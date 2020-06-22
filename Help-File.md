# ExtractTrainData 9.1.5 : Extract Values from Raster
### **_Author: Subhadip Datta_**



    This package is build for _Extract pixel values_ of any _spatial raster by corresponding Point, Line or Polygon_.
    One can use this package to generate _training/ testing datasets_ to build _Statistical models for Classification, Regression or Prediction_.

To install this package from R-Gui or R Studio run those codes:

_**Cran**_: `install.packages("ExtractTrainData")`

**_Github_**: `install.packages("devtools")`\
 `devtools::install_github("SubhadipDatta/ExtractTrainData")`

### A guide with codes:

>_# import Packages_\
`library(raster)`\
`library(ExtractTrainData)`\
>\
_#Import Dataset_\
`img<-brick(system.file("extdata","ras.tif",package = "ExtractTrainData"))` _#import image from help file_\
`point.shp<-shapefile(system.file("extdata","poin.shp",package = "ExtractTrainData"))` _#import point shapefile from help file_\
`line.shp<-shapefile(system.file("extdata","lines.shp",package = "ExtractTrainData"))` _#import line shapefile from help file_\
`poly.shp<-shapefile(system.file("extdata","poly_shp.shp",package = "ExtractTrainData"))` _#import polygon shapefile from help file_
>
>_#plot datasets_\
`plotRGB(img,3,2,1,stretch="lin")`\
`plot(poly.shp,add=T,lwd=2,col="NA")`\
`plot(line.shp,add=T,lwd=2,col="red")`\
`plot(point.shp,pch=21,col="white",add=T)`
***

![Plot of Image and shapefiles](https://github.com/SubhadipDatta/ExtractTrainData/blob/master/Picture1.png)

***

>_#Name of input and output Collumns_\
`In.colName<-"Id"` _# collumn name of shapefile attribute where class values are available._\
`Out.colName<-"Class ID"` _# collumn name of data frame to store shapefile attribute  class values._\
>\
_#Extract data from image_\
`trdPoly<-ExtractByPoly(img,poly.shp,In.colName,Out.colName)`\
`trdPoint<-ExtractByPoint(img,point.shp,In.colName,Out.colName)`\
`trdline<-ExtractByLine(img,line.shp,In.colName,Out.colName)`\
>\
_**It show you some general Information, at the time of execution.**_\
 trdPoly<-ExtractByPoly(img,poly.shp,In.colName,Out.colName)\
_No. of bands - 9_\
_No. of classes - 3_\
_.....33% .....67% .....100%_\
_Extraction Completed_

### **It is a Example of output from ExtractByPoly:**

    This data frame contained Class ID and corresponding value of the raster within a polygon.

> head(trdPoly)\
       ras.1      ras.2      ras.3      ras.4      ras.5     ras.6      ras.7       ras.8      ras.9     Class ID\
1 0.0057 0.0334 0.0171 0.2488 0.1176 0.0429 0.8713802 -0.4300000 -0.1980824        1\
2 0.0097 0.0334 0.0171 0.2684 0.1295 0.0487 0.8802101 -0.4802431 -0.2130634        1\
3 0.0057 0.0334 0.0228 0.2749 0.1256 0.0487 0.8468257 -0.3622378 -0.2149528        1\
4 0.0016 0.0409 0.0284 0.2880 0.1335 0.0545 0.8204803 -0.3148371 -0.2194559        1\
5 0.0097 0.0409 0.0228 0.3010 0.1454 0.0545 0.8591723 -0.4100906 -0.2362104        1\
6 0.0057 0.0409 0.0228 0.2945 0.1454 0.0545 0.8562874 -0.4100906 -0.2299291        1