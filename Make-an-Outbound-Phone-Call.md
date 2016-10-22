The following API enables you to make a single call to a landline phone or cell phone.
## Request
<pre>
POST https://api.voice2phone.com/call
</pre>

## Header
<pre>
Authorization: Your API key
Content-Type: application/json
</pre>

## Body

<pre>
{
    Phone:
    {
        "Number":"4252337837",
        "CountryCode":"US"
    },
    Message: "Hello World",
    
    Dtmf:
    {
        "1"     : "Thank you"
    }
}
  
</pre>

## Arguments
<table>
<tr>
<th>
Parameter</th>
<th>Description</th>
</tr>

<tr>
<td>
Phone.Number (mandatory)</td>
<td>The phone number to call. The phone number can be in local or international format.</td>
</tr>


<tr>
<td>
Phone.CountryCode (mandatory)</td>
<td>The ISO code A2 of the country. For example: US, CA, GB etc.</td>
</tr>


<tr>
<td>
Message (mandatory)</td>
<td>The text to be played during a call using text-to-speech engine.
The Voice2Phone Call API also supports the ability to insert your audio files to the message.
To do it, please use the following tag format: <your file name>. For example: Hello <john.wav></td>
</tr>

<tr>
<td>
Dtmf (optional)</td>
<td>Provides a mapping from a touch-key to a message.
The message is played during a call when the touch key is pressed.</td>
</tr>


</table>

## Response
HTTP Status Code: 200 OK
<pre>
{
    CallId : "54b16dd7-8e68-4a2a-973d-063e39a6998c"
}
</pre>