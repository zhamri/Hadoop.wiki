## Start
```
start-dfs.sh
start-yarn.sh
(mr-jobhistory-daemon.sh start historyserver) - lama

mapred --daemon start historyserver
```

## Stop
```
stop-dfs.sh
stop-yarn.sh
(mr-jobhistory-daemon.sh stop historyserver) - lama 

mapred --daemon stop historyserver
```