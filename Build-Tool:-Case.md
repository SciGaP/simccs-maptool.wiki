## A case

A case is a collection of user-specific sources, sinks, cost surfaces, and candidate networks. 

**Data structure:**

Minimum design to work with the map tool.

```
CaseID
Title
Description
Datasets
    [ DataID, Name, Description, Type[sink|source|costsurface|network] ]  
Maptool
    [ DataID, Location|URL, Style, BBOX]
```

## A simple testing case

## Launch the map tool with a case