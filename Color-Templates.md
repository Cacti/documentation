# Color Templates

Use a color template to distinguish members of an [aggregate
graph](Aggregates.md). Open **Console > Templates > Color** and choose an
existing palette or duplicate one to test a new order.

![Color templates and available actions](images/color-templates.png)

Add, remove or reorder colors. Cacti walks the list in member order for
each plotted item that uses this template. After the last color, it starts
again with the first. With eight colors and sixteen members, each color
appears twice for that series. Legend items do not advance the rotation.

![Order the colors in a template](images/color-templates-edit1.png)

Search the list for a [Cacti color](Colors.md). If a shade is missing,
add it under **Console > Presets > Colors** first.

![Choose a color for one position](images/color-templates-edit2.png)

Assign the color template to a plotted item in the
[aggregate template](Aggregate-Templates.md). Check the first member and
the first repeated color against the legend. Use **Sync Aggregates** to
apply changes to existing aggregates. Remove references to a template
before deleting it.

---

Copyright (c) 2004-2026 The Cacti Group
