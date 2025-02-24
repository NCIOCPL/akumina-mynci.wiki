This page captures the steps needed for Akumina upgrades that aren't done through the codebase.

## Akumina Core 6.2.2405.13081

Exactly the same as 6.2.2405.1308 except that jsTree has been removed for security reasons.

## Akumina Core 6.2.2405.1308

Date: February 2025

Steps:

* Go to the front-end config settings at https://mynci-preprod.cancer.gov/admin/configSettings
* Change the CDN version to 6.2.2405.1308
* Bump the implementation version up by 1
* Go to the App Manager
* Switch to the central site
* Go to Management Apps > View Manager
* Update the needed views
   * Views to update
      * EmployeeDetailWidget/employeedetailhive.html
      * PageListingWidget/default.html
      * LaunchPadWidget/launchpadview.html
   * Perform the following changes:
      * Select the Foundation Site Version dropdown and choose `6.2.0.0 Digital Workplace Hive Foundation Site (v4)`
      * Click "Replace current view"
      * Click "Save" at the top

Issues:

- [#85](https://github.com/NCIOCPL/akumina-mynci/issues/85): Can be done post-release
- [#86](https://github.com/NCIOCPL/akumina-mynci/issues/86): Can be done post-release
