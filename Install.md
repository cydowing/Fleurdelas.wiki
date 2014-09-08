### How to load Fleurdelas into IDL/ENVI API

There is two way to get fleurdelas, you either clone the source code or get the release out of Github. For the source code, import the folder into IDL workbench, build the project and you're ready to go. If you downloaded the release, i.e. the SAV file, you need to restore it with the following command:

```idl
IDL> restore, '/fully/qualified/path/to/carbomap_faisdodo_v103.sav'
```

Make sure to change the version accordingly. Once this is done, fleurdelas in ready to be use in IDL or ENVI.