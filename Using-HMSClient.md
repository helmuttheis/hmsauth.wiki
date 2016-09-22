## Using HMS.Auth.Net.Client
On UWP and Windows Phone 8.1 there are bugs in `System.Net.Http.HttpClient`. So you are forced to use `Windows.Net.Http.HttpClient`, but this is not available for portable class libraries.

One solution for this problem is to write a wrapper, that performs the following steps:

1.	convert a System.NET request to a Windows.NET request
2.	execute the Windows.Net request
3.	convert the Windows.Net response to a System.Net response

This is what the class HMS.Auth.Net.Client does. It just implements one function:

    public Task<System.Net.Http.HttpResponseMessage> SendAsyncX(
												System.Net.Http.HttpRequestMessage request, 
												System.Net.Http.HttpClientHandler handler);
    

Note that you have to pass in the handler as well, since we have to get the credentials.
You may only specify `System.Net.NetworkCredential`. If you use `System.Net.CredentialCache` the function will though an exception.