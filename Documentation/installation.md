# Installation Instructions and Download

ESDC Developers can use the internal NuGet Source External developers can download the NuGet packages and create a NuGet Source that points to a local folder or include it in their departmental NuGet source. 

## ESDC Instructions

[For details on NuGet, the URL and User Guide for the Internal NuGet Source.](https://github.com/esdc-devcop/ESDC-Development-Setup/blob/master/nugetuserguide.md)

## External Developers

**See the [latest release details](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/releases) for WebForms (ASPX), MVC and CoreMVC.**

#### Previous versions
> **WebForms (ASPX):** [GoC.WebTemplate-WebForms.1.31.2.zip](uploads/b3c9c1785f003d1d4ea0aba957edc692/GoC.WebTemplate-WebForms.1.31.2.zip)     
> **MVC:** [GoC.WebTemplate-MVC.1.31.2.zip](uploads/a06fcaf5c088a90787cae8edee58cda3/GoC.WebTemplate-MVC.1.31.2.zip)  
> **WebForms (ASPX):** [GoC.WebTemplate-WebForms.1.30.2.zip](uploads/9f2f5cee9328963920cde573c2438cd2/GoC.WebTemplate-WebForms.1.30.2.zip)    
> **MVC:** [GoC.WebTemplate-MVC.1.30.2.zip](uploads/fdef18f8cca1b794f9446de939ec47af/GoC.WebTemplate-MVC.1.30.2.zip)  

[Instructions on how to setup a local feed as a NuGet Source](https://docs.microsoft.com/en-us/nuget/hosting-packages/local-feeds)

## Selecting a version

It's always best to update to the latest version.
If you want to know the specific version of CDTS or WET-BOEW that you are implementing, see the [Supported Dependencies graph in the CDTS documentation](https://cenw-wscoe.github.io/sgdc-cdts/docs/index-en.html#Current_CDTS_supported_versions).

## How to add the Templates to your projects

- Open your web project in Visual Studio;
- Right click on your project;
- Select "Manage NuGet Packages...";
- In the NuGet Window:
  - Select the Web Template Package Source
  - **For WebForms (ASPX):** Select the package named `GoC.WebTemplate-WebForms` for the template only (This will require the package named `GoC.WebTemplate-Components.Framework` and `GoC.WebTemplate-Components` as well);
  - **For MVC:** Select the package named `GoC.WebTemplate-MVC` for the template only (This will require the package named `GoC.WebTemplate-Components.Framework` and `GoC.WebTemplate-Components` as well);
  - **For CoreMVC:** Select the package named `GoC.WebTemplate-CoreMVC` for the template only (This will require the package named `GoC.WebTemplate-Components.Core` and `GoC.WebTemplate-Components` as well);
    - Complete with some manual edits to your code, noted bellow [CoreMVC Todo](#core-todo)
  - Click "Install".
- After the installation is complete, close the NuGet Window.

Sample code can be referenced by forking the respective project:
- [WebForms (ASPX) Sample](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/dotnet-webforms-sample)
- [MVC Sample](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/dotnet-mvc-sample)
- [CoreMVC Sample](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/dotnet-coremvc-sample)

### For WebForms (ASPX):
- Added a reference to the `GoC.WebTemplate.Components.dll`, `GoC.WebTemplate.Components.Framework.dll` and `GoC.WebTemplate.WebForms.dll`
- Added a folder `GoC.WebTemplate` with:
  - 9 master pages
  - A folder `StaticFallbackFiles` containing the Static backup files for the version of the template release;
- Added entries to your `web.config`.

### For MVC:
- Added a reference to the `GoC.WebTemplate.Components.dll`, `GoC.WebTemplate.Components.Framework.dll` and `GoC.WebTemplate.MVC.dll`
- Added a folder `Views\GoC.WebTemplate` with:
  - 9 layout pages
  - A folder `StaticFallbackFiles` containing the Static backup files for the version of the template release;
- Added entries to your `web.config`.

### For CoreMVC:
- Added a reference to the `GoC.WebTemplate.Components.dll`, `GoC.WebTemplate.Components.Core.dll`, and `GoC.WebTemplate.CoreMvc.dll`
- Added references to `Views\GoC.WebTemplate` with:
  - 9 layout pages
  - A folder `StaticFallbackFiles` containing the Static backup files for the version of the template release  
  _These files are visible from within Visual Studio and will be deployed (as compiled assets) with your solution but will not be added to your source._

#### CoreMVC Additional Steps:

- Edit the `Startup.cs`
  - Add using statements
    ```csharp
    using GoC.WebTemplate.Components.Core.Services;
    ```
  - Add the following to `ConfigureServices` function
    ```csharp
    services.AddModelAccessor();
    services.ConfigureGoCTemplateRequestLocalization(); // >= v2.3.0
    ```
  - Add the following to `Configure` function
    ```csharp
    app.UseRequestLocalization(); // >= v2.3.0
    app.UseRequestLocalization(CultureConfiguration.GetLocalizationOptions()); // <= v2.3.0
    ```
- Add default Application Settings for the CDTS Template
  - Add the following at the root level of your `appsettings.json` file
  ```json
  "GoCWebTemplate": {
    "version": "v4_0_39", //change to current CDTS version
    "environment": "AKAMAI" //change to the appropriate environment for your application
  }
  ```
  - See all the available [Environments](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/wikis/Enviornments)
  - See [Configurations](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/wikis/Documentation/configurations) for all the other configurations you can add to this section.

### Next Steps (Implementation): 
Now that the template packages have been successfully installed, please see [Implementation](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/wikis/Documentation/Implementation) for the remaining implementation steps. 