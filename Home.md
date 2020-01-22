# RQ Dashboard 
## How to migrate from 0.6 to 1.0

Now some options merged into single one.
So you need move next options
   RQ_DASHBOARD_REDIS_HOST
   RQ_DASHBOARD_REDIS_PORT
   RQ_DASHBOARD_REDIS_PASSWORD
   RQ_DASHBOARD_REDIS_DATABASE
   RQ_DASHBOARD_REDIS_SENTINELS
   RQ_DASHBOARD_REDIS_MASTER_NAME
into RQ_DASHBOARD_REDIS_URL by this pattern:
   redis+sentinel://[:password@]host:port[,host2:port2,...][/service_name[/db]][? 
   param1=value1[&param2=value=2&...]]

If you use deprecated old form options, you will be shown a warning plate in the app intarface.