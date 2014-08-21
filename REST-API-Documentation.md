1. All queries are made using sending GET HTTPS requests to the server on ip=192.168.1.40 and port 9119 (i.e. https://192.168.1.40:9119)
2. Each call has to pass a token, verifying the user. (i.e. has a GET argument : &token=<token>)
3. To get a token you need to call: /auth?username=\<username\>&password=\<password\> the only query made without a token.
4. The following APIs are supported as of 21/08/14, 10:00 am:


4. To make client requests use /client URL and to make ap requests use /ap url. Apart from that the /count URL can be used to get occupancy information.
1. As of now data can be accessed in two ways: Last: Make query with uid, and a number n,which will return the last n logs in the database. URL: uid=<uid>&last=<n>
1. And From/To: Make a query with specified date and time. You have to specify a format which will be used to convert the date and time.
1. URL: uid=<uid>&from=2014-01-02-23:10:10&to=2014-01-02-23:10:15&format=yyyy-mm-dd-hh24:mi:ss
1. Look here at the to_timestamp function what how you can specify the format.
Examples:
Here is a standard way to use the api:
https://192.168.1.40:9119/auth?username=test&password=test
https://192.168.1.40:9119/uid?mac=<mac>&token=<token from last query>
https://192.168.1.40:9119/client?uid=<uid from last query>&last=10&token=<token>
OR
https://192.168.1.40:9119/client?uid=<uid from last query>&from=2014-05-01-01:01:01&to=2014-07-01-01:01:01&format=yyyy-mm-dd-hh24:mi:ss&token=<token>