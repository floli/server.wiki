## Hostname / IP
Following the tradition the server is named after an ancient god:
```
venus.centershock.net
188.68.38.242
```

## Quota
Hardlimit is 30GB, Softlimit is 25GB. Grace period is 7 days.
As always, in case you need more, just ask.

## Copy of Homes
All homes are synced every 20 minutes. Data that is created on venus is deleted during the sync.
To stop the syncing create a file ```STOP_SYNC``` in your home

``` touch $HOME/STOP_SYNC```
(on venus)

The timestamp of the last sync in your home is available at ```~/LAST_SYNC```

```STOP_SYNC``` files from the previous server relocation have been removed.