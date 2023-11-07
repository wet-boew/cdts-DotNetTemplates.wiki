# GoC Web Template Samples - Redirect
    
[Web Template Documentation (GCPedia)](http://www.gcpedia.gc.ca/wiki/Content_Delivery_Network/GoC_.NET_template_guide)

You have been redirected to this page.<br/>
This feature is executed after a user exits the current secured site/session and has selected to continue with the redirect.<br/>
**To return to the Web Templates Samples, please click the *back* button on your browser**

## How it works
After the "Yes" button been clicked on the modal window or if <code class="wb-prettify">DisplayModalWindow</code> is set to false:
<ul>
    <li>the user will first be redirected to the url set in <code class="wb-prettify">"LeavingSecureSiteWarning.URL"</code></li>
    <li>the info of the linked that was clicked is part of the querystring</li>
    <li>this page should be invisible to the user.</li>
    <li>this page is there to execute any clean up code your application requires</li>
    <li>once executed this page redirects the user to the url of the clicked link</li>
</ul>

## MVCCore - How to implement
### Create your "redirect" page
* Create a new web page
* In the page_load event
* enter your clean up code if required
* redirect to the "targetURL" in the querystring

```csharp
[HttpGet()]
public override RedirectResult Redirect(string targetUrl)
{
    //add any necessary clean up code (clear session, logout user, etc...)
 
    //NOTE: We MUST check the redirect link to make sure there isn't a malicious attempt to redirect a user to an undesired site
    //Create a list of domains that are accepted to redirect to
    List<string> acceptedDomains = new List<string>();
    acceptedDomains.Add("gccode.ssc-spc.gc.ca");
    acceptedDomains.Add("google.ca");

    // decide how you want to handle this situation if targetUrl is null/empty
    if (string.IsNullOrEmpty(targetUrl)) throw new ApplicationException("targetUrl must be specified.");
    var uri = new Uri(targetUrl);

    //redirect user to link they had clicked
    if (acceptedDomains.Contains(uri.Host)) return base.Redirect(targetUrl);
    throw new ApplicationException("Unable to redirect to targetUrl specified. Make sure the targetUrl is part of the accepted domain list.");
}
```

## MVC - How to implement
### Create your "redirect" page
* Create a new web page
* In the <code class="wb-prettify">Redirect</code> function
  * enter your clean up code if required
  * redirect to the <code class="wb-prettify">"targetURL"</code> in the querystring

```csharp
public ActionResult Redirect()
{
    //this page has no visual and will not be displayed to the user
    string targetURL = Server.HtmlDecode(Request.QueryString.Get("targetUrl"));
    
    //add any necessary clean up code (clear session, logout user, etc...)

    //NOTE: We MUST check the redirect link to make sure there isn't a malicious attempt to redirect a user to an undesired site
    //Create a list of domains that are accepted to redirect to
    List<string> acceptedDomains = new List<string>();
    acceptedDomains.Add("gccode.ssc-spc.gc.ca");
    acceptedDomains.Add("google.ca");

    // decide how you want to handle this situation if targetURL is null/empty
    if (string.IsNullOrEmpty(targetURL)) throw new ApplicationException("targetURL must be specified.");
    var uri = new Uri(targetURL);

    //redirect user to link they had clicked
    if (acceptedDomains.Contains(uri.Host)) return Redirect(targetURL);
    throw new ApplicationException("Unable to redirect to targetURL specified. Make sure the targetURL is part of the accepted domain list.");
}
```
## **ASP - How to implement:**
### Create your "redirect" page
* Create a new web page
* In the <code class="wb-prettify">Page_Load</code> event
  * enter your clean up code if required
  * redirect to the <code class="wb-prettify">"targetURL"</code> in the querystring

```csharp
protected void Page_Load(object sender, EventArgs e)
{
    //this page has no visual and will not be displayed to the user
    string targetURL = Server.HtmlDecode(this.Request.QueryString.Get("targetUrl"));

    //add any necessary clean up code (clear session, logout user, etc...)

    //NOTE: We MUST check the redirect link to make sure there isn't a malicious attempt to redirect a user to an undesired site
    //Create a list of domains that are accepted to redirect to
    List<string> acceptedDomains = new List<string>();
    acceptedDomains.Add("gccode.ssc-spc.gc.ca");
    acceptedDomains.Add("google.ca");

    // decide how you want to handle this situation if targetUrl is null/empty
    if (string.IsNullOrEmpty(targetURL)) throw new ApplicationException("targetURL must be specified.");
    var uri = new Uri(targetURL);

    //redirect user to link they had clicked
    if (acceptedDomains.Contains(uri.Host)) return Response.Redirect(targetURL);
    throw new ApplicationException("Unable to redirect to targetURL specified. Make sure the targetURL is part of the accepted domain list.");
}
```