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

## 6. Avoid messy HTML attribute

```php
// ❌ Wrong
<h1 class="post-title <?php if ($args['bg_color']): ?> has-background <?php endif; ?>">
  <?php the_title(); ?>
</h1>

// ✅ Correct
<?php $extra_classes = $args['bg_color'] ? 'has-background' : ''; ?>
<h1 class="post-title <?= $extra_classes ?>">
  <?php the_title(); ?>
</h1>

```