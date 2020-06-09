### HTML Structures

```HTML
<button class="button-modal-js" data-modal-js="unique-modal-id-name" type="button">Open unique modal id</button>
```
* `class` must be respected.
* `data-modal-js` attribute must be the same as in the modal.


```HTML
<div class="modal-js" data-modal-js="unique-modal-id-name">
	<div class="container">
		<div class="content">
			<h2>Title of the modal</h2>
			<p>Content of the modal</p>
		</div>
		<button class="close-button" type="button">
			<svg viewBox="0 0 24 24">
				<polygon points="12,13.9 22.1,23.9 24,22 13.9,12 23.9,1.9 22,0 12,10.1 1.9,0.1 0,2 10.1,12 0.1,22.1 2,24"/>
			</svg>
			Close
		</button>
	</div>
</div>
```
* `class` must be respected.
* `data-modal-js` attribute must be the same as in the button.
* `<div class="content"></div>` can have any content inside. This demo contains an `h2` and `p`, but it's only a demo.

---

### Helper classes

##### `no-padding`
* Adding this class to an element will make to touch the left and right edges.

---

### Example to add an element side to side
* This is an example to add an element, side to side inside the content (touching the left and right edges).
* Note that the `div` has `no-padding` class.

```HTML
<div class="no-padding">
	<img src="https://www.talkwalker.com/images/2020/blog-headers/image-analysis.png" alt="">
</div>
```

---

### CSS Variables

##### `--modal-js--background`
* Sets the background color of the modal.
* The default value is: `rgba(0, 0, 0, 0.6)`

##### `--animation_close--time`
* Sets the duration of the closing animation.
* The default value is: `0.4s`

##### `--animation_open--time`
* Sets the duration of the opening animation.
* The default value is: `0.4s`

##### `--modal-js--container--background`
* Sets the background color of the container.
* The default value is: `white`

##### `--modal-js--container--color`
* Sets the color of the text and heading inside the container.
* The default value is: `black`
* If the tag has its own color setted, it won't inherit the color of the content container.

##### `--modal-js--container--max-width`
* Sets the maximum width of the container.
* The default value is: `782px`

##### `--modal-js--content--padding-bottom`
* Sets the padding-bottom of the content, so that it's not over the edges.
* The default value is: `20px`

##### `--modal-js--content--padding-left`
* Sets the padding-bottom of the content, so that it's not over the edges.
* The default value is: `24px`

##### `--modal-js--content--padding-right`
* Sets the padding-bottom of the content, so that it's not over the edges.
* The default value is: `24px`

##### `--modal-js--content--padding-top`
* Sets the padding-bottom of the content, so that it's not over the edges.
* The default value is: `20px`

---

### Real Example

```
<button class="button-modal-js" data-modal-js="more-details" type="button">Check more details</button>
		<div class="modal-js" data-modal-js="more-details" style="--modal-js--container--background: #FBF59D; --modal-js--container--max-width: 480px; --modal-js--content--padding-top: 0; ">
			<div class="container">
				<div class="content">
					<p class="no-padding" style="background: white; text-align: center;">
						We're Dedicated to Keeping our Patients Safe
					</p>
					<p>We’ve always followed standard universal precautions issued by the CDC and ADA to help protect every one of our patients and team members from the many infectious diseases that we are potentially exposed to on a daily basis. We will continue to enact an even higher standard of infection-control until this health risk is fully resolved. Additionally, we are following the same stringent sterilization and disinfection strategies we have in place during the flu season, including frequent cleaning of all office door handles, chairs, bathrooms, public areas, and surfaces with EPA-approved, intermediate-level disinfectant as per the recommendations from the Centers for Disease Control and Prevention (CDC). Please be assured we’ve got all of the essential safety supplies and equipment we need to keep you and our team safe and healthy.</p>
				</div>
				<button class="close-button" type="button">
					<svg viewBox="0 0 24 24">
						<polygon points="12,13.9 22.1,23.9 24,22 13.9,12 23.9,1.9 22,0 12,10.1 1.9,0.1 0,2 10.1,12 0.1,22.1 2,24"/>
					</svg>
					Close
				</button>
			</div>
		</div>
```