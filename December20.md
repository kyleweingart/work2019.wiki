**December 1, 2020**

1. Fixed issues with reports bug - pushed new branch - and created a a pull request to merge the changes.  Unfortunately the build on AWS Dev did not take - there is still an issue with the rows drawing too far beneath the column headers.  This behaviour is only noticeable in the AWS dev instance - my dev instance in AWS looks as expected as does my local dev enviroment.  Not really sure why this would be happening. 

**December 2 and 3, 2020**

1. After researching (and this took a long time) because the bug was very innocuous i finally solved the issue with the rows drawing too far beneath the column header. This was happening due to a small change in the css with the map extent pull request (it was affecting this unrelated pull request) - which was why different environments had the bug (they had the map extent changes) and others did not (no map extent changes)

2. After finding the error I fixed it and resubmitted the pull requests, etc. 

**December 7, 2020**

1. Did a code review of all of Adels time changes. Looked at the TOA wind timing graphics, etc. 

