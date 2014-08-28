## 2.40
- Chg : Bootstraping
- Chg : New admin
- Chg : New navigation bars

## 2.30
- Chg : Plugin definition are now in JSON (backport all changes from CGP)
- Chg : Support for SSC Serv and Collectd 4/5, now really better than how I made it in 2.20
- Fix : Add dynamic datetime refresh on zooming graph
- Fix : Check github

## 2.20
- ADD : Support SSC Serv (Windows collecter) format (Memory, Disk)
- Fix : Filename with special characters wasn't graph

## 2.10
- FIX : Zooming error in some case
- ADD : configure collectd_version per server
- ADD : Add debugging image when rrd format is unknown
- CHG : better admin (confirm on delete, cascading delete, redirect to "add element" after a delete)
- CHG : Switch to another PDO class
- CHG : Split databasae configuration from config.php (I need to continue to split this big configuration file)
- CHG : New multiselect library
- CHG : Update JQuery libraries
- CHG : Better CSS
- and more (check commit logs)
