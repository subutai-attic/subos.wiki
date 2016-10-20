#### Metrics
` metrics -s <start date> -e <end date> <instance>` - get instance metrics

Examples:

    subutai metrics localhost -s "2016-10-18 09:00:00" -e "2016-10-18 10:30:00"
    subutai metrics container1 -s "2016-10-12 04:30:00" -e "2016-10-18 22:40:00" 

Description:

Metrics command retrieves monitoring data from time-series database deployed in SS Management container. Statistics is being collected by Subutai daemon and includes such common information as CPU utilization, network load, RAM and disk usage for both containers and hosts. Since database is located on SS Management, hosts which are not a part of Subutai peer has no this information.  
Data aggregation in time-series database has following configuration:
- last hour statistic is stored "as is"
- last day data aggregates to 1 minute interval
- last week is in 5 minute intervals
  
After 7 days all statistics is being overwritten by new incoming data.