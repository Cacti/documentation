# Card API Developer Guide

Use Cacti's Card API when a plugin needs a dashboard of movable panels, or
when an existing page needs a small chart. PHP renders the measurements as
HTML or SVG. The shared stylesheet lays out the cards. The JavaScript
controller handles keyboard and pointer interaction and calls your plugin
when it needs new content or a layout saved.

The example below builds two cards from sample poller measurements. You
can move a card, expand its details, and refresh it from PHP. It runs on
the Cacti `develop` and `1.2.x` revisions listed under
[Implementation references](#implementation-references).

![Poller load and device availability][overview]

## Choose the parts you need

| Use case | What to load or supply |
| --- | --- |
| Show a gauge, bar, or statistic in an existing Cacti page | Call a PHP widget helper and print its return value. |
| Lay out several cards | Render a `.ccGrid` with one direct `.ccCard` child per card. |
| Enable card controls | Call `CactiCards.init(grid, adapter)` after inserting the grid. |
| Save a layout or load fresh data | Implement the corresponding adapter callbacks in the plugin. |

Cacti's standard page header includes `include/css/cards.css`,
`include/css/card-widgets.css`, and `include/js/cards.js` on both tested
branches. The PHP helpers live in `lib/html.php`. On older installations,
check for the helpers and the controller before advertising these controls.
A plugin that emits a standalone fragment relies on the enclosing page to
load the assets.

## Build the example plugin

[Download the example plugin](resources/carddemo.zip) and extract it into
your development installation’s `plugins/` directory, or create
`plugins/carddemo/` and copy the four files below. The sample uses fixed
measurements so you can compare your result with the screenshots without
configuring a poller.

### INFO

```ini
[info]
name = carddemo
version = 1.0
longname = Card API Example
author = Example Maintainer
homepage = https://www.cacti.net
compat = 1.2.32
```

### setup.php

Register the page as a realm so the full dashboard and the refresh
response use the same Cacti permission check.

```php
<?php

function plugin_carddemo_version() {
    $info = parse_ini_file(__DIR__ . '/INFO', true, INI_SCANNER_RAW);
    return $info['info'];
}

function plugin_carddemo_install() {
    api_plugin_register_realm('carddemo', 'dashboard.php',
        'View Card API Example', 1);
}
```

### dashboard.php

The page can return the whole grid or one card. Both paths call the same
renderer, which keeps the card ID, controls, and markup consistent.
Only the two IDs in the catalogue select content.

```php
<?php

chdir(dirname(__DIR__, 2));
require_once './include/auth.php';

$titles = [
    'load' => __('Poller load', 'carddemo'),
    'devices' => __('Device availability', 'carddemo'),
];

function carddemo_render($id, $title, $expanded) {
    $load = $id === 'load';
    ?>
    <section class="ccCard ccW2" data-card="<?= html_escape($id) ?>"
        data-severity="<?= $load ? 'warn' : 'up' ?>"
        data-expandable="<?= $load ? '1' : '0' ?>"
        data-expanded="<?= $load && $expanded ? '1' : '0' ?>" data-height="1">
        <header class="ccCardHeader">
            <button type="button" class="ccDrag"
                aria-label="<?= __esc('Move %s', $title, 'carddemo') ?>">↕</button>
            <h2 class="ccTitle"><?= html_escape($title) ?></h2>
            <span class="ccTools">
                <?php if ($load) { ?>
                <button type="button" class="ccTool" data-tool="expand">
                    <?= __esc('Show more', 'carddemo') ?></button>
                <button type="button" class="ccTool" data-tool="collapse">
                    <?= __esc('Show less', 'carddemo') ?></button>
                <?php } ?>
                <button type="button" class="ccTool" data-tool="refresh">
                    <?= __esc('Refresh', 'carddemo') ?></button>
            </span>
        </header>
        <div class="ccCardBody">
            <?php
            if ($load) {
                print card_gauge(72, '72%', __('Cycle budget used', 'carddemo'), 'warn');
                print card_bullet(12, 24, 42, __('Cycle duration', 'carddemo'),
                    __('12 / 24 / 42 seconds', 'carddemo'), 'warn', 0, 60);
                print card_bar(80, __('Worker utilization: 80%', 'carddemo'), 'up');
                print card_stat('18', __('Idle workers', 'carddemo'));
            } else {
                print card_stat('48 / 50', __('Devices responding', 'carddemo'));
                print card_stackbar([
                    ['percent' => 96, 'severity' => 'up', 'label' => __('48 up', 'carddemo')],
                    ['percent' => 4, 'severity' => 'down', 'label' => __('2 down', 'carddemo')],
                ], true);
            }
            ?>
        </div>
    </section>
    <?php
}

if (isset($_GET['card'])) {
    $id = $_GET['card'];
    if (!is_string($id) || !isset($titles[$id])) {
        http_response_code(404);
        exit;
    }

    carddemo_render($id, $titles[$id], ($_GET['expanded'] ?? '') === '1');
    exit;
}

top_header();
?>
<div id="carddemo-grid" class="ccGrid">
    <?php foreach ($titles as $id => $title) {
        carddemo_render($id, $title, false);
    } ?>
</div>
<p id="carddemo-message" role="status"
    data-failure="<?= __esc('Refresh failed. Reload the page and try again.', 'carddemo') ?>"></p>
<?php
print get_md5_include_js('plugins/carddemo/dashboard.js');
bottom_footer();
```

### dashboard.js

The controller passes the current expanded state to the refresh callback.
Send that state to the same authenticated PHP page and return the outer
HTML of one card. The example reports a failed refresh next to the grid.
Use the Cacti URL path for the endpoint so refresh works when Cacti is
installed in a subdirectory.

```javascript
(function () {
    const grid = document.getElementById('carddemo-grid');
    const message = document.getElementById('carddemo-message');

    if (!grid) {
        return;
    }

    CactiCards.init(grid, {
        async fetchCard(id, state) {
            const url = new URL('plugins/carddemo/dashboard.php',
                new URL(urlPath, window.location.origin));
            url.searchParams.set('card', id);
            url.searchParams.set('expanded', state.expanded ? '1' : '0');

            try {
                const response = await fetch(url);
                if (!response.ok || response.redirected) {
                    throw new Error('Card unavailable');
                }
                const html = await response.text();
                const fragment = document.createElement('template');
                fragment.innerHTML = html.trim();
                const card = fragment.content.firstElementChild;
                if (!card || !card.matches('.ccCard') || card.dataset.card !== id) {
                    throw new Error('Unexpected card response');
                }
                message.textContent = '';
                return card.outerHTML;
            } catch (error) {
                message.textContent = message.dataset.failure;
                throw error;
            }
        }
    });
})();
```

### Install and try it

From the Cacti root, use the same account you normally use to manage
plugins and run the following command.

```console
php cli/plugin_manage.php --plugin=carddemo --install --enable
```

Sign in with **View Card API Example** and open
`plugins/carddemo/dashboard.php` under your Cacti URL. Focus the move
button on **Device availability** and press Left. Select **Show more** on
**Poller load** to reveal **Idle workers**, then select **Refresh**.
The expanded card should stay open and the device card should stay first.
Reloading the full page restores the initial order in this example.

![Device card first, with poller details expanded][expanded]

## Choose a widget

All five helpers return a string. Pass plain text labels, including translated
labels, and print the returned HTML once. The helpers escape their labels.
Give each measurement a unit or a denominator that the reader can interpret.

| Helper and arguments, in order | What the reader sees |
| --- | --- |
| `card_gauge($percent, $center_label, $sub_label = '', $severity = 'none')` | A semicircle filled from 0 to 100 with a central value and optional caption. |
| `card_bar($percent, $label = '', $severity = 'none')` | A horizontal percentage bar and optional label beneath it. |
| `card_stat($value, $label)` | A large formatted value with a caption. Format its units before passing it. |
| `card_stackbar($segments, $legend = false)` | One bar with a segment for each array entry. Each entry has `percent`, `severity`, and an optional `label`. Set the second argument to true to show labeled legend chips. |
| `card_bullet($min, $avg, $max, $label, $summary = '', $severity = 'none', $scale_min = 0.0, $scale_max = 100.0)` | A colored band from minimum to maximum, an average marker, and the two scale endpoints. All five numbers use the same measurement unit. |

Calculate percentages from a common total before building a stacked bar.
The helper clamps individual percentages to the range 0–100 and leaves
their relative totals to the caller. For a bullet, supply an increasing
scale and measurements from the same sampling window. Handle missing
measurements and a zero denominator before calling a helper. Display
**No data** when the source has no sample. The stable and development
implementations differ in how they handle non-finite numeric inputs.

`card_severity($value)` normalizes a widget severity. The aliases `up` and
`good` select green by default. `warn`, `warning`, and `recovering` select
warning styling. `down`, `bad`, and `error` select error styling. Other
values use `none`. For a card header, set `data-severity` to the normalized
token. Pair the color with a label such as **2 down**.

## Grid, controls, and themes

- Give each card a unique, stable string in `data-card`. The controller
  uses that ID to match a refresh to the live card and to serialize order.
  Keep the grid's direct children in reading order. Put toolbars outside it.
- Set `--cc-cols` on the grid to choose a column count (default 4).
  The width classes run from `.ccW1` to `.ccW8`. At narrow breakpoints,
  use a plugin stylesheet to reduce both column count and card spans.
- Use `data-expandable="1"` for a card with more content than its preview.
  The controller synchronizes `data-expanded` and `.ccCardExpanded`.
  The stylesheet clips the collapsed body at 210 CSS pixels. Include both
  expand and collapse buttons so keyboard focus can move between them.
- For stepped resizing, set `data-size-model="steps"`, a numeric
  `data-height`, and a matching `.ccH1`, `.ccH2`, or `.ccH3` class.
  Implement the size limits in your adapter. Return markup with the new
  class and height together so the saved state matches the visible layout.
- Use focusable buttons for `.ccDrag` and `.ccTool`. Give each icon-only
  button an accessible name. On the handle, Left or Up moves one position
  earlier, and Right or Down moves one later.
- Set theme variables on the grid to scope them to the dashboard. Examples
  include `--cc-card`, `--cc-text`, `--cc-border`, `--cc-header-bg`,
  `--cc-header-fg`, and `--cc-sev-warn`. Check text and controls against
  their background in a light and a dark theme.

## Adapter reference

Pass an object as the second argument to `CactiCards.init(grid, adapter)`.
Initialization runs once per grid element. If Cacti replaces the entire
grid during navigation, initialize the new element after inserting it.

| Member | When it runs and what to return |
| --- | --- |
| `cardSelector`, `idAttr` | Override the controller's card selector and ID attribute. The defaults are `.ccCard` and `data-card`. Keep the shared CSS classes when using the core stylesheet. |
| `fetchCard(id, state)` | Refresh one card. Return its complete HTML or a promise for it. State contains `expanded` and `height`. A null result leaves the markup in place. |
| `onRefresh(id, card)` | Takes precedence over `fetchCard`. Use this when the plugin replaces only the body. The host owns completion, ordering, and error feedback on this path. |
| `onResize(id, direction, card)` | A grow or shrink button was activated. Return replacement HTML, directly or through a promise, or update the live card in the callback. |
| `maximize(id, mode, card)` | Open a host-provided detail view. Mode comes from `data-maximize` and defaults to `body`. Manage dialog focus and return it when the dialog closes. |
| `addControl`, `onAddCard(id)` | Supply a select element or its DOM ID. On change, return the new card's complete HTML or a promise. Use the empty option as the prompt. |
| `onRemoveCard(id, card)` | Return a promise when removal must be confirmed by storage. Rejection keeps the card. Without a callback, removal updates the current grid only. |
| `onLayoutChange(state)` | Receives the current order, expanded flags, and heights after a layout change. Calls are debounced by 250 ms. The host chooses storage and handles write failures. |
| `applyTheme(grid)` | Set host-specific theme variables. Runs on initialization and when the controller adds or replaces a card. |

For controller-managed replacement, a refresh requested during a resize
waits for that card's resize to finish. If a user toggles expansion during
a pending refresh, the controller preserves the live choice when the
returned card can still expand. Keep scripts and event handlers in your
plugin JavaScript when returning a fragment. Render user-visible data with
the same authorization and escaping as the initial page.

## Save and restore a layout

With the example grid open, run the following in the browser console.

```javascript
const grid = document.getElementById('carddemo-grid');
CactiCards.serialize(grid, {});
```

After the reorder and expansion above, the result has this shape.

```json
{
  "order": ["devices", "load"],
  "cards": {
    "devices": { "expanded": false, "height": 1 },
    "load": { "expanded": true, "height": 1 }
  }
}
```

To retain changes across visits, add `onLayoutChange` to the adapter passed
during the original initialization. Save a user's layout under that user's
account and dashboard ID. For server storage, use Cacti's authenticated
request and CSRF handling for writes. Allow only authorized card IDs,
discard duplicates, and validate heights against each card's limits.

On the next visit, intersect the saved order with the current catalogue.
Decide where newly available cards belong. Render cards in that order and
apply the saved `data-expanded`, `data-height`, and size class **before**
calling `init`. Pass the same adapter to `serialize` if you customized
the selector or ID attribute.

For a host that inserts cards itself, `CactiCards.bindCard(grid, adapter,
card)` wires a newly attached card. `CactiCards.replaceCard(grid, adapter,
oldCard, html)` replaces one card, binds it, reapplies the theme callback,
and returns the new element or null. Keep the same stable ID across a
replacement.

## Verify and troubleshoot

| Symptom | Check |
| --- | --- |
| Values appear but buttons do nothing | Confirm the page loaded `cards.js`, the grid exists when initialized, and each tool has the `ccTool` class and its `data-tool` action. |
| Expand has no visible effect | Check `data-expandable`, the `ccCardBody` wrapper, and whether the contents exceed the collapsed height. |
| Grow does not change height | Confirm the steps model, the adapter's size calculation, and the matching row class and numeric height in the response. |
| Refresh shows the login page or a whole dashboard | Inspect the response after signing in again. The fragment route must return exactly one authorized card with the requested ID. |
| A layout reverts after reloading | Inspect the saved state and verify that the next full-page render restores it before initialization. |

Test keyboard reordering, expansion during a slow refresh, and a failed
refresh with the browser open. Verify that keyboard focus follows the move
handle and that a failed refresh preserves the existing content. If your
plugin saves layouts, also test reload, a removed card ID, and two users
with different permissions.

## Implementation references

- [PHP widgets and page assets on develop][php-dev]
- [PHP widgets and page assets on 1.2.x][php-stable]
- [JavaScript controller and adapter implementation][controller]
- [Card layout and control styles][chrome]
- [Widget markup styles][widgets]
- [Controller regression tests][tests]

[overview]: images/card-api-overview.png
[expanded]: images/card-api-expanded.png
[php-dev]:
  <https://github.com/Cacti/cacti/blob/32e8be90738ed35136f55d6a0dba68906cf792e2/lib/html.php#L3319-L3569>
[php-stable]:
  <https://github.com/Cacti/cacti/blob/06bcf95c3857bcd5c95719d4b33aa579774b38aa/lib/html.php#L2769-L3040>
[controller]:
  <https://github.com/Cacti/cacti/blob/32e8be90738ed35136f55d6a0dba68906cf792e2/include/js/cards.js>
[chrome]:
  <https://github.com/Cacti/cacti/blob/32e8be90738ed35136f55d6a0dba68906cf792e2/include/css/cards.css>
[widgets]:
  <https://github.com/Cacti/cacti/blob/32e8be90738ed35136f55d6a0dba68906cf792e2/include/css/card-widgets.css>
[tests]:
  <https://github.com/Cacti/cacti/blob/32e8be90738ed35136f55d6a0dba68906cf792e2/tests/js/cards_controller.test.js>

---

Copyright (c) 2004-2026 The Cacti Group
