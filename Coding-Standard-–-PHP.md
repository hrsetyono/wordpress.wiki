This is [PixelStudio.id](https://pixelstudio.id) PHP coding standard for WordPress project.

If you are looking for the **HTML Template standard**, [click here](https://github.com/hrsetyono/wordpress/wiki/Coding-Standard-–-HTML-Template)

## 1. No empty space between parentheses

Having empty space between parentheses is a common standard in PHP. But we feel it's perfectly readable without and looks more compact.

```php
// ❌ Wrong
if ( $is_true ) {
  do_something( 10 );
}

// ✅ Correct
if ($is_true) {
  do_something(10);
}
```

```php
// ❌ Wrong
function do_something( $param1, $param2 ) {
  // ...
}

// ✅ Correct
function do_something($param1, $param2) {
  // ...
}
```

## 2. Use string interpolation instead of concatenating with dot

```php
$name = 'John';

// ❌ Wrong
$message = 'Hello, my name is ' . $name;

// ✅ Correct
$message = "Hello, my name is {$name}";
```

As additional note, always enclose the variable with curly braces. It works without curly braces, but easier to read with one.

## 3. Append all custom functions with the same name

If it's a custom theme, use `my_`. Besides that, it should be a unique name and the same across your theme or plugin.

```php
add_action('wp_enqueue_scripts', 'my_enqueue_scripts', 50);

function my_enqueue_scripts() {
  // ...
}
```

## 4. Group all hooks first before defining the functions

Check out the code below. You won't have any idea what this file does until you scroll all the way down:

```php
// ❌ Wrong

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
// ✅ Correct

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

## 5. Split template code with `get_template_part()`

Since WP 5.8, we can pass in arguments to `get_template_part()`. This is a game changer because it makes splitting Controller and View code easier.

**Controller** is where you assign and process variables. **View** is where you put the HTML template.

For example, we split page template like this:

```php
// page.php

<?php
$args = [];

get_header();
get_template_part('views/page', '', $args);
get_footer();
```

```php
// views/page.php

<main role="main">
  <h1>
    <?php the_title(); ?>
  </h1>
  <?php the_content(); ?>
</main>
```