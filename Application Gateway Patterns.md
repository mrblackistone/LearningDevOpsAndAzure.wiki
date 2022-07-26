
<!-- TOC -->

- [Introduction](#introduction)
- [HTTP Only](#http-only)
- [HTTPS Front End Only](#https-front-end-only)
- [HTTPS Front End and Back End](#https-front-end-and-back-end)
- [Custom Domain on Front End](#custom-domain-on-front-end)
- [Custom Domain on Front End and Back End](#custom-domain-on-front-end-and-back-end)

<!-- /TOC -->

# Introduction

# HTTP Only

![Application Gateway Only](images/appgatewaypattern01.png "Application Gateway Only")

Configuration:  <span style="color:lightgreen">**Very Easy**</span><br>
Security:  <span style="color:pink">**Insecure**</span><br>
Recommended for:  Initially testing integration of application gateway app service

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTP all of the way through.
- Bad:  App gateway can be circumvented!
- Can browse to your website using:
   - Front end IP address of application gateway
   - URI of application gateway front end IP (if configured)
   - App service Microsoft-managed domain name
- Cannot browse to your website using:
   - A custom domain name
- Cannot use Azure AD authentication via the app service.

The simplest implementation is to simply stand up an Application Gateway, add your App Service as a back end pool, and browse to the URI for the application gateway's front end IP address.  However, traffic can circumvent the application gateway by simply browsing to the app service's URI, and traffic is subject to man-in-the-middle attacks and is unencrypted by default.

The main purpose for this configuration is when you are initially developing the integration of an application gateway with your app service, as this allows you to confirm that your app service is functioning correctly by browsing directly to it.  Once you have this configuration working you can then add an IP rule to your app service restricting inbound traffic to only that which is seen as coming from the application gateway, as is seen in the next pattern...

<hr>

![Application Gateway with IP rule](images/appgatewaypattern02.png "Application Gateway with IP rule")

Configuration:  **Very Easy**<br>
Security:  **Insecure**<br>
Recommended for:  Use as a starting point when you're ready to begin integrating HTTPS capabilities into your app gateway and app service architecture.

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTP all of the way through.
- Insecure without app-level encryption of traffic.
- IP firewall rule on App Service forces traffic to come through the application gateway.
- Can browse to your website using:
   - Front end IP address of application gateway
   - URI of application gateway front end IP (if configured)
- Cannot browse to your website using:
   - App service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the app service.

This implementation is as simple as the last, but inbound traffic to the app service is restricted to that which comes through the application gateway first.  The HTTP listener and HTTP back end can be used to test that both the application gateway and the app service are still functional while you develop and add your HTTPS configurations to the solution.  This implementation is not recommended for production use.

&nbsp;  

# HTTPS Front End Only

![Application Gateway with HTTPS front end](images/appgatewaypattern03.png "Application Gateway with HTTPS front end")


Configuration:  **Easy**<br>
Security:  **Mildly Secure**<br>
Recommended for:  Production workloads that do not handle any sensitive data.

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTPS to front end.
- HTTP privately to app across backbone.
- Public traffic is secured with TLS.
- Traffic between the application gateway and the app service is not encrypted, but traverses the Azure backbone rather than the public internet.
- IP firewall rule on app service forces traffic to come through the application gateway.
- Can browse to your website using:
   - URI of application gateway front end IP (if configured)
- Cannot browse to your website using:
   - Front end IP address of application gateway
   - App service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the app service.

In this configuration you have added an HTTPS listener to the application gateway, so traffic traversing the internet is encrypted/secured using TLS.  Traffic to the app service from the application gateway is still using HTTP, but traverses the Azure Backbone network and not the public internet.

If you are developing your solution and you can access your app service using the application gateway's HTTPS listener, then you should then do one of the following to further secure it:
- (Preferred) Change the HTTP settings to redirect sessions to the HTTPS listener, or
- Remove the HTTP listener and associated configurations.

This configuration is the minimum recommendation for a production workload.

&nbsp;  

# HTTPS Front End and Back End

![Application Gateway with end to end HTTPS/TLS](images/appgatewaypattern04.png "Application Gateway with end to end HTTPS/TLS")


Configuration:  **Easy**<br>
Security:  **Secure**<br>
Recommended for:  Production workloads that handle sensitive data where a custom domain is not desired and where authentication is application-based or non-existent.

- Incredibly easy to set up&mdash;no certificates need to be created.
- HTTPS to front end.
- HTTPS to back end using well-known CA.
- Public traffic and back end traffic is secured with TLS.
- IP firewall rule on app service forces traffic to come through the application gateway.
- Can browse to your website using:
   - URI of application gateway front end IP (if configured)
- Cannot browse to your website using:
   - Front end IP address of application gateway
   - App service Microsoft-managed domain name
   - A custom domain name
- Cannot use Azure AD authentication via the app service.

&nbsp;  

# Custom Domain on Front End

![Application Gateway with custom domain front end](images/appgatewaypattern05.png "Application Gateway with custom domain front end")


Configuration:  **Easy**<br>
Security:  **Secure**<br>
Recommended for:  

- HTTPS to front end using custom domain via CNAME or A record.
- HTTPS to back end using well-known CA.
- More secure than having HTTP back end.
- Cannot use Azure AD authentication via the app service.

&nbsp;  

# Custom Domain on Front End and Back End

![Application Gateway with custom domain front and back end](images/appgatewaypattern06.png "Application Gateway with custom domain front and back end")


Configuration:  **Hard**<br>
Security:  **Most Secure**<br>
Recommended for:  

- HTTPS to front end using custom domain via:
  - CNAME associated to App Gateway's front end public IP URI, or...
  - A record associated to App Gateway's front end public IP address.
- HTTPS to back end using same custom domain.
- Most secure.
- Allows use of Azure AD authentication via the app service.

App Service-level AAD authentication behind an App Gateway requires the following:
- Custom domain acquired and added to App Service.
- "HTTPS required" enabled on the App Service.
- A password-protected PFX with the private key for the custom domain, including all certificates in the certification path, and issued by a well-known public CA.
- A CER generated from the PFX.
- The PFX uploaded to the App Service.
- SNI-based SSL binding configured on the App Service for the custom domain.
- AAD authentication enabled on the App Service.
- AAD app registration configured to have the proper reply URLs.  e.g. https://myapp.contoso.com/.auth/login/aad/callback
- Backend health probe configured to accept 401 responses.
- CER loaded on backend HTTP settings in App Gateway.
- PFX also loaded on HTTPS listener in App Gateway.


