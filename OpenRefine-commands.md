### You can find all GRELL functions in the official [OpenRefine wiki](https://github.com/OpenRefine/OpenRefine/wiki).

### Add new column to project A, identical to a column in project B, based on a common column between the two projects.

cell.cross("Merge Test B", "HESA code").cells["Average Teaching Score"].value[0]

### Transform date field to custom string.

toString(value,"dd/MM/yyyy")