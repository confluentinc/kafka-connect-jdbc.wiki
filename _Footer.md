**Hello, **
        **I've been studying your Kafka connect jdbc connector project recently, and I've met some confusing problems. I can't find a solution in Google. So I'm looking for help from you.  I'm very grateful if you can answer me. **
        **When I was configuring Kafka connect jdbc, when I synchronize new data in one table, I successfully synchronized it , but when I wanted to synchronize the entire database, I found some configuration really confused me, so I just try to synchronize two tables first, so I configure it in sink properties as follows: **

name=mysql-sink-test
connector.class=io.confluent.connect.jdbc.JdbcSinkConnector
tasks.max=1
topics=mysql-kafka-person,mysql-kafka-test2
connection.url=jdbc:mysql://x.x.x.x:0/x?user=x&password=x
auto.create=false
insert.mode=upsert
pk.mode = record_value
pk.fields = pid
table.name.format=kafkaperson,test2kafka


**in this configuration, <topics> configuration option, I understand that should be consistent with the source configuration. Source produces several topics which need to be matched in sink configuration. **
**Errors did not occur here. <pk. fields> also doubts me, not to talk about it temporary . But this, <table. name. format> configuration really let me down, it seems that the sink configuration can only synchronize one table, is that so? Because I thought I can write the names of two tables, but it just looking for this table like this:**
_<_
_INFO Using MySql dialect table "kafkaperson,test2kafka" absent (io.confluent.connect.jdbc.dialect.MySqlDatabaseDialect:500)_
_[2019-06-06 15:34:36,307] ERROR WorkerSinkTask{id=mysql-sink-test-0} Task threw an uncaught and unrecoverable exception. Task is being killed and will not recover until manually restarted. (org.apache.kafka.connect.runtime.WorkerSinkTask:584)_
_org.apache.kafka.connect.errors.ConnectException: Table "kafkaperson,test2kafka" is missing and auto-creation is disabled_
_>_
**I want to confirm that  does sink terminal can only synchronize just one table? The configuration of <pk. fields> seems to confirm this too.**
**I also can not find about this at docs in https://docs.confluent.io, so I send this mail to you.**
**I hope you can give me a negative answer and tell me that my configuration is wrong. **
**Thank you. Have a nice day!**