## Statistics

We provide usage statistics for the Overleaf instance in the "Instance
statistics" page of the admin panel.

There are three tabs showing graphs for:
   - Users:
      * Total count
      * Active (last day)
   - Projects:
      * Total count
      * Active (last day)
      * Total number of files
   -  Storage:
      * Overleaf disk usage
      * Mongodb storage
      * Redis storage (RAM and disk)

These are gathered automatically, and can be displayed for the time periods:
   - 1 month (default)
   - 6 months
   - 1 year
   - All


### Configuration

Enable setting

    INSTANCE_STATS_ENABLED=true

If using [Guest Users](Extended-CE%3A-Guest-Users), you can divide the user
statistics by "Standard" and "Guest Users" with

    INSTANCE_STATS_USER_SEGMENTATION_ENABLED=true