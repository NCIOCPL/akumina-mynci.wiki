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