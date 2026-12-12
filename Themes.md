# Themes and plugin appearance

Set the default **Theme** in [Visual Settings](Settings-Visual.md). A user
with access to personal settings can select a different theme. Test with
an account configured like the person who reported a display problem.

![Visual settings for the default theme](images/settings-visual-1.png)

## Compare the themes

Cacti 1.2.x ships with nine themes. The images below show the same
Intropage dashboard for the `admin` account in each theme. They were taken
on Cacti 1.2.32 in a 1600 pixel wide browser window, so you can compare
colors, navigation and panel styling side by side. Panel values and the
set of panels differ slightly because the images were not all taken at
the same time.

| Theme | Background | Navigation |
| ----- | ---------- | ---------- |
| [Classic](#classic) | Light | Image tabs and breadcrumbs |
| [Modern](#modern) | Light | Text tabs and breadcrumbs |
| [Dark](#dark) | Dark | Text tabs and breadcrumbs |
| [Paper-plane](#paper-plane) | Dark | Menu bar with user menu |
| [Paw](#paw) | Light | Menu bar with user menu |
| [Sunrise](#sunrise) | Dark with a background image | Menu bar with user menu |
| [Deepness](#deepness) | Dark navy | Menu bar with user menu |
| [Emerald](#emerald) | Dark forest green, styled after www.cacti.net | Menu bar with user menu |
| [Midwinter](#midwinter) | Light or dark, follows the system by default | Icon sidebar and breadcrumbs |

The **Graphs** page layout also depends on the theme. See
[Viewing Graphs](Viewing-Graphs.md).

### Classic

![Intropage dashboard in the Classic theme](images/theme-classic.png)

### Modern

![Intropage dashboard in the Modern theme](images/theme-modern.png)

### Dark

![Intropage dashboard in the Dark theme](images/theme-dark.png)

### Paper-plane

![Intropage dashboard in the Paper-plane theme](images/theme-paper-plane.png)

### Paw

![Intropage dashboard in the Paw theme](images/theme-paw.png)

### Sunrise

![Intropage dashboard in the Sunrise theme](images/theme-sunrise.png)

### Deepness

![Intropage dashboard in the Deepness theme](images/theme-deepness.png)

### Emerald

Emerald uses the colors and fonts of the Cacti website: dark green
surfaces with a bright green accent, Space Grotesk for text and JetBrains
Mono for table headers. The fonts are included with the theme, so nothing
is loaded from outside your Cacti server. The **Console** tab shows a
cactus icon.

![Intropage dashboard in the Emerald theme](images/theme-emerald.png)

### Midwinter

Midwinter is the only theme with both a light and a dark color mode. By
default it follows the light or dark preference of your operating system or
browser. To choose a mode yourself, click the user icon at the bottom of
the sidebar and use the options under **Theme**:

- **Ignore System Color** - stop following the system setting. Midwinter
  then uses its dark mode and shows the **Light Color Mode** option.
- **Light Color Mode** or **Dark Color Mode** - switch between the two
  modes. This option is shown only while the system setting is ignored.
- **Use System Color** - follow the system setting again.

![Midwinter user menu with the color mode options](images/theme-midwinter-color-menu.png)

The same menu also switches between the compact and standard layouts and
changes the font size. Midwinter saves these choices in the browser, not
in your Cacti account, so set them again in each browser you use.

Midwinter in light mode:

![Intropage dashboard in the Midwinter theme in light mode](images/theme-midwinter.png)

Midwinter in dark mode:

![Intropage dashboard in the Midwinter theme in dark mode](images/theme-midwinter-dark.png)

## Check a plugin after a theme change

1. Open the same populated plugin page under two installed themes using
   the same account, filters and time range.
2. Compare headings, links, selected rows, input focus and status labels.
   Check a native Cacti page as well. A difference confined to one plugin
   helps its maintainer locate an overriding stylesheet.
3. Record the Cacti and plugin versions, theme, browser and window size.
   Include the steps and a screenshot using sample data. If the graph is
   empty in both themes, check [data collection](Data-Debug.md).

Developers can run the [theme tests](Development-and-Testing.md) against
the maintenance branch. The available themes depend on the installed build.

---

Copyright (c) 2004-2026 The Cacti Group
