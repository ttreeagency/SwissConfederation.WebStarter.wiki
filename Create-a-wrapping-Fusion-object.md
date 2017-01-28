## Why ?

It's a common use case for many website to have many components wrapped with the same type of element. In the admin.ch styleguide, many elements this kind of markup:

    <div class="mod mod-foo">
      [component markup]
    </div>

To avoid code duplication, let's create a Fusion object that can wrap an other Fusion object with this markup.