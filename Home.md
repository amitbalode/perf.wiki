GenerateWorkLoad.java
`
[machine1 ~ : ~]$while true; do sleep 1; cat /proc/vmstat | grep -w 'nr_dirty\|nr_writeback' | xargs echo ;done
nr_dirty 97837 nr_writeback 0
nr_dirty 122740 nr_writeback 0
nr_dirty 147979 nr_writeback 0
nr_dirty 172830 nr_writeback 0
nr_dirty 157491 nr_writeback 13158
nr_dirty 150341 nr_writeback 15646
nr_dirty 149117 nr_writeback 14147
nr_dirty 146075 nr_writeback 13594
nr_dirty 142542 nr_writeback 14434
nr_dirty 131544 nr_writeback 18262
`Welcome to the perf wiki!