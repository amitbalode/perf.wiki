#GenerateDiskLoad#
GenerateDiskLoad is used to simulate disk load.
```
 Ex, java GenerateDiskLoad; GenerateDiskLoad command also take custom parameters.
  speedInMBPerSec is used to specify speed of disk write.
  fileSizeInMB is used to specify size of the file being written to disk.
  iterations is used to loop through file creation multiple times.
 Ex, java GenerateDiskLoad --speedInMBPerSec=100 --fileSizeInMB=1000 --iterations=2
```