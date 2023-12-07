![CrowdStrike Falcon](https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/cs-logo.png)
<img width="1200" alt="image" src="https://github.com/CrowdStrike/Cribl-Stream-JSON-Configurations/assets/25459335/b5c917dd-010c-4cf0-97eb-2edf9640cfe4">

[![CrowdStrike Subreddit](https://img.shields.io/badge/-r%2Fcrowdstrike-white?logo=reddit&labelColor=gray&link=https%3A%2F%2Freddit.com%2Fr%2Fcrowdstrike)](https://reddit.com/r/crowdstrike)

# Using Pagination and Filters with CrowdStrike Sources 
----------------
## Pagination
>
> Pagination is currently only supported in Stream's Collection phase of data collection. Typically CrowdStrike combined API endpoint can be supported by this since it's a since API call and the pagination data will be done in the next API call. However there are a large number of CrowdStrike APIs where the pagination takes place in Stream's Discover phase of data collection, for those APIs pagination is not currently possible and the best way to overcome this is to leverage filtering and scheduling together so that the available data can be collected in a single call.
>
>The following is an example of a configuration to CrowdStrike's combined Exposure Management Vulnerabilities API endpoint. 
>*   The Collect URL is at combined endpoint and does not use a Discover process
>*   The Collect parameters includes that 'after' field name and a reference to the value
>*   The Pagination configuration shows that the pagination information is a Response Body Attribute
>*   The Response attribute indicates the specific field that contains the pagination information
>*   The Max Pages attribute is set to 500 (this can be configured as desired)
>*   The Last page expression is a javascript expression that is used to determine the last page and when pagination is complete
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Pagination_Filtering/Pagination%20Configuration%202.png" width=50%, height=50%>
>
> The source configuration that leverages this example can be found [here](Sources/Vulnerability_Management_REST/CrowdStrike_Vulnerability_Management_Combined.json)
----------------

## Limits
> The limits filter when collecting data from CrowdStrike APIs is especially important when the pagination is not possible.  

----------------