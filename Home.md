Welcome to the Outbound Phone Calling Api wiki!

[Getting Started](https://github.com/Voice2Phone/Outbound-Calling-Api/wiki/Getting-Started)<br/>
[Authentication](https://github.com/Voice2Phone/Outbound-Calling-Api/wiki/Authentication)<br/>
[API Responses](https://github.com/Voice2Phone/Outbound-Calling-Api/wiki/API-Responses)<br/>
[Make an Outbound Phone Call](https://github.com/Voice2Phone/Outbound-Calling-Api/wiki/Make-an-Outbound-Phone-Call)<br/>
[Get Call Status](https://github.com/Voice2Phone/Outbound-Calling-Api/wiki/Call-API---Get-Call-Status)

<pre>
using System;
using System.Collections.Generic;
using System.Threading.Tasks;
using Voice2Phone.Api;
using Voice2Phone.Api.Responses;

namespace TestApp
{
    class Program
    {
        public static MakeCallResponse MakeCall(
            string secretKey, 
            string phone, 
            string country)
        {
            Dictionary<string, string> dtmf = new Dictionary<string, string>();
            dtmf.Add("1", "You have pressed one");
            dtmf.Add("2", "You have pressed two");

            var ret = 
                Client.MakeCallAsync(
                    secretKey, 
                    phone, 
                    country, 
                    "Please press one or two", 
                    dtmf);

            ret.Wait();
            

            return ret.Result;
        }

        public static  void PrintCallStatus(
            string secretKey, 
            Guid callId)
        {
            Task<GetStatusResponse>res = null;

            do
            {
                res =  Client.GetStatusAsync(secretKey, callId);

                res.Wait();
                

                if (res.Result.Status == System.Net.HttpStatusCode.OK)
                    Console.WriteLine(
                        string.Format("{0} {1}   {2}", 
                        res.Result.CallStatus, 
                        res.Result.CreatedDateUtc, 
                        res.Result.UpdatedDateUtc));
                else
                {
                    Console.WriteLine(string.Format("ERROR: {0}, {1}", res.Result.Status, res.Result.Message));
                    break;
                }

            } while (res != null && res.Result.CallStatus <= 1);
        }

        static  void Main(string[] args)
        {
            string yourSercretApiCode = "< Your Secret Api Key >";
            string yourPhone = "< Your Phone Number >";
            string yourCountryCode = "< Two letter country code >";
            
           var response =  MakeCall(
                yourSercretApiCode, 
                yourPhone, 
                yourCountryCode);


            if (response.Status == System.Net.HttpStatusCode.OK)
            {
                Console.WriteLine(string.Format("CallId is: {0}", response.CallId));
                PrintCallStatus(yourSercretApiCode,
                    response.CallId);
            }
            else           
                Console.WriteLine(string.Format("ERROR: {0}, {1}", response.Status, response.Message));
                
          
        }
    }
}
</pre>