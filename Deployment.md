Akumina code in the `site` folder of the repository deploys to different locations:

Code                                             | Pipeline         | Deployment Option | Notes
-- | -- | -- | --
`build/sitedefinitions/Client/CDNAssets/*`       | Headless         | cdnassets |  
`build/sitedefinitions/Client/ContentTypes/*`    | Central/Delivery |  | used by the List Definitions  
`build/sitedefinitions/Client/ListDefinitions/*` | Central/Delivery | lists, updatelists |  
`build/sitedefinitions/Delivery/ContentApps`     | Delivery         | contentapps |  
`build/sitedefinitions/Delivery/ContentTypes`    | Delivery         |  | used by the List Definitions
`build/sitedefinitions/Delivery/ListDefinitions` | Delivery         | lists |  
`build/sitedefinitions/Delivery/ListSettings`    | Delivery         | listsettings |  
`build/sitedefinitions/Delivery/VirtualPages`    | Delivery         | virtualpages |  
`src/css`                                        | Headless         | cdnassets | packed to `build/.../CDNAssets`
`src/js`                                         | Headless         | cdnassets | packed to `build/.../CDNAssets`
`src/Masterpage`                                 | Headless         | cdnassets | Packed to `build/.../CDNAssets`
`src/staticfiles`                                | Headless?        | cdnassets? | Not currently in webpack

## myNCI Setup

In our codebase we have configured the pipelines to deploy as follows...

TBD

## Site Deployer

The official Akumina Site Deployer releases are [on GitHub](http://github.com/akumina/SiteDeployer/releases). They don't always put the latest version there, however. So if we need another version available we can upload it here for reference.

- [6.0.2301.1506-Akumina.SiteDeployer.zip](https://github.com/user-attachments/files/18969562/6.0.2301.1506-Akumina.SiteDeployer.zip)
