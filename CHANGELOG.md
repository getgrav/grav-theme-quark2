# v1.1.34
## 12/30/2026

1. [](#bugfix)
    * Font variables set on `:root` in `custom.css`, as the README describes, now apply in light mode too [#38](https://github.com/getgrav/grav-theme-quark2/issues/38)

# v1.1.33
## 12/08/2026

1. [](#bugfix)
    * The theme no longer ships an empty `css/custom.css`, so the one you create is kept when the theme updates instead of being reset [getgrav/grav#4449](https://github.com/getgrav/grav/issues/4449)

# v1.1.32
## 12/03/2026

1. [](#improved)
    * Styles the Login plugin's new icon account button (Login 3.13.11): the header shows the user icon and the account name heads the menu [getgrav/grav-plugin-login#358](https://github.com/getgrav/grav-plugin-login/issues/358)
1. [](#bugfix)
    * The pagination always links to the first and last page, so with the Pagination plugin's `delta` set you can jump back to the start or to the oldest posts, and the previous and next links have names for screen readers

# v1.1.31
## 12/01/2026

1. [](#bugfix)
    * The breadcrumbs follow the Breadcrumbs plugin's Link Trailing setting, so the current page's crumb is a link when it's turned on [getgrav/grav-plugin-breadcrumbs#41](https://github.com/getgrav/grav-plugin-breadcrumbs/issues/41)
    * A blog post's title no longer links to the post itself on its own page. Titles in the blog list still link, and the post keeps its microformats URL [#37](https://github.com/getgrav/grav-theme-quark2/issues/37)
    * Blog page links work with Absolute URLs turned on. They were coming out as `https:/example.com/page:2`, which the browser sent to the wrong address [getgrav/grav-plugin-pagination#64](https://github.com/getgrav/grav-plugin-pagination/issues/64)

# v1.1.30
## 11/30/2026

1. [](#improved)
    * Styles for the login plugin's account menu: the name in the header opens a dropdown with Profile and Logout that matches the navigation menus in both colour modes, and closes on a click elsewhere or Escape [getgrav/grav-plugin-login#353](https://github.com/getgrav/grav-plugin-login/issues/353)

# v1.1.29
## 11/28/2026

1. [](#bugfix)
    * The Gallery module's grid layout only applies to the Gallery module again. Since 1.1.23 it also reached Lightbox Gallery's `[lightbox-gallery]` shortcode and the example gallery partial in its docs, which wrapped to 3 thumbnails per row instead of 4, and 1 instead of 2 on a phone [getgrav/grav-premium-issues#651](https://github.com/getgrav/grav-premium-issues/issues/651)

# v1.1.28
## 11/24/2026

1. [](#improved)
    * Blades CSS updated to 3.1 under its new `@sveti/blades` package name. Code blocks are a touch darker and body text no longer hyphenates words at line ends [#36](https://github.com/getgrav/grav-theme-quark2/pull/36)
1. [](#bugfix)
    * Images with `?classes=float-left` or `float-right` float with the text wrapping around them, as they did in Quark, and a floated image no longer spills out of the bottom of the page content [#35](https://github.com/getgrav/grav-theme-quark2/issues/35)

# v1.1.27
## 11/23/2026

1. [](#bugfix)
    * Modular pages work with Grav 2's Twig 3 compatibility mode turned off, instead of failing with an "Unexpected token" error [getgrav/grav-theme-quark#220](https://github.com/getgrav/grav-theme-quark/issues/220)

# v1.1.26
## 11/22/2026

1. [](#bugfix)
    * A custom SVG logo follows the light/dark toggle and the over-hero header colors however its colors are set in the file. Logos saved from Inkscape, which put the color in a `style` attribute, stayed black in dark mode, outline logos were filled in solid, and over a hero only `<path>` shapes changed color [getgrav/grav#4418](https://github.com/getgrav/grav/issues/4418)

# v1.1.25
## 11/16/2026

1. [](#improved)
    * The current page's menu link is marked with `aria-current="page"` for screen readers in both the desktop and mobile menus, and so is the current page number in pagination [#34](https://github.com/getgrav/grav-theme-quark2/issues/34)
1. [](#bugfix)
    * The mobile menu works with screen readers: the menu button says whether the menu is open, a closed menu's links are hidden from screen readers and the Tab key, an open menu is read straight after the button, and Escape closes it [#33](https://github.com/getgrav/grav-theme-quark2/issues/33)

# v1.1.24
## 11/13/2026

1. [](#improved)
    * Form fields in columns line up: inputs, selects and textareas no longer add Pico's margin on top of the field spacing, which spaced every field twice and pushed fields without a text control out of line
    * Number, telephone, date and time inputs match the other text inputs (they fell back to Pico's grey style), and fieldset legends read as section headings
    * Field descriptions show as a short muted note under the field instead of as body text
    * A field with errors has room around its label and inputs and a red tint that also reads in dark mode, and its message is red again instead of taking the body text colour
    * The Previous, Next and Add buttons of Forms Pro multi-step forms and repeaters match the form's submit button, with Previous and Add in the lighter reset style
1. [](#bugfix)
    * A form that shows its errors beside each field now says to check the highlighted fields, instead of an empty "Validation failed:" message

# v1.1.23
## 11/10/2026

1. [](#new)
    * The Gallery module has a Columns option, 1 to 5 per gallery, or Auto (the default, unchanged) [#32](https://github.com/getgrav/grav-theme-quark2/pull/32)

# v1.1.22
## 11/03/2026

1. [](#bugfix)
    * The theme's `blueprints.yaml` parses with Symfony YAML again: the Fluid Layout help text had an unquoted colon [#31](https://github.com/getgrav/grav-theme-quark2/issues/31)

# v1.1.21
## 11/01/2026

1. [](#bugfix)
    * Markdown Notices are readable in dark mode, with tinted dark backgrounds instead of the plugin's pale ones under light text

# v1.1.20
## 10/29/2026

1. [](#new)
    * New Fluid Layout option stretches the header, content and footer to the full window width, site-wide or per page with `body_classes: layout-fluid` [#30](https://github.com/getgrav/grav-theme-quark2/issues/30)

# v1.1.19
## 10/26/2026

1. [](#improved)
    * Pressing Enter or the search button in the blog sidebar's TNTSearch box opens the full search results page (needs TNTSearch 3.4.9) [trilbymedia/grav-plugin-tntsearch#149](https://github.com/trilbymedia/grav-plugin-tntsearch/issues/149)
2. [](#bugfix)
    * The Popular Tags sidebar on a blog post lists the blog's tags instead of coming up empty [#29](https://github.com/getgrav/grav-theme-quark2/pull/29)

# v1.1.18
## 10/22/2026

1. [](#new)
    * The blog sidebar shows a TNTSearch search box when that plugin is enabled, the same way it does for SimpleSearch [trilbymedia/grav-plugin-tntsearch#149](https://github.com/trilbymedia/grav-plugin-tntsearch/issues/149)
1. [](#bugfix)
    * The archives sidebar now lists posts by year when the Archives plugin's date format is set to `Y`, instead of showing every entry as 1970 [getgrav/grav-plugin-archives#39](https://github.com/getgrav/grav-plugin-archives/issues/39)

# v1.1.17
## 10/09/2026

1. [](#bugfix)
    * On phones the menu button now lines up with the logo, at the top of the page and once the header shrinks on scroll [#28](https://github.com/getgrav/grav-theme-quark2/issues/28)

# v1.1.16
## 10/01/2026

1. [](#bugfix)
    * The 404 and other error pages now sit in the same white content card as regular pages. Thanks @Mikanoshi and @Jah-yee [#26](https://github.com/getgrav/grav-theme-quark2/issues/26)
    * The "Back home" button on error pages can now be translated instead of always showing English. Thanks @Mikanoshi [#26](https://github.com/getgrav/grav-theme-quark2/issues/26)

# v1.1.15
## 09/28/2026

1. [](#new)
    * You can now upload your own favicon (PNG, SVG or ICO) in the theme settings, next to the custom logos. Thanks @abesnier [#25](https://github.com/getgrav/grav-theme-quark2/pull/25)

# v1.1.14
## 09/15/2026

1. [](#new)
    * Spanish is now available as a site language. Thanks @pmoreno-rodriguez [#24](https://github.com/getgrav/grav-theme-quark2/pull/24)

# v1.1.13
## 09/11/2026

1. [](#bugfix)
    * Meta tag content was escaped twice, so a description containing `&` or a space showed up as `&amp;amp;` and `&#x20;` in the page source. The theme's copy of the metadata partial is gone and Grav core's is used instead, which also adds the `<link rel="alternate" type="text/markdown">` tag for Grav 2.1's Markdown output
1. [](#improved)
    * The theme now requires Grav 2.1.0 or later
    * The sidebar's feed links use Grav 2.1's format-aware page URLs, so a blog at the site root links to `/index.rss` and `/index.atom` instead of working around the home route by hand

# v1.1.12
## 09/09/2026

1. [](#bugfix)
    * Icons chosen in the admin now render. The icon picker saves a value with the `fa-` prefix already on it, and the templates added a second one, so a changed icon silently disappeared while the ones shipped with a skeleton kept working. Feature, menu and page icons all accept whatever form the value arrives in. Thanks to @UnixxSH [getgrav/grav-skeleton-onepage-site#20](https://github.com/getgrav/grav-skeleton-onepage-site/issues/20)

# v1.1.11
## 08/13/2026

1. [](#bugfix)
    * The appearance toggle's tooltip and screen-reader label are now translatable, instead of always appearing in English ([#23](https://github.com/getgrav/grav-theme-quark2/issues/23))
    * Every other screen-reader label in the theme, covering the menus, breadcrumbs, pagination and post navigation, is now translatable too

# v1.1.10
## 08/04/2026

1. [](#bugfix)
    * Dropdown menus near the right edge of the window no longer run off-screen, and nested sub-menus now open toward whichever side has room ([#22](https://github.com/getgrav/grav-theme-quark2/issues/22))
    * Removed the stray horizontal scrollbar that off-screen dropdown panels were adding to every page
    * The theme no longer ships a rule that kept custom logos out of your site's git repository ([#21](https://github.com/getgrav/grav-theme-quark2/issues/21))

# v1.1.9
## 08/02/2026

1. [](#bugfix)
    * The active menu item is no longer white-on-white in dark mode while the header sits over a hero
    * Removed a hairline of page background that showed above the hero in light mode before scrolling

# v1.1.8
## 08/02/2026

1. [](#new)
    * Restored the `header-dark` and `header-light` body classes from the original Quark theme, so you can pick a readable header colour when it sits over a hero image
2. [](#bugfix)
    * The `header-transparent` option now actually lets the hero show through the header, instead of only clearing the header's own background ([#21](https://github.com/getgrav/grav-theme-quark2/issues/21))
    * The Features module's `Layout` option now controls the column count as its description says, giving 4 / 3 / 2 columns for Small and 3 / 2 / 1 for Standard ([#20](https://github.com/getgrav/grav-theme-quark2/pull/20))

# v1.1.7
## 07/30/2026

1. [](#improved)
    * Forum Pro's own headings now use Cal Sans along with the rest of the theme. The forum falls back to the body font when a theme hands it no display face, which left a forum page title looking lighter than the headings sitting under it

# v1.1.6
## 07/20/2026

1. [](#new)
    * Restored the full set of hero classes from the original Quark theme, so `hero-fullscreen`, the hero size options, `text-light`/`text-dark`, `title-h1h2`, and the image overlays all work again ([#18](https://github.com/getgrav/grav-theme-quark2/issues/18)).
2. [](#bugfix)
    * The hero background parallax effect now works again; it was lost when the theme was rebuilt for Grav 2.0 ([#17](https://github.com/getgrav/grav-theme-quark2/issues/17)).

# v1.1.5
## 07/17/2026

1. [](#new)
    * Tag lists now respect an optional `filterend` limit so you can cap how many tags are shown ([#219](https://github.com/getgrav/grav-theme-quark/issues/219))
2. [](#bugfix)
    * The `image_align: left` option on modular text sections now moves the image to the left instead of leaving it on the right ([#16](https://github.com/getgrav/grav-theme-quark2/issues/16))

# v1.1.4
## 07/14/2026

1. [](#bugfix)
    * The login plugin's admin-style panels now follow dark mode instead of staying light, so the login, forgot, and reset forms match the rest of the theme in dark mode ([#14](https://github.com/getgrav/grav-theme-quark2/issues/14))

# v1.1.3
## 07/09/2026

1. [](#bugfix)
    * Custom SVG logos are now inlined so they follow light and dark mode like the built-in logo, instead of staying a fixed color

# v1.1.2
## 06/24/2026

1. [](#bugfix)
    * Pagination buttons no longer show list-item markers
    * On-page menu items now highlight as active on modular pages

# v1.1.1
## 06/12/2026

1. [](#improved)
    * Headings and body text now read their fonts from CSS variables, so the display and sans-serif fonts can be changed from custom.css without editing the theme

# v1.1.0
## 06/01/2026

1. [](#improved)
    * Moved the theme's CSS foundation to Blades CSS, the actively maintained successor to the now-dormant Pico CSS, with no change to the look or layout
    * Added a small npm build so the CSS base can be refreshed with `npm install && npm run build` instead of swapping files by hand
    * Tightened the spacing inside dropdown menus so longer menus stay compact and no longer run off the bottom of the screen
1. [](#bugfix)
    * Fixed the PHP Debug Bar message text being unreadable in light mode
    * Fixed the third-level dropdown menu sitting slightly too high next to the item that opens it

# v1.0.5
## 05/28/2026

1. [](#bugfix)
    * Restored the oklab color-mixing across the theme that was temporarily switched to sRGB in 1.0.4 — links, accents, focus rings, alert backgrounds, and hero gradients are back to their original tints
1. [](#new)
    * Added two Twig helpers, `q2_mix_white(hex, pct)` and `q2_mix_alpha(hex, pct)`, that return pre-resolved `rgb()` / `rgba()` strings for sites that need to feed third-party widgets a color value their parser can understand
    * Documented an optional `#disqus_thread` override block in the README for sites running Disqus via JSComments, where the embed's older color parser cannot read modern `color-mix()` results in dark mode

# v1.0.4
## 05/27/2026

1. [](#bugfix)
    * Fixed Disqus comments failing to load when a page is opened directly in dark mode
1. [](#improved)
    * Form tabs now have a visible active state in dark mode and use a clean underlined nav style
    * Form toggles now match input field height and use the configured accent color for the selected option
    * Form submit and reset buttons no longer stretch the full container width and use a readable foreground color against the accent background
    * Form checkboxes and radios now pick up the configured accent color and have consistent sizing across light and dark modes
    * Form basic captcha now uses the theme palette, the verification image fills the field vertically, and the reload button is always visible
    * Form file upload (Dropzone) now renders with dark mode colors and a muted action button instead of an accent-styled pill
    * Form Filepond uploader panels, labels, and item action buttons now use the theme palette in dark mode

# v1.0.3
## 05/17/2026

1. [](#new)
    * Added admin blueprints for the `default`, `blog`, `item`, and `modular` page templates so every option is now editable from the admin panel
    * Added admin blueprints for the `hero`, `features`, `text`, and `gallery` modular sub-templates
1. [](#bugfix)
    * Fixed pagination rendering as empty on blog listings when the Pagination plugin is enabled
    * Fixed the sticky header flickering between its full and collapsed sizes when scrolled to right around the trigger point
    * Fixed a 500 error that could occur when a custom logo value was left in a malformed or empty state, now falls back to the default Grav logo

# v1.0.2
## 05/13/2026

1. [](#bugfix)
    * Fixed appearance toggle showing the same icon for two consecutive clicks when the OS preference matched the resolved theme — the icon now reflects your light/dark/auto choice rather than the resolved color scheme

# v1.0.1
## 04/16/2026

1. [](#new)
    * Accent color is now a full color picker (any hex) and tints links, buttons, and focus rings
    * First-class styling for the `github-markdown-alerts` plugin — five alert types with accent stripe, icon, and title in both light and dark modes
    * `dark` class is now added to `<html>` in dark mode (alongside `data-theme`) for compatibility with class-based libraries
1. [](#improved)
    * Refined dark mode — brighter card surface, deeper canvas, and stronger contrast across the board
    * Polished navigation — better spacing, vertical dropdowns with a hover-bridge, distinct active vs. hover states, and a properly stacked mobile overlay
    * Polished blog listing — 3-column max grid (2 with sidebar), equal-height cards, 16:9 images, borderless drop-shadow surfaces
    * Refined typography — lighter `h1`, bolder `h2` with an accent bar, generous section spacing, scoped card-body headings
1. [](#bugfix)
    * Fixed numerous Pico CSS bleed-through issues affecting cards, navigation, buttons, and the mobile menu
    * Removed the non-functional `production-mode` setting (use Grav's site-wide asset pipeline instead)

# v1.0.0
## 04/15/2026

1. [](#new)
    * Initial release of Quark 2 — the modernized default theme for Grav 2.0
    * Built on PicoCSS v2 (classless variant), Cal.com-inspired design system
    * Cal Sans (display) + Inter (body) hosted locally as woff2
    * Font Awesome 7 free icon set (CDN by default, optional self-host)
    * Auto / Light / Dark appearance toggle with `localStorage` persistence and pre-paint bootstrap
    * Multi-level dropdown nav with hover and touch support
    * Sticky animated header that condenses on scroll
    * Full-page mobile navigation overlay
    * Page templates: default, blog, item, modular, error, comments
    * Modular sub-templates: hero, features, text, gallery
