
input {
  file {
    type => "gamelogs"
	codec => plain {
      charset => "GB2312"
    }
    path => "/home/hadoop/gamelog/basedir/*/*.txt"
    sincedb_path =>"/home/hadoop/elk/logstash-2.3.1/conf/.sincedb"
    discover_interval => 5
    start_position => "beginning"
  }

  file {
    type => "accesslogs"
	codec => plain {
      charset => "UTF-8"
    }
    path => "/home/hadoop/accesslog/track.log"
    sincedb_path =>"/home/hadoop/elk/logstash-2.3.1/conf/.sincedb"
    discover_interval => 5
    start_position => "beginning"
  }
}

output {
    if [type]=="gamelogs"{
      kafka {
	     topic_id => "gamelog"
	     codec => plain {
         format => "%{message}"
		 charset => "GB2312"
         }
       bootstrap_servers => "hadoop1:9092,hadoop2:9092,hadoop3:9092"
     }
    }
    
    if [type]=="accesslogs"{
      kafka {
	  topic_id => "accesslog"
	  codec => plain {
        format => "%{message}"
		charset => "UTF-8"
        }
      bootstrap_servers => "hadoop1:9092,hadoop2:9092,hadoop3:9092"
     }
    }
    
}
