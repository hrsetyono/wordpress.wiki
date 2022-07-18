This is [PixelStudio.id](https://pixelstudio.id) HTML coding standard for WordPress project. Remember that this is heavily opinionated and quite different from other standard.

If you are looking for the **PHP standard**, [click here](https://github.com/hrsetyono/wordpress/wiki/Coding-Standard-–-PHP)

## 1. Use short tag (`<?=`) instead of echo

PHP 5.4+ has this feature always enabled. Unless you are trying to support PHP 5.3 or below, just go with the short tag.

```php
// ❌ Wrong
<?php echo $args['title']; ?>

// ✅ Correct
<?= $args['title'] ?>
```

## 2. Semicolon usage in Template

No need for semicolon in short tags because it's always a one liner:

```php
<p>
  <?= $args['description'] ?>
</p>
```

Use semicolon for everything else. It's technically optional, but it will develop a good habit when you write PHP outside template.

```php
<?php if ($is_true): ?>
  <h1>
    <?php do_something(); ?>
  </h1>
<?php endif; ?>
```

## 3. Split multiple HTML attributes into several lines

Generally, if a tag has more than 3 attributes, split each into their own line.

If only 2 attributes, but already long enough, split them too.

```php
// ❌ Wrong
<a class="post-thumbnail" href="<?= $link['href'] ?>" target="<?= $link['target'] ?>">
  <img src="<?= $image['src'] ?>" alt="<?= $image['alt'] ?>" loading="lazy">
</a>

// ✅ Correct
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
// ❌ Wrong
<?php if ($is_true) { ?>
  ...
<?php } ?>

// ✅ Correct
<?php if ($is_true): ?>
  ...
<?php endif; ?>

<?php foreach ($items as $item): ?>
  ...
<?php endforeach; ?>
```

## 5. Do not inline PHP block with HTML tag

```php
// ❌ Wrong
<h1><?php the_title(); ?></h1>
<p><?= $args['description'] ?></p>

// ✅ Correct
<h1>
  <?php the_title(); ?>
</h1>
<p>
  <?= $args['description'] ?>
</p>
```

## 6. Avoid complex computation in Template

This is a concept from Handlebars JS. A template should only contains HTML tags, printing variables, conditional, and loop.

Any computation should be done inside the Controller (`/page.php`, `/index.php`, etc).

❌ Here's a wrong example:

```php
// views/products.php

<h2>Discounted Products</h2>
<ul class="products">
  <?php foreach ($args['products'] as $p): ?>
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

Noticed the computational block after foreach? That is not ideal because we're mixing Controller and View.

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

✅ Now we simply echo the price:

```php
// views/products.php

<h2>Discounted Products</h2>
<ul class="products">
  <?php foreach ($args['products'] as $p): ?>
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

## 7. Avoid messy HTML attribute

In no.6, we mentioned that conditional is one of the allowed elements in Views.

❌ But that doesn't mean we should let a messy code like this to pass through:

```php
<h1
  class="post-title <?php if ($args['bg_color']): ?> has-background <?php endif; ?> size-<?= $args['title_size']; ?>"
  <?php if ($args['bg_color']): ?>
    style="background-color: <?= $args['bg_color'] ?>;"
  <?php endif; ?>
>
  <?php the_title(); ?>
</h1>
```

✅ The best way is to split it into Controller like we did in no.6

```php
// controller
...

$args['extra_classes'] = '';
$args['style'] = '';

if ($args['bg_color']) {
  $args['extra_classes'] .= ' has-background ';
  $args['style'] .= " background-color: {$args['bg_color']}; ";
}

if ($args['title_size']) {
  $args['extra_classes'] = "size-{$args['title_size']}";
}

...
```

```php
// Views
<h1
  class="post-title <?= $args['extra_classes'] ?>"
  style="<?= $args['style'] ?>"
>
  <?php the_title(); ?>
</h1>
```