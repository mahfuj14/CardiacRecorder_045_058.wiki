<p><h2>Learning Objectives</h2><br>
&bull; Solve a problem by constructing a simple, interactive application using Android and Java.<br>
&bull; Document an object-oriented design in Unified Modeling Language (UML).<br>
&bull; UI design mockup by designing the activity screens of your app in advance.<br>
&bull; Work collaboratively using git and GitHub.<br>
&bull; Create Documentation using Javadoc and host it using github.io<br>
&bull; Create documentation and user guide using README file and GitHub Wiki<br>
&bull; Write unit tests and intent tests to do rigorous checking of your code and UI.<br>
&bull; Continuous integration using Travis CI with GitHub.</p>
<h2>Problem Description</h2>
<p>
Consider the situation of someone who needs to monitor their blood pressure and heart rate data.
Make a simple, attractive, intuitive, Android mobile app to track this data. Let us call this app:
<b>CardiacRecorder</b>
</p>
<h3>Specifically, each measurement has the following fields:</h3>
<ul>
    <li>date measured (presented in dd-mm-yyyy format)</li>
    <li>time measured (presented in hh:mm format)</li>
    <li>systolic pressure in mm Hg (non-negative integer)</li>
    <li>diastolic pressure in mm Hg (non-negative integer)</li>
    <li>heart rate in beats per minute (non-negative integer)</li>
    <li>comment (textual, up to 20 characters)</li>
</ul>
<p>Only the comment field may be left blank for a measurement.</p>
<h3>The app should allow the user to:</h3>
<ul>
    <li>show a list of measurements.</li>
    <li>add a new measurement (which always appends to the bottom end of the list).</li>
    <li>view and edit the details of an existing measurement.</li>
    <li>delete a measurement.</li>
    <li>see unusual blood pressures highlighted or flagged.</li>
    <li>comment (textual, up to 20 characters)</li>
</ul>
<p>Normal pressures are systolic between <b>90</b> and <b>140</b> and diastolic between <b>60</b> and <b>90</b>.</p>
<p>The list need not show all the information for a measurement if space is limited. Minimally, each record in the list should show the date, systolic pressure, diastolic pressure, and heart rate.</p>
<p><b>The app must assist the user in proper data entry.</b> For example, use appropriate user interface controls to enforce particular data types and avoid illegal values.</p>
<p>The app must be persistent. That is, exiting and fully stopping the app should not lose data. <b>Therefore, you need to store the data offline or online.</b></p>
<p><b>You can use a splash screen to decorate your app.</b>
</p>

Thank You For Your Time