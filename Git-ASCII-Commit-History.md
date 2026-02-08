```
* 3e1cacb (HEAD -> main, tag:
*   3750563 Merge pull request #5 from aaron5m/better-viewer
|\  
| * 88a280a (origin/better-viewer, 
| * 8459dda prettier watch_monitor.sh
| * fcf16fd (logging-viewer) add watch
| * 496c967 (better-logging) start_mon
| * cf0ae5f logs written to separate files by website
|/  
* b080366 show plan for terraform in README and CHANGELOG
* 42f8d04 (tag: v2.1) update CHANGELOG.md and 
* 599bcd6 add cloudwatch-agent.json to monitor/config
* 986bcd3 add installation-and-usage.md to docs
* a85184f (tag: v1.7) update CHANGELOG.md for 
* d083144 clean up cached files and enforcing gitignore
* 822de07 add setting permissins and verifying writeable directories to 
*   dbe8f2d Merge pull request #4 from aaron5m/cron-vs-user
|\  
| | * cb26c56 (cron-vs-user) j
| |/  
| * 0c1412b (tag: v1.6, origin/
| * f40d0dc clean up files no longer used
| * 83f497c ignore tmp and logs
| * 3629e3e add stop_monitor to beginning of start_monitor
| * 52e8c50 added stop_monitor.sh
| * d3160d2 refactoring bash for an online instance and easy use
| * d6bff34 (url-list-feature) finally
| | * 7441c81 (cronfeatures, 
| | | * 350107d (cron-vs-person
| | | * 01b23d3 too hasty, even as other commi
| | | * ef2243a too hasty, reverting to earlie
| | |/  
| |/|   
| * | 80ca16e the refactoring of the monitor folder wo
| * | e229559 run_monitor.sh correctly calls parse_url
| * | b241c12 refactoring the monitor directory for re
| * | 29bad63 move urls.txt to config directory
| * | 1382607 updated changelog to show urls.txt motiv
| * | 7581e22 docs: update cloud migration notes with 
| * | 27dabd0 docs: document EC2 cloud migration (#3)
|/ /  
* | 21e3472 updated README.md
* | 5770f52 Stop trackign .DS_Store
* | b4932f8 Add .gitignore file
* | d4cc3bc Merge pull request #2 from aaron5m/cronfeatures
|\| 
| * 73dfae8 (origin/cronfeatures) tr
| * d62b7d7 added cron jobs to start_monitor
| * 8dd450b Added start_monitor.sh, which calls check.sh Up ne
| * ec400a7 updated readme
|/  
* a21254c updated README.md v1.2 includes current progress
*   cb9d38d Merge pull request #1 from aaron5m/cleanbash
|\  
| * e9242db (origin/cleanbash, 
| * 9cd0075 Refactor check.sh for clean, defensive Bash struct
|/  
* 58373d3 Initial working prototype: basic URL uptime monitor with redir
* eb996c3 Initialize UDAMonitor project with v1 README and structure
```