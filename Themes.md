# Themes and plugin appearance

Set the default **Theme** in [Visual Settings](Settings-Visual.md). A user
with access to personal settings can select a different theme. Test with
an account configured like the person who reported a display problem.

![Visual settings for the default theme](images/settings-visual-1.png)

## Compare the themes

Cacti 1.2.x ships with eight themes. The images below show the same
Intropage dashboard for the `admin` account in each theme. They were taken
on Cacti 1.2.32 in a 1600 pixel wide browser window, so you can compare
colors, navigation and panel styling side by side. Panel values differ
slightly because the images were taken a few minutes apart.

| Theme | Background | Navigation |
| ----- | ---------- | ---------- |
| [Classic](#classic) | Light | Image tabs and breadcrumbs |
| [Modern](#modern) | Light | Text tabs and breadcrumbs |
| [Dark](#dark) | Dark | Text tabs and breadcrumbs |
| [Paper-plane](#paper-plane) | Dark | Menu bar with user menu |
| [Paw](#paw) | Light | Menu bar with user menu |
| [Sunrise](#sunrise) | Dark with a background image | Menu bar with user menu |
| [Deepness](#deepness) | Dark navy | Menu bar with user menu |
| [Midwinter](#midwinter) | Light | Icon sidebar and breadcrumbs |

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

### Midwinter

![Intropage dashboard in the Midwinter theme](images/theme-midwinter.png)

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
