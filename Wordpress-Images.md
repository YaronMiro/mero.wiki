** Responsive images:

* [srcset images toturial](https://www.malthemilthers.com/responsive-images-and-how-to-implement-them-in-wordpress/)

**Wordpress image upload:** (generate thumbs) missing packages:

* Install dependent packages: `$ sudo apt-get install php5.6-gd`,
verify if package is installed with `php_info()`

**WP-CLI**

* List the registered `image_size` => `wp media image-size`

* Regenerate all `image_size` => `wp media regenerate`

* Regenerate specific image `image_size` => `wp media regenerate --image_size=large`

