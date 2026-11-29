# javascriptTrainingWebsite

A Persian (Farsi) JavaScript training website — «جاوااسکریپتوس» (JavaScript with Sina). A simple PHP site with a homepage of course cards, a blog section and an admin area.

## What is in it
- `index.php` — homepage (course cards, blog teaser, footer), in Persian
- `include/menu.php` — site navigation
- `assets/` — CSS, images and fonts
- `admin/` — admin area (JavaScript + assets)

## How to run
PHP is required; no database or install step is needed:

```bash
git clone https://github.com/sinamahboub/javascriptTrainingWebsite.git
cd javascriptTrainingWebsite
php -S localhost:8000
```

Then open http://localhost:8000/ in your browser.

Note: the course and blog texts are still placeholder (lorem ipsum).

## License
See LICENSE.
