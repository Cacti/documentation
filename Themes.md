# Themes and plugin appearance

Set the default **Theme** in [Visual Settings](Settings-Visual.md). A user
with access to personal settings can select a different theme. Test with
an account configured like the person who reported a display problem.

![Visual settings for the default theme](images/settings-visual-1.png)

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
