![CrowdStrike Falcon](https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/cs-logo.png)
<img width="1200" alt="image" src="https://github.com/CrowdStrike/Cribl-Stream-JSON-Configurations/assets/25459335/b5c917dd-010c-4cf0-97eb-2edf9640cfe4">

[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using Pagination and Filters with CrowdStrike Sources 
----------------
## Using Pagination with CrowdStrike Sources
>
> Pagination is currently only supported in Stream's Collection phase of data collection. Typically CrowdStrike combined API endpoint can be supported by this since it's a since API call and the pagination data will be done in the next API call. However there are a large number of CrowdStrike APIs where the pagination takes place in Stream's Discover phase of data collection, for those APIs pagination is not currently possible and the best way to overcome this is to leverage filtering and scheduling together so that the available data can be collected in a single call.
>
>The following is an example of a configuration to CrowdStrike's combined Exposure Management Vulnerabilities API endpoint. 
>*   The Collect URL is a combined endpoint and does not use a Discover configuration in its collection process
>*   The Collect parameters include an 'after' field name and a reference to the value
>*   The Pagination configuration shows that the pagination information will be a Response Body Attribute
>*   The Response attribute indicates the specific field that contains the pagination information
>*   The Max Pages attribute is set to 500 (this can be configured as desired)
>*   The Last page expression is a javascript expression that is used to determine the last page and when pagination is complete
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/Pagination%20Configuration%20p2.png" width=50%, height=50%> 
>
> The source configuration that leverages this example can be found [here](Sources/Vulnerability_Management_REST/CrowdStrike_Vulnerability_Management_Combined.json)
----------------

## Using Filters with CrowdStrike Sources
----------------
> The use of filters is a key configuration when working with CrowdStrike APIs. Leveraging refied filters in a Discover configuration can help compensate for the lack of pagination support, specifically when using time and limit filtering. Setting the limit filter to the highest number allowed and using filtering to target a time window that (most likely) won't exceed that limit prevents the need for paginating. In addition, coupling it with scheduling means that all the available data should be collected efficiently and consistently.
### Time Filtering
> The first step in creating a time filter is to identify the timestamp field in the data that will be used. In multiple CrowdStrike APIs there's a timestamp field that reflects when the last time the data was updated. Often this updated timestamp field value is initially set to the same timestamp value as a created timestamp field and changed when certain action(s) are taken against the data. These updated timestamp fields are the recommended/preferred fields types to leverage when creating time filters.
> One of the most effective and efficient ways to create the field value for a time filter is to leverage JavaScript expressions to craft the value instead of putting in a 'hard coded' value. These JavaScript expressions can be used to create timestamp values in epoch time or convert the timestamp to an ISO format. CrowdStrike APIs often have updated timestamp values in ISO format and that will be what is shown here, though these examples could easily be modified to produce an epoch timestamp if needed. While developing the sample REST Collector Source configuration there were 2 expressions that were typically used. <br>

#### Time Filtering: Earliest Value Conversion
> The first expression leverages the 'earliest' value configured in either a manual search or a scheduled search and converts it to an ISO formatted string.
> ```js
> ${(new Date(`${earliest}`*1000).toISOString())}
> ```
> The 'earliest' field value should be configured the relative syntax (ie -1h, -15m) in the following locations: <br>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/earliest_locations.png" height=70%, width=70%>

> [!TIP]
> For more information about the relative time syntax please refer to the Cribl Stream documentation: [Relative Time Syntax](https://docs.cribl.io/stream/collectors-schedule-run/#time-range)

> Here is an example of the earliest value conversion being used as a filter in a Discover configuration for a CrowdStrike Falcon Incident event REST Collector: <br>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/earliest_ui_example.png" height=50%, width=50%> <br>
> In this example the filter is being used to collected incidents who's 'end' filed value is greater than the converted 'earliest' value. If this REST collector is configured with a schedule and the 'earliest' value is -1h (1 hour) and the schedule runs the query every hour, as long as the return does not exceed the 499 limit and there's not API throttling issues, all the incident data should be retrieved. 

#### Time Filtering: Date.now() JavaScript Function
> The second expression leverages the 'Date.now()' JavaScript function and can easily be configured to reduce the time by a matter of hours, minutes or seconds. 
> ```js
> ${new Date((Date.now() - 3 * 60 * 60 *1000)).toISOString()}
> ```
> In this example the time is being reduced by 3 hours. 
> The following are additional example of this syntax that reduce the time for 23 hours, minutes and seconds: <br>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/date_now_func.png" height=50%, width=50%>
> <br>

> [!TIP]
> Ensure to properly close the functions in back ticks when necessary.


### Limit Parameter Configurations
> Limit parameter configurations, when collecting data from CrowdStrike APIs, are especially important when the pagination is not possible. In order to get the most value from the API call, it's critical to ensure that the limit parameter is set to greatest value it can be. CrowdStrike API maximum limits vary depending on the API collection being queries, so it's important to consult the published documentation in the Falcon UI. In most cases, if a limit configuration is not included, the default tends to be 100.    <br>
>
> In the example above there was a 'limit' parameter listed in the 'Discover parameters' configuration and it was set to 10000. <br>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/Limit_filter_discover.png" height=70%, width=70%> <br>
> 
> 

## Combining Time Filtering and the Limit Parameter 
> The time filtering and limit parameter configuration can be combined to collect data sets that don't require pagination support. The way this is accomplished is by maximizing the limit parameter to provide the largest number of responses while at the same time using time filtering to target a time window that will return a number of events that does not exceed that maximum limit. 

----------------