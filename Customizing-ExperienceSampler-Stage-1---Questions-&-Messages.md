## How to customize Experience Sampler with your own questions and end-of-questionnaire messages

We will use JSON (JavaScript Object Notation) to store survey questions, end-of-questionnaire messages, and participant setup questions. <br />

### Customizing Questions
ExperienceSampler can currently support 9 question formats: descriptive text (i.e., instructions), multiple choice, rating scale, checklist, sliding scale, open-ended text, time picker, date picker, and date and time picker. <br /><br />
For each question, you will need to specify values for at least <strong>3</strong> of the 6 customization variables:
<ul>
<li><strong>"type"</strong>: this stores the question format. <br />It can be assigned 1 of 9 values: 
<ul><b>
<li>instructions</li> 
<li>mult1</li> 
<li>mult2</li> 
<li>checklist</li> 
<li>slider</li> 
<li>text</li> 
<li>timePicker</li> 
<li>datePicker</li> 
<li>dateAndTimePicker</li>
</b></ul></li>
<li><strong>"variableName"</strong>: the name of the question that should contain no spaces similar to variable names used in SPSS</li>
<li><strong>"questionPrompt"</strong>: the actual wording of the question to be presented to participants</li>
</ul>
<ul>The other 3 customization variables are:
<li><strong>"minResponse"</strong>: the lowest numerical value on the rating scale (e.g., 1 on e.g., 1 on a scale ranging from 1 to 7), or 1 for the first option in a multiple-choice question. Values can also range from positive to negative values (e.g., -3 to +3)</li>
<li><strong>"maxResponse"</strong>: the highest numerical value on the rating scale (e.g., 7 on a scale ranging from 1 to 7), or the total number of options (e.g., 10 options, makes the maxResponse value 10). The script will automatically increment values starting from the minResponse value so that each button is one unit higher than the previous until it reaches the maxResponse value</li>
<li><strong>"labels"</strong>: the labels that participants see for each response. There should a label for every value on your scale or option in your multiple-choice question  (i.e., if you have seven points on your scale, there should be seven label lines).</li>
</ul>
<h4>Instruction and Descriptive Text</h4>
These questions require values for <b>3</b> customization variables:
<ul>
<li><strong>"type"</strong>: <strong>"instructions"</strong></li>
<li><strong>"variableName"</strong>:"variableName"</li>
<li><strong>"questionPrompt"</strong>: "Input your instructions or descriptive text here"</li>
</ul>
<p>These questions are written in this format: <br \>

```
var surveyQuestions = [
     {
     "type":"instructions",
     "variableName": "the name of the question that should contain no spaces similar to variable names used in SPSS",
     "questionPrompt": "Instructions or descriptive text wording",  
     },
```
Below is an example of an instruction screen: <br />

```
     {
     "type": "instructions", 
     "variableName": "generalInstructions",
     "questionPrompt": "On the following screens, we will be asking you questions about your experiences since we last beeped you.",
     },
```

</p>

<h4>Rating-Scale Items, Multiple Choice Questions, and Checklist Questions</h4>
These questions require values for all <strong>6</strong> customization variables:
<ul>
<li><strong>"type"</strong>:<strong>"mult1"</strong> (for multiple choice questions and ascending rating scale items)</li>
<li>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OR <strong>"mult2"</strong>(for descending rating scale items. That is positive numbers on top and negative numbers on the bottom)</li>
<li>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;OR<strong>"checklist"</strong>(for checklist questions)</li> </li>
<li><strong>"variableName"</strong>: "the name of the question that should contain no spaces similar to variable names used in SPSS"</li>
<li><strong>"questionPrompt"</strong>: "the actual wording of the question to be presented to participants"</li>
<li><strong>"minResponse"</strong>: the lowest numerical value on the rating scale (e.g., 1 on e.g., 1 on a scale ranging from 1 to 7), or 1 for the first option in a multiple-choice question. Values can also range from positive to negative values (e.g., -3 to +3)</li>
<li><strong>"maxResponse"</strong>: the highest numerical value on the rating scale (e.g., 7 on a scale ranging from 1 to 7), or the total number of options in a multiple-choice question. The script will automatically increment values starting from the minResponse value so that each button is one unit higher than the previous until it reaches the maxResponse value</li>
<li><strong>"labels"</strong>: the labels that participants see for each response. There should a label for every value on your scale or option in your multiple-choice question  (i.e., if you have seven points on your scale, there should be seven label lines).</li>
</ul>
<p>These questions are written in this format: <br \>

```
	/*1*/ 
	{	
          "type": "mult1", 
          "variableName": "variableName", 
          "questionPrompt": "Exact question wording",  
          "minResponse": minimum numerical value of scale or multiple choice option,  
          "maxResponse": maximum numerical value of scale or multiple choice option,  
          "labels": [ 
		{"label": "label for minimum numerical value of scale or first option for multiple-choice questions"}, 
		… 
		{"label": "label for maximum numerical value of scale or last option for multiple-choice questions"} 
		], 
	}, 
	/*2*/ 
	{	
          "type": "mult2", 
          "variableName": "variableName", 
          "questionPrompt": "Exact question wording",  
          "minResponse": minimum numerical value of scale or multiple choice option,  
          "maxResponse": maximum numerical value of scale or multiple choice option,  
          "labels": [ 
		{label: "label for maximum numerical value of scale"}, 
		… 
		{label: "label for minimum numerical value of scale"} 
		], 
	}, 
	/*3*/ 
	{	
          "type": "checklist", 
          "variableName": "variableName", 
          "questionPrompt": "Exact question wording",  
          "minResponse": minimum numerical value of checklist option,  
          "maxResponse": maximum numerical value of checklist option,  
          "labels": [ 
		{"label": "label for minimum numerical value of first option for checklist"}, 
		… 
		{"label": "label for maximum numerical value of last option for checklist"} 
		], 
	},
```
Below is an example of an ascending scale question:
```
	{ 
		"type": "mult1",
		"variableName": "closeness", 
		"questionPrompt": "How close do you feel to this person?", 
		"minResponse": 0,
		"maxResponse": 6,
		"labels": [
		{"label": "0 Not at all close"},
			{"label": "1"},
			{"label": "2"},
			{"label": "3"},
			{"label": "4"},
			{"label": "5"},
			{"label": "6 Very close"}
	]
	},
```
Below is an example of a multiple choice question: 
```
	{
		"type": "mult1",
		"variableName": "experienceConflict",
		"questionPrompt": "Did you experience any conflicts since the last time you completed the survey?",
		"minResponse": 0,
		"maxResponse": 1,
		"labels": [
			{"label": "No"},
			{"label": "Yes"}
		]
	},
```
Below is an example of a descending rating scale item: 
```
	{
		"type": "mult2",
		"variableName": "mood",
		"questionPrompt": "Please indicate how you feel right now.",
		"minResponse": -3,
		"maxResponse": 3,
		"labels": [
			{"label": "+3 Very positive"},
			{"label": "+2 Somewhat positive"},
			{"label": "+1 A little positive"},
			{"label": "0 Neutral"},
			{"label": "-1 A little negative"},
			{"label": "-2 Somewhat negative"},
			{"label": "-3 Very negative"}
		]
	},
```
Below is an example of a checklist item: 
```
	{
		"type": "checklist",
		"variableName": "typeOfSupport",
		"questionPrompt": "Please tell us what kind of support this person provided. Please select as many as applicable.",
		"minResponse": 1,
		"maxResponse": 4,
		"labels": [
			{"label": "Emotional support (e.g., listened to you, cheered you up)"},
			{"label": "Esteem support (e.g., encouraged you, boosted your confidence)"},
			{"label": "Informational support (e.g., gave you advice, offered ideas and suggestions)"},
			{"label": "Tangible support (e.g., helped you with tasks)"},  
		]
	},
```
</p>
<h4>Sliding Scale Items</h4>
<p>Sliding scale items can only range from 0 to 100</p>
These questions require values for <strong>5</strong> variables:
<ul>
<li><strong>"type"</strong>:<strong>"slider"</strong></li>
<li><strong>"variableName"</strong>: "the name of the question that should contain no spaces similar to variable names used in SPSS"</li>
<li><strong>"questionPrompt"</strong>: "the actual wording of the question to be presented to participants"</li>
<li><strong>"minResponse"</strong>: 0</li>
<li><strong>"maxResponse"</strong>: 100</li></ul>
<p>These questions are written in this format: <br \>

```
	{	
		"type": "slider", 
		"variableName": "variableName", 
		"questionPrompt": "Exact question wording",  
		"minResponse": minimum numerical value of scale or multiple choice option,  
		"maxResponse": maximum numerical value of scale or multiple choice option,  
	}, 
```
Below is an example of a sliding scale item: <br />
```
 	{
		"type": "slider",
		"variableName": "stressThermometer",
		"questionPrompt": "Please indicate the amount of stress you are experiencing at the moment by moving the slider up or down. 0
		means you are experiencing no stress and 100 means you are experiencing the highest amount of stress. You can see the value to the
		right of the slider.",
		"minResponse": 0,
		"maxResponse": 100,
	},
```
</p>