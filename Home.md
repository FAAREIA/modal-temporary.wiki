### Theme and files

In the theme folder `/public_html/wp-content/themes/animate/` you will find all the files used in the website.

### css folder
This folder contains all the `css` files and they are generated through SASS.
* `sass --no-source-map --style=compressed _styles.scss:styles.css` will output `styles.css`
* `sass --no-source-map --style=compressed media:./` will output all the files of `media` folder

### img folder
This folder contains all the images and vectors.
* If you want to add an icon you should add it to `symbols.svg` and basically use it like this:
```HTML
<!-- "check" is the symbol ID -->
<svg aria-hidden="true"><use xlink:href="<?php echo get_template_directory_uri()?>/img/symbols.svg#check"></use></svg>
```

### js folder
This folder contains all the js files.

### root
* In the root you will find all the templates.
* The files contains all the HTML for the different pages.
* Every page on the website is created in Wordpress with a specific slug, and this **slug is used for the filename**.
* Pages files:
  * 404.php - This is a CMS recognized file
  * front-page.php - This is a CMS recognized file
  * page-24-hour-blood-pressure-monitor.php
  * page-24-hour-ecg-holter-monitor.php
  * page-about-me-private-cardiologist-london.php
  * page-consultation-virtual-or-face-to-face.php
  * page-echocardiogram-test.php
  * page-electrocardiogram-ecg-test.php
  * page-exercise-tolerance-test.php
  * page-privacy-policy.php
  * page-thank-you.php
* Almost all other files are template fragments called within the pages with `get_template_part`

###


```HTML
<div class="modal-js" data-modal-js="">
	<div class="container">
		<div class="content"></div>
		<button class="close-button" type="button">
			<svg viewBox="0 0 24 24">
				<polygon points="12,13.9 22.1,23.9 24,22 13.9,12 23.9,1.9 22,0 12,10.1 1.9,0.1 0,2 10.1,12 0.1,22.1 2,24"/>
			</svg>
			Close
		</button>
	</div>
</div>
```