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
> The first step in creating a time filter is to identify the timestamp field in the data that will be used. In multiple CrowdStrike APIs there's a timestamp that reflects when the last time the data was updated. Often this field value is initially set to the creation timestamp and changed when certain action(s) are taken against the data. These types of fields are the recommended fields types to leverage when creating time filters.
> One of the most effective and efficient ways to create the field value for a time filter is to leverage JavaScript expressions to craft the value instead of putting in a 'hard coded' value. While developing the sample REST Collector Source configuration there were 2 expressions that were typically used. <br>

#### Earliest Value
> The first expression leverages the 'earliest' value configured in either a manual search or a scheduled search and converts it to an ISO formatted string.
> ```js
> ${(new Date(`${earliest}`*1000).toISOString())}
> ```
> This field is present in the following locations: <br>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/earliest_locations.png" height=70%, width=70%>

#### Date.now() JavaScript Function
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


### Limit Filtering
> Limit filters, when collecting data from CrowdStrike APIs, is especially important when the pagination is not possible.  

----------------