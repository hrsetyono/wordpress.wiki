This is [PixelStudio.id](https://pixelstudio.id) PHP coding standard for WordPress project.

If you are looking for the **HTML Template standard**, [click here](https://github.com/hrsetyono/wordpress/wiki/Coding-Standard-–-HTML-Template)

## 1. No empty space between parentheses

Having empty space between parentheses is a common standard in PHP. But we feel it's perfectly readable without and looks more compact.

```php
// ❌ Worse
if ( $is_true ) {
  do_something( 10 );
}

// ✅ Better
if ($is_true) {
  do_something(10);
}
```

```php
// ❌ Worse
function do_something( $param1, $param2 ) {
  // ...
}

// ✅ Better
function do_something($param1, $param2) {
  // ...
}
```

But still add empty space for inline array that uses square bracket (`[]`):

```php
// ❌ Worse
$list = ['item1', 'item2', 'item3'];

// ✅ Better
$list = [ 'item1', 'item2', 'item3' ];
```

## 2. Use string interpolation instead of concatenating with dot

```php
$name = 'John';

// ❌ Worse
$message = 'Hello, my name is ' . $name;

// ✅ Better
$message = "Hello, my name is {$name}";
```

As additional note, always enclose the variable with curly braces. It works without curly braces, but easier to read with one.

## 3. Split long parameters into 1 per line

```php
// ❌ Worse
function do_something($param1, $param2 = 'default', $param3 = false) {

}

// ✅ Better
function do_something(
  $param1,
  $param2 = 'default',
  $param3 = false
) {

}
```

Same goes when calling a function:

```php
// ❌ Worse
do_something('Hello world', do_shortcode($post->post_content), get_post_meta('price', $post->ID));

// ✅ Better
do_something(
  'Hello world',
  do_shortcode($post->post_content),
  get_post_meta('price', $post->ID)
);
```

## 4. Append all custom functions with the same name

If it's a custom theme, use `my_`. Besides that, it should be a unique name and the same across your theme or plugin.

```php
add_action('wp_enqueue_scripts', 'my_enqueue_scripts', 50);

function my_enqueue_scripts() {
  // ...
}
```

## 5. Group all hooks first before defining the functions

Check out the code below. You won't have any idea what this file does until you scroll all the way down:

```php
// ❌ Worse

add_action('wp_enqueue_scripts', 'my_enqueue_scripts', 50);

function my_enqueue_scripts() {
  // ...
  // ...
  // ...
}

add_action('admin_enqueue_scripts', 'my_enqueue_admin_scripts', 100);

function my_enqueue_admin_scripts() {
  // ...
  // ...
  // ...
}

add_action('enqueue_block_editor_assets', 'my_enqueue_editor_scripts', 100);

function my_enqueue_editor_scripts() {
  // ...
  // ...
  // ...
}
```

By grouping them like below, you can quickly have a general idea of what this file does:

```php
// ✅ Better

add_action('wp_enqueue_scripts', 'my_enqueue_scripts', 50);
add_action('admin_enqueue_scripts', 'my_enqueue_admin_scripts', 100);
add_action('enqueue_block_editor_assets', 'my_enqueue_editor_scripts', 100);

function my_enqueue_scripts() {
  // ...
  // ...
  // ...
}

function my_enqueue_admin_scripts() {
  // ...
  // ...
  // ...
}

function my_enqueue_editor_scripts() {
  // ...
  // ...
  // ...
}
```

## 6. Split template code with `get_template_part()`

Since WP 5.5, we can pass in arguments to `get_template_part()`. This is a game changer because we can create a Controller and View structure.

**Controller** is how you assign and process variables. **View** is how you render those variables.

For example, we split page template like this:

```php
// page.php

<?php
$args = [
  'thumbnail' => get_the_post_thumbnail_url(null, 'large'),
];

get_header();
get_template_part('views/page', '', $args);
get_footer();
```

```php
// views/page.php

<?php if ($args['thumbnail']): ?>
  <figure class="banner">
    <img
      src="<?= $args['thumbnail'] ?>"
      alt="<?php the_title(); ?> Banner image"
    >
  </figure>
<?php endif; ?>

<main role="main">
  <h1>
    <?php the_title(); ?>
  </h1>
  <?php the_content(); ?>
</main>
```

## 7. Prioritize positive condition

```php
// ❌ Worse
if (!$has_image) {
  $image_src = get_placeholder_image();
} else {
  $image_src = get_image();
}

// ✅ Better
if ($has_image) {
  $image_src = get_image();
} else {
  $image_src = get_placeholder_image();
}
```

Same thing applied if you're using ternary operator:

```php
// ❌ Worse
$image_src = !$has_image ? get_placeholder_image() : get_image();

// ✅ Better
$image_src = $has_image ? get_image() : get_placeholder_image();
```

The decision on whether to use `if` or ternary depends on readability. If it's just a short code like above, then ternary is better.