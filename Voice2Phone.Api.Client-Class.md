The **Voice2Phone.Api.Client** class provides simple methods for making phone calls, and receiving phone call status using [Voice2Phone REST Phone Calling API](https://voice2phone.com/call-api)  in asynchronous blocking mode.

## Methods
<table>
<tr>
<td>
<pre>
MakeCallAsync(
            string secretApiKey, 
            string phoneNumber,
            string countryCode, 
            string message,
            Dictionary<string, string> dtmfs)
</pre>
</td>
<td>
Begins an asynchronous request for a phone call.
</td>
</tr>
<tr>
<td>
<pre>
GetStatusAsync( 
            string secretApiKey, 
            Guid callId)
</pre>
</td>
<td>Gets the status of the current call.</td>

</tr>
</table>

## Examples

The following code example places a new phone call using Voice2Phone REST API Client.