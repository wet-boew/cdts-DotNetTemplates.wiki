# Releasing the DotNetTemplates

Note this section is intended for developers working on the DotNetTemplates who have permission to deploy a release.

## Step 1 - Prepare the Solution

* Make sure all changes that are intended to be released have been merged into the master branch.
* Update the [CHANGELOG](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/CHANGELOG.md) identifying all _Breaking changes_, _New features and improvements_, and _Fixes / Patches_ form the last release; identify the version number appropriately for [Semantic Versioning](https://semver.org/).  
  _Note: The projects change log follows the [recommendation for API Logs](https://esdc-devcop.github.io/guides/change-logs.html#api-logs)_

### For CDTS releases

1. Update the CDTS version in the following files (must use `_` to replace `.` in version):
   - [CoreMVC/appsettings.json](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/CoreMVC/appsettings.json) `GoCWebTemplate:Version`
   - [MVC/Web.config](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/MVC/Web.config) `Configuration:GoC.WebTemplate[version]`
   - [MVC/Web.config.install.xdt](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/MVC/Web.config.install.xdt) `Configuration:GoC.WebTemplate[version]`
   - [WebForms/Web.config](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/WebForms/Web.config) `Configuration:GoC.WebTemplate[version]`
   - [WebForms/Web.config.install.xdt](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/WebForms/Web.config.install.xdt) `Configuration:GoC.WebTemplate[version]`
1. Check with the developers of CDTS to identify all changes to their API, and make the appropriate changes to the template.

> When updating the templates for CDTS, it could be a Patch, Feature or Breaking change. Take care to notice if the changes made to the DotNetTemplates API would be anything more than a patch; and identify it properly in the changelog and version.

## Step 2 - Create the deploy

1. Navigate to [CI / CD -> Pipelines](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/pipelines) for the project
1. Click _Run Pipeline_
1. Under _Run for_ ensure the `master` branch is selected (it should be by default)
1. Add a _Variable_ with:
   - The _Key_ being `DEPLOY_VERSION` (Will match the value in the [.gitlab-ci.yml](https://gccode.ssc-spc.gc.ca/iitb-dgiit/sds/GOCWebTemplates/DotNetTemplates/-/blob/master/.gitlab-ci.yml)
   - The _Value_ being the **version** you are deploying (eg `2.2.0`)
1. Click _Run Pipeline_
