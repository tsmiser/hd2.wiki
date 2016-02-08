# Intro

Honest Dollar has an opportunity to increase it's market visibility through API integrations with well known app vendors that provide related services. As a piece of a larger ecosystem sold to businesses, HD increases it's marketability.
Business Development will be the driving force behind which apps are chosen to integrate with. At present the integrations targeted are listed below in order of priority:

* Namely
* Xero
* Intuit

# Requirements/Use Cases

The purpose of this section will be to enumerate the data (and which direction said data flows) that HD will be interested in consuming from 3rd party applications and producing for the consumption of third party applications.

* HD pulls employee data from a 3rd party system
* 3rd party system pushes (or HD polls for) employee change data to  HD
* HD pushes employee data to a 3rd party system
* HD pushes IRA contribution info to 3rd party system
* HD pulls compensation information 3rd party system

# High-Level Design

![](http://i62.tinypic.com/zirbbk.png)

Phase one of this integration will just be a unidirectional, pull relationship with data moving from the 3rd party systems to HD. For this we will need to define an expected 3rd party contract that fulfills exactly the needs that HD has around payroll integration. The adapters will then transform the data from the different 3rd party systems to conform to this contract. The HD internal system will invoke the endpoint provided by the adapter to pull the relevant data. 

Subsequent phases will potentially require data to be pushed to or pulled from HD, either through direct contact from the 3rd party system or via a polling mechanism on the adapter. For this we will need to define a public integration API in HD. Future discussions around this should also include API doc, developer site, etc. 

## Security

On the HD side we will continue to rely on the JWT based security system that is in place for the UI API. We will adapt it to also support App to App security as it is currently only servicing user level security. More details on this to come.

Each of the integrating systems will have their own form of security. Listed below are how we will implement each, specifically. 

### Namely

Offers a few different types of security, in our case the HTTP session based model they offer should suffice. If the end user is already logged in to namely it should just work seemlessly (end user may have to authorize HD the first time). If they are not logged in a login url will be provided and can be displayed to the end user as a simple popup which closes upon successful authentication. This is represented in the mockups in the UI section below.

####Authorization Flow

**Client Steps:**

* Login to namely. 
* Go to Admin->API. 
* Under API Clients, click new API Client.
* Fill out the fields as follows: Name - HonestDollar, Website - http://www.honestdollar.com, Redirect Uri - http://www.honestdollar.com . Submit.
* Click on your newly created client under API Clients. 
* Copy the Client Identifier into your clipboard.

**UI Steps:**

* Guide user to select from import source.

* Once Namely is selected the user is presented with two input fields. One is the organization name in namely (this is whatever the subdomain is: \<org-name\>.namely.com . The other is the client Id.

* Direct the user to https://\<org-name\>.namely.com/api/v1/oauth2/authorize?response_type=token&client_id=4905c59a0c6698731601660dabcb29ee&redirect_uri=http://www.honestdollar.com/close. An old school popup might work well here as we will probably want to redirect and close on redirect.

* The redirect_uri is where the user will be redirected to after they authorize HD to access their account. The end of the url will have something like this appended on to it: #access_token=dcc313fe0d9241268a122416f8151942&expires_in=899&token_type=bearer . Store the access_token value;

* Sign all subsequent requests with the headers:
 - Authorization: Bearer \<access_token\>
 - Client: \<Organization-name (same as above)\>

### Xero

Will use a similar front end integration like the Namely integration. The main difference is Xero uses Oauth1.0 for authentication. Xero uses a strict Oauth1.0 flow so a javascript lib for Oauth 1.0 is recommended. Below is one example: 

https://github.com/ddo/oauth-1.0a


#### Authorization Flow

**Xero Demo Account**

username: tim@honestdollar.com
password: Password123 

**Client Steps:**

* Sign up for a Xero account and log in.

**UI Steps:**

HD's Xero App Consumer Key: OFSJRCQREICBLBWLLYED3ASTW4XIPV
HD's Xero App Consumer Secret: R4F9LZV3DRG9SO4WUJVDLTN5ODSCPR



1. Retrieve the initial Oauth token: https://api.xero.com/oauth/RequestToken?oauth_callback=callback_url_under_honest_dollar_domain&oauth_consumer_key=OFSJRCQREICBLBWLLYED3ASTW4XIPV&oauth_signature_method=HMAC-SHA1&oauth_timestamp=current-epoch-timestamp&oauth_nonce=unique_key_oauth_lib_will_handle&oauth_version=1.0&oauth_signature=see_below

2. The oauth_signature is a hash of the whole rest of the url. Manual instructions are here: https://dev.twitter.com/oauth/overview/creating-signatures . An Oauth 1.0 lib will handle this (recommended). 

3. Returned from the initial call will be a token and a token_secret. Cache both. 

4. Redirect the HD User to: https://api.xero.com/oauth/Authorize?scope=payroll.employees&oauth_consumer_key=OFSJRCQREICBLBWLLYED3ASTW4XIPV&oauth_token=token_retrieved_from_step_1&oauth_signature_method=HMAC-SHA1&oauth_timestamp=current-epoch-timestamp&oauth_nonce=unique_key_oauth_lib_will_handle&oauth_version=1.0&oauth_signature=generated_signature . Both the consumer_secret and token_secret should be involved in signing this request.

5. User will be redirected to the callback url provided in step 1 and a new token and token_verifier number will be returned as url params on the callback.

6. Next call: https://integration.ap2cloud.com/hd2xero/employees with the following http headers:

* Authorization - The token received from the callback
* Token-Secret - The secret received in step 3
* Token-Verifier - The token_verifier number retrieved in Step 5

7. Normalized employee data should then be returned. Same format as Namely integration. 



### Zen/Gusto

###

# REST Contract

## Expected 3rd Party Contract

a. 3rd party contract

In the urls below "--3rdPartySystemName--" is a variable that corresponds to the system HD is integrating with. The contract will always be the same only the name of the system will change. The potential values for this as it pertains to the integration list above are: namely, xero and intuit.


**http://integration.ap2cloud.com/hd2--3rdPartySystemName--/employee**

**GET**

Returns a list of all employees for the organization.

Response: JSON List - Employee Model



**http://integration.ap2cloud.com/hd2--3rdPartySystemName--/employee/{id}**

**GET**

Returns a single employee record.

Response: JSON - See Employee Model

## Data Model

### Employee

```json
{
    "payrollId": "String, required",
    "lastName": "String, required",
    "firstName": "String, required",
    "email": "String, required"
}
```

# UI Mockups

## Namely Integration

![](http://i59.tinypic.com/2uxv4wi.png)

## Xero Integration

![](http://i65.tinypic.com/2uxwit5.jpg)
## Zen/Gusto Integration


# Future Considerations

* Bidirectional Integrations

* Published Integration API/Dev site

 


