This is [PixelStudio.id](https://pixelstudio.id) HTML coding standard for WordPress project. Remember that this is heavily opinionated and quite different from other standard.

If you are looking for the **PHP standard**, [click here](https://github.com/hrsetyono/wordpress/wiki/Coding-Standard-–-PHP)

## 1. Use short tag (`<?=`) instead of echo

PHP 5.4+ has this feature always enabled. Unless you are trying to support PHP 5.3 or below, just go with the short tag.

```php
// ❌ Worse
<?php echo $title; ?>

// ✅ Better
<?= $title ?>
```

## 2. Always end your code with semicolon (short tag is optional)

The closing PHP tag (`?>`) acts the same as semicolon. So technically, a one-liner code doesn't need semicolon.

But we prefer using it because it will develop a good habit when you write PHP outside of template.

```php
// ❌ Worse
<?php if ($is_true): ?>
  <h1>
    <?php do_something() ?>
  </h1>
<?php endif ?>

// ✅ Better
<?php if ($is_true): ?>
  <h1>
    <?php do_something(); ?>
  </h1>
<?php endif; ?>
```

A special case is for short tags. Short tags are always a one-liner and we don't use it outside of template. So we lean more on not adding semicolon:

```php
// ✅ Fine
<p>
  <?= $description; ?>
</p>

// ✅ Better
<p>
  <?= $description ?>
</p>
```


## 3. Split multiple HTML attributes into several lines

Generally, if a tag has more than 3 attributes, split each into their own line.

If only 2 attributes, but already long enough, split them too.

```php
// ❌ Worse
<a class="post-thumbnail" href="<?= $link['href'] ?>" target="<?= $link['target'] ?>">
  <img src="<?= $image['src'] ?>" alt="<?= $image['alt'] ?>" loading="lazy">
</a>

// ✅ Better
<a
  class="post-thumbnail"
  href="<?= $link['href'] ?>"
  target="<?= $link['target'] ?>"
>
  <img
    src="<?= $image['src'] ?>"
    alt="<?= $image['alt'] ?>"
    loading="lazy"
  >
</a>
```

## 4. Always use the `endif` / `endforeach` style for control block

```php
// ❌ Worse
<?php if ($is_true) { ?>
  ...
<?php } ?>

// ✅ Better
<?php if ($is_true): ?>
  ...
<?php endif; ?>

<?php foreach ($items as $item): ?>
  ...
<?php endforeach; ?>
```

## 5. Do not inline PHP block with HTML tag

```php
// ❌ Worse
<h1><?php the_title(); ?></h1>
<p><?= $description ?></p>

// ✅ Better
<h1>
  <?php the_title(); ?>
</h1>
<p>
  <?= $description ?>
</p>
```

## 6. Destructure the `$args` at the top of the file

❌ Don't directly use the `$args` in your HTML like this:

```php
<a class="post-preview <?= $args['style'] ?>">
  <?php if ($args['thumbnail_src']): ?>
    <img src="<?= $args['thumbnail_src'] ?>" alt="<?= $args['title'] ?>'s thumbnail">
  <?php endif; ?>
  <h3>
    <?= $args['title'] ?>
  </h3>
  <p>
    <?= $args['description'] ?>
  </p>
</div>
```

✅ Instead, destructure them into a variable with the same name like this:

```php
<?php
  $title = $args['title'] ?? '';
  $description = $args['description'] ?? '';
  $style = $args['style'] ?? 'is-style-default';
  $thumbnail_src = $args['thumbnail_src'] ?? '';
?>

<a class="post-preview <?= $style ?>">
  <?php if ($thumbnail_src): ?>
    <img src="<?= $thumbnail_src ?>" alt="<?= $title ?>'s thumbnail">
  <?php endif; ?>
  <h3>
    <?= $title ?>
  </h3>
  <p>
    <?= $description ?>
  </p>
</div>
```

You might find this redundant, but there are 3 purposes of doing this:

- Self-documenting of what arguments are needed for this template. You don't need to read the whole HTML to find out.
- Make HTML easier to read.
- Assign default value to avoid fatal error.

❌ Also, we're not using the PHP 7.1 native destructuring because it doesn't allow us to set default value.

```php
<?php
  [
    'title' => $title,
    'description' => $description,
    'style' => $style,
    'thumbnail_src' => $thumbnail_src,
  ] = $args;
?>

...
```

## 7. Avoid complex computation in Template

This is a concept from Handlebars JS. A template should only contains HTML tags, printing variables, conditional, and loop.

Any computation should be done inside the Controller.

❌ Here's a worse example:

```php
// views/products.php
<?php
  $products = $args['products'] ?? [];
?>

<h2>Discounted Products</h2>
<ul class="products">
  <?php foreach ($products as $p): ?>
    <?php
      $price = (int) get_post_meta($p->ID, 'price', true);
      $discount_percent = (int) get_post_meta($p->ID, 'discount', true);
      $discounted_price = $price - ($price * $discount_percent / 100);
    ?>
    <li>
      <h3>
        <?= $p->post_title ?>
      </h3>
      <del class="original-price">
        <?= $price ?>
      </del>
      <span class="discount-price">
        <?= $discounted_price ?>
      </span>
    </li>
  <?php endforeach; ?>
</ul>
```

Noticed the variable assignment block after foreach? That is not ideal because we're mixing Controller and View.

✅ Below is the better way:

```php
// archive-product.php

global $wp_query;

$args = [
  'products' => $wp_query->get_posts(),
];

$args['products'] = array_map(function($p) {
  $p->price = (int) get_post_meta($p->ID, 'price', true);
  $discount_percent = (int) get_post_meta($p->ID, 'discount', true);
  
  $p->discounted_price = $price - ($price * $discount_percent / 100);
  return $p;
}, $args['products']);

get_header();
get_template_part('views/products', '', $args);
get_footer();
```

✅ Now we simply echo the price and discount:

```php
// views/products.php
<?php
  $products = $args['products'] ?? [];
?>

<h2>Discounted Products</h2>
<ul class="products">
  <?php foreach ($products as $p): ?>
    <li>
      <h3>
        <?= $p->post_title ?>
      </h3>
      <del class="original-price">
        <?= $p->price ?>
      </del>
      <span class="discount-price">
        <?= $p->discounted_price ?>
      </span>
    </li>
  <?php endforeach; ?>
</ul>
```

## 8. Avoid messy HTML attribute

In no.7, we mentioned that conditional is one of the allowed elements in Views.

❌ But that doesn't mean we should let a messy code like this to pass through:

```php
<?php
  $bg_color = $args['bg_color'] ?? 'white';
  $text_color = $args['text_color'] ?? 'black';
  $title_size = $args['title_size'] ?? 'normal';
?>

<h1
  class="post-title <?php if ($bg_color): ?> has-background <?php endif; ?> text-size-<?= $title_size ?>"
  style="<?php if ($bg_color): ?> background-color: <?= $bg_color ?>; <?php endif; ?>
    <?php if ($text_color): ?> color: <?= $text_color ?>;" <?php endif; ?>"
>
  <?php the_title(); ?>
</h1>
```

✅ The best way is to split it into Controller like we did in no.7

```php
// controller
...

$extra_classes = '';
$style = '';

if ($bg_color) {
  $extra_classes .= ' has-background ';
  $style .= " background-color: {$bg_color}; ";
}

if ($text_color) {
  $style .= " color: {$text_color}; ";
}

if ($title_size) {
  $extra_classes .= " text-size-{$title_size} ";
}

$args = [
  'extra_classes' => $extra_classes,
  'style' => $style,
];

...
```

```php
// view

<?php
  $extra_classes = $args['extra_classes'] ?? '';
  $style = $args['style'] ?? '';
?>

<h1
  class="post-title <?= $extra_classes ?>"
  style="<?= $style ?>"
>
  <?php the_title(); ?>
</h1>
```

## 9. Abandon WordPress Loop

The Loop sucks. It has archaic syntax that doesn't make sense. Luckily, it's quite simple to abandon them.

> Check out the theme we developed with this workaround: [Edje Theme](https://github.com/hrsetyono/edje-wp-theme)

### ✅ POSTS LOOP

```php
// index.php
global $wp_query;

$args = [
  'posts' => $wp_query->get_posts(),
];


get_header();
get_template_part('views/index', '', $args);
get_footer();
```

```php
// views/index.php
<?php
  $posts = $args['posts'] ?? [];
?>

<?php if (count($posts) > 0): ?>
  <ul class="wp-block-latest-posts is-grid columns-3">
  <?php foreach ($posts as $post): ?>
    <?php setup_postdata($post); ?>

    <li>
      <?php if (has_post_thumbnail()): ?>
        <div class="wp-block-latest-posts__featured-image">
          <a href="<?php the_permalink(); ?>">
            <?php the_post_thumbnail('medium'); ?>
          </a>
        </div>
      <?php endif; ?>
    </li>

    <a href="<?php the_permalink(); ?>">
      <?php the_title(); ?>
    </a>

    <div class="wp-block-latest-posts__post-excerpt">
      <?php the_excerpt(); ?>
    </div>
  <?php endforeach; ?>
  </ul>

<?php else: ?>
  <h2>Posts not found</h2>
  <p>
    Sorry, there are no posts that fit this category.
  </p>
<?php endif; ?>
<?php wp_reset_postdata(); ?>
```

## ✅ SINGLE POST LOOP

```php
// single.php

$args = [];

get_header();
get_template_part('views/single', $post->post_type, $args);
get_footer();
```

```php
// views/single.php

<?php the_post(); ?>

<main role="main">
  <header class="post-header">
    <h1>
      <?php the_title(); ?>
    </h1>
    <span>
      By <?php the_author(); ?>
    </span>
    <time class="meta-date">
      <?= get_the_date() ?>
    </time>
  </header>
  
  <?php the_content(); ?>

  <nav class="post-nav">
    <?php previous_post_link(); ?>
    <?php next_post_link(); ?>
  </nav>
</main>
```