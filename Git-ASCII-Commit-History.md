```
* cb26c56  (cron-vs-user) just for logs and tmp                             
| *   dbe8f2d  (HEAD -> main, origin/main) Merge pull request #4 from aaron5m/cron-vs-user   
| |\  
| |/  
|/|   
* | 0c1412b  (tag: v1.6, origin/cron-vs-user) update CHANGELOG.md and docs/cloud-migration.md   
* | f40d0dc  clean up files no longer used                     
* | 83f497c  ignore tmp and logs                               
* | 3629e3e  add stop_monitor to beginning of start_monitor    
* | 52e8c50  added stop_monitor.sh                             
* | d3160d2  refactoring bash for an online instance and easy..
* | d6bff34  (url-list-feature) finally on the right branch brought in changelog  
| | * 7441c81  (cronfeatures, cron-vs-person-two) brought in changelog updates for cron refactor    
| | | * 350107d  (cron-vs-person) finally reverting after mistakes with cron        
| | | * 01b23d3  too hasty, even as other commit shows, reverting..
| | | * ef2243a  too hasty, reverting to earlier branch            
| |_|/  
|/| |   
* | | 80ca16e  the refactoring of the monitor folder works now ..
* | | e229559  run_monitor.sh correctly calls parse_urls.sh and..
* | | b241c12  refactoring the monitor directory for readabilit..
* | | 29bad63  move urls.txt to config directory                 
* | | 1382607  updated changelog to show urls.txt motivation     
* | | 7581e22  docs: update cloud migration notes with SSH acce..
* | | 27dabd0  docs: document EC2 cloud migration (#3)           
|/ /  
* | 21e3472  updated README.md                                 
* | 5770f52  Stop trackign .DS_Store                           
* | b4932f8  Add .gitignore file                               
* | d4cc3bc  Merge pull request #2 from aaron5m/cronfeatures   
|\| 
| * 73dfae8  (origin/cronfeatures) transitioned to running the checker through a cr..
| * d62b7d7  added cron jobs to start_monitor                  
| * 8dd450b  Added start_monitor.sh, which calls check.sh Up ..
| * ec400a7  updated readme                                    
|/  
* a21254c  updated README.md v1.2 includes current progress  
*   cb9d38d  Merge pull request #1 from aaron5m/cleanbash      
|\  
| * e9242db  (origin/cleanbash, cleanbash) Refactor check.sh for clean Bash and redirect co..
| * 9cd0075  Refactor check.sh for clean, defensive Bash stru..
|/  
* 58373d3  Initial working prototype: basic URL uptime moni..
* eb996c3  Initialize UDAMonitor project with v1 README and..
```