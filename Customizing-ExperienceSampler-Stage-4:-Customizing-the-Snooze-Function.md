<h2>How to customize the snooze feature in ExperienceSampler</h2>

<p>In this stage, we will customize several functions. This stage will also introduce you to the notification scheduling function, which we will use
more in the next stage. If you do not want to include a snooze function, we would still highly recommend that you read over this page to begin to familiarize
yourself with the notification scheduling function and be aware of the lines of code that should remain commented out. </p>

<h3>recordResponse function</h3>
<p>The <strong>recordResponse</strong> function is the first function that needs to be customized. First find the following line: <br />

```
else if (count == SNOOZEQ && response == X) {app.renderLastPage(lastPage[Y], count);}
```

where <br />
<strong>X</strong> is the response value associated with the participant choosing to snooze the app.<br />
<strong>Y</strong> is the index number of the end-of-questionnaire message that you would like to display when the participant chooses to snooze the app. <br />
The default for this line based on the template should be: <br />
```
else if (count == SNOOZEQ && response == 0) {app.renderLastPage(lastPage[1], count);}
```

</p>

<h3>renderLastPage function</h3>
<p>This function specifies the appearance of the last page screen, schedules the snooze notification if the app is on the snooze question, and sends the data to the server. We have called this function several times before when we customized the question logic for the questionnaire in Stage 3. <br /><br />
To specify when to call the snooze scheduling function (<strong>app.snoozeNotif();</strong>), you simply have to customize the following line: <br />

```
renderLastPage: function(pageData, question_index) {
$("#question").html(Mustache.render(lastPageTmpl, pageData));
if ( question_index == X ) {
app.snoozeNotif();
localStore.snoozed = Y;
}
app.saveDataLastPage();
},
```

where <br />
<strong>X</strong> is the index number of the snooze question. <br />
<strong>Y</strong> is the response value associated with the participant choosing to snooze the app.<br />
</p>
<h3>snoozeNotif function</h3>

<p>To customize the properties the snooze notification, you will need to customize the <strong>snoozeNotif</strong> function: <br />

```
snoozeNotif: function() {
var now = new Date().getTime(), snoozeDate = new Date(now + X*1000);
var id = ‘notification id number’;
window.plugin.notification.local.add({
icon: 'name of icon to appear with notification (for Android)',
id: id,
message: 'message to be shown to participants in notification’,
autoCancel: true,
date: snoozeDate,
});
}
```

where<br />
<strong>X</strong> is the number of seconds that will elapse between the time participants press snooze and when the snooze reminder will fire (e.g., 600 for 10 minutes). <br /><br />
Thus, the <strong>snoozeDate</strong> variable represents the time when the snooze notification will be fired. This value is multiplied by 1000 because the local notification plugin we used calculates time in milliseconds. <br /><br />
For more information about the other properties, see <a href="https://github.com/katzer/cordova-plugin-local-notifications/blob/master/README.md">katzer's README</a>.
</p>

<h3>sampleParticipant Function</h3>
<p>This function allows you to specify a <strong>lockout period</strong>. This provides participants with some flexibility to multitask while completing the questionnaire.<br /><br />
The <strong>lockout period</strong> is the amount of time that has to elapse before the participants have to restart the questionnaire. For example, in our study we specified a lockout period of 10 minutes.
This means that if a participant was in the process of completing our questionnaire and exited the app to answer a text message they received, they could pick up where they left off in the questionnaire if they return to the app
within 10 minutes of exiting the app. But if the participant returns to the app after 11 minutes have passed, he or she would have to restart the questionnaire. <br /><br />
The <strong>lockout period</strong> is also the minimum amount of time between sets of responses. That is, if the lockout period is set for 10 minutes, participants must wait
10 minutes after finishing the questionnaire to do another questionnaire. This allows you to prevent participants from hoarding questionnaires. </p>
You can specify these time periods separately with additional conditional statements: <br />

```
sampleParticipant: function() {
var current_moment = new Date();
var current_time = current_moment.getTime();
if ((current_time - localStore.pause_time) > X){
localStore.snoozed = Y;
app.renderQuestion(0);
}
if (localStore.snoozed == Z) {
	localStore.snoozed = Y;
	app.renderQuestion(B);
	}
	app.saveData();
}, 
```

where <br />
<strong>X</strong> is the lockout period in milliseconds (e.g., 10 minutes is 600 000 ms)<br />
<strong>Y</strong> is the snooze question response value associated with choosing <strong>NOT</strong> to snooze the app<br />
<strong>0</strong> in the <strong>app.renderQuestion</strong> function indicates that the app should start at the beginning of the survey. If the app should start at a different question, you can change the value to the index number that corresponds with the question that should appear.</p>
<p>Now you're ready to move on to customizing your signalling schedule!</p>