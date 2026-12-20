# Performance Settings (Boost)

The Boost Settings sub-tab in Cacti contains settings that
can help improve the life of your Cacti server and significantly
lower the I/O wait of your Cacti system
through caching of RRDfile disk writes.  In the development source, this
settings tab is labeled **Boost**.

It will also reduce the number of CPU cores required to render
Cacti **Graphs** due to its image cache mechanism.

We will explain how these settings work briefly in the next
two sections.  However, there is a more detailed guide in
the [Advanced Topics](Boost.md).  Please refer to that guide
as well.

## On-demand RRD Update Settings

These are settings to place RRDfile updates into a database
table and cache them.  Then, on a periodic basis dump those
updates to disk at once.  This will reduce the overall wear
and tear of your disks, and reduce the time periods where
disk I/O will be higher.  You can see the available settings
in the image below.

![Boost On-Demand Settings](images/settings-boost-ondemand.png)

The settings include:

- **Enable On-demand RRD Updating** - This check-box will enable
  on-demand updating and caching of unwritten updates.  If you
  disable it, the poller must first clear the cache before it
  can be fully disabled.  So, disabling is not immediate after
  it has been activated for some time.

- **System Level RRD Updater** - Enable the system-level Boost RRD updater
  service instead of relying solely on web/poller-triggered runs.

- **How Often Should Boost Update All RRDs** - As it says, what
  is the desired frequency of performing updates.  The idea with
  boost is to reduce the amount of disk I/O, so if your poller
  frequency/interval is say 5 minutes, you may want to cache
  a few hours of updates.

- **Number of Boost Processes** - For systems with shared disk
  where I/O performance is impacted by file system
  overhead or latency, the concurrent boost process
  setting comes in handy.  Cacti will spawn the number
  of collectors specified by this setting.

- **Maximum Records** - This is a threshold in cache records
  that if that number is exceeded, the cache will immediately
  begin to be cleared.  This setting works together with the
  **How Often** setting.

- **Maximum Data Source Items Per Pass** - Cacti will count
  the number of distinct data sources in your system, and then
  divide it by this amount, and then make X number of passes
  through the data.  If you have 1M **Data Sources** and 100M
  records in the cache, and set the setting to 100k, Cacti
  will make 10 passes through the **Data Sources** each pass
  processing approximately 10M cache entries.

- **Maximum Argument Length** - This is the longest RRDtool
  update command to use.  Most Linux systems allow for a very
  long command line.  It's advisable to use something less
  than 32k though as some versions of RRDtool have problems
  with longer command lines.

- **Memory Limit for Boost and Poller** - In a modern Cacti
  system, unless you have more than a million **Data Sources**
  the default of 1GB is likely enough.

- **Maximum RRD Update Script Run Time** - This is the longest
  to allow the cache clearing script to run before notifying
  the primary Cacti admin.  The process will be allowed to
  continue to run, but will issue a WARNING.

- **Enable Boost Debugging** - If set, Boost will log debug
  information directly to the Boost log file.  Enabling it
  can cause a high I/O rate on the local file system.  The
  log file location is the **Boost Debug Log** setting on the
  Paths sub-tab, and it must be in the same directory as the
  Cacti log file.

## Image Caching

The Image Caching setting on the Boost sub-tab
basically defines where to store time sensitive
image caches of your various Cacti **Graphs**.  These
Cached images only live for a few minutes, but can
be consumed by multiple users simultaneously.

The image of the settings is shown below.  They are
fairly self-explanatory.

![Image Caching](images/settings-boost-image-cache.png)

Those settings include **Enable Image Caching** (toggle caching of rendered
graph images) and **Location for Image Files** (writable directory for cached
PNG/SVG graph images).

---
Copyright (c) 2004-2026 The Cacti Group
