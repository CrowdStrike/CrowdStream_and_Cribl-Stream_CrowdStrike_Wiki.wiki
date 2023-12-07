<img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/cs-logo.png" width=70% height=70%> <br>
# How to Deploy and Configure Example REST API Sources

-----------
### Table of Contents
* [Uploading the Sample Configuration](https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/tree/main/Sources/README.md#Uploading-the-Configuration)
* [General Modifications to the Configuration](https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/wiki/How-to-Deploy-and-Configure-Example-REST-API-Sources/_edit#general-modifications-to-the-configuration)


-----------

## Uploading the Sample Configuration 


### Step 1: Navigate to the REST Source:
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Navigate%20to%20Collectors.png" width=50% height=50%>


### Step 2: Add a new REST Collector:
> Locate the REST Collector source icon and click 'Add Collector' in the top right corner.
> 
><img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Add%20Collector.png" width=50% height=50%>

### Step 3: Upload the JSON Configuration:
> In the New Collector configuration, at the bottom of the window select 'Manage as JSON'. In the pop-up window that appears, select the 'import' selection and import the JSON configuration or cut and past the JSON configuration information into the window. 
> 
><img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Import%20JSON.png" width=70% height=70%>
>
> Once this is completed, select 'OK' to save the configuration.
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Complete%20JSON%20Upload.png" width=50% height=50%>

-----------

## General Modifications to the Configuration

-----------

### Authentication Section 
> [!NOTE] 
> The 'Login (credentials secret)' authentication format is recommended and what is described in this section for the Authentication configuration of the collector but it is not required for this example to function.

-----------
#### Step 1: Locate and Expand the Authentication Section
> Locate and expand the 'Authentication' section of the uploaded configuration.
> 
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Select%20Auth%20Section.png" width=50% height=50%>

#### Step 2: Set the Authentication Type and Create the Credentials Secret
> Under the 'Authentication' section, ensure that the 'Login (credentials secret)' selection has been selected. Then located the 'Credentials secret' setting. If there are credentials that are available to use with the API then select them from the dropdown list. 
> If an API credential is not available, one will need to be created. To create a new credential click 'create'. 
> 
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Configure%20Auth%20Section.png" width=50% height=50%>
> 

#### Step 3: Create a Credential
> Populate the required fields, it is highly recommended to also give the new secret a description and leverage the Tags field if possible/appropriate. Once this is completed select 'Save' to save the credentials.
> 
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Configuring%20the%20Authentication%202.png" width=50% height=50%>
-----------


### REST Endpoint Configuration Section 

-----------
> There are multiple vendors that may have different API endpoint addresses or different base URLs for different geographic regions (such as CrowdStrike does). It's important to ensure that URLs used in the data collection process are properly configured to try an minimize any potential impact. Therefore the Discover URL and Collect URL should be validated prior to testing or implementing a REST collector.

#### Validating the Discover URL
> If there is a Discover phase in the data collection process then it should be a URL configured under the 'Discover' section of the Collector Setting. Expand this section to determine if a Discover URL has been configured. In the provided example there is a Discover URL that has been configured and it's for CrowdStrike's US1 cloud.
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Discover%20URL%20Validation.png" width=50% height=50%>

> In the event that the CrowdStrike instance was located in another CrowdStrike Cloud, the base URL for the Discover URL should be changed. The base URL for a CrowdStrike instance can be located in the Falcon UI under Support and resources -> API clients and Keys:
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Falcon%20Base%20URL%20UI.png" width=30% height=30%>

#### Validating the Collect URL
> In the Collect phase of the data collection process there is a URL configured under the 'Collect' section of the Collector Setting. Expand this section to determine if a Collect URL has been configured. In the provided example there is a Collect URL that has been configured and it's for CrowdStrike's US1 cloud. 

> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Collect%20URL%20validation.png" width=50% height=50%>
>
> In the event that the CrowdStrike instance was located in another CrowdStrike Cloud, the base URL for the Collect URL should be changed. The base URL for a CrowdStrike instance can be located in the Falcon UI under Support and resources -> API clients and Keys:
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Falcon%20Base%20URL%20UI.png" width=30% height=30%>

#### Event Breakers
> In some instances the API data may require a configuration to break the response into the correctionsections, this is called an 'Event Breaker'. Configuring an Event Breaker is done within the 'Result Settings' -> 'Event Breaker' section of the REST Collector configuration. 
>
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Event%20Breaker%20Setting.png" width=50% height=50%>
>
> In this example a default Cribl Event Breaker is being used. In the event that a configuration needs a customer Event Breaker, it will most likely be located is this folder: [Custom Event Breakers](https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/tree/main/Event_Breakers#:~:text=t-,Event_Breakers,-CrowdStrike_Vulnerability_Manager_Event_Breaker)
