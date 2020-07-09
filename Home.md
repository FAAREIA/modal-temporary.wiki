### Theme and files

In the theme folder `/public_html/wp-content/themes/animate/` you will find all the files used in the website.

### CSS folder
This folder has all the `css` files and they are generated through SASS.
* `sass --no-source-map --style=compressed _styles.scss:styles.css` will output `styles.css`
* `sass --no-source-map --style=compressed media:./` will output all the files of `media` folder

### IMG folder
This folder contains all the images and vectors.
* If you want to add an icon you should add it to `symbols.svg` and basically use it like this: `<svg><use xlink:href="img/symbols.svg#check"></use></svg>`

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