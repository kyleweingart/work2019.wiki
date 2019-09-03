**September 3, 2019**

1. Trying to fix data source for psurge - requires building consumer code on the backend (hvx-src-server) with Java.  
2. Spent most of the day trying to understand the exisiting code so that i can amend it to work with new data source. 
3. Unfortunately- new format and old methods do not seem like they will work together. 
4. Spent a lot of time doing new builds on the backend with mvn clean install - then taking the new psurge consumer that was created during the build and replacing it - then changing the consumer.properties file - then restarting tomcat and looking at the log files 
5. I created a bunch of new logs and a few new functions trying to create new fileSources, etc. 