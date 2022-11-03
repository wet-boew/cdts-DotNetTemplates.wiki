# Template Configurations

The Web Template offers multiple ways to configure your site and its behavior to meet your needs. Below are the items that may be configured either statically via the configuration entries (**web.config**) or programmatically.

See [CDTS Web Template Configurations](http://www.gcpedia.gc.ca/wiki/CDTS_Web_Template_Configurations)

## Setting the Enviornment

`environment` is **required**, and sets the environment to be used on the application. See the available [Environments](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/wikis/Enviornments).

## Setting the Fallback files location

`staticFilesLocation` is **required**, and sets the location where the `StaticFallBackFiles` folder is located.   
Defaults for:
- **WebForms** is `~\GoC.WebTemplate\StaticFallBackFiles`
- **MVC** is `~\Views\GoC.WebTemplate\StaticFallBackFiles`
- **CoreMVC** is `~\Views\GoC.WebTemplate\StaticFallBackFiles`

### What they are

The Static Fallback Files are files that contain the html to render certain sections of the pages should JavaScript be disabled and the Google Closure Templates cannot be executed to render the content from the CDN for your theme and version. The Web Template includes a copy of these files for the supported themes and for its version. 

The Static Fallback Files:
- Are theme specific
- All files for each theme is included in the GoC Web Template
- Are used when JavaScript is disabled, to display the page in an acceptable format, with lack of some functionality

## Setting the version of CDTS

The `version` is **required**, and allows you to change the version of CDTS without changing the version of the Templates themselves. Note not all versions are backwards or forwards compatiable.

## Other Settings

- signOutLinkURL - string (url)
- signInLinkURL - string (url)
- customSiteMenuURL - string (url)
- useHTTPS - bool
- loadJQueryFromGoogle - bool
- showPreContent - bool
- showPostContent - bool
- showFeedbackLink - bool
- feedbackLinkUrl - string (url); assumes bilingual if feedbackLinkUrlFr is not provided
- feedbackLinkUrlFr - string (url)
- showSearch - bool
- showSharePageLink - bool
- showLanguageLink - bool
- gcToolsModal - bool (v2.1.0)

# Adding your own StyleSheets CSS
The Web Template provides a "string" collection to include HTML Elements, including Link Tags for stylesheets, to the head section of the page. This collection can be used by your application to include any Link Tag required by your site.

**Note: Before adding your own CSS, please make sure that the style doesn't already exist in the theme and/or will not interfere with the styles of the theme. We also recommend talking with the Portfolio Web or the Principal Publisher since they may consider adding your style to the theme for others to use.**

- Set programmatically by populating the "HTMLHeaderElements" collection of the Web Template.
- The collection is of type "String", and the complete html tag for your stylesheet to include should be supplied. ex: `<link rel='stylesheet' type='text/css' href='mystyle.css'>`
- In MVC you can add a partial section called `CustomStyles` to your views and add all the custom css to that file.

# Adding your own Javascripts
The Web Template provides a "string" collection to include HTML Elements, including Script Tags for JavaScript, to the head or body section of the page. This collection can be used by your application to include any JavaScript file required by your site.
- Set programmatically by populating the `HTMLHeaderElements` collection of the Web Template, to add the tag to the Header section of the page.
- Set programmatically by populating the `HTMLBodyElements` collection of the Web Template, to add the tag to the Body section of the page.
- The collection is of type `String`, and the complete html tag for your JavaScript to include should be supplied. ex: `<script src='myJS.js'></script>`

# Language and Language Toggling

The Web Template handles the culture and language toggling of the site for you via the language link at the top of the page. The template allows you to invoke your own logic should the default behaviour not meet your needs.

By default the language toggle link is displayed, but the Web Template allows you the flexibility of displaying it or not. To do so set the key `GoC.WebTemplate.ShowLanguageLink` in the web.config `(true = displayed, False = not displayed)`.

## Web Template Behaviour:

The language is managed by the Globalization features built into .Net framework. The url of the language link is set by the Web Template to post back to the current page with an extra querystring parameter `GoCTemplateCulture` which identifies the desired language. By clicking on the language link, the page will post to itself, triggering an event which will switch the culture and session key `GoC.Template.Culture` to the desired language. This method will set the culture to the one specified in the querystring of the URL. If not present, it will use the one stored in the session under the key `GoC.Template.Culture`. If not present, it will default to english. 

## To Override:

If the default behaviour of the template does not meet your requirements, you can provide a url to one of your pages for the language link. On this page you would implement your logic and then redirect the user back to the original page in the proper language. It is crucial that you set the session key used by the template to the new language for this to work.
- Change programmatically the `LanguageLink_URL` property of the WebTemplate to your page with your language toggle logic.
- Before redirecting to your page, you must **set the session key `GoC.Template.Culture` to the new language**. This is the key that the Web Template relies on to render the page in the proper language.

## TwoLetterCultureLanguage
The Web Template has a public property `TwoLetterCultureLanguage` which will return the `TwoLetterISOLanguageName` of the `CurrentUICulture` (en, fr). 

# Session Timeout

This sample helps web page owners by providing session timeout and inactivity timeout functionality and is based on the [WET Session Timeout plugin](http://wet-boew.github.io/wet-boew/demos/session-timeout/session-timeout-en.html). When a user requests a page with this plugin implemented their session will begin. After the specified session period, they will be notified that their session is about to timeout. At this point, they will have the option to remain logged in by clicking "Continue session", or signing out by clicking "End session now".

At any time during the session, if the user remains idle for a specified amount of time, they will be notified that they're session is about to timeout. In either case, if the user does not respond to the timeout notification within a specified amount of time, once they click either "Continue session" or "End session now" they will be automatically redirected to the sign out page.

The WET plugin is responsible for the pop up to display. It is up to you to write the necessary code to update the session timeout on the server as the plug in does not take care of this. This sample has a complete example on how to implement the plug in properly and update your server session. 

## Configurations

To Enable the session timeout:
- Set the key `GoC.WebTemplate.SessionTimeout.Enabled` in the web.config to `true`.
- or set the property programmatically. `this.WebTemplateMaster.WebTemplateCore.SessionTimeout.Enabled = true;`

### Configuration:

The configurations are set in the config or programmatically under the `GoC.WebTemplate.SessionTimeout` section
- inactivity: inactivity period of time after which the modal dialog will appear (default 20 minutes)
- reactionTime: period of time the user has to perform an action once the modal dialog is displayed (default 3 minutes)
- sessionalive: period of time for the session to stay alive until the modal dialog appears (default 20 minutes)
- logouturl: URL that users are sent to when the session has expired. This page can be invisible to the user and should perform any necessary clean up code.
- refreshCallbackUrl: URL used to perform an ajax request to determine the validity of the session
- refreshOnClick: Determines if clicking on the document should reset the inactivity timeout and perform an ajax request (if a refreshCallbackUrl has been specified)
- refreshLimit: Sets the amount of time that must pass before an ajax request can be made
- method: Sets the request method used for ajax requests. Recommended: GET or POST
- additionalData: Additional data to send with the request

### Notes:
The inactivity, reactionTime and sessionalive parameters are set in milliseconds.  

Your sessionalive and inactivity parameters should be equal to your web server session alive time minus the reactionTime time. If you set your sessionalive time and inactivity time to the same as your web server without taking into consideration the reactionTime time then the session will have ended by the server as soon as the popup appears to extend the session.

The server response needs to contain a message body. Don't use a request method (e.g. HEAD) that disallows a message body in the response.

# Leaving Secure Site Warning

In certain scenarios (ex: secure sites) we want to notify the user that the link or action they have just performed will exit the current secured site/session and it is possible that data could be lost. The message allows the user to cancel the redirect or continue with the redirect.

This feature can be enabled in the Web Template and will:
- inform the user via a modal window that they are leaving a secure site
- display (or not) the message your application provides
- allow your application to execute any clean up code (ex: close session, gracefully logout user etc...)
- allow your application to exclude any domains from raising the warning

## How it works

- When enabled, and when the user clicks an external link,
- If `DisplayModalWindow` is set to true
  - the modal window will be displayed to the user.
  - A `Cancel` button appears on the window to allow the user to return to their page.
  - A `Yes` button appears on the window to allow the user to continue with the redirection to the selected link.
- if the `Yes` button is clicked on the modal window of if the `DisplayModalWindow` was set to false:
  - the user will first be redirect to the url set in `leavingSecureSiteWarning_URL`
  - the info of the linked that was clicked is part of the QueryString
  - this page should be invisible to the user.
  - this page is there to execute any clean up code your application requires
  - once executed this page redirects the user to the url of the clicked link

## Steps to implement:

### Enable the leaving secure site feature

- Set, via the config or programmatically, `leavingSecureSiteWarning_Enabled` to `true`
- Determine if the modal window should be displayed by setting the `LeavingSecureSiteWarning_DisplayModalWindow` property of the Web Template programmatically.
- Provide the message to be displayed by setting the `LeavingSecureSiteWarning_Message` property of the Web Template programmatically.
- Set, via the config or programmatically, `leavingSecureSiteWarning_URL` to your page which will execute your clean up code and then redirect to the selected url.
- Set, via the config or programmatically, `leavingSecureSiteWarning_ExcludedDomains` the list of domains you do not want to raise the warning. Do not include `http://` in your list, domains can start with `www` or `esdc.gc.ca`. If you have multiple links to the same URL, but some links start with `www` and others don't, you will need to include both domains in the collections.

### Create your "redirect" page

- Create a new web page
- In the `page_load` event
- enter your clean up code if required
- redirect to the `targetURL` in the querystring

# Form Tags

The `<form>` tag is not included in the master/layout pages of the Web Template. This requires that your application manages the <form> and includes them your applications pages when required. 

