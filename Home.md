# How to migrate from 0.6 to 1.0

### Now some options merged into single one.
##### So options
*  ##### <code>RQ_DASHBOARD_REDIS_HOST</code>
*  ##### <code>RQ_DASHBOARD_REDIS_PORT</code>
*  ##### <code>RQ_DASHBOARD_REDIS_PASSWORD</code>
*  ##### <code>RQ_DASHBOARD_REDIS_DATABASE</code>
*  ##### <code>RQ_DASHBOARD_REDIS_SENTINELS</code>
*  ##### <code>RQ_DASHBOARD_REDIS_MASTER_NAME</code>
##### moved into <code>RQ_DASHBOARD_REDIS_URL

##### You can move this options into <code>RQ_DASHBOARD_REDIS_URL</code> by using this pattern:
##### <code>redis+sentinel://[:password@]host:port[,host2:port2,...][/service_name[/db]][?param1=value1[&param2=value=2&...]]</code>