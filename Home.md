### Modal HTML Structure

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

**This HTML structure is within the JS file and only admits some configurations**.

---

### Create a Modal
To create a modal you must use the following code:
```JS
const modalConfig = {
	background: 'rgba(0, 0, 0, 0.6)',
	body: '<p>Hello modal, ANY HTML can be inserted here.</p>',
	containerBackground: '#FFFFFF',
	heading: '<h2>Hello heading</h2>',
	id: 'unique-modal-id-name',
	opened: 0
};

window.onload = () => createModal(modalConfig);
```

* `modalConfig` is an object that has all the possible configurations.
* `background` is the background color of the modal. If omitted, defaults to 'rgba(0, 0, 0, 0.6)'.
* `body` it must be a single line HTML. It's mandatory.
* `containerBackground` is the background color of the container. If omitted, defaults to '#FFFFFF'.
* `heading` it must be a single line HTML. It's mandatory.
* `id` is a unique id name and it's only useful if a button opens the modal. It's mandatory.
* `opened` can be `0` or `1`. If `0`, modal is initially hidden. If omitted defaults to `1`.

Also note that in `modal-js.js` file, there is `const` value that must be defined so that modal-js styles are called.
```JS
const modalJsCssUrl = 'css/modal-js.css';
```

---

### Button HTML Structure

```HTML
<button class="button-modal-js" data-modal-js="unique-modal-id-name" type="button">Open unique modal id</button>
```
* `class` must be respected.
* `data-modal-js` attribute value must be the same as in the modal.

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
* This variables can be setted via CSS and only a few of them can be setted from javascript when `createModal` is called.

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

```HTML
<main>
	<button class="button-modal-js" data-modal-js="work-details" type="button">Check details</button>
</main>
<script>
	const modalConfig = {
		body: '<p>This is a list of details</p><ul><li>Detail 01</li><li>Detail 02</li></ul>',
		heading: '<h2>Details</h2>',
		id: 'work-details'
	};

	window.onload = () => createModal(modalConfig);
</script>
```