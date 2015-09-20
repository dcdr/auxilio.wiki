<p><strong>Use Case:</strong> Notify Volunteer of Event/Event Changes<br/><br/>

<strong>Primary Actor:</strong> System<br/><br/>

<strong>Secondary Actors:</strong> Volunteer 1<br/><br/>

<strong>Goal:</strong> The system needs to notify Volunteer 1 about an upcoming event.<br/><br/>

<strong>Preconditions:</strong> <br/>
<ol>
<li>Volunteer 1 has an email.</li>
<li>Volunteer 1 has an account.</li>
<li>Volunteer 1 is already signed up for an event.</li>
<li>Volunteer 1 has signed up for email notifications.</li>
<li>The system has a "no reply" email account.</li>
</ol>
<br/><br/>

<strong>Steps:</strong> <br/>
<ol>
<li>The event Volunteer 1 is signed up for is one week away.</li>
<li>The system sees this and finds Volunteer 1's email.</li>
<li>The system writes an automated email at 12:00 a.m. telling Volunteer 1 <br/> "Hello [insert Volunteer 1's profile name], <br/> The [insert event name] on [insert event date] that you are signed up for is one week away. If you cannot make the event, please find a replacement as soon as possible.<br/>
Thank you,<br/>
The Auxilio Team</li>
<li>The event Volunteer 1 is signed up for is 3 days away.</li>
<li>The system writes an automated email telling Volunteer 1 <br/> "Hello [insert Volunteer 1's profile name], <br/> The [insert event name] on [insert event date] that you are signed up for is 3 days. If you cannot make the event, please find a replacement AS SOON AS POSSIBLE.<br/>
Thank you,<br/>
The Auxilio Team</li>
<li>The event Volunteer 1 is signed up for is today.</li>
<li>The system writes an automated email telling Volunteer 1 <br/> "Hello [insert Volunteer 1's profile name], <br/> The [insert event name] on [insert event date] that you are signed up for is <strong>TODAY!</strong> If you cannot make the event, please notify the host of the event and/or contact another who might be available on such short notice.<br/>
Thank you,<br/>
The Auxilio Team</li>
</ol><br/><br/>
 
<strong>Extension:</strong> Invalid Email Address<br/><br/>

<strong>Steps to replace: </strong> 3-7<br/><br/>

<strong>Steps:</strong> 
<ol>
<li>Email cannot be sent due to an invalid email address.</li>
<li>System does not try to resend notification.</li>
</ol><br/><br/>
 </p>
