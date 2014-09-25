### Basic usage

The typical workflow for using Fleurdelas is the following.

1. Fleurdelas object is initialised
2. Fleurdelas object is tie to a LAS file. At this point, no data is effectively store into the object
3. a Fleurdelas::getData() call is perform to get some data into memory. At that point, further processing can be done to the data. 
4. At that point, any methods/functions from fleurdelas will act on the set to points selected by the previous fleurdelas::getData().


##### Initialization of the object

```idl
lasObj=Obj_New("fleurdelas")
```


##### Linking the object to a LAS file

```idl
lasObj.loadDataWithPath, inputFile = '/path/to/file.las' [,TILESIZE = TILESIZE] [,/TILEDATA] [,LOGMODE]
```
###### Available keywords

* TILESIZE is will take a vector of floats values [xTileSize, yTileSize] that defines the size of the tiling in data unit.

* TILEDATA is a keyword that enable the tilling right after linking the file to the object, if not TILESIZE is provided, then it will use the default size [300., 300.]. Note that might cause a problem if the data coordinates are in Degrees.

* LOGMODE set how much verbose fleurdelas is. By default it will output everything to the console. It can be turn off or directed to a file. The available keywords are; QUIET|FILE. If FILE is setup then an additional LOG = '\path\to\file.log' needs to be provided. If no LOG keyword is provided, then a file named 'idl_console_output.log' will be created in the user directory.


##### Loading data into fleurdelas and retrieve them

```idl
Result = lasObj.getData( [BOUNDINGBOX=BBOX] [,/MIN] [,/MAX] [,POINTNUMBER=INDEX] [,/ALL])
```

Result will be a structure (BBOX is a scalar) or an array of structure (other cases). The structure will correspond to the point format define by the LAS file standard.

###### Available keywords

* BOUNDINGBOX is a keyword that will enable geographical and/or elevation filtering of the points cloud. The filtering process will adapt depending on the nature of BBOX. The possibilities are; [xMax, xMin, yMax, yMin, zMax, zMin], [zMax, zMin], [zMax] or [zMin]. If only one scalar is pass as BBOX, then complementary keyword; MIN|MAX, is required to specify what is the type of elevation cutoff is apply. If /MAX is setup, then all value greater true then zMax will be discard. If /MIN is setup, then all value lower true then zMin will be discard. **Note that the BBOX values need to match the data coordinates unit**.
  
* POINTNUMBER will accept a scalar, a pair of scalar or a array. The value passed to the keyword correspond to the index number of the points. Note that in the case of a pair of scalar, all the points within these two index number will be loaded. In the case of a vector, the index number can be either subsequent or random.

* ALL will load all the points of the file


##### Some examples
***

To get all the points of the LAS file. Result is an array of structure (of LAS point)
```idl
Result = lasobj.getData(/ALL)
```

To get the 250th data point
```idl
pointData = lasobj.getData(pointNumber = 250)
```

To get the associated waveform, i.e. the 250th waveform (if the LAS version support waveforms)
```idl
wavefromData = lasobj.getWave()
```

To get a set of data points - 100th to 199th point - it could also be any index array with non-consecutive indexes.
```idl
index = indgen(100)+100
pointsData = lasobj.getData(pointNumber = index)
```

To get data that lie into the bounding box define by the 4 elements array
```idl
pointsData = lasobj.getData(boundingBox=[486492.218750D, 486419.937500D, 239796.812500D, 239399.734375D])
```

To get data that are above 10 m and below 25 m
```idl
pointsData = lasobj.getData(boundingBox=[25.D, 10.D])
```

To remove all the points below elevation 0 m
```idl
pointsData = lasobj.getData(boundingBox=0., /MIN)
```

***
