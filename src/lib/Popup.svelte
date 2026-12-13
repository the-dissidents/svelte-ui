<script lang="ts">
import type { Snippet } from 'svelte';
import type { HTMLAttributes } from 'svelte/elements';
import { Debug } from './Debug.js';

export type PopupOpen = {
  left: number, top: number, width?: number, height?: number,
  popupWidth?: number, popupHeight?: number
}

export type TooltipPosition = 'top' | 'bottom' | 'left' | 'right';

interface Props extends HTMLAttributes<HTMLSpanElement> {
  kind?: 'panel' | 'tooltip';
  manual?: boolean,
  offset?: number,
  maxWidth?: string;
  position?: TooltipPosition;
  onclose?: () => void;
  children?: Snippet;
}

let {
  position = 'top', kind = 'panel', maxWidth = '200px', manual,
  offset = 5, onclose, children, class: class_, ...rest
}: Props = $props();

let id = $props.id();
let transformClass = $state('');
let isOpen = false;
let tooltip: HTMLElement | undefined = $state();

const OPPOSITE: Record<TooltipPosition, TooltipPosition> = {
  top: 'bottom',
  bottom: 'top',
  left: 'right',
  right: 'left',
};

const PERPENDICULAR: Record<TooltipPosition, [TooltipPosition, TooltipPosition]> = {
  top: ['left', 'right'],
  bottom: ['left', 'right'],
  left: ['top', 'bottom'],
  right: ['top', 'bottom'],
};

function clamp(value: number, min: number, max: number) {
  return Math.max(min, Math.min(max, value));
}

/** The viewport used by `position: fixed` (excludes scrollbars). */
function viewportSize(): [number, number] {
  const root = document.documentElement;
  return [root.clientWidth, root.clientHeight];
}

/**
 * `position` is only a preference: try it first, then fall back to the
 * opposite and perpendicular sides before clamping into the viewport.
 */
function computePosition(
  rect: DOMRect, preferred: TooltipPosition, popupWidth: number, popupHeight: number
): [TooltipPosition, number, number] {
  const [vw, vh] = viewportSize();

  function fits(pos: TooltipPosition): boolean {
    switch (pos) {
      case 'top':
        return rect.top - offset >= popupHeight;
      case 'bottom':
        return rect.bottom + offset + popupHeight <= vh;
      case 'left':
        return rect.left - offset >= popupWidth;
      case 'right':
        return rect.right + offset + popupWidth <= vw;
    }
  }
  function room(pos: TooltipPosition): number {
    switch (pos) {
      case 'top':
        return rect.top - offset;
      case 'bottom':
        return vh - rect.bottom - offset;
      case 'left':
        return rect.left - offset;
      case 'right':
        return vw - rect.right - offset;
    }
  }

  // Prefer `position`, then the opposite side, then the perpendicular sides
  // (most room first). If nothing fits, use the side with the most room.
  const extras = [...PERPENDICULAR[preferred]].sort((a, b) => room(b) - room(a));
  const candidates = [preferred, OPPOSITE[preferred], ...extras];

  let pos = candidates.find((p) => fits(p));
  if (pos === undefined) {
    pos = candidates.reduce((best, p) => room(p) > room(best) ? p : best);
  }

  switch (pos) {
    case 'top': {
      const x = clamp(rect.left + rect.width / 2, popupWidth / 2, vw - popupWidth / 2);
      const y = clamp(rect.top - offset, popupHeight, vh);
      return [pos, x, y];
    }
    case 'bottom': {
      const x = clamp(rect.left + rect.width / 2, popupWidth / 2, vw - popupWidth / 2);
      const y = clamp(rect.bottom + offset, 0, vh - popupHeight);
      return [pos, x, y];
    }
    case 'left': {
      const y = clamp(rect.top + rect.height / 2, popupHeight / 2, vh - popupHeight / 2);
      const x = clamp(rect.left - offset, popupWidth, vw);
      return [pos, x, y];
    }
    case 'right': {
      const y = clamp(rect.top + rect.height / 2, popupHeight / 2, vh - popupHeight / 2);
      const x = clamp(rect.right + offset, 0, vw - popupWidth);
      return [pos, x, y];
    }
  }
}

export function open({left, top, width = 0, height = 0, popupHeight, popupWidth}: PopupOpen) {
  Debug.assert(tooltip !== undefined);
  tooltip.style.width = popupWidth ? `${popupWidth}px` : '';
  tooltip.style.height = popupHeight ? `${popupHeight}px` : '';
  tooltip.showPopover();

  const pw = popupWidth ?? tooltip.offsetWidth;
  const ph = popupHeight ?? tooltip.offsetHeight;
  const [pos, x, y] = computePosition(
    new DOMRect(left, top, width, height), position, pw, ph);

  tooltip.style.left = `${Math.round(x)}px`;
  tooltip.style.top = `${Math.round(y)}px`;
  transformClass = pos;
};

export function openAt(x: number, y: number, w?: number, h?: number) {
  Debug.assert(tooltip !== undefined);
  tooltip.style.left = `${x}px`;
  tooltip.style.top = `${y}px`;
  tooltip.style.width = w ? `${w}px` : '';
  tooltip.style.height = h ? `${h}px` : '';
  transformClass = '';
  tooltip.showPopover();
}

export function close() {
  Debug.assert(tooltip !== undefined);
  if (!isOpen) return;
  tooltip.hidePopover();
}

export function openState() {
  return isOpen;
}

</script>

<style lang='scss'>
  @use 'parameters.sass' as *;

  @media (prefers-color-scheme: light) {
    .tooltip {
      background-color: v(page-background-dark);
      color: v(text-dark);
      box-shadow: 1px 3px 10px -3px v(shadow-dark);
    }
    .panel {
      background-color: v(page-background-light);
      color: v(text-light);
      box-shadow: 1px 3px 10px -3px v(shadow-light);
    }
  }
  @media (prefers-color-scheme: dark) {
    .tooltip {
      background-color: v(page-background-medium);
      color: v(text-light);
      box-shadow: 1px 3px 10px -3px v(shadow-light);
    }
    .panel {
      background-color: v(page-background-dark);
      color: v(text-dark);
      box-shadow: 1px 3px 10px -1px v(shadow-dark);
    }
  }

  .popup {
    border: none;
    border-radius: 6px;
    padding: 6px 8px;
    margin: 0;
    position: fixed;
    inset: auto;

    transition: opacity 0.2s;
    opacity: 0;

    &:popover-open {
      opacity: 1;
      @starting-style {
        & {
          opacity: 0;
        }
      }
    }
  }

  .tooltip {
    text-align: start;
    white-space: pre-wrap;
    font-size: 0.85rem;
    line-height: 1.25;
  }

  .panel {
    font-size: 0.85rem;
  }

  .right {
    transform: translate(0%, -50%);
  }
  .left {
    transform: translate(-100%, -50%);
  }
  .top {
    transform: translate(-50%, -100%);
  }
  .bottom {
    transform: translate(-50%, 0);
  }
</style>

<span popover={
      manual ? 'manual'
    : kind == 'tooltip' ? 'hint' : 'auto'
  }
  bind:this={tooltip}
  style="max-width: {maxWidth};"
  role={kind == 'tooltip' ? 'tooltip' : 'toolbar'}
  id={`${id}-tooltip`}
  class={[`popup ${kind} ${transformClass}`, class_]}
  ontoggle={(e) => {
    isOpen = e.newState == 'open';
    if (!isOpen) onclose?.();
  }}
  {...rest}
>
  {@render children?.()}
</span>
