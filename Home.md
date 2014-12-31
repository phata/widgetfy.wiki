Widgetfy
========

**Widgetfy** is a PHP library to translate URLs of video sites into the embed / widget.


Development
-----------

This library is under active development. Changes may break the API interface.

If you want to use in a production environment, please be careful.


### Roadmap to 1.0

- [x] Provide easier API interface.
- [ ] Allow explicitly specify the video output width.
- [ ] Provide responsive friendly embed.
- [ ] Review and correct phpdoc comments.


Instructions
------------

### Usage

    <?php

    require 'PATH/TO/Widgetfy/autoload.php';
    if (($embed = Phata\Widgetfy\Site::translate($link)) != NULL) {
        $code = $embed['html'];
        // display the embed code the way you like
    }

    ?>

### Licence

This file is part of Widgetfy.

Widgetfy is free software: you can redistribute it and/or modify it under the
terms of the GNU Lesser General Public License as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version.

Widgetfy is distributed in the hope that it will be useful, but WITHOUT ANY
WARRANTY; without even the implied warranty of MERCHANTABILITY or FITNESS FOR
A PARTICULAR PURPOSE.  See the GNU Lesser General Public Licensefor more
details.

You should have received a copy of the GNU Lesser General Public License along
with Widgetfy.  If not, see <http://www.gnu.org/licenses/lgpl.html>.
