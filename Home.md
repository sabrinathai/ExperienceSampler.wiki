<strong> **** DISCLAIMER: This wiki is still a work in progress. For missing pages, please refer to the original tutorial on the ExperienceSampler website. **** </strong>

Welcome to the ExperienceSampler wiki!

<p>In this Experience Sampler customization tutorial, we will show you how to customize Experience Sampler's functions to meet your study needs. <br /><br />
After you've created your own Cordova app (see <a href="https://github.com/sabrinathai/ExperienceSampler/wiki/Creating-Your-Cordova-App">here</a> for instructions on how to create your own Cordova app), all the changes you will make are to the JavaScript file in the <strong>www folder you see when you open your app folder</strong>. Click <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/ExperienceSampler%20Template%20Files/ExperienceSampler%20Template%20files%20for%20Android/js/index.js" target="blank_">here</a> for the Android JavaScript file and <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/ExperienceSampler%20Template%20Files/ExperienceSampler%20Template%20files%20for%20iOS/js/index.js" target="blank_">here</a> for the iOS JavaScript file. <strong>Do <u>NOT</u> edit the www folder that is <u>inside</u> the platform > android or platform > ios folder.</strong> 

When you run the `cordova run` or `cordova build` commands, cordova will copy the files from the www folder into the www folder in the platform > android or platform >ios folder. <br /><br />
In the HTML file, the only lines you need to be edit are <strong>lines 61-62</strong>; you just have to copy and paste the URL of your data collector in these lines. You can change the <a href="https://github.com/sabrinathai/ExperienceSampler/blob/master/ExperienceSampler%20Template%20Files/ExperienceSampler%20Template%20files%20for%20iOS/css/index.css" target="blank_">CSS</a> file if you want to change the appearance of the app.
(Please see this <a href="http://www.w3schools.com/css/" target="blank_">W3School's tutorial</a> about CSS). <br /><br />
We have divided the customization procedure into five stages (see below). After completing each customization stage,
you should test the code using the appropriate emulator. By dividing the customization process into stages, you will be able to identify errors in the code more easily. The functions included in each stage will also increase in difficulty; thus, the stages also scaffold the programming process, making it easier for people with no programming experience to become accustomed to the app development process. To help you move through the stages, we have noted which functions or parts of the function are used in which stages and have commented out the code that is not needed. You should uncomment parts of the JavaScript code as you progress through the stages. JavaScript comments are preceded by <strong>//</strong>. Blocks of code or specific parts of a line of code that are commented out are preceded by <strong>/*</strong> and end with <strong>*/</strong>. To uncomment the code, remove the comment indicators (i.e., <strong>//</strong> and <strong>/* */</strong>). If you are using a text editor designed specifically for programming or an IDE, you should look for a commenting/uncommenting command. </p>

<h2><a href="https://github.com/sabrinathai/ExperienceSampler/wiki/Customizing-ExperienceSampler-Stage-1:--Questions-&-Messages">Stage 1 - Questions and Messages</a></h2>
<p>Learn how to customize your survey questions, end-of-questionnaire messages, and participant setup questions.</p>

<h2><a href="">Testing the App - NOT YET AVAILABLE</a></h2>
<p>It's important to test your app after each customization stage. Learn how to test your app on a smartphone emulator.</p>

<h2><a href="https://github.com/sabrinathai/ExperienceSampler/wiki/Customizing-ExperienceSampler-Stage-2:-Saving-Your-Data">Stage 2 - Saving the Data</a></h2>
<p>In this stage, you'll learn how to set up your server and app to save your questionnaire data.</p>

<h2><a href="https://github.com/sabrinathai/ExperienceSampler/wiki/Customizing-ExperienceSampler-Stage-3:-Specifying-Question-Logic-and-Piped-Text">Stage 3 - Advanced Survey Features</a></h2>
<p>In this stage, you'll learn how to implement skip logic, question branching, and piped text for your questionnaire.</p>

<h2><a href="https://github.com/sabrinathai/ExperienceSampler/wiki/Customizing-ExperienceSampler-Stage-4:-Customizing-the-Snooze-Function">Stage 4 - Snooze Function</a></h2>
<p>Implement a snooze function to remind participants to complete questionnaires at a later time if they are currently busy.</p>

<h2><a href="">Stage 5 - Scheduling Notifications - NOT YET AVAILABLE</a></h2>
<p>Schedule your signals for either a signal-contingent design (with random or fixed intervals) or an interval-contingent design.</p>
