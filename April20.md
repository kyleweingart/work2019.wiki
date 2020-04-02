**April 1, 2020** 7.5 hours worked

1. continued working on the wind timing report.  I have a list of bugs and or fixes i'm attempting to work through.  Today I fixed the updatetoptext function to work on the correct active tab and add the correct selected include items.  I then fixed an issue where the active tab was not getting its data removed and or added correctly - the other tab was getting added etc. 

**April 1, 2020** 9 hours worked

1. more work on wind timing - went thru some bugs and fixed them. - error handling on failed request, error when you grabbed reports before having an active advisory, update button disable and enable, etc. 
2. spent a bit of time trying to figure out how to add a unique store instance for each view - eventually scrapped this as i was using an array created in the controller to create a cache for already requested data and started adding a advId field, etc and filtering through these instead.  Just had a thought - might be able to push the empty cache arrays to the view - and populate each cache in the view array? 