# Folders structure

On start, server creates data directory (default path is `data` in the same folder), if it is not exists.

Whithin data server uses this folders and files:

* `defaults.pref` - this preferences will be propagated on device after certificate enrollment and (if this option is set) after each connection. [File example](https://github.com/kdudkov/goatak/blob/master/data/defaults.pref)
* `maps` - all xml files from this folder will be propagated to client as map source descriptions [example](https://github.com/kdudkov/goatak/tree/master/data/maps)
* `log` - here server stores binary log files with all cot messages, if it is enabled in server config. You can dump binary log files with `takreplay` utility.
* `mp` - all Data Packages uploaded by clients will be saved in this folder
* `feeds` - all video feed descriptions uploaded by clients will be saved in this folder, every feed description in one yaml file