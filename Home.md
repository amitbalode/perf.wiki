#GenerateDiskLoad#
GenerateDiskLoad is used to simulate disk load.
```
 Ex, java GenerateDiskLoad; GenerateDiskLoad command also take custom parameters.
  speedInMBPerSec is used to specify speed of disk write.
  fileSizeInMB is used to specify size of the file being written to disk.
  iterations is used to loop through file creation multiple times.
 Ex, java GenerateDiskLoad --speedInMBPerSec=100 --fileSizeInMB=1000 --iterations=2
```

##Output##
```
[machine1 ~/perf : ~]$java GenerateDiskLoad --fileSizeInMB=1000
Printing command line arguments or their default values: {fileSizeInMB=1000, speedInMBPerSec=100, iterations=1}
Total data written to file: 0
Total data written to file: 93 MB
Total data written to file: 190.4 MB
Total data written to file: 289.8 MB
Total data written to file: 389.3 MB
Total data written to file: 488.8 MB
Total data written to file: 588.1 MB
Total data written to file: 687.4 MB
Total data written to file: 788.3 MB
Total data written to file: 888.5 MB
Total data written to file: 938.5 MB
Total data written to file: 976.8 MB
Total data written to file: 976.8 MB
Iteration 0 Took 12.945 seconds to write to a 1000 MB, file rate: 81.0 MB/s