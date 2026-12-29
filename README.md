# Forum-Style

The [Discourse][discourse] theme of the FreeCAD forum at https://forum.freecad.org.

## Layout

| Path | Contents |
|---|---|
| `about.json` | the theme's name and metadata, its two color palettes, the components it uses, its font files and its site settings |
| `common/common.scss` | the theme's styles, for desktop and mobile: headings in Evolventa |
| `assets/` | the Evolventa font files |

Discourse decides what each file is for by its path: see [Structure of themes and theme components][structure].

The logos and the favicon are not part of the theme. They are uploaded in Discourse's admin pages.

## Components

The theme uses two of Discourse's own theme components, listed in `about.json` by the address of their repositories. Their code is not copied here.

- [Brand Header][brand-header]: the bar of links above the forum's header.
- [Density Toggle][density-toggle]: the menu for choosing the default, cozy or compact layout.

Discourse links the listed components when the theme is first installed, using the copy it already has if it was installed from the same address. Adding a component to `about.json` later does not add it to an installed theme: an admin does that in the admin pages.

A component's settings are kept in Discourse, not in this repository, and are changed in the admin pages. Density Toggle has none. Brand Header's are:

| Setting | Value |
|---|---|
| `brand_name` | `freecad.org` |
| `website_url` | `https://freecad.org` |
| `links` | the links below, in this order |

| Link text | URL |
|---|---|
| User Docs | https://wiki.freecad.org |
| Dev Docs | https://www.freecad.org/dev/ |
| Donate | https://www.freecad.org/donate/ |
| Swag | https://shop.freecad.org |
| Source Code | https://github.com/FreeCAD/FreeCAD |

Its other settings have their default values.

## Making Changes

Please submit changes as normal pull requests to this repo. Merging one does not change the forum by itself: the change arrives when a forum admin updates the theme in Discourse's admin pages, or when the forum's software is next rebuilt, if automatic updates are on for the theme.

Make changes here rather than in Discourse's admin pages, where an update could overwrite them. Three things behave differently:

- **Colors** are changed in `about.json`, as six-digit hex values without the `#`. Discourse ignores the three-digit form and uses its default color instead.
- **`theme_site_settings`** apply only when the forum has no value for that setting in this theme. After the first installation they are changed in the admin pages.
- **Which palettes are used** for light and dark mode is chosen in the admin pages.

## License

The repository as a whole is distributed under the GNU General Public License, version 2 (see [LICENSE](LICENSE)). It includes a third-party component under its own license:

| Component | Path | License |
|---|---|---|
| Evolventa | `assets/evolventa-*.woff2` | © 2016 Alex I. Kuznetsov, under the GPL-2.0 or the LaTeX Project Public License 1.3c or later at the recipient's choice; distributed here under the GPL-2.0 ([LICENSE](LICENSE)). Contains URW Gothic L, released by URW++ Design and Development GmbH |

[discourse]: https://www.discourse.org/
[structure]: https://meta.discourse.org/t/structure-of-themes-and-theme-components/60848
[brand-header]: https://github.com/discourse/discourse-brand-header
[density-toggle]: https://github.com/discourse/density-toggle
