# Cellsius — Technical Wiki

This is the full technical reference for Cellsius: every variable the engine understands, how the templating and theming systems work behind the scenes, and what each activation, click, and keystroke actually does. It is the companion to the [README](./README.md), which covers the high-level feature tour.


## 1. The Workspace: (`elements.json`)

Cellsius uses the file  **`elements.json`** as the source to generate the entire TUI. This moves the creation of TUI layouts to a single JSON file that Cellsius uses for all TUI designing.

```json
{
  "my_panel": {
    "type": ["button"],
    "icon": ["◈"],
    "label": ["my panel"],
    "w": ["40%"],
    "h": ["60%"],
    "anchor": ["50%,50%"],
    "position": ["x:50%,y:50%"]
  }
}
```

Each different visual element is defined within the **`elements.json`** as separate objects within the json. Every element then has a variety of variables that can be defined by creating arrays/ number values/ booleans within the element object. Most element array type variables support multiple items, allowing variables to cycle through the item values (most cycling is done by interacting with the element). There are then modifiers that can be added to many variable values allowing special behaviours and values.

### Elements

Cellsius uses predefined elements as objects within the TUI to perform a wide variety of tasks. The behaviour of these elements have been polished for user interaction by relentless self testing, while still offering a variety of settings.

Element types:
- button
- textbox
- input
- list
- item
- trackpad
- scroll
- slider


### Variables

Every element has multiple variables to help define its look and function. If variables that are necessary to the element are missing or broken, they will revert to the default value for that variable.

| Variable | Supported Elements | Value Type | Variable Type | Default | Purpose |
|---|---|---|---|---|---|
| `type` | all | array | string | `button` | Defines the type of element |
| `w` | all | array | string | none | Defines the element width |
| `h` | all | array | string | none | Defines the element height |
| `anchor` | all | array | string | `50%,50%` | Defines the anchor point position (within the element) of the item for positioning |
| `position` | all | array | string | `x: 50%, y:50%` | Defines the position of the element within the TUI window |
| `border` | all | array | string | `┌,─,┐,│,│,└,─,┘` | Defines the border styling of the element |
| `border-highlight` | all | array | string | `┌,─,┐,│,│,└,─,┘` | Defines the border highlight styling of the element |
| `odd-x` | all | boolean |  | `false` | Forces the element to only resize to odd value widths |
| `even-x` | all | boolean |  | `false` | Forces the element to only resize to even value widths |
| `odd-y` | all | boolean |  | `false` | Forces the element to only resize to even value heights |
| `even-y` | all | boolean |  | `false` | Forces the element to only resize to even value heights |
| `hidden` | all | boolean |  | `false` | Defines the visibility of an element |
| `toggles` | all | array | string | none | Toggles the visibility of defined elements |
| `growToFit` | all | boolean |  | `true` | Allows the element to grow in size to accommodate inside displayed values |
| `icon` | button, input, list, item, trackpad, scroll | array | string | | Defines the element icon character/ string |
| `label` | all | array | string | | Defines the element text within |
| `alignment` | textbox, input, trackpad | array | string | `center,center` | Defines the text alignment (`"h,v"`) within the element |
| `icon-alignment` | button | array | string | `center,center` | Defines the icon placement (`"h,v"`) within the button |
| `label-alignment` | button | array | string | `center,center` | Defines the label placement (`"h,v"`) within the button |
| `icon-priority` | button | array | string | `before` | Which of the icon / label comes first when they share a row |
| `action` | all | array | string | | Defines the element fire ability (usually system inputs) |
| `action-hold` | all | array | string | | Defines the element fire ability on hold (usually system inputs) |
| `ability` | all | array | string | | Defines the element fire ability (the same as action but hidden from the supplementary **`binary.json`**) |
| `sensitivity` | trackpad, scroll | array | string/ number | 4 (trackpad) / 5 (scroll) | Defines the input sensitivity for mouse position based elements |
| `compass` | trackpad, scroll | array | string | | Defines the direction based input for mouse position based elements |
| `scale` | slider | array | string | `["1","10","1","0","h"]` | Defines the slider value range: `[lowest, highest, step, start, orientation]` |
| `track` | slider | array | string | `["","-","|"," ",""]` | Defines the slider track symbols: `[start, active, place, inactive, end]` |
| `count` | slider | scalar | number | scale start | The slider's current value; saved to the **`binary.json`** and restored on load |
| `shortcut` | all | array | string | | Defines the keyboard shortcut for moving focus to the element |
| `items` | list | scalar | number | | Caps the number of visible item rows; overflow enables `⋯` scrolling |
| `itemBackground` | list | array | string | | Defines the default colours of list items within a list |
| `itemAlignment` | list | array | string | | Defines the default alignment of list information within a list |



### Special Values

[elementname].[side]

### Modifying Values

Values can be modified with both basic math, and modifier variables to create more functionality within Cellsius.

#### Math

Element variables that result in the value being a number, such as "h": ["6"] can use simple math. Most notably the math can allow the numbers to be percentages such as "h": ["60%"] *(For H & W element variables percentages will be based on window size, but all others will be based on the element size within the window).*

Other than percentages adding math to values can support functions such as: 
- "10%-4"
- "8*30%"
- "40%/6".

*all units are 1 character cell*

##### Clamping Numbers

Number based values (string or number) can be clamped by "<" to restrict values.

- "5<10%" - ten percent but no smaller than 5
- "2<50%<10" - fifty percent but no larger than 10, or smaller than 1
- "20%<15" - twenty percent but no larger than 15

#### Modifiers

Modifiers are special strings you can add to values within variables to affect their behaviour. They are written as bracketed tags attached to the edges of a value, and come in two kinds:

- **Flag modifiers** — `[!]`, `[HOT]`, `[&&]`, `[._._.]`. Recognized at **either edge** of a value; placement and order never matter (`"[!]date[&&]"` ≡ `"[&&][!]date"` ≡ `"date[!][&&]"`).
- **Content-bearing modifiers** — `[#]`, `[#,#]`, `[FETCH]`, `[SET]`. Recognized at the **leading edge** only; the rest of the value is their payload (a script command, a fetch reference, or a set target).

Only exact registered tags match — any other bracket text (a `[sep]` inside a FETCH, shell globs in a plain command) passes through untouched. Every marker is stripped before a value is used in memory, so the app only ever works with the clean core.

| Modifier | Supported Variables | Kind | Purpose |
|---|---|---|---|
| `[!]` | all cycling value lists: icon, label, position, w, h, action, ability, toggles, border, border-highlight | flag | Advances the value's cycle at click **start** instead of click release; turns a `@<button>` / `#<code>` action into a press-time hold |
| `[HOT]` | any (meaningful on action and compass values) | flag | Makes the value immune to the `FRZ` freeze — an element whose freeze-relevant values are all `[HOT]` ignores FRZ completely |
| `[&&]` | action, ability | flag | Fires the value **together with** the next value(s) in its cycle — a two/three/four… in one |
| `[._._.]` | ability (and ability-hold) | flag | Makes the ability fire **after** the element's action instead of before it |
| `[#]` | icon, label | content | Runs the text after it as a shell command (`sh -c`); the trimmed stdout becomes the value until the cycle refreshes it |
| `[#,#]` | icon, label | content | Like `[#]`, but splits the stdout on the `[\]` separator into **multiple cycle values** |
| `[FETCH]` | all value lists | content | References another registered element's array and resolves it synchronously on every read |
| `[SET]` | action, ability | content | **Assigns** a computed value to a target element variable — never runs as a command |

#### Math With Modifiers


### Render Order

Elements will render in order they are defined in the **`elements.json`** file. Elements defined lower in the **`elements.json`** will render on top of elements defined earlier in the **`elements.json`**.

## 2. Element Types

### button -
The `button` element is the standard default element, and the most simple. It has an action or/ & ability values that fire on either click or click release. Buttons also have a long press and turbo. 

Timings are: regular (≤250 ms), long click (250 ms–1.5 s fires `action-hold` at release, or the regular action without one), or turbo (≥1.5 s — the regular action repeats at 120 ms while held).

#### Special button Variables

- `icon-alignment` — the icon's placement inside the button (`"h,v"`: `left`/`center`/`right` × `top`/`center`/`bottom`, default `center,center`; both word orders accepted, `middle` = `center`)
- `label-alignment` — the label's placement inside the button (same syntax and default)
- `icon-priority` — `"before"` (default) = the icon comes first when the element shrinks so the icon and label share one row; `"after"` = the label comes first

Alignment is per-axis and independent: moving the label never moves the icon and vice versa, and where the icon's cell intersects the label's cells the **icon is drawn on top**. When the icon and label use the **same** alignment they do not overlay — they sit **next to** each other on that shared alignment, icon first. The defaults (`center,center` for both) show an unconfigured icon+label button side by side, centered. All three are serialized to the **`binary.json`** only when defined (a file value overrides the template).

### textbox
The `textbox` element is a rectangular block meant to be filled with text at all times. The text inside is highlightable, selectable, copyable, and scrollable. The textbox can also be navigated from within by using the keyboard. If a textbox's label becomes too long to fit within, and `growToFit` is set to `false`, the textbox will ellipse the text automatically to fit the container (this is where scrolling comes in). The textbox has no scrollbar, and uses the ellipse to signify that there is more information in a direction.

#### Special textbox Variables

- `alignment` — the text placement (`"h,v"`: `left`/`center`/`right` × `top`/`center`/`bottom`, default `center,center`)

*(A textbox's style block in the **`binary.json`** also omits the `icon` variable entirely — it has no symbol colour.)*

### input
The `input` element behaves like a textbox visually until interacted with. On interaction the element label disappears and the user can then type into the input element, with the respective typed text showing where the label was. Like a `textbox` the `input` text that is typed in is highlightable, selectable, copyable, scrollable, but also able to be deleted and cut.

#### Special input Variables

- `alignment` — the same as a `textbox` (`"h,v"` text placement, default `center,center`)

*(The typed value is session-only — it is never written to the **`binary.json`**.)*

### list
The `list` element renders a fixed-height box of item blocks. The items are their own `item` elements (declared separately in the **`elements.json`** with `"type": ["item"]`) stacked inside the list in registration order. When the items overflow the box, input-style `⋯` rows appear — the top `⋯` shows while scrolled, the bottom `⋯` when more items are below — and clicking an ellipsis row (or scrolling the mouse wheel over the list) moves one item at a time. Item heights are layout-driven: each item gets its minimum (3 rows with a border, 1 without) plus an even share of the leftover space, so heights stay constant while scrolling. Items are selectable by row: Enter/Space on the highlighted list enters item mode, and pressing Enter again fires that item's `action`/`ability`. List clicks fire on click release — a plain click selects the row under the release, a drag past 3 rows turns the list into a scrollbar.

#### Special list Variables

- `items` — caps the number of visible item rows (`min(Items, item count)`); overflow enables the `⋯` scrolling
- `itemBackground` — the default background colour of the list's items (item `i` uses `values[min(i, len-1)]` — the first value hits the first item, the last value covers the rest)
- `itemBorderType` — the border shape of the items (`""` renders them borderless; undefined falls back to the item's own theme block, then the list's own border)
- `itemAlignment` — the item text alignment (`"h,v"`: `left`/`center`/`right` × `top`/`center`/`bottom`, default `center,center`)
- the rest of the `item*` style mirror: `itemForeground`, `itemIconForeground`, `itemIconBackground`, `itemBorderForeground`, `itemBorderBackground` and their `...Highlight` variants — the full element style mirror, styling the items positionally

### item
The `item` element is a button that lives inside a list. Items are declared like any other element (with `"type": ["item"]`) but never render on the canvas themselves — the parent `list` displays them as its item blocks, and the list's `item*` variables style them positionally. Each item keeps its own full style block in the **`binary.json`** so items stay individually restylable (a pending colour/border pick paints all of a list's items at once). An item's label wraps into the lines its allocated height allows and ellipsizes on the right when the text overflows.

#### Special item Variables

None that I know of — an item is a button confined to its list, with its `action`/`ability` firing on Enter while in item mode.

### trackpad
The `trackpad` element converts a press-drag into relative cursor movement. Each dragged cell emits `sensitivity` pixels of pointer motion in the session the app runs in; the drag keeps tracking beyond the element's bounds like a real trackpad and ends on release with no click, no action, and no cycles. Keyboard activation is a silent no-op. It renders iconless like a textbox — border-only focus highlight — showing its label, or a centered crosshair glyph when both label and icon are empty.

#### Special trackpad Variables

- `sensitivity` — the cursor pixels moved per dragged cell (default 4; a value list, so it can be a `[FETCH]` reference)
- `alignment` — the label's text placement (`"h,v"`, default `center,center`)
- `compass` — not used for dragging; only matters for the freeze — a trackpad whose compass values all carry `[HOT]` ignores the `FRZ` freeze (with no compass it freezes like any drag surface)

### scroll
The `scroll` element converts a press-drag into wheel events. The press point is the origin and the drag direction is the dominant axis of the press-origin vector (north/south = vertical, west/east = horizontal); the element's `compass` defines what each direction fires. Each cell on the dominant axis accumulates `sensitivity`/10 of a wheel notch, and whole notches are injected into the session (wheel scrolls, or tilt ticks folded onto the horizontal axis). A scroll-element CLICK — a press+release that fired no notches and released within 2 cells of the press point — fires the element's `action`/`ability` like a button: regular (≤250 ms), long click (250 ms–1.5 s fires `action-hold` at release, or the regular action without one), or turbo (≥1.5 s — the regular action repeats at 120 ms while held). Scrolling cancels the hold at any time after the press, so a scroll never triggers long-press or turbo (the one exception: a turbo that already engaged survives scrolling and keeps repeating).

#### Special scroll Variables

- `sensitivity` — the wheel rate, 1–10 (default 5; a notch fires every `sensitivity`/10 cells)
- `compass` — mandatory `"direction.action"` pairs, e.g. `["north.@north", "south.@south", "west.@tiltleft", "east.@tiltright"]` — direction one of west/east/north/south, action one of `@north`/`@south`/`@west`/`@east` (wheel scrolls) or `@tiltleft`/`@tiltright` (wheel tilts); a direction with no definition fires nothing, and an empty or broken compass disables the whole scroll element

### slider
The `slider` element renders like a scroll element plus a track — a strip centered on the orientation axis showing the current value. The value range comes from `scale`, the track symbols from `track`, and the current value is `count`. Press-drags scrub the count (east/north +, west/south −, snapped to the step grid), a plain click on the track jumps the count to that position at the click start, and a plain click off the track fires the element's `action`/`ability` like a scroll-element click (regular/long/turbo zones; a fired step cancels the hold). The count is readable anywhere via `[FETCH]element.count`. Keyboard activation is a silent no-op, and sliders freeze like drag surfaces.

#### Special slider Variables

- `scale` — the value range, `[lowest, highest, step, start, orientation]` (e.g. `["-10","10","1","0","h"]`); `step` is the value per dragged cell, or empty (`""`) for auto (one cell = one track division, the full track always spans the range); orientation `"v"` renders a vertical track. Broken/missing falls back to `["1","10","1","0","h"]`
- `track` — the five symbol slots `[start, active, place, inactive, end]` (default `["","-","|"," ",""]`; an empty slot renders nothing and the fills expand into that spot). Any slot may be a comma-separated list (e.g. `"▁,▂,▃,▄,▅,▆,▇,█"`) shown as a gradient across the track
- `count` — the slider's current value; starts at the scale's start value, saved to the **`binary.json`** and restored on load, editable after build

## 3. Modifier Types

#### `[!]` — press marker

A value carrying `[!]` advances its cycle at click **start** instead of click release: the click that cycles to it uses the value immediately (it is "press-armed"). On a mouse-button action (`@left` etc.) or keystroke (`#72`) the marker goes further and turns the click into a **press-time hold**: the input presses at the click start and stays down until the click's release lifts it (no hold action engages). Tilt actions (`@tiltleft`/`@tiltright`) have no press/release pair and are unaffected; keyboard triggers cannot observe a release, so they keep the instant press+release. Composes with every other modifier: `"[HOT][!]FRZ"`, `"[!][#]date"`, `"[!][SET]senbar.count,(senbar.count)+1"`, `"[!]y[&&]"`.

#### `[HOT]` — freeze immunity

A value carrying `[HOT]` keeps working while the app is frozen (an `FRZ` action is active). An element whose freeze-relevant values are **all** `[HOT]` completely ignores FRZ — buttons: the action cycle; drag surfaces (trackpad/scroll): the compass. Composes with `[!]` and scripted markers: `"[HOT][!]FRZ"`, `"[HOT][#]date"`.

#### `[&&]` — fire-together chain

An action/ability value carrying `[&&]` fires **together with** the next value(s) in its cycle; consecutive `[&&]` values string into one group, stopping at the first unmarked value or the list end — the chain never wraps (an all-marked list fires itself every time without looping). The chain group is always **last** in the fire order (after the normal ability/action ordering, including `[._._.]` after-abilities; the marker dominates `[._._.]` — a value carrying both joins the chain group). The fired chain positions are consumed by the cycle advance, so the same string fires together on every pass: `"action": ["a[&&]", "b[&&]", "c", "d"]` fires `a+b+c`, then `d`, then `a+b+c`. Composes with `[!]` (`"[!]y[&&]"` fires the whole chain on the landing press) and `[SET]` (a chain of `[SET]` values fires together). Ignored on hold values — `action-hold`/`ability-hold` never cycle.

#### `[._._.]` — after marker

An ability value carrying `[._._.]` fires **after** the element's action instead of before it (the default order is ability first). Ignored when the element has no action. On an ability-hold value it still means "after the action-hold". `[&&]` dominates it.

#### `[#]` — scripted single value

Runs the text after it as a shell command (`sh -c`, stdout captured, stderr discarded, own process group) in the background; the trimmed stdout becomes the value until the cycle refreshes it. **Every arrival at a scripted slot re-runs its script** (async — the advance never waits and the cycle is never blocked); the previous output keeps showing while a run is in flight and is kept on a failed/empty run (no timeout — a hung script just never delivers). A scripted value at the initial position resolves at startup, so textbox/input content and list-item first labels resolve the same way (they never cycle). Session-only, never serialized. Example: `"label": ["CTRL", "[#]date +'%T'"]` — a live clock refreshed on every click.

#### `[#,#]` — scripted multi value

Like `[#]`, but the stdout is split on the `[\]` separator into **multiple cycle values** (chunks trimmed, empty ones dropped, no cap). Each generated chunk may carry its own `[!]` press marker. Wrapping the cycle **discards** the generated values and the next arrival re-runs fresh. Session-only, never serialized. Example: `"label": ["[!][#,#]printf '[!]%s[\]\n' {1..3}", "END"]` — press-start expansion walking 1/2/3.

#### `[FETCH]` — fetch reference

A value prefixed with `[FETCH]` references another registered element's array and resolves **synchronously on every read**, so it always tracks its source:

- `"[FETCH]example.label"` — the currently cycled value of `example`'s `label`
- `"[FETCH]example.label[sep]"` — **ALL** of the array's values joined with `sep` (`[.]` joins with `.`, `[\n]` with newlines)
- `"[FETCH]example.label[sep]N"` — the N-th item (1-based)

Fetchable arrays: `icon`, `label`, `position`, `w`, `h`, `action`, `ability`, `action-hold`, `ability-hold`, `sensitivity` — plus a slider's live `count`. A **parenthesized payload** evaluates the fetched value with integer math — `"[FETCH](trackpad.sensitivity-1)"` (a pure reference may carry the `[math]` tag; unresolvable math → `""`). **Interpolation**: `[FETCH]…` tokens anywhere inside a value substitute in place — `"Trackpad: ([FETCH]trackpad.sensitivity)"` → `"Trackpad: (5)"` (only the plain `[FETCH]element.count` form; the `[sep]`/`[N]` forms don't apply to it). Any failure — unknown element/array, out-of-range item, malformed form, or a reference cycle (chains bounded at 16 levels, so a fetch that leads back to itself) — resolves to the empty string. Session-only, never serialized.

#### `[SET]` — assignment effect

An **assignment effect** — the payload is `"target,value"`, with two forms decided by the target's array:

- `"[SET]element.count,<expression>"` — the integer form: the expression is integer math (`+ − * /`, parentheses, unary signs) with `<element>.<array>` references resolved like FETCH (a slider's `count` resolves to its live value); the result is written to the slider's `count`, clamped into the scale (a step past a bound settles there).
- `"[SET]element.array,<literal>"` — the string form: assigns the literal (everything after the FIRST comma, so it may itself contain commas) to the element's variable. Wrap the literal in double quotes for exact injection of a comma/space-heavy value: `"[SET]trackpad.position,\"x: 50%, y:10%\""` → `x: 50%, y:10%`.

Every string template variable is settable **except `type`**: the cycled value lists (icon, label, position, w, h, action, ability, action-hold, ability-hold, sensitivity, compass, border, border-highlight), the scalar strings (anchor, alignment, icon-alignment, label-alignment, icon-priority, shortcut, toggles), and the positional `item*` style lists. A cycled list is overwritten at its current cycle position (a single-value list replaced in place; empty → the new single value), an `item*` list is replaced wholesale, and a `w`/`h`/`position`/`anchor` write re-resolves the element's bounds (position/anchor also drop its focus/press). `scale`/`track` (slider multi-slot arrays) are not settable as a raw string. Broken payloads, unknown targets, and unresolvable expressions drop silently. `[SET]` values never enter the five effect forms (they never run as commands) — they apply at fire time, before the rest of the activation. Composes with `[!]`; `[SET]` values inside a `[&&]` chain fire together. Session-only — mutates the in-memory registry, never the template or theme file.

## 4. User Customization: (`[BINARY].json`)

TUI's made with Cellsius offer deep customization for both the creator and user. For the user, each run of a Cellsius TUI generates a supplementary  **`binary.json`** file next to the built **`BINARY`**. The **`binary.json`** contains all element styling settings, allowing the user to save their theming on the close of the **`BINARY`**. 

The **`binary.json`** also contains most element variable values, allowing the user to tweak the look and behaviour of their TUI's to better suit them, while still retaining core functionality the TUI was built for. 

*Note: The specific element variable "actions" will populate the **`binary.json`**. Actions can be edited post build to run scripts, which can be a security issue on many systems. To stop this behaviour the variable "ability" behaves the same as actions, but will not populate the  **`binary.json`**.*