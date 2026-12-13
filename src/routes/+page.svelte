<script lang="ts">
  import * as Color from "colorjs.io/fn";
  Color.ColorSpace.register(Color.sRGB);
  Color.ColorSpace.register(Color.HSL);
  Color.ColorSpace.register(Color.OKLCH);

  import "../lib/utility.scss";

  import Collapsible from "$lib/Collapsible.svelte";
  import NumberInput from "$lib/NumberInput.svelte";
  import Tooltip, { type TooltipPosition } from "$lib/Tooltip.svelte";
  import OrderableList from "$lib/OrderableList.svelte";
  import TabView from "$lib/TabView/TabView.svelte";
  import TabPage from "$lib/TabView/TabPage.svelte";
  import Colorpicker from "$lib/Colorpicker.svelte";
  import Resizer from "$lib/Resizer.svelte";
  import Banner from "$lib/Banner.svelte";
  import { overlayMenu } from "$lib/OverlayMenu.svelte";
  import ListView from "$lib/ListView.svelte";
  import { showProgress } from "$lib/ProgressDialog.svelte";
  import ButtonStrip from "$lib/ButtonStrip/ButtonStrip.svelte";
  import StripItem from "$lib/ButtonStrip/StripItem.svelte";
  import StripRadioItem from "$lib/ButtonStrip/StripRadioItem.svelte";
  import StripCheckbox from "$lib/ButtonStrip/StripCheckbox.svelte";
  import ConfigTable from "$lib/ConfigTable/ConfigTable.svelte";
  import ConfigRow from "$lib/ConfigTable/ConfigRow.svelte";
  import Popup from "$lib/Popup.svelte";
  import { showConfirmationPopup } from "$lib/ConfirmationPopup.svelte";
  import { showInputPopup } from "$lib/InputPopup.svelte";
  import ScrollShadows, { scrollShadows } from "$lib/ScrollShadows.svelte";
  import { SvelteMap } from "svelte/reactivity";
  import TreeView, { type TreeViewItem } from "$lib/TreeView/TreeView.svelte";
  import TreeButtonItem from "$lib/TreeView/TreeButtonItem.svelte";

  let value = $state(1.23);
  let tooltipPos: TooltipPosition = $state('bottom');

  function randomString(len = 15) {
    let cps: number[] = [];
    for (let i = 0; i < len; i++)
      cps.push(Math.floor(Math.random() * (122 - 65)) + 65);
    return String.fromCharCode(...cps);
  }

  const list2 = $state<{
      a: number;
      b: string;
      c: boolean;
  }[]>([]);
  for (let i = 0; i < 50; i++)
    list2.push({
      a: Math.round(Math.random() * 1000),
      b: randomString(Math.random() * 50 + 5),
      c: Math.random() > 0.3
    });

  const list = $state<{text: string}[]>([]);
  for (let i = 0; i < 20; i++)
    list.push({text: randomString(Math.random() * 10 + 5)});

  let leftPane = $state<HTMLElement>();
  let topPane = $state<HTMLElement>();

  let errorBanner = $state(false);
  let infoBanner = $state(false);
  let disableStrips = $state(false);

  let manual = $state(true);
  let popup: Popup;

  let customTabs = new SvelteMap<string, { alignment: 'start' | 'end' }>();
  let counter = 0;

  type TreeItem = TreeViewItem<{text: string, n: number}, {text: string}>;
  let treeView = $state<TreeView<{text: string, n: number}, {text: string}>>();
</script>

<style lang="scss" global>
  @use '../lib/main.sass' as *;
  @include configure();

  article {
    width: 100vw;
    display: flex;
    flex-direction: column;
    align-items: center;
  }
  main {
    width: 800px;
  }
  label {
    display: flex;
    flex-direction: row;
    margin-bottom: 5px;
  }
  hr {
    margin-block: 5px;
  }
</style>

<Banner style='error' bind:open={errorBanner}
  text="this is an error banner without buttons"/>

<Banner style='normal' bind:open={infoBanner}
  text="this is a normal banner with 3 buttons"
  buttons={[
    { name: '1', localizedName: () => 'Button A' },
    { name: '2', localizedName: () => 'Button B' },
    { name: '2', localizedName: () => 'Button C' }
  ]}/>

<article>
<main>
  <h1>Svelte UI test page by <code>@the-dissidents</code></h1>

  <div class="vlayout">
    <div class="hlayout" style="height: 500px;" bind:this={topPane}>
      <div bind:this={leftPane} style="width: 300px;">
        <TabView>
          <TabPage id="1">
            {#snippet header()}
              Common
            {/snippet}

            <Collapsible active={true}
              showCheck={true} checked={true}
            >
              {#snippet header()}
                <span class="hlayout">
                  <span class="flexgrow">
                    Custom header <span style="color:gray">(value=<code>{value}</code>)</span>
                  </span>
                  <span>right</span>
                </span>
              {/snippet}
              <ConfigTable>
                <ConfigRow name="first" checked={true}>
                  <NumberInput bind:value step="0.01"/>
                </ConfigRow>
                <ConfigRow name="second">
                  <button>hello</button>
                </ConfigRow>
                <ConfigRow name="this is a really long item name">
                  <textarea>textarea</textarea>
                </ConfigRow>
              </ConfigTable>

              <h5>ButtonStrip</h5>
              <div style="display: flex; flex-direction: column; gap: 5px">
                <label>
                  <input type='checkbox' bind:checked={disableStrips}>
                  disable button strips
                </label>
                <ButtonStrip disabled={disableStrips}>
                  <StripItem>copy</StripItem>
                  <StripItem>cut</StripItem>
                  <StripItem disabled>paste</StripItem>
                </ButtonStrip>
                <ButtonStrip selectValue="1" disabled={disableStrips}>
                  <StripRadioItem value=0 disabled>disabled</StripRadioItem>
                  <StripRadioItem value=1>first</StripRadioItem>
                  <StripRadioItem value=2>second</StripRadioItem>
                  <StripRadioItem value=3>third</StripRadioItem>
                </ButtonStrip>
                <ButtonStrip selectValue="2" disabled={disableStrips}>
                  <StripRadioItem value=1>mixed</StripRadioItem>
                  <StripRadioItem value=2>radios</StripRadioItem>
                  <StripCheckbox value={false}>and</StripCheckbox>
                  <StripCheckbox value={true}>checkboxes</StripCheckbox>
                </ButtonStrip>
              </div>
            </Collapsible>

            <Collapsible header="Styled native controls" active={true}>
              <button>button</button>
              <button disabled>disabled button</button>
              <br>
              <select value="disabled select" disabled>
                <option>disabled select</option>
                <option>second</option>
                <option>third</option>
              </select>
              <select value="second">
                <option>first</option>
                <option>second</option>
                <option>third</option>
              </select>
              <label>
                Slider:
                <input type='range' min="0" max="100" value="5" />
              </label>

              <hr>

              <div class="hlayout" style="gap: 0 1em;">
                <div class="vlayout">
                  <label>
                    <input type='checkbox' checked>
                    Ketchup
                  </label>
                  <label>
                    <input type='checkbox' disabled>
                    Yoghurt
                  </label>
                  <label>
                    <input type='checkbox'>
                    Mayonnaise
                  </label>
                </div>
                <div class="vlayout">
                  <label>
                    <input type='radio' name='1'>
                    Email
                  </label>
                  <label>
                    <input type='radio' name='1' checked>
                    Phone
                  </label>
                  <label>
                    <input type='radio' name='1'>
                    Mail
                  </label>
                  <label>
                    <input type='radio' name='1' disabled>
                    Telepathy
                  </label>
                </div>
              </div>

              <h5>Text inputs</h5>
              <label>
                text:
                <input type="text" placeholder="placeholder">
              </label>
              <label>
                disabled text:
                <input type="text" placeholder="placeholder" disabled>
              </label>
              <textarea>textarea...</textarea>
              <textarea disabled>disabled textarea...</textarea>

              <h5>Button-style checkboxes</h5>
              <label>
                <input type='checkbox' class="button">
                aka Toggle Button
              </label>
              <br>
              <label class="left">
                <input type='checkbox' class="button">
                Bold
              </label><label class="middle">
                <input type='checkbox' class="button">
                Italic
              </label><label class="middle">
                <input type='checkbox' class="button" disabled>
                Disabled
              </label><label class="right">
                <input type='checkbox' class="button">
                Underline
              </label>
            </Collapsible>
          </TabPage>

          <TabPage id="3">
            {#snippet header()}
              Scrolling shadows
            {/snippet}
            <ScrollShadows>
              <ol role="listbox" style="max-height: 250px;" {@attach scrollShadows}>
                {#each list as {text}}
                  <li>{text} with shadows</li>
                {/each}
              </ol>
            </ScrollShadows>
          </TabPage>

          <TabPage id="2" alignment='end'>
            {#snippet header()}
              Advanced
            {/snippet}

            <h5>Colorpicker</h5>
            <Colorpicker color={Color.getColor('pink')}
              onchange={(c) => console.log('change', $state.snapshot(c))}
              oninput={(c) => console.log('input', $state.snapshot(c))} />

            <h5>Overlay menu</h5>

            <button onclick={() => {
              overlayMenu([
                { text: 'first item' },
                { text: 'second item' },
                { text: 'third item' },
              ], {
                title: 'overlay menu title',
                text: 'Choose one of the items',
                emptyText: '(no items)'
              });
            }}>
              show overlay menu
            </button>

            <h5>Popups</h5>

            <select bind:value={tooltipPos}>
              <option value="top">top</option>
              <option value="left">left</option>
              <option value="right">right</option>
              <option value="bottom">bottom</option>
            </select>

            <Tooltip position={tooltipPos} text="content of tooltip">
              <button>tooltip</button>
            </Tooltip>

            <button onclick={(ev) => popup.open(ev.currentTarget.getBoundingClientRect())}>
              popup
            </button>
            <label>
              <input type='checkbox' class="button" bind:checked={manual}>
              manual
            </label>
            <Popup bind:this={popup} {manual}>
              <h5>Popup content</h5>
              <button>content</button>
              <button onclick={() => popup.close()}>close</button>
            </Popup>

            <button onclick={(e) => showConfirmationPopup(e.currentTarget, 'prompt string')}>
              confirmation
            </button>

            <button onclick={(e) => showConfirmationPopup(e.currentTarget, 'yes',
              { text: 'are you sure to delete?'}
            )}>
              confirmation w/ text
            </button>

            <button onclick={(e) => showConfirmationPopup(e.currentTarget, 'ok',
              { text: 'Error when submitting', type: 'error' },
            )}>
              confirmation w/ error
            </button>

            <button onclick={(e) => showInputPopup(e.currentTarget, 'must include the letter z', {
              validate: (v) => v.includes('z')
            })}>
              input
            </button>

            <h5>Listbox</h5>
            <ol role="listbox" style="max-height: 250px;">
              {#each list as {text}}
                <li>{text}</li>
              {/each}
            </ol>
          </TabPage>

          {#each customTabs as [id, tab] (id)}
            <TabPage {id} header={id} alignment={tab.alignment}
              reorderable={true}
              onCloseRequested={() => customTabs.delete(id)}
            >
              custom tab {id}
            </TabPage>
          {/each}
        </TabView>
      </div>
      <Resizer first={leftPane} vertical={true}/>
      <div class="flexgrow" style="overflow-y: scroll;">
        <h5>TreeView</h5>
        <button onclick={() => treeView?.reload()}>reload</button>
        <span>selected: {treeView?.getSelected()}</span>
        <TreeView bind:this={treeView} getItems={async (item): Promise<TreeItem[]> => {
          const result = $state<TreeItem[]>([]);
          for (let i = 0; i < 5; i++) {
            const id = item ? `${item.key}/${i}` : `~/${i}`;
            result.push(i < 3
              ? { key: id, leaf: true,
                  data: { text: `item ${id}`, n: 0 } }
              : { key: id, leaf: false,
                  data: { text: `node ${id}` } });
          }
          await new Promise((r) => setTimeout(r, 500));
          return result;
        }} style="max-height: 10em;">
          {#snippet leaf({data})}
            <TreeButtonItem onclick={() => {data.n++}}>
              {data.text} ({data.n})
            </TreeButtonItem>
          {/snippet}
          {#snippet node({data})}
            {data.text}
          {/snippet}
        </TreeView>

        <h5>ListView</h5>
        <ListView style="max-height: 300px; overflow-x:hidden;"
          columns={[
            ['a', { header: 'number', align: 'end' }],
            ['b', { header: 'string', width: '1fr', ellipsis: true }],
            ['c', { header: 'ok' }],
            ['d', { header: 'button' }]
          ]}
          items={list2}
        >
          {#snippet a(item)}
            {item.a}
          {/snippet}
          {#snippet b(item)}
            {item.b}
          {/snippet}
          {#snippet c(item)}
            {item.c ? '✅' : '❌'}
          {/snippet}
          {#snippet d()}
            <button>hi</button>
          {/snippet}
        </ListView>

        <h5>You can reorder this list</h5>
        <OrderableList list={list}>
          {#snippet row(item)}
            <input type="text" bind:value={item.text}
              style="width: 100%; height: 1lh;" />
          {/snippet}
        </OrderableList>
      </div>
    </div>
    <Resizer first={topPane}/>
    <div>
      <button onclick={() => errorBanner = true}>
        show error banner
      </button>
      <button onclick={() => infoBanner = true}>
        show info banner
      </button>
      <button onclick={() => showProgress(async (a) => {
        const max = 100;
        for (let i = 0; i < max; i++) {
          a(i / max, `${i} / ${max}`);
          await new Promise((r) => setTimeout(r, 100));
        }
      }, 'title')}>
        show progress modal
      </button>
      <button onclick={() => showProgress(async () => {
        await new Promise((r) => setTimeout(r, 2000));
      }, 'title', null)}>
        show progress modal (indeterminate)
      </button>
      <button onclick={() => {
        customTabs.set('custom' + counter.toString(), { alignment: 'start' });
        counter++;
      }}>add custom tab on left</button>
      <button onclick={() => {
        customTabs.set('custom' + counter.toString(), { alignment: 'end' });
        counter++;
      }}>add custom tab on right</button>
    </div>
  </div>
</main>

</article>
