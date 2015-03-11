### You can find all GRELL functions in the official [OpenRefine wiki](https://github.com/OpenRefine/OpenRefine/wiki).


### You can find more examples in this School of Data [post](http://schoolofdata.org/handbook/recipes/cleaning-spending-data-open-refine/).

## Data Merging

#### Add new column to project A, identical to a column in project B, based on a common column between the two projects.

`cell.cross("Merge Test B", "HESA code").cells["Average Teaching Score"].value[0]`

#### Merge two columns in the same dataset.

`cells["col1"].value + " " + cells["col2"].value`

You can find more info and examples on this [post.](http://blog.ouseful.info/2011/05/06/merging-datesets-with-common-columns-in-google-refine/)

## Data Transform

#### Transform date field to custom string.

`toString(value,"dd/MM/yyyy")`

#### Replace some value.

`value.replace("old","new")`