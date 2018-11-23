How to set up ExperienceSampler to save and send data to your server

<h3>Unique Key</h3>
<p>
To make it easier for you to identify which responses belong to a set, we have programmed the app to generate a unique key at the beginning of each set of responses. That is, each time the participant completes the survey, a new unique key is generated. If the participant briefly pauses in the middle of the survey but then resumes the survey, a new unique key is not generated. Instead, the app reuses the original unique key to ensure that the responses are still grouped together. But if the participant stops in the middle of the survey but does <strong>not</strong> resume it, the app will start from the beginning of the questionnaire and a new unique key will be generated. To ensure that the unique key is always a unique string of numbers, we used the time that participants started the questionnaire in <a href="http://en.wikipedia.org/wiki/Unix_time" target="blank_">Unix time</a> (also known as Epoch time).
This property will also allow you to sort your responses into chronological order because questionnaires completed at a later time will have larger unique key values.
</p>

<p>
The unique key is implemented the same way for both Android and iOS versions, so it has been programmed as a default feature.
</p>

<h4>You Can Never Test the Unique Key Too Much!</h4>
We advise you to test the unique key feature a lot before you start collecting data. The unique key helps you determine which responses belong to which questionnaire. If the unique key feature does not work properly, you will have to sort the responses later. Manually sorting the responses is a tedious, time-consuming, and error-prone process that we recommend avoiding. Moreover, we speak from personal experience. It really really sucks. <br/><br />
<b>Test Cases</b><br/>
You should test to see if a new unique key is generated each time you start a new questionnaire. If you are using the snooze feature, you should check that a new unique key is generated when the participant starts the questionnaire after snoozing
ExperienceSampler. Finally, if you have set the ExperienceSampler questionnaire to restart after a certain amount of time, test resuming ExperienceSampler when less than that amount of time has elapsed and when more than that amount of time has elapsed. For example, let's say you set the timeout period (that's what we'll call it) to be 10 minutes. You should test the unique key after leaving ExperiencerSampler and resuming after 9 minutes has passed. This first test situation should produce the same unique key. Then you should test the unique key after leaving ExperienceSampler and resuming after 11 minutes have passed. The test should restart the questionnaire and a new unique key should be generated
</p>

<h3>Storing the Data</h3>
<p>
There are two options for storing your data. You can either store your data using Google Spreadsheets or a server. We describe both options below. 
</p>
<h4>Google Option</h4>
<p>
A PDF file with instructions on how to implement the Google Data Collector and other ExperienceSampler Google Tools can be found <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/Implementing%20ExperienceSampler%20Google%20Tools.pdf" target="_blank">here</a>.<br />
You can also find everything on <a href="https://github.com/sabrinathai/ExperienceSampler/tree/master/Google-Script-Data-Collector" target="_blank">our ExperienceSampler Repository</a>.
The instructions are <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/Google-Script-Data-Collector/Instructions.md" target="_blank">here</a> and a copy of the script is <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/Google-Script-Data-Collector/DataCollector.gs" target="_blank">here</a>.
</p>

<h4>Server Option</h4>
<p>
You will need to set up a server for the app to send the data to. This can either be a computer in your lab that is set up to store data or an externally hosted server. <br />
On the <strong>server side</strong>, all you have to do is upload <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/data_collector.cgi" target="_blank">this PERL script</a> that tells the server that it will be receiving data. <br />
In the app, you simply need to specify the location (i.e., IP address or domain) that the app will be sending its data to whenever it is connected to the Internet in the <strong>url</strong> property of the
<strong>saveData</strong> and <strong>saveDataLastPage</strong> functions: <br />

```
	saveData:function() {
		var storage = JSON.stringify(localStore);
		var storage_save=JSON.parse(storage);	
		$.ajax({
			type: 'post',
			url: 'IP address or domain name/data_collector.cgi',
			data: storage_save,
			crossDomain: true,
			success: function (result) {
			var pid = localStore.participant_id, snoozed = localStore.snoozed;
			localStore.participant_id = pid;
			localStore.snoozed = snoozed;
			},
			error: function (request, error) {console.log(error;} 
		});
	}
```
The only difference between the <strong>saveData</strong> and <strong>saveDataLastPage</strong> functions is that participants will be notified whether their data was sent to the server successfully when the <strong>saveDataLastPage</strong> is called but not when the <strong>saveData</strong> function is called. This ensures that data is being sent to the server as often as possible to ensure that participant data files are as up-to-date as possible, but not annoy participants by notifying them every time their data is sent successfully.

We chose to notify participants when they would naturally expect to receive such confirmation: when they have completed their questionnaire.<br /><br />

For the <strong>Android</strong> version, you will need to add a timeout feature in order to use the Google Server option. This function will timeout if it is unable to successful send the data to Google, and then it will remind participants to resend the data at a later time. 

```
saveDataLastPage:function() {
	var storage = JSON.stringify(localStore);
	var storage_save=JSON.parse(storage);
    $.ajax({
           type: 'post',
           url: 'https://script.google.com/macros/s/AKfycbz4pXe1qVfEqgdqfbcxTHAbSU_6JNNctEoYHz4lkR8wj2OJTqFF/exec', 
           data: storage_save,
           crossDomain: true,
           timeout: 120000,
           success: function (result) {
           var pid = localStore.participant_id, snoozed = localStore.snoozed, uniqueKey = localStore.uniqueKey, pause_time=localStore.pause_time;
           localStore.clear();
           localStore.participant_id = pid;
           localStore.snoozed = snoozed;
           localStore.uniqueKey = uniqueKey;
           localStore.pause_time = pause_time;
           $("#question").html("<h3>Your responses have been recorded. Thank you for completing this survey.</h3>");
           },
           error: function (request, error, textstatus) {
                      if (textstatus === "timeout"){
                                 $("#question").html("<h3>It looks like the server is currently overloaded. Please try resending your data later. Click on the button below, and we'll remind you in 30 minutes to try sending your data again. If problems persist, please contact the researchers (experiencesindailylife@gmail.com).</h3><br><button>Set Data Sending Reminder</button>");
                                 $("#question button").click(function () {app.dataSendingNotif();localStore.snoozed=2;console.log("localStore.snoozed is " + localStore.snoozed);});    
           		}
                      else {
                      console.log(error);
                      $("#question").html("<h3>Please try resending data. If problems persist, please contact the researchers (email@email.com).</h3><br><button>Resend data</button>");
                      $("#question button").click(function () {app.saveDataLastPage();});    
                      }
           }
    });
},
```

</p>
<h5>ExperienceSampler HTML File</h5>
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Once you have set up your server or your Google database, you will need to add the URL of your server into the index.html file in your ExperienceSampler file. This will let ExperienceSampler know that your Data Collector has permission to access the data, and the Data Collector is not doing anything malicious. If you are using the Server option, you will only need to copy the server URL into the HTML file. This is the only change you have to make to the HTML file.
</p>
<p>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;First, open your index.html file in your <b>www</b> folder. You will see a line that contains <b>Content-Security-Policy</b>. In this line, you will add the additional property of <b>connect-src</b>, followed by the URL of your data collector. Your entire Content-Security-Policy should be: <br \>
<b>meta http-equiv="Content-Security-Policy" content="default-src 'self' 'unsafe-inline' 'unsafe-eval' data: gap: https://ssl.gstatic.com; style-src 'self' 'unsafe-inline'; media-src *; connect-src https://server URL"</b>
<br \><br \>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;where <b>server URL</b> is the URL of your server.
</p>

<h3>Telling ExperienceSampler App to Save the Data</h3>
<p>
In order to save the data to your new database, you need to uncomment the following lines in the <strong>recordResponse</strong> function:<br />

```
          if (count <= -1) {uniqueRecord = currentQuestion}
          else {uniqueRecord=uniqueKey + "_" + currentQuestion + "_" + year + "_" + month + "_" + day + "_" + hours + "_" + minutes + "_" + seconds + "_" + milliseconds;}
          localStore[uniqueRecord] = response;
```
</p>
<h3>Getting the Data</h3>
<h4>Server Option</h4>
<p>
The script on the server will generate a csv file for each participant. To access a specific participant's data, you should enter a URL with the following format: <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong>server address/participant_X_data.csv</strong><br />
where <br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<strong>server address</strong> is either the IP address of the domain address of the server<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;and <strong>X</strong> is the participant's ID number<br />
Now you can check whether your app is actually saving and sending your data correctly! When you actually collect data from participants, we recommend that you check that data files a data file is created for each participant once the participant has started the study to ensure that there is no error in the data saving functions on the app or the server.
</p>
<p>Now you're ready to move on to specifying question branching and skip logic!</p>