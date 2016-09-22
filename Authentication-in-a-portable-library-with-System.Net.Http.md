##Authentication in a portable library with System.Net.Http

If you want to access a server with authentication, for example `NTLM`, you can do so with the `HttpClient` from `System.Net.Http`.


    NetworkCredential netCred = new NetworkCredential(this.userName, this.password);
    
    using (var handler = new HttpClientHandler() { AllowAutoRedirect = false })
    using (var client = new HttpClient( handler))
    {
    	handler.Credentials = netCred;
    	var request = new HttpRequestMessage(HttpMethod.Get,useUrl);
    	request.Headers.Add("Connection", "keep-alive");
        HttpResponseMessage response = await client.SendAsync(request); 
    }
    

----------

**I am aware that the `using` blocks are not always the best solution, but currently its the way we do it.**

----------

There are three important points to have in mind:

1. Make sure that you use `NetworkCredential` and not `CredentialCache`.
	- This guaranties that the `HttpClient` does the handshaking.
2. Set `AllowAutoRedirect` to   `false`.
	- This guaranties that you are not redirected to the Login page.
3. Set the `Connection` header to `keep-alive`.
	- This maybe required for the handshaking.
4. Always use the three classes `HttpClientHandler`, `HttpClient` and `HttpRequestMessage`.
	- This makes the later fine tuning of the requests much easier. 



###Problems on UWP and Windows Phone 8.1###

On UWP and Windows Phone 8.1 there are bugs in `System.Net.Http.HttpClient`. So you may be forced to use `Windows.Web.Http.HttpClient`, but this is not available for portable class libraries.

See [Using HMS.Auth.Net.Client](Using-HMSClient) for a possible solution.
