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
> **NOTE:** The 'Login (credentials secret)' authentication format is recommended for the Authentication configuration but it is not required for this example to function.

#### Step 3: Create a Credential
> Populate the required fields, it is highly recommended to also give the new secret a description and leverage the Tags field if possible/appropriate. Once this is completed select 'Save' to save the credentials.
> 
> <img src="https://github.com/CrowdStrike/CrowdStream_and_Cribl-Stream_CrowdStrike_Wiki/blob/main/Visuals/Configuring%20the%20Authentication%202.png" width=50% height=50%>




