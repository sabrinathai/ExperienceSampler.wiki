## How to specify question branching, skip logic, and piped text in Experience Sampler

<p>To specify question logic, you will need to uncomment the second portion of the <strong>recordResponse</strong> function.</p>

<h3>Question Branching</h3>
<p>To implement question branching, you need to create a variable that records the response to the question that determines which branch of the questionnaire participants get. For example, if participants get one set of questions if they experience a particular event and another set of questions if they don't experience that event, you may want to name your variable <strong>phenomenonPresence</strong>. We make the <strong>response</strong> to the question asking about whether participants experienced this event equal to <strong>phenomenonPresence</strong>.<br />
For example, if we are interested in whether participants made a social comparison, and the social comparison question is the first question (i.e., question index =0), this is what the code would look like<br />

```
if (count == 0) {comparisonResponse = response;}
```
In this example, <strong>comparisonResponse</strong> is our equivalent of <strong>phenomenonPresence</strong>.<br />
The point where the questionnaire splits into its two or more branches does not have to occur immediately after you ask the question that determines which branch participants complete. That is, in our example, the branching does not have to occur for the next question, it can occur after question 10 or question 5.<br />
At the point where you want the questionnaire to split, you will have to customize the following two lines of code: <br />
```
else if (count == X && phenomenonPresence == Y){app.renderQuestion(A);}
else if (count == X && phenomenonPresence == Z){app.renderQuestion(B);}
```
where <br />
<strong>X</strong> is the question index of the question before the questionnaire branches (again, this does not need to be the question that asks participants to indicate whether the event occurred or not).<br />
<strong>Y</strong> is the response value that indicates that the event was present <br />
<strong>Z</strong> is the response value that indicates that the event was absent <br />
<strong>A</strong> is the question index of the question that the app should skip to if the event was present<br />
<strong>B</strong> is the question index of the question that the app should skip to if the event was absent<br />

<h3>Skip Logic</h3>
<p>A similar format is used to specify question logic in the <strong>recordResponse</strong> function, except instead of
<strong>phenomenonPresence</strong>, these lines use the <strong>response</strong> variable. The <strong>response</strong> variable specifies which response value or values need to be selected in order for a certain question to be shown. For example, if you have an "other" option in your multiple choice question that you would like participants to specify, you can do so like this: <br />

```
else if (count == X & response < Y){app.renderQuestion(Z);}
else if (count == X && response == Y){app.renderQuestion(A);}
```

where <br />
<strong>X</strong> is the question index of the question <br />
<strong>Y</strong> is the response value associated with the "other" option <br />
<strong>Z</strong> is the question index of the question that the questionnaire should skip to if "other" is <strong>NOT</strong> chosen <br />
<strong>A</strong> is the question index of the question that the app should skip to so participants can specify what they meant by "other"<br /></p>

## PUT EXAMPLE OF SKIP LOGIC HERE


<h4>Skip Logic for Checklist Questions</h4>
<p>The response for a checklist question is saved as a string of the list of the responses selected. To implement skip logic for checklist responses, you will need to use the <b>indexOf</b> function to determine whether the response option is in the string of responses selected. The <strong>indexOf</strong> tells you the position of a specific value in a string with 0 being the first position, 1 being the second position, and so forth. <br />
If you want to display a question if a participant selected a specific response in the checklist, the <b>if</b> statement would look like this<br />

```
else if (count == X && response.indexOf("Y")>=0){app.renderQuestion(Z);}
```           

where <br />
<strong>X</strong> is the question index of the question <br />
<strong>Y</strong> is the response value selected <br />
<strong>Z</strong> is the question index of the question that the app should go to if this response is selected<br />
The statement `response.indexOf("Y")>=0` is telling ExperienceSampler to determine whether the response of interest is in the string of checklist responses selected.<br /><br />

Alternatively, you can display a question if the participant did <strong>NOT</strong> select a response by changing the value of `response.indexOf("Y")` from `>=0` to `===-1<`. For example, if your follow-up question is asking for more details about the participant's' interaction partner, and all the options in the checklist are about people except for one option, then this method is more efficient than including an if statement for each response selected in the checklist. That is, if you have 6 options in your checklist, you could write 1 if statement by setting the value of `indexOf` to `-1` instead of 5 if statements that each set the value of `indexOf` to `>=0`. The `indexOf` function interprets `===-1` to mean that specific value is <strong>NOT</strong> included in the string, so your if statement now looks like this <br />
```
else if (count == X && response.indexOf("Y")===-1){app.renderQuestion(Z);}
```
where <br />
<strong>X</strong> is the question index of the question <br />
<strong>Y</strong> is the response value that is <strong>NOT</strong> selected <br />
<strong>Z</strong> is the question index of the question that the app should go to if this response is <strong>NOT</strong> selected<br /></p>


<p>Finally, you can place the code needed to fade the current question out,<br/>

```
$("#question").fadeOut(400, function () {$("#question").html("");
```

in front of the `app.renderQuestion()` function inside each `else if` statements. This feature accompanies the fade-in feature in the `renderQuestion` function, and lets participants know that ExperienceSampler is advancing to the next question. You can choose to omit this, but we recommend including it because the fade-in feature is more aesthetically pleasing when its fade-out counterpart accompanies it. </p>

<h3>No Logic or Branching Specified?</h3>
<p>When no question logic or question branching is specified, the function will progress through the questions in the order in which they are entered into `surveyQuestion`. To ensure this occurs, you should uncomment the `else` in the second last line of the `recordResponse` function: <br />

```
/*else*/ if (count < surveyQuestions.length-1){app.renderQuestion(count+1);}
```

We commented out this <strong>else</strong> so that you could first test whether all your questions were being displayed in the correct format in Stage 1, but to implement question logic, this statement must be an "else if" statement.</p>

<h3>Specifying End-of-Questionnaire Messages</h3>
p>To specify which end-of-questionnaire message is shown <strong>after the participant setup questions</strong>, you can customize this line of the `recordResponse` function: <br />

```
if (count == -1){app.scheduleNotifs();app.renderLastPage(lastPage[X], count);app.scheduledNotifs();}
```

where <strong>X</strong> is the index number of the message from the `lastPage` variable. <br />
This line states that when the app gets to the last question of participant setup, it should schedule all notifications (which we will learn to do in Stage 5), then render the last page, and then list all the IDs of the notifications that have been scheduled.<br /></p>

<p>To specify which end-of-questionnaire message participants receive when they <strong>complete the entire questionnaire</strong>, you will have customize the last line of the <strong>recordResponse</strong> function: <br />

```
else {app.renderLastPage(lastPage[X], count);};
```
where <strong>X</strong> is the index number of the message from the <strong>lastPage</strong> variable. <br />
</p>

<h3>Piped Text</h3>
<p>To implement piped text, you will need to use a placeholder for your piped text in your actual question and choice wording. You will then need to tell ExperienceSampler with which response it should replace this placeholder. For example, you could be interested in learning more about a social interaction with one particular person, so you ask participants to input their interaction partner’s name as part of your questionnaire and you pipe this name into the subsequent questions and choices.</p>

<p>First, we will go over how to specify which response to replace the placeholder with, then we will explain how to pipe text into question wording, and then how to pipe text into choice wording.

<h4>Placeholder and Response</h4>
First, you will need a placeholder for the piped text. For example, if you want to pipe the interaction partner’s name into your question and choice wordings, you may want to use `NAME` as your placeholder.
You can place this placeholder anywhere you want the piped text to appear. You do this in `surveyQuestions`. If you want to pipe in more than one response, you will need a placeholder for each response you want to pipe.
Now you want to tell ExperienceSampler with which response it should replace this placeholder. <br/><br/>

First you have to declare a global variable for the response that you with which to replace the placeholder.
A global variable is a variable that all functions in ExperienceSampler can access. We want to declare this response as a global variable because several functions will need to use this variable, and we want all these functions to use the same variable. To make a variable global, you declare it outside of a function.
This is how all the functions know to use the same variable. In contrast, if you declare the variable inside a function, it is a local variable.
A local variable can only be used in the function in which it was declared. The variable is created when the function starts and deleted when the function ends.
You do not want this variable to disappear once one function finishes using it because then another function cannot use it. To learn more about local and global variables, please see <a href="http://www.w3schools.com/js/js_scope.asp" target="blank_">this W3Schools page</a>.

To declare the response variable, go to the section after the participant setup questions. You will see a few lines that all start with var, which will let ExperienceSampler know that you are declaring a variable not a function.  This is where we have been declaring all the global variables for ExperienceSampler. At the end of this block of code, you should
declare the global variable for your response variable. Going back to the name example, we can make this response variable be name:

```
var name
```

You may think that ExperienceSampler will confuse this variable with the placeholder, but it will not because all variables are case-sensitive. <br/><br/>
But we did not assign a value to this variable yet. To do this, you will need to use an `if` statement in the `recordResponse` function, just like when you implement skip logic.
This will be an `if` statement that you specify at the <b>very beginning of the block of conditional statements</b> in the `recordResponse` function. Place this `if` statement above the `if (count <= -1){uniqueRecord = currentQuestion}` statement.
<br/><br/>For this <b>if</b> statement, you want to tell ExperienceSampler that if it is on the question where the piped text is entered, it should assign the value of that response to the global variable.

For our example, let’s say the the index number of the question where you ask the participant to input the name of their interaction partner is <b>6</b>. Then the if statement will look like this:<br/>

```
if (count == 6){name = response;}
```

Now ExperienceSampler knows that the response the participant inputs for this question is the value it should assign to the name variable. <br/><br/>

<h4>Piped Text in Question Wording</h4>
Now we have to tell ExperienceSampler to replace all our placeholders with our piped text. Again, we do this using an `if` statement. Because we want to change the way our questions appear, we will put these if statement in the `renderQuestion` function. This statement should be placed after the `var questionPrompt = question.questionPrompt` line, but <u>before</u> the `question.questionText = Mustache.render…` line at the beginning of the `renderQuestion` function.

Now think about what the condition is and what we want ExperienceSampler to do when it encounters this condition: If ExperienceSampler encounters a question that contains our placeholder, we want it to replace it with our piped text.
<br/><br/>Returning to our name example, the first part of our `if` statement will be <br/>

```
if (questionPrompt.indexOf('NAME') >= 0)
```

The first part tells ExperienceSampler that it should search `questionPrompt`, the variable that represents the question wording, for our placeholder, `NAME`.
The `indexOf` function determines the questionPrompt contains our placeholder NAME.<br/>
If questionPrompt <b>does NOT</b> contain NAME, indexOf will be -1.<br/>
If questionPrompt <b>does</b> contain NAME, indexOf will be 0 or greater.<br/>
The value of indexOf indicates the position of NAME in questionPrompt. For example, if indexOf equals 0, that means NAME appears at the very beginning of questionPrompt. <br/><br/>
Now we tell ExperienceSampler what to do if it finds a questionPrompt that contains our placeholder. <br/>
We want ExperienceSampler to replace our placeholder with our response value. To do this, we use the `replace` function <br/>
The replace function takes two arguments: <b>the string it is finding</b> and the <b>new value</b>. <br/>
The new value in the replace function should be a string, which is a constant value. In our case, however, we want to replace our placeholder with a variable because the value changes depending on the response to our question.
To do this, we create a function that will return the value of our response variable. Going back to our example, this function would be <br/>

```
function replacer(){return name}
```

Together, the whole action ExperienceSampler perform if it finds a placeholder in the question wording for our example is <br/>

```
questionPrompt = questionPrompt.replace(‘NAME’, function replacer() {return name})
```

This statement says to replace the original questionPrompt with our new questionPrompt that replaces our placeholder, NAME, with the value of our response variable, name. Because we use the questionPrompt variable in this statement, we have to place it after the statement that declares the variable questionPrompt. We then want ExperienceSampler to display the question, which is why we place this statement before the next line, which renders it using Mustache.render.<br/><br/>

<h4>Piped Text in Choice Wording</h4>
Once you understand how to pipe text into question wording, it is very easy to pipe text into the choice wording. It is exactly the same, except for <u>two</u> differences.
<br/>For choice wording, instead of questionPrompt, we use <b>label</b>. So in our example, the piped text <b>if</b> statement becomes<br/>

```
if (label.indexOf(‘NAME’) >=0){label = label.replace(‘NAME’, function replacer() {return name})}
```
								
The other difference is <b>where we place this if statement</b>. If you will recall, we had to specify the type of question for each question in surveyQuestions.
We then tell ExperienceSampler how to render the format of the question in the renderQuestion function. The part of renderQuestion that does this is the section that
follows the questionPrompt render statement (i.e., `question.questionText = Mustache.render…`) and starts with `switch(question.type)`.
In this part of the function, you will see the various types of question (e.g., `case ‘checklist’:`).
The question types that you can pipe text into the choice wording are `mult1`, `mult2`, and `checklist`.
For these question types, you will place the if statement in the same place.<br/><br/>
First, determine which question types in your questionnaire will have piped text in the choice wording.
For our example, let’s say that there is piped text in the choices for checklist questions.
Next, locate the part of the `renderQuestion` function that displays your question type(s).
In our example, we will look for the part of the code the starts with `case ‘checklist’`; however, the same will apply for `mult1` and `mult2`.
Once you find the part of the function that displays your question type, look for the following statement: <br/>

```
var label = question.labels[label_count++].label
```

You will want to place your if statement after this statement, but <u>before</u> the `question.buttons += Mustache.render…` statement.<br/>
Notice that the placement of the choice wording piped text if statement is the same as the placement of the question wording piped text if statement.
It appears after the statement that declares the variable that represents the choice wording for the question (i.e., var label), which we use in our choice wording if statement. We then want ExperienceSampler to display our new choices, so we render it using Mustache.render. Now you have piped text in your choice wording.</p>

<p>Now you're ready to move on to implementing the snooze feature!</p>