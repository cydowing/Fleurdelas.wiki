They are essentially 3 types of getter functions.

* The **getDataFrom...** methods can be invoke right after the linking procedure. They will temporary load all the points into memory, filter based on the method that has been invoke, and return the result into the data object.

* The **getSelectedData...** methods can **only be invoke after a call of fleurdelas::getData()**. They will act on the data already loaded into the data object. 

* The **get...** methods that can generally can only be invoke after a call of fleurdelas::getData(). They usually get various information related to the header, the point, or more generally to the overall data set.


***
***

#### The fleurdelas::getDataFrom...() Methods

***
***


##### fleurdelas::getDataFromClass()


This function returns a point selection base on class index from the points from a LAS file.

```idl
result = lasObj.getDataFromClass(CLASS=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points corresponding to the CLASS value. In case that the selection return nothing, then Result will be !NULL


###### Available keywords

* CLASS is an integer value that represents the class to keep. All other classes will be discard.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).


<br/>
<br/>
***
##### fleurdelas::getDataFromNumberOfReturns()


This function returns a point selection base on the Numberof Returns from the points in a LAS file.

```idl
result = lasObj.getDataFromNumberOfReturns(RETURN_NUMBER=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points having the corresponding number of return(s).


###### Available keywords

* RETURN_NUMBER is an integer value that represents the number of returns.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).


<br/>
<br/>
***
##### fleurdelas::getDataFromReturnNumber()


This function returns a point selection base on the RETURN NUMBER from the points in a LAS file.

```idl
result = lasObj.getDataFromReturnNumber(RETURN_NUMBER=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points having the corresponding return numner.


###### Available keywords

* RETURN_NUMBER is an integer value that represents the return number.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).


<br/>
<br/>
***
##### fleurdelas::getDataFromSelectedData()


This methods will select/filter points loaded into memory. Strickly speaking, this method should be in the fleurdelas::getSelectedData...() section as it requires that some points are loaded into the data object.

```idl
Result = lasObj.getDataFromSelectedData( [BOUNDINGBOX=BBOX] [,/MAX], [,/MIN] [,POINTNUMBER=long] [, /ALL])
```

Result will be a structure (BBOX is a scalar) or an array of structure (other cases). The structure will correspond to the point format define by the LAS file standard.


###### Available keywords

* BOUNDINGBOX is a keyword that will enable geographical and/or elevation filtering of the points cloud. The filtering process will adapt depending on the nature of BBOX. The possibilities are; [xMax, xMin, yMax, yMin, zMax, zMin], [zMax, zMin], [zMax] or [zMin]. If only one scalar is pass as BBOX, then complementary keyword; MIN|MAX, is required to specify what is the type of elevation cutoff is apply. If /MAX is setup, then all value greater true then zMax will be discard. If /MIN is setup, then all value lower true then zMin will be discard. **Note that the BBOX values need to match the data coordinates unit**.
  
* POINTNUMBER will accept a scalar, a pair of scalar or a array. The value passed to the keyword correspond to the index number of the points. Note that in the case of a pair of scalar, all the points within these two index number will be loaded. In the case of a vector, the index number can be either subsequent or random.

* ALL will load all the points of the file. Using this keyword will have no effect on the current data object.

**Note that invoking this command will modify the current data object by the result of the selection/filtering**


<br/>
<br/>
***
***

#### The fleurdelas::getSelectedData...() Methods

***
***


##### fleurdelas::getSelectedDataAnchorPoint()

This function will compute the wavefrom anchor point from the point information.

```idl
Result = lasObj.getSelectedDataAnchorPoint()
```

Result is a structure that contains the anchor point coordinates {x0:0.D, y0:0.D, z0:0.D}


<br/>
<br/>
***
##### fleurdelas::getSelectedDataByClass()

This function returns a point selection base on class index from the points from a LAS file.

```idl
Result = lasObj.getSelectedDataByClass(CLASS=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points corresponding to the CLASS value. In case that the selection return nothing, then Result will be !NULL


###### Available keywords

* CLASS is an integer value that represents the class to keep. All other classes will be discard.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).

**Note that invoking this command will modify the current data object unless the OUTPUTID keyword is set.**


<br/>
<br/>
***
##### fleurdelas::getSelectedDataByNumberOfReturns()


This function returns a point selection base on the Numberof Returns from the points in a LAS file.

```idl
Result = lasObj.getSelectedDataByNumberOfReturns(RETURN_NUMBER=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points having the corresponding number of return(s).


###### Available keywords

* RETURN_NUMBER is an integer value that represents the number of returns.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).

**Note that invoking this command will modify the current data object unless the OUTPUTID keyword is set.**


<br/>
<br/>
***
##### fleurdelas::getSelectedDataByReturnNumber()


This function returns a point selection base on the RETURN NUMBER from the points in a LAS file.

```idl
Result = lasObj.getDataFromReturnNumber(RETURN_NUMBER=VALUE [,/OUTPUTID])
```

Result will be an array of structure of all the points having the corresponding return numner.


###### Available keywords

* RETURN_NUMBER is an integer value that represents the return number.

* OUTPUTID ,if set, the return is an array of the index of the selected points instead of the actual points (array of structure).

**Note that invoking this command will modify the current data object unless the OUTPUTID keyword is set.**


<br/>
<br/>
***
##### fleurdelas::getSelectedDataIndex()


This function returns the index of the last loaded points into memory.

```idl
Result = lasObj.getSelectedDataIndex()
```

Result will be an index array corresponding to the point loaded into the data object


<br/>
<br/>
***
##### fleurdelas::getSelectedDataMaximumHeight()


This function will extract the maximum elevation from the data object.

```idl
Result = lasObj.getSelectedDataMaximumHeight([/OUTPUTID])
```
Result will be a scalar representing the maximum elevation of the data object.


###### Available keywords

* OUTPUTID ,if set, the return is the index of the maximum elevation point in the data object.


<br/>
<br/>
***
#### fleurdelas::getSelectedDataMinimumHeight()


This function will extract the minimum elevation from the data object.

```idl
Result = lasObj.getSelectedDataMinimumHeight([/OUTPUTID])
```
Result will be a scalar representing the minimum elevation of the data object.


###### Available keywords

* OUTPUTID ,if set, the return is the index of the minimum elevation point in the data object.


<br/>
<br/>
***
##### fleurdelas::getSelectedDataNumberOfPoints()


This function returns the number of point(s) hold in the data object.

```idl
Result = lasObj.getSelectedDataNumberOfPoints()
```

Result is an integer value 


<br/>
<br/>
***
##### fleurdelas::getSelectedDataPulseVector()


This function will compute the pulse vector determined from the point and anchor coordinates. The vector will have the direction of the emitting pulse.

```idl
Result = lasObj.getSelectedDataPulseVector()
```

Result is a vectorclass object. Note that the vector is normalized before being returned.


<br/>
<br/>
***
##### fleurdelas::getSelectedDataRandom()


This function will return an index of n randomly selected data points

```idl
Result = lasObj.getSelectedDataRandom(seed, n [,/OUTPUTID])
```

The result is eiter an scalar or array. The function returns the point structure unless the keyword OUTPUTID is set. 


###### Available keywords

* seed is an integer value required to extablish the random distribution. Note that the seed value allows repetability in the execusion.

* n is an integer value that specifies the number of random value(s) to be return

* OUTPUTID ,if set, the return is the index of the minimum elevation point in the data object.


<br/>
<br/>
***
***

### Because some prefers examples...

***
***


Get all the points corresponding to Ground: 
```idl
Result = lasObj.getSelectedDataByClass(CLASS=2)
```

Get all the points that have 3 returns:
```idl
Result = lasObj->getDataFromNumberOfReturns(RETURN_NUMBER=3)
```

Get all the points corresponding to first return (to create a DSM):
```idl
Result = lasObj->getDataFromReturnNumber(RETURN_NUMBER=1)
```


Get 10 random points among the data object, using a seed value of 314:
```idl
Result = lasObj.getSelectedDataRandom(314, 10)
```


***


<br/>
<br/>
***
***

#### The fleurdelas::get...() Methods

***
***


##### fleurdelas::getDataTime()


This function returns the start and end timestamp of the linked LAS file. Note no data needs to be loaded into the data object.

```idl
Result = lasObj.getDataTime()
```

Result is an array of double [minTime, maxTime].


<br/>
<br/>
***
##### fleurdelas::getDayCoverage()


This function returns the geographical coverage of all the LAS file from a single survey day. The returned value is a box that encompass all the data, **Note that is function is specific to NERC-ARSF data.**

```idl
Result = lasObj.getDayCoverage()
```

Result is a double array with the following content [XMax,XMin,YMax,YMin].


<br/>
<br/>
***
##### fleurdelas::getEVlr()


This function gets the EXTENDED VARIABLE LENGTH RECORDS.

```idl
Result = lasObj.getEvlr([HEADER])
```

Result is the header of the EXTENDED VARIABLE LENGTH RECORDS. **Note that this function needs some fix.**


###### Available keywords

* HEADER when set, returns the header of the EVLR.


<br/>
<br/>
***
##### fleurdelas::getHeaderProperty()


This function gets the information contain in the header block of the LAS file.

```idl
result = fleurdelas::getHeaderProperty( [/header] [,/signature] [,/versionMajor] [,/versionMinor] [,/systemID] [,/softwareID] [,/surveyDay] [,/surveyYear] [,/sizeOfHeader] [,/dataOffset] [,/numberOfVLR] [,/pointFormat] [,/pointLength] [,/numberOfPoints] [,/numberOfReturns] [,/xScale] [,/yScale] [,/zScale] [,/xOffset] [,/yOffset] [,/zOffset] [,/xMax] [,/xMin] [,/yMax] [,/yMin] [,/zMax] [,/zMin] [,/boundingBox] [,/PLOTBOUNDINGBOX])
```

Result will be a function of the keyword. **Note that the keywords are mutually exclusive.**


###### Available keywords

* HEADER if set, will return the complet header structure. The Result will be a structure of header type.

* SIGNATURE if set, will return the FILE SIGNATURE field. The result will be a an array of bytes.

* VERSIONMAJOR if set, will return the VERSION MAJOR field. The result will be a byte scalar.

* VERSIONMINOR if set, will return the VERSION MINOR field. The result will be a byte scalar.

* SYSTEMID if set, will return the VERSION SYSTEM IDENTIFIER field. The result will be a array of 32 bytes.

* SOFTWAREID if set, will return the GENERATING SOFTWARE field. The result will be a array of 32 bytes.

* SURVEYDAY if set, will return the FILE CREATION DAY OF YEAR field. The result will be a unsigned short scalar.

* SURVEYYEAR if set, will return the FILE CREATION YEAR field. The result will be a unsigned short scalar.

* SIZEOFHEADER if set, will return the HEADER SIZE field. The result will be a unsigned short scalar.

* DATAOFFSET if set, will return the OFFSET TO POINT DATA field. The result will be a unsigned long scalar.

* NUMBEROFVLR if set, will return the NUMBER OF VARIABLE LENGTH RECORDS field. The result will be a unsigned long scalar.

* POINTFORMAT if set, will return the POINT DATA FORMAT ID field. The result will be a byte scalar.

* POINTLENGTH if set, will return the POINT DATA RECORD LENGTH field. The result will be a unsigned short scalar.

* NUMBEROFPOINTS if set, will return the NUMBER OF POINT RECORDS field. The result will be a unsigned long scalar.

* NUMBEROFRETURNS if set, will return the NUMBER OF POINTS BY RETURN field. The result will be a byte scalar.

* XSCALE if set, will return the X SCALE FACTOR field. The result will be a double scalar.

* YSCALE if set, will return the Y SCALE FACTOR field. The result will be a double scalar.

* ZSCALE if set, will return the Z SCALE FACTOR field. The result will be a double scalar.

* XOFFSET if set, will return the X OFFSET field. The result will be a double scalar.

* YOFFSET if set, will return the Y OFFSET field. The result will be a double scalar.

* ZOFFSET if set, will return the Z OFFSET field. The result will be a double scalar.

* XMAX if set, will return the MAX X field. The result will be a double scalar.

* XMIN f set, will return the MIN X field. The result will be a double scalar.

* YMAX if set, will return the MAX Y field. The result will be a double scalar.

* YMIN if set, will return the MIN Y field. The result will be a double scalar.

* ZMAX if set, will return the MAX Z field. The result will be a double scalar.

* ZMIN if set, will return the MIN Z field. The result will be a double scalar.

* BOUNDINGBOX if set, will return the bounding box of the LAS file. The result will be an array of double of the following composition [XMAX,XMIN,YMAX,YMIN,ZMAX,ZMIN].

* PLOTBOUNDINGBOX if set, will return the bounding box of the LAS file specifically formatted for the plot procedure. The result will be an array of double of the following composition [YMIN,XMIN,YMAX,XMAX].


<br/>
<br/>
***
##### fleurdelas::getLoadFileName()


This function returns the name of the current LAS file loaded in the object.

```idl
Result = lasObj.getLoadFileName()
```

Result is a string of the fully qualify LAS file path.


<br/>
<br/>
***
##### fleurdelas::getNumberOfFlightline()


This function returns the number of flightlines of a specific survey day.

```idl
Result = lasObj.getNumberOfFlightline(DAY=SURVEYDAY)
```

Result is a integer scalar. **Note this function is for ARSF-NERC data.**


###### Available keywords

* DAY is the JULIAN day value


<br/>
<br/>
***
##### fleurdelas::getPointDensity()


This function computes the pulse density as well as the NPS.

```idl
Result = lasObj.getPointDensity()
```


The result is a structure of the form {area: sceneArea, pointDensity: pDensity, NPS: nomPointSpacing}. **Note that further developments are required at this stage.**


<br/>
<br/>
***
##### fleurdelas::getPointSize()


This function return the size in bytes of the point data structure.

```idl
Result = lasObj.getPointSize()
```

The result is a byte scalar.


<br/>
<br/>
***

##### fleurdelas::getTileIndex()


This function returns the Tile InDex (.tid) file content. This file is generated by the fleurdelas::tileData() method.

```idl
Result = lasObj.getTileIndex([index])
```

The result is a structure


###### Available parameter

* index is an optional parameter. It can be a scalar or an array (it cannot be an interval array like [minIndex, maxIndex]). If set, is the tile number that needs to be return. If index is not set, it will return the whole tile index file.


<br/>
<br/>
***
##### fleurdelas::getTileNumber()


This function returns the number of tile contain in the Tile InDex (.TID).

```idl
Result = lasObj->getTileNumber()
```

Result is an integer scalar.


<br/>
<br/>
***
##### fleurdelas::getVlr()


This function gets access to the Variable Length Records.



<br/>
<br/>
***
##### fleurdelas::getWave()


This function return the waveform data record.

```idl
Result = lasObj.getWave([/ALL] [,/LOADEDPOINTS] [,/ELECTRIC])
```

Result will depend on how the waveform data is store into the data object. It can be an array, a structure.


###### Available keywords

* ALL if set, returns all the waveforms of the file as an array (n, m) where n is the number of samples per waveform and m is the number of waveform(s) returned.

* LOADEDPOINTS if set, returns the waveforms associate to the points loaded in memory during the last call of fleurdelas::getData() method. It will return an array (n,m) where n is the number of samples per waveform and m is the number of waveform(s) returned.

* ELECTRIC if set, the return waveform are converted to voltage value as recorded by the system. It will return an array (n,m) where n is the number of samples per waveform and m is the number of waveform(s) returned.


<br/>
<br/>
***
##### fleurdelas::getXYZ()


This function returns the selected data coordinates with the scale and offset factor applied,

```idl
Result = fleurdelas::getXYZ([index])
```

Result will be an array (m, 3) where m is the number of points returned by fleurdelas::getData().


###### Available parameter

* index is an optional parameter. It can be a scalar or an array (it cannot be an interval array like [minIndex, maxIndex]). if set, the function will return the points corresponding to the provided index. The points considered are the ones in the data object. Therefore index 1 in the data object might not be the first point of the file, if some selection/filetering have been applied prior this call.



