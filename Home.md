Index
* [Basic requirements](#basic-requirements)
* [css folder](#css-folder)
* [img folder](#img-folder)
* [js folder](#js-folder)
* [template folder](#template-folder)
* [How to update the theme?](#how-to-update-the-theme)
* [Update contact form config](#update-contact-form-config)
* [Password protected log in](#password-protected-log-in)
* [How to minify?](#how-to-minify)

---

### Basic requirements
* Git (to clone or update this repository)
* SASS
* Node.js
* Check `package.json` in the repository to see the dependencies
* `src` folder contains the files to minify
* `public` folder contains the minified files and these are the ones to upload

---

### css folder
This folder contains all the `css` files and they are generated through SASS.
* `sass --no-source-map --style=compressed _styles.scss:styles.css` will output `styles.css`
* `sass --no-source-map --style=compressed media:./` will output all the files of `media` folder

---

### img folder
This folder contains all the images and vectors.
* If you want to add an icon you should add it to `symbols.svg` and basically use it like this:
```HTML
<!-- "check" is the symbol ID -->
<svg aria-hidden="true"><use xlink:href="<?php echo get_template_directory_uri()?>/img/symbols.svg#check"></use></svg>
```

---

### js folder
This folder contains all the js files.

---

### template folder
* This folder contains all the PHP templates.
* The files contains all the HTML for the different pages.
* Every page on the website is created in Wordpress with a specific slug, and this **slug is used for the filename**.
* Pages files:
  * 404.php - This is a CMS recognized file
  * front-page.php - This is the home page
  * page-24-hour-blood-pressure-monitor.php
  * page-24-hour-ecg-holter-monitor.php
  * page-about-me-private-cardiologist-london.php
  * page-consultation-virtual-or-face-to-face.php
  * page-echocardiogram-test.php
  * page-electrocardiogram-ecg-test.php
  * page-exercise-tolerance-test.php
  * page-privacy-policy.php
  * page-thank-you.php
* Almost all other files are template fragments called within the pages with `get_template_part()`

---

### How to update the theme?
* Never delete the theme and upload a new one
* Replace the files in the theme using `WP File Manager`. It's on the dashboard menu.
* In the theme folder `/public_html/wp-content/themes/animate/` you will find all the files used in the website and this is where you upload the updates.

---

### Update contact form config
1. Go to `Contact` on the dashboard menu
2. Edit the only contact form.
3. Once there, you will see 4 tabs: `Form`, `Mail`, `Messages`, `Additional Settings`.
4. `Form` tab contains the HTML of the form.
5. `Mail` tab contains the mail configuration and also the message of the body in HTML.
6. `Messages` tab can be ignored. We don't use it.
7. Same as before for `Additional Settings` tab.

---

### Password protected log in
**This plugin is only in the .com site!!**

1. First login with the password: francesco123
2. Then login as always into the dashboard
3. Go to `Plugins` > `Password Protected` > `Settings`
4. In there you can enable/disable the plugin and change the password.
5. Don't forget to click on `Save changes` button.

---

### How to minify?
1. Meet the [basic requirements](#basic-requirements)
2. Clone the repository
3. Run `npm run build` in the root of the repository you just downloaded/cloned
4. Copy from `src` folder to `public` folder, the following files: `functions.php`, `head.php`, `password-protected-login.php`
5. Manually minify `head.php`
6. Copy `src/js` to `public/js` and minify the `js` files using an online tool.
7. Done, all files are minified and can be uploaded to `/public_html/wp-content/themes/animate/`.
8. Update the repository