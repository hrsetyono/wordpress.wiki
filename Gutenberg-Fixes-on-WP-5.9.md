WordPress 5.9 introduced many breaking changes into Gutenberg, such as:

- **New Gallery markup** - The new one is better, but older theme doesn't support it.
- **Missing Inner Container in Group?** - The useful inner container is removed for unknown reason.
- **Missing Alignment class in Buttons?** - The `is-content-justification-xx` class is missing from Buttons block.
- **Inspector getting more complex** - Now there are options to change padding, margin, and border in Group block. Although I can see this being useful, I don't want my client to have more options to mess up the layout even further.
- **Huge CSS on Head?** - Those CSS are written directly into Head, so it can't be cached properly.
- **Extra wrapper on blocks?** - Some blocks like Group and Buttons has this `wp-container-xx` class. The styling for those are inside Head too, which is bad. Moreover, this makes the CSS DevTools looks dirty.

Below are the code I wrote to fix the problems above.

## Re-add Groups' Inner Container

Add this into `functions.php`:

```php
if (!is_admin()) {
  add_filter('render_block_core/group', 'my_add_group_inner_container', 5, 2);
}

/**
 * Add back the Group's inner container missing from WP 5.9
 * 
 * @filter render_block_core/group
 */
function my_add_group_inner_container($content, $block) {
  // Abort if still the old group
  if (strpos($content, '__inner-container')) { return $content; }

  $content = preg_replace(
    '/(wp-block-group.+>)(.+)(<\/div>$)/Uis',
    '$1<div class="wp-block-group__inner-container">$2</div>$3',
    $content,
  );
  return $content;
}
```

## Re-add Alignment class in Buttons

```php
add_filter('render_block_core/buttons', 'my_add_buttons_alignment', 5, 2);

/**
 * Add back the missing Buttons alignment class from WP 5.9
 * 
 * @filter render_block_core/buttons
 */
function my_add_buttons_alignment($content, $block) {
  // Abort if still the old buttons
  if (strpos($content, 'is-content-justification-')) { return $content; }

  $justify = isset($block['attrs']['layout']['justifyContent'])
    ? $block['attrs']['layout']['justifyContent']
    : false;

  if ($justify) {
    $content = preg_replace(
      '/class="wp-block-buttons/',
      "$0 is-content-justification-{$justify} ",
      $content
    );
  }

  return $content;
}
```

## Remove New Inspector Controls

This requires JavaScript. Enqueue it first via PHP:

```php
add_action('enqueue_block_editor_assets', 'my_enqueue_editor', 20);

/**
 * @action enqueue_block_editor_assets
 */
function my_enqueue_editor() {
  if (!is_admin()) { return; }
  
  $dir = get_template_directory_uri() . '/assets'; // if in theme
  // $dir = plugin_dir_url(__FILE__) . '/assets'; // if in plugin, __FILE__ refers to the path of this file

  wp_enqueue_script('my-gutenberg', $dir . '/js/my-gutenberg.js', [], null, true);
}
```

Here's the JavaScript `/assets/js/my-gutenberg.js`:

```js
const { wp } = window;

wp.hooks.addFilter('blocks.registerBlockType', 'my/change_default_settings', (settings, name) => {
  switch (name) {
    case 'core/button':
      settings.supports = {
        ...settings.supports,
        ...{
          __experimentalBorder: false, // remove border setting
        },
      };
      break;

    case 'core/group':
      settings.supports = {
        ...settings.supports,
        ...{
          __experimentalLayout: false,
          layout: false,
          spacing: false, // remove padding and margin setting
        },
      };

      settings.attributes = {
        ...settings.attributes,
        ...{
          align: {
            type: 'string',
            default: 'full', // make default alignment into full
          },
          layout: {
            type: [Object],
            default: { inherit: true },
          },
        },
      };
      break;
  }
  return settings;
});
```

## Remove the Gutenberg CSS in Head

```php
add_action('wp_enqueue_scripts', 'my_enqueue_assets', 99);

function my_enqueue_assets() {
  wp_dequeue_style('global-styles');
}
```

## Remove `wp-container` Wrapper Class

```php
if (!is_admin()) {
  remove_filter('render_block', 'wp_render_layout_support_flag', 10, 2);
  remove_filter('render_block', 'gutenberg_render_layout_support_flag', 10, 2);
}
```