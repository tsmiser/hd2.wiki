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

### Xero

### Intuit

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
    "inviteCode": "String, not required",
    "lastName": "String, required",
    "firstName": "String, required",
    "address": {
        "lineOne": "String, required",
        "lineTwo": "String, not required",
        "city": "String, required",
        "state": "String, not required",
        "postalCode": "String, not required",
        "country": "String, not required"
    },
    "email": "String, required",
    "phone": "String, not required",
    "ssn": "String, not required",
    "dob": "String, not required",
    "citizenship": "String, not required",
    "permanent_resident": "boolean, not required",
    "terms_accepted": "String, not required",
    "retirement_age": "String, not required",
    "retirement_accounts": [
        {
            "apex_id": "String, not required",
            "type": "String, not required",
            "value": "String, not required",
            "status": "String, not required",
            "funding_source": "boolean, not required",
            "deposit_eligible": "boolean, not required",
            "positions": {
                "key": "value"
            },
            "balancing_needed": "boolean, not required",
            "pending_trading": "boolean, not required"
        }
    ],
    "account_status": "String, not required",
    "contribution": {
        "day": "String, not required",
        "amount": "String, not required"
    },
    "auto_escalation": "boolean, not required",
    "company": "String, not required",
    "companyid": "String, required",
    "married": "boolean, not required",
    "married_joint_filing": "boolean, not required",
    "max_income": "String, not required",
    "min_income": "String, not required",
    "bank_id": "String, not required",
    "displayed_bank_id": "String, not required",
    "risk_model": "String, not required",
    "calculated_risk_model": "String, not required"
}
```

# UI Mockups

## Namely Integration

![](http://i59.tinypic.com/2uxv4wi.png)


# Future Considerations

* Bidirectional Integrations

* Published Integration API/Dev site

 




