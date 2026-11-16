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

This module has the following default environment variables for its configuration:

    INSTANCE_STATS_ENABLED=true                    # Enable gathering and showing the statistics
    INSTANCE_STATS_USER_SEGMENTATION_ENABLED=false # Split the statistics based in Guest/Standard users, see PR#176
    INSTANCE_STATS_RETENTION_DAYS=365              # limit the maximum amount of days to show in the "All" tab to have a bounded query
