To interact with SharePoint we are currently using SharePoint application permissions for an app-only integration to a site collection.

Here are the setup steps. You will need to fill in some variables:

- Replace `<site-name>` with your correct site. E.g. `myNCI-dev`
- Replace `<tier>` with the tier level. E.g. `dev`
- Replace `<domain>` with the myNCI domain this is for. E.g. `myNCI-dev.cancer.gov`

## Register a new application

  - Go to `https://nih.sharepoint.com/sites/<site-name>/_layouts/15/AppRegNew.aspx`
  - Click "Generate" for both Client ID and Client Secret
  - Type in `NIH-NCI-myNCI-<tier>-Data-Importer` for the title
  - Type in `<domain>` for the domain
  - Type in `https://<domain>` for the redirect
  - Click "Create" and then copy down the outputs in a secure location

##  Grant permissions to the application

  - [Microsoft documentation here](https://learn.microsoft.com/en-us/sharepoint/dev/sp-add-ins/add-in-permissions-in-sharepoint)
  - Go to `https://nih.sharepoint.com/sites/<site-name>/_layouts/15/AppInv.aspx`
  - Paste in the app ID from the registration and click "Lookup"
  - It will autofill the other fields
  - Enter the XML below

```xml
<AppPermissionRequests AllowAppOnlyPolicy="true">
  <AppPermissionRequest Scope="http://sharepoint/content/sitecollection" Right="Manage" />
</AppPermissionRequests>
```

  - Click "Create"
  - Choose to Trust the application

## View permissions
  - Go to `https://nih.sharepoint.com/sites/<site-name>/_layouts/15/AppPrincipals.aspx`
  - You should see your application listed (note, you cannot see the actual permissions assigned)