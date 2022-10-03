
<!-- TOC -->

- [Introduction](#introduction)
- [HTTP Only](#http-only)
- [HTTP Only with App Service IP Rule Added](#http-only-with-app-service-ip-rule-added)
- [Front End SSL](#front-end-ssl)
- [End-to-End SSL](#end-to-end-ssl)
- [End-to-End SSL with Custom Domain on Front End](#end-to-end-ssl-with-custom-domain-on-front-end)
- [End-to-End SSL with Custom Domain](#end-to-end-ssl-with-custom-domain)
- [Appendix](#appendix)
  - [Application Gateway Detailed Diagram](#application-gateway-detailed-diagram)
  - [Requirements Summaries](#requirements-summaries)
  - [Q & A](#q--a)

<!-- /TOC -->

# Introduction

This wiki is meant to present potential deployment patterns for an App Service that's protected by an Application Gateway.

The example endpoints provided below are associated with the Azure U.S. Government sovereign cloud.  Azure Commercial cloud and other sovereign clouds will have different endpoint URIs.  They are provided only to illustrate what type of service or URI is used at any given point in each pattern.

Summary

| Pattern                                         | Configuration | Security          | App Service<br>AAD Auth? | Recommended? |
|-------------------------------------------------|:-------------:|:-----------------:|:------------------------:|:--------------:|
| HTTP Only                                       | Easy          | Very Insecure     | No                       | No             |
| HTTP w/ IP Rule                                 | Easy          | Insecure          | No                       | No             |
| Front End SSL                                   | Medium        | Moderately Secure | No                       | No             |
| End-to-End SSL                                  | Medium        | Secure            | No                       | No             |
| End-to-End SSL<br>w/ Custom Domain on Front End | Medium-Hard   | Secure            | No                       | No             |
| End-to-End SSL<br>w/ Custom Domain at Both Ends | Medium        | Very Secure       | Yes                      | Yes            |

Note:  The solution marked "recommended" is preferred for production workloads because having a different host name at the app gateway than the one that's provided to the back-end website can lead to cookies or redirect URLs that don't work properly. For example, session state can get lost, authentication can fail, or back-end URLs can inadvertently be exposed to end users. You can avoid these problems by preserving the host name of the initial request so that the website sees the same domain as the web browser.  See:  https://docs.microsoft.com/en-us/azure/application-gateway/configure-web-app

See best practices relating to host name preservation:  https://docs.microsoft.com/en-us/azure/architecture/best-practices/host-name-preservation

&nbsp;  

# HTTP Only

![Application Gateway Only](images/appgatewaypattern01.png "Application Gateway Only")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Easy**            |
| Security             | **Insecure**             |
| App Service AAD Auth | **No**                   |
| Can be used for      | Initial testing and integration of Application Gateway with an App Service. |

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
- Mismatch between hostnames can cause issues or require rewrite rules.
- Session state should be maintained outside of memory and in a central repository such as cache or Azure SQL DB.
- applicationHost.xdt and web.config should be used to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST, because the Host field that the website sees isn't the same as what the client sees.

The simplest implementation is to simply stand up an Application Gateway, add your App Service as a back end pool, and browse to the URI for the Application Gateway's front end IP address.  However, traffic can circumvent the Application Gateway by simply browsing to the App Service's URI, and traffic is both subject to man-in-the-middle attacks and is unencrypted by default.

The main purpose for this configuration is when you are initially developing the integration of an Application Gateway with your App Service, as this allows you to confirm that your App Service is functioning correctly by browsing directly to it.  Once you have this configuration working you can then add an IP rule to your App Service restricting inbound traffic to only that which is seen as coming from the Application Gateway, as is seen in the next pattern...

&nbsp;  

# HTTP Only with App Service IP Rule Added

![Application Gateway with App Service IP rule](images/appgatewaypattern02.png "Application Gateway with App Service IP rule")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Easy**            |
| Security             | **Insecure**             |
| App Service AAD Auth | **No**                   |
| Can be used for      | A starting point when you're ready to begin integrating HTTPS capabilities into your Application Gateway and App Service architecture. |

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
- Mismatch between hostnames can cause issues or require rewrite rules.
- Session state should be maintained outside of memory and in a central repository such as cache or Azure SQL DB.
- applicationHost.xdt and web.config should be used to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST, because the Host field that the website sees isn't the same as what the client sees.

This implementation is as simple as the last, but inbound traffic to the App Service is restricted to that which comes through the Application Gateway first.  The HTTP listener and HTTP back end can be used to test that both the Application Gateway and the App Service are still functional while you develop and add your HTTPS configurations to the solution.  This implementation is not recommended for production use.

&nbsp;  

# Front End SSL

![Application Gateway with HTTPS front end](images/appgatewaypattern03.png "Application Gateway with HTTPS front end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Medium**               |
| Security             | **Moderately Secure**    |
| App Service AAD Auth | **No**                   |
| Can be used for      | Workloads that do not handle any sensitive data. |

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
- Mismatch between hostnames can cause issues or require rewrite rules.
- Session state should be maintained outside of memory and in a central repository such as cache or Azure SQL DB.
- applicationHost.xdt and web.config should be used to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST, because the Host field that the website sees isn't the same as what the client sees.

In this configuration you have added an HTTPS listener to the Application Gateway, so traffic traversing the internet is encrypted/secured using TLS.  Traffic to the App Service from the Application Gateway is still using HTTP, but traverses the Azure Backbone network and not the public internet.

If you are developing your solution and you can access your App Service using the Application Gateway's HTTPS listener, then you should then do one of the following to further secure it:
- (Preferred) Change the HTTP settings to redirect sessions to the HTTPS listener, or...
- Remove the HTTP listener and associated configurations.

This configuration is the minimum recommendation for a production workload.

&nbsp;  

# End-to-End SSL

![Application Gateway with end to end HTTPS/TLS](images/appgatewaypattern04.png "Application Gateway with end to end HTTPS/TLS")

|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Medium**               |
| Security             | **Secure**               |
| App Service AAD Auth | **No**                   |
| Can be used for      | Workloads that handle sensitive data where a custom domain is not desired and where authentication is application-based or will not be used. |

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTPS to front end using custom domain via:
  - A 'CNAME' record associated to Application Gateway's front end public IP's URI, or...
  - An 'A' record associated to Application Gateway's front end public IP address.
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
- Mismatch between hostnames can cause issues or require rewrite rules.
- Session state should be maintained outside of memory and in a central repository such as cache or Azure SQL DB.
- applicationHost.xdt and web.config should be used to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST, because the Host field that the website sees isn't the same as what the client sees.

&nbsp;  

# End-to-End SSL with Custom Domain on Front End

![Application Gateway with custom domain front end](images/appgatewaypattern05.png "Application Gateway with custom domain front end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Medium-Hard**          |
| Security             | **Secure**               |
| App Service AAD Auth | **No**                   |
| Can be used for      | Workloads that handle sensitive data with a custom domain name and where authentication is application-based or will not be used. |

- HTTPS to front end using custom domain via CNAME or A record.
- HTTPS to back end using well-known CA.
- More secure than having HTTP back end.
- Cannot use Azure AD authentication via the App Service.
- Mismatch between hostnames can cause issues or require rewrite rules.

As with the other patterns above, you won't be able to use App Service level AAD authentication, so if you want AAD authentication you'll need to use the built-in security features of the web framework you're using for your application.  Note that this has its own set of consequences:
- The Host field that the website sees isn't the same as what the client sees.  For that you could use applicationHost.xdt and web.config to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST.
- There would also be an issue with ARRAffinity cookie, with no resolution for that.  But it's cloud app best practice to maintain session state outside of memory and in a central repository such as cache or Azure SQL DB.

&nbsp;  

# End-to-End SSL with Custom Domain

**This pattern is recommended for production workloads.**

![Application Gateway with custom domain front and back end](images/appgatewaypattern06.png "Application Gateway with custom domain front and back end")


|                      |                          |
|----------------------|--------------------------|
| Configuration        | **Medium**               |
| Security             | **Most Secure**          |
| App Service AAD Auth | **Yes**                  |
| Can be used for      | Any workload, but especially production workloads that handle sensitive data with a custom domain name and where authentication will be configured on the App Service using Azure AD. |

- HTTPS to front end using custom domain via:
  - (Preferred) A 'CNAME' record associated to Application Gateway's front end public IP's URI, or...
  - An 'A' record associated to Application Gateway's front end public IP address.
- HTTPS to back end using same custom domain.
- Most secure.
- Allows use of Azure AD authentication via the App Service.

App Service-level AAD authentication behind an Application Gateway requires the following:
- DNS for the clients updated with a CNAME (preferred) or A record pointing to the Application Gateway's URI or IP address respectively.
- **Custom domain** acquired and added to App Service.
- **Custom domain verified** with a TXT record.
- **HTTPS required** enabled on the App Service.
- **Custom backend health probe** configured in the Application Gateway to accept 401 responses.  e.g. `200-399,401`
- Backend pool configured in the Application Gateway with the Microsoft-provided URI of the App Service (e.g. myapp.azurewebsites.us)
- HTTPS Backend setting configured to:
   - Use a well-known CA.
   - Use the custom health probe.
   - Set "override with new host name" to "no"
- Create a password-protected **PFX**:
   - Issued by a well-known public CA (e.g. DigiCert).  This is true regardless of whether you're using a multi-tenant app service or an isolated app service environment (ASE).
   - CN set to the custom domain for the web site.
   - Password protected.
   - Includes the private key.
   - Includes all certificates in the certification path to the root CA
- Create a **CER** public key file generated from the PFX.
- The PFX uploaded to Key Vault, and:
   - Referenced by the App Gateway's listener via User-Assigned Managed Identity.
   - Referenced by the App Service via System-Assigned Managed Identity.
- SNI-based SSL binding configured on the App Service for the custom domain.  (Note:  The binding is what requires the use of a certificate issued by a well-known CA in this scenario).
- AAD authentication enabled on the App Service.
- AAD app registration configured to have the proper reply URLs.  e.g. https://myapp.organization.gov/.auth/login/aad/callback

Example reply URLs:
![Reply URL screenshot](/images/RedirectExamples.png 'Reply URL redirect example')

&nbsp;  

# Appendix

&nbsp;  

## Application Gateway Detailed Diagram

![Detailed diagram of an application gateway for a multi-tenant app service](/images/AppGatewayDetails.png 'Detailed diagram of an application gateway for a multi-tenant app service')

&nbsp;  

## Requirements Summaries

To use App Service-level integrated AAD authentication with your Web App, you must use:
- A custom domain name.
- A certificate issued by a trusted CA.
- An SNI-based SSL binding.
- HTTPS only.
The above are true for both multi-tenant app services and Isolated (ASE) app services.

To use an App Gateway when the front end and back end URLs do not match, you must:
- Ensure your application in written in such a way that session state is maintained outside of memory and in a central repository such as cache or Azure SQL DB, as you cannot use an ARRAffinity cookie.
- Leverage applicationHost.xdt and web.config to override the Host header, injecting X-ORIGINAL-HOST in the place of HOST, because the Host field that the website sees isn't the same as what the client sees.

If you cannot or are not allowed to use a well-known public CA to sign the certificate of your App Service with custom domain, you can do one of the following instead:
- Skip authentication.
- Code AAD authentication into your application.
- Deploy an IaaS-based website solution instead of using an App Service.

&nbsp;  

## Q & A

- Q: Why must I use a well-known public CA to sign the certificate for my App Service with custom domain name?
- A:  The App Service's front end performs SSL offloading before forwarding the traffic to the appropriate back end, and it can only check certificate validity based on its list of well known authorized CAs.  This is true of both multi-tenant and isolated SKUs.

- Q:  How does the end-to-end SSL work?
- A:  Traffic from the client browser is sent to the front end (public or private) of the App Gateway, so its HOST header will contain the URI used by the App Gateway front end (or the custom domain associated to it in DNS via "A" or "CNAME" record).  The App Gateway decrypts the traffic, inspects it, and then separately encrypts and forwards the traffic to the App Service back end.  You can think about it as you (the user) are communicating with the App Gateway, and the App Gateway is in a separate SSL session communicating with the App Service.
