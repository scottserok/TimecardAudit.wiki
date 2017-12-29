Welcome to the TimecardAudit wiki!

## Installing
`TimecardAudit.jar` is the executable JAR file you can download and run from any computer with a newer [Java Runtime](www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html).

You can browse and download the latest release from the [releases page](https://github.com/sas5437/TimecardAudit/releases).

### From Source
```
git clone git@github.com:sas5437/TimecardAudit.git && cd TimecardAudit && gradle run
```

### Release Notes
#### [v0.1.1](https://github.com/sas5437/TimecardAudit/releases/v0.1.1)  
Download [TimecardAudit.jar](https://github.com/sas5437/TimecardAudit/releases/download/v0.1.1/TimecardAudit.jar)
* Fix height of table so that the last row doesn't appear to be cut off.  
#### [v0.1.0](https://github.com/sas5437/TimecardAudit/releases/v0.1.0)
* Split table views showing raw input and calculated time cards.
* Sortable table columns.
* Shortcuts: **Esc** (to exit), **Ctrl-o** (to open a file)
* Time pairs can be rounded to the nearest quarter or half hour (default is to not round).
* [[Demo|demo-v0-1-0]]