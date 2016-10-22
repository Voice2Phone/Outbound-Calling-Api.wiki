The following API enables you to get information about a call

## Request
<pre>
GET https://api.voice2phone.com/call/{callId}
</pre>

## Header
<pre>
Authorization: Your API key 
</pre>

## Response
HTTP Status Code: 200 OK

## Fields
<table>
<tr>
<th>Name</th>
<th>Description</th>
</tr>

<tr>
<td>
Status
</td>
<td>
The call status (Not started, Calling, Answered, Touch-key pressed, Failed, Not answered)
</td>
</tr>
<tr>
<td>
CreatedDateUtc
</td>
<td>
	UTC time when the call was placed.
</td>
</tr>

<tr>
<td>
UpdatedDateUtc
</td>
<td>
UTC time when the call status was updated.
</td>
</tr>

<tr>
<td>
Dtmf
</td>

<td>
Pressed touch-key.
</td>
</tr>




</table>