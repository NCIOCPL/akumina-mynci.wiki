This is the overall flow for importing content into the Akumina SharePoint site from the Drupal 7 myNCI site. Roughly what we have to do is:

- Load all the content from Drupal
- Process content to determine URLs and convert fields
- Insert content into SharePoint

## Diagram

```mermaid=
flowchart TD

    start((Start)):::start
    start-->rs
    
    subgraph rs ["Reset SharePoint site"]
        t1("Truncate Blogs")
        t2("Truncate Events")
        t3("Truncate Pages")
        t4("Truncate Files")
        t5("Truncate Images")
    end

    rs-->ct1

    subgraph ct1 ["For each Content Type"]
        load("Load content
            from XML")
        load-->gu
        subgraph gu ["For each Content Item"]
            generateUrls("Generate URL
            translations")
        end
    end
    ct1-->ct2
    subgraph ct2 ["For each Content Type"]
        subgraph pc ["For each Content Item"]
            direction TB
            translateUrls("Translate urls")
            translateUsers("Translate
                usernames")
            translateTerms("Translate terms")
            translateUrls-->insert
            translateUsers-->insert
            translateTerms-->insert
            insert("Insert content
                into list")
        end
    end

    ct2-->
    stop((Stop)):::stop

    classDef start fill:lightgreen,stroke:darkgreen,color:darkgreen
    classDef stop fill:pink,stroke:red,color:darkgreen
    classDef sub fill:lightblue,stroke:blue
    classDef decision fill:lightyellow,stroke:orange
    classDef note fill:peachpuff,stroke:salmon,stroke-dasharray: 5,font-size:10pt
    classDef non-workflow fill:lightCyan,stroke:darkCyan,stroke-dasharray: 2
```