I. Installation
===============

1. Composer
-----------
In your `composer.json`, added Widgetfy to your requirement

```json
{
    "some-other-property": "some-other-value",
    "require": {
        "phata/widgetfy": "1.2",
        "some-other-property": "some-other-value",
    },
    "some-other-property": "some-other-value",
}
```

Then use the command `composer install` normally.

For detailed instruction of using `composer`, please see [Packagist Website](https://packagist.org/) or [Composer's Documentation](https://getcomposer.org/doc/).


2. Direct install
-----------------

You may also extract the source code to a folder you choose. Then include the `autoload.php` in the package.

```php
require_once 'PATH/TO/Widgetfy/autoload.php';
```
Then you can use right the way.


II. Usage
=========

###A) Basics

Your are encouraged to use the `Phata\Widgetfy` shortcut class:

```php
use Phata\Widgetfy\Core as Widgetfy;
$embed = Widgetfy::translate('http://foobar.com/video/123456');
```

Most of the sites and video support altering width. You may enforce width to the embed code with an `$options` array:

```php
use Phata\Widgetfy\Core as Widgetfy;
$options = array('width'=>640);
$embed = Widgetfy::translate(
  'http://foobar.com/video/123456', $options
);
echo $embed['html'];
```




###B) Advanced

####Site and MedaiFile

The library is divided into 2 part:

 - `Site`
    Identifies embedable source with the site URL path. For example, it identifies a Youtube video URL and tranlates into embed.

 - `MediaFile`
    Identifies embedable source with file extension. For example, it identifies a .mp4 URL and translates into `<video>` tag.

You may run either part directly:

```php
$options = array('width'=>640);

// only match $url with sites that support embed
$url = 'http://foobar.com/video/123456';
$embed = Phata\Widgetfy\Site::translate($url, $options);

// only match $url with extension that support embed
$url = 'http://foobar.com/files/123456.mp4';
$embed = Phata\Widgetfy\MediaFile::translate($url, $options);
```
####Using specific Site or MediaFile

At the end, the URL are translated by the `Site` or `MediaFile` implementations. If you are only interested in 1 class, you may run this directly:

```php
$options = array('width'=>640);
$info = Phata\Widgetfy\Site\Youtube::preprocess(parse_url($url));
$embed = Phata\Widgetfy\Site\Youtube::translate($info, $options);
```

####Specify the width of different sites
The `$options` overrides the default options regardless of what the URL is.

If you want to change the option to a specific `Site` or `MediaFile`, you may supply additional `sites` and `mediafiles` options:

```php
$options = array(
    'width'=>640,
    'overrides' => array(

        // this only affect the option 'width' to
        // Phata\Widgetfy\Site\Youtube::translate
        'Phata\Widgetfy\Site\Youtube' => array(
            'width' => 800,

        // this only affect the option 'width' to
        // Phata\Widgetfy\Mediafile\HTML5Video::translate
        'Phata\Widgetfy\MediaFile\HTML5Video' => array(
            'width' => 600,
        ),

    ),
);

// only match $url with sites that support embed
$embed = Phata\Widgetfy::translate($url, $options);

```

####Other Options

For options beyond 'width', please read [Dimension and Options](#dimension_and_options).


III. Extending Widgetfy
--------------------------------------

You may write your own `Site` or `MediaFile` to extend Widgetfy's functionality.

##A) Implementing new site

To write a new `Site`, you can write your own class that implementing the `Phata\Widgetfy\Site\Common` interface. For example,

```php
<?php

use Phata\Widgetfy\Site\Common as Site;
use Phata\Widgetfy\Utils\Dimension as Dimension;

class FooBar implements Site {

    public static preprocess($url_parsed) {
        $processed = array();
        // Your code to translate the $url_parsed array into
        // useful $info array. If the URL is not a video, return FALSE.
        return $info;
    }

    public static translate($info, $options=array()) {

        // It is recommended to use Dimension to determine
        // the width and height of the video.
        $default_options = array('default_width' => 580);
        $d = Dimension::fromOptions($options);

        // use $info to form your embed code
        return array(
            'html' => '<iframe '.$d->toAttr().' src="https://foobar.com/embed/v/'.$info['vid'].'"></iframe>',
            'dimension' => $d,
        );
    }

}

?>
```

To use the implementation, you should register your `Site` class to `Phata\Widgetfy\Site`.

Widgetfy matches `Site` classes by the URL's **host** with regular expression (see: [preg_match()](https://php.net/preg_match)). Please register your site to assoc array `Phata\Widgetfy\Site::$registry` with regular expression that matches your domain.

```php
<?php

// tell Widgetfy about yourself
Phata\Widgetfy\Site::$registry['/www\.foobar\.com/'] = 'FooBar';

?>
```

##B) Implementing new media file type

Similarly, you may write your own `MediaFile` class like this:

```php
<?php

use Phata\Widgetfy\MediaFile\Common as MediaFile;
use Phata\Widgetfy\Utils\Dimension as Dimension;

class FooBar implements MediaFile {

    public static preprocess($url_parsed) {
        $processed = array();
        // Your code to translate the $url_parsed array into
        // useful $info array. If the URL is not a video, return FALSE.
        return $info;
    }

    public static translate($info, $options=array()) {

        // It is recommended to use Dimension to determine
        // the width and height of the video.
        $default_options = array('default_width' => 480);
        $d = Dimension::fromOptions($options, $site_default_options);

        // use $info to form your embed code
        return array(
            'html' =>
                '<video '.$d->toAttr.'><source src="movie.foo" type="video/foobar" />'.
                    'Your browser does not support video tag.</video>',
            'dimension' => $d,
        );
    }

}

?>
```

Widgetfy matches `MediaFile` classes by the URL's **path** with regular expression (see: [preg_match()](https://php.net/preg_match)). Please register your site to assoc array `Phata\Widgetfy\MediaFile::$registry` with regular expression that matches your file extension.

```php
<?php

// tell Widgetfy about yourself
Phata\Widgetfy\MediaFile::$registry['/\.foo$/i'] = 'FooBar';

?>
```

Please read `src/Site/Common.php` and `src/MediaFile/Common.php` for details. Please also read the implementations in Widgetfy for reference.

##C) Dimension and Options

Not all sites provides `<iframe>` as embed code. And not all embed use 16:9 aspect ratio. All `Site` and `MediaFile` implementation that 

The `Phata\Widgetfy\Dimension` class support render embed dimension with various options.


###Common options

  - `width` _mixed_ (Default: FALSE)

    The preferred pixel width of the video. Please note that this is only the **preferred** width. Some site / media file may not support. FALSE for not having one.

  - `scale_model` _string_ (Default: 'scale-width-height')

    Describe how the video scales to a given `width` parameter.

    There are 3 scale models: 'scale-width-height', 'scale-width' and 'no-scale'.

    For details, please read [Dimension](#dimension) section above.

 - `dynamic` _bool_ (Default: TRUE)

    Indicates if the site or media file embed support changing width after page loaded. This flag hints how you should generate the embed element.


###Scale Model specific options

Depends on the value of `scale_model`, these are some other available options

  - **'scale-width-height'**

    Youtube and most modern video provider site provides iframe as embed code. HTML iframe requires width and height. Widgetfy calculates the height by applying the `factor` to it.

    Supported options:

      - `factor`: _float_ (Default: 0.5625 _(16:9)_)

        The height / width of a specific site.

      - `default_width`: _int_ (Default: 640)

        The pixel width to use if no option `width` is provided. .

      - `max_width`: _mixed_  (Default: FALSE)

        The maximum pixel width allowed by the source. FALSE for no limit.

  - **'scale-width'**

    Some sites provides embed that do not allow you to mess with its height. They either fixes the height or their embed element calculates its own height dynamically.

    Supported options:

      - `default_width`: _int_ (Default: 640)

        The pixel width to use if no option `width` is provided. Default value is 640.

      - `default_height`: _mixed_ (Default: FALSE)

        The pixel height to use if it is fixed. FALSE if the height is emforced by widget dynamically.

  - **'no-scale'**

    Some sites provides embed that don't even let you change the width. Please note that this kind of embed do not use `width` to determine the embed's width at all.

    Supported options:

      - `default_width`: _(int)_ (Default: _provided by the implementation_*)

        The pixel width to use. Implementation must provide this option.

      - `default_height`: _(int)_ (Default: _provided by the implementation_*)

        The pixel height to use. Implementation must provide this option.


IV. Source Code
---------------------------

Widgetfy follows [PSR-4](http://www.php-fig.org/psr/psr-4/) standard. All classes (except the `Phata\Widgetfy` shortcut) are located in `src` folder.

 - Namespace: `Phata\Widgetfy`
 - Subnamespace:
    - `Site`
    - `MediaFile`
    - `Utils`
    - `Utils\Cache`

###Contributing code

We do appriciate code contribution, especially `Site` and `MediaFile` implementations. Please send us pull request :-)
