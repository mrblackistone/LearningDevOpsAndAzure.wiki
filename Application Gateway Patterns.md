
<!-- TOC -->

- [Introduction](#introduction)
- [HTTP Only](#http-only)
- [HTTP Only with App Service IP Rule Added](#http-only-with-app-service-ip-rule-added)
- [HTTPS Front End Only](#https-front-end-only)
- [HTTPS Front End and Back End](#https-front-end-and-back-end)
- [Custom Domain on Front End](#custom-domain-on-front-end)
- [Custom Domain on Front End and Back End](#custom-domain-on-front-end-and-back-end)

<!-- /TOC -->

# Introduction

This wiki is meant to present deployment patters for an App Service that's protected by an Application Gateway.

The example endpoints provided below are associated with the Azure U.S. Government Sovereign Cloud.  Azure Commercial Cloud and other sovereign clouds will have different endpoint URIs.  They are provided only to illustrate what type of service or URI is used at any given point in each pattern.

# HTTP Only

![Application Gateway Only](images/appgatewaypattern01.png "Application Gateway Only")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Very Easy** |
| Security             | **Insecure** |
| App Service AAD Auth | **No** |
| Recommended for      | Initially testing integration of Application Gateway with an App Service. |

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTP all of the way through.
- Insecure without app-level encryption of traffic.
- Application Gateway can be circumvented!
- Can access your website using:
   - Front end IP address of Application Gateway
   - URI of Application Gateway front end IP (if configured)
   - App Service Microsoft-managed domain name
- Cannot access your website using:
   - A custom domain name
- Cannot use Azure AD authentication via the App Service.

The simplest implementation is to simply stand up an Application Gateway, add your App Service as a back end pool, and browse to the URI for the Application Gateway's front end IP address.  However, traffic can circumvent the Application Gateway by simply browsing to the App Service's URI, and traffic is both subject to man-in-the-middle attacks and is unencrypted by default.

The main purpose for this configuration is when you are initially developing the integration of an Application Gateway with your App Service, as this allows you to confirm that your App Service is functioning correctly by browsing directly to it.  Once you have this configuration working you can then add an IP rule to your App Service restricting inbound traffic to only that which is seen as coming from the Application Gateway, as is seen in the next pattern...

&nbsp;  

# HTTP Only with App Service IP Rule Added

![Application Gateway with App Service IP rule](images/appgatewaypattern02.png "Application Gateway with App Service IP rule")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Very Easy** |
| Security             | **Insecure** |
| App Service AAD Auth | **No** |
| Recommended for      | Use as a starting point when you're ready to begin integrating HTTPS capabilities into your Application Gateway and App Service architecture. |

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTP all of the way through.
- Insecure without app-level encryption of traffic.
- IP firewall rule on App Service forces traffic to come through the Application Gateway.
- Can access your website using:
   - Front end IP address of Application Gateway
   - URI of Application Gateway front end IP (if configured)
- Cannot access your website using:
   - App Service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the App Service.

This implementation is as simple as the last, but inbound traffic to the App Service is restricted to that which comes through the Application Gateway first.  The HTTP listener and HTTP back end can be used to test that both the Application Gateway and the App Service are still functional while you develop and add your HTTPS configurations to the solution.  This implementation is not recommended for production use.

&nbsp;  

# HTTPS Front End Only

![Application Gateway with HTTPS front end](images/appgatewaypattern03.png "Application Gateway with HTTPS front end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Easy** |
| Security             | **Moderately Secure** |
| App Service AAD Auth | **No** |
| Recommended for      | Production workloads that do not handle any sensitive data. |

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTPS to front end.  Public traffic is secured with TLS.
- HTTP from Application Gateway to App Service across Azure backbone.  Traffic between the Application Gateway and the App Service is not encrypted by default, but traverses the Azure backbone rather than the public internet.
- IP firewall rule on App Service forces traffic to come through the Application Gateway.
- Can access your website using:
   - URI of Application Gateway front end IP (if configured)
- Cannot access your website using:
   - Front end IP address of Application Gateway
   - App Service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the App Service.

In this configuration you have added an HTTPS listener to the Application Gateway, so traffic traversing the internet is encrypted/secured using TLS.  Traffic to the App Service from the Application Gateway is still using HTTP, but traverses the Azure Backbone network and not the public internet.

If you are developing your solution and you can access your App Service using the Application Gateway's HTTPS listener, then you should then do one of the following to further secure it:
- (Preferred) Change the HTTP settings to redirect sessions to the HTTPS listener, or...
- Remove the HTTP listener and associated configurations.

This configuration is the minimum recommendation for a production workload.

&nbsp;  

# HTTPS Front End and Back End

![Application Gateway with end to end HTTPS/TLS](images/appgatewaypattern04.png "Application Gateway with end to end HTTPS/TLS")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Easy** |
| Security             | **Secure** |
| App Service AAD Auth | **No** |
| Recommended for      | Production workloads that handle sensitive data where a custom domain is not desired and where authentication is application-based or non-existent. |

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTPS to front end.
- HTTPS to back end using well-known CA.
- Public traffic and back end traffic is secured with TLS.
- IP firewall rule on App Service forces traffic to come through the Application Gateway.
- Can access your website using:
   - URI of Application Gateway front end IP (if configured)
- Cannot access your website using:
   - Front end IP address of Application Gateway
   - App Service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the App Service.

&nbsp;  

# Custom Domain on Front End

![Application Gateway with custom domain front end](images/appgatewaypattern05.png "Application Gateway with custom domain front end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Easy** |
| Security             | **Secure** |
| App Service AAD Auth | **No** |
| Recommended for      |  |

- HTTPS to front end using custom domain via CNAME or A record.
- HTTPS to back end using well-known CA.
- More secure than having HTTP back end.
- Cannot use Azure AD authentication via the App Service.

&nbsp;  

# Custom Domain on Front End and Back End

![Application Gateway with custom domain front and back end](images/appgatewaypattern06.png "Application Gateway with custom domain front and back end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Hard** |
| Security             | **Most Secure** |
| App Service AAD Auth | **Yes** |
| Recommended for      |  |

- HTTPS to front end using custom domain via:
  - CNAME associated to Application Gateway's front end public IP URI, or...
  - A record associated to Application Gateway's front end public IP address.
- HTTPS to back end using same custom domain.
- Most secure.
- Allows use of Azure AD authentication via the App Service.

App Service-level AAD authentication behind an Application Gateway requires the following:
- Custom domain acquired and added to App Service.
- "HTTPS required" enabled on the App Service.
- A password-protected PFX with the private key for the custom domain, including all certificates in the certification path, and issued by a well-known public CA.
- A CER generated from the PFX.
- The PFX uploaded to the App Service.
- SNI-based SSL binding configured on the App Service for the custom domain.
- AAD authentication enabled on the App Service.
- AAD app registration configured to have the proper reply URLs.  e.g. https://myapp.contoso.com/.auth/login/aad/callback
- Backend health probe configured to accept 401 responses.
- CER loaded on backend HTTP settings in Application Gateway.
- PFX also loaded on HTTPS listener in Application Gateway.


