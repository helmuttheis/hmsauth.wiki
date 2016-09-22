## Using HMS.Auth.Net.Client

**This is a utility class for HMS.Auth. See the remark at the end for details.**

If you only want to read data (`HttpMethod.Get`) you may use `System.Net.Http.HttpClient`. This will work on all platforms, but not on WindowsPhone.

But if you need `HttpMethod.Put` or `HttpMethod.Post` on UWP as well, you will run into the bug described in 
[Win10SDKToolsIssues](https://social.msdn.microsoft.com/Forums/en-US/9e137127-e0e5-4aec-a7a9-d66f5b84c70b/rtm-known-issue-systemnethttphttpclient-or-httpwebrequest-class-usage-in-a-uwp-app-throws-a?forum=Win10SDKToolsIssues "Win10SDKToolsIssues").

On Windows Phone 8.1 there maybe the error:

`The Connection header is empty.` 

This forces you to switch over to `Windows.Web.Http.HttpClient`. But this is not available in portable libraries.



One solution for this problem is to write a wrapper, that performs the following steps:

1.	convert a `System.NET.Http` request to a `Windows.Web.Http` request
2.	execute the `Windows.Web.Http` request
3.	convert the `Windows.Web.Http` response to a `System.Net.Http` response

This is what the class `HMS.Auth.Net.Client` does. It just implements one function:

    public Task<System.Net.Http.HttpResponseMessage> SendAsyncX(
												System.Net.Http.HttpRequestMessage request, 
												System.Net.Http.HttpClientHandler handler);
    

Note that you have to pass in the handler as well, since we have to get the credentials.
You may only specify `System.Net.NetworkCredential`. If you use `System.Net.CredentialCache` the function will though an exception.

This class is available for UWP and WindowsPhone only.
**It is not a portable class library.**

If you want to use it in a portable class library, you have to create a `HMS.Auth.Net.Client` instance in the platform specific start up file `MainPage.xaml.cs`

For WindowsPhone:
	
	public MainPage()
    {
        this.InitializeComponent();

        this.NavigationCacheMode = NavigationCacheMode.Required;
        HMS.Auth.Net.Client hmsClient = new HMS.Auth.Net.Client();
        LoadApplication(new App1.App(HMS.Auth.AppPlatform.WindowsPhone, hmsClient));
    }

or for UWP:


    public MainPage()
    {
        this.InitializeComponent();

        LoadApplication(new App1.App(HMS.Auth.AppPlatform.UWP));
    }


In the portable class library you have to store the object and than you can call `SendAsyncX`.

##Usage without HMS.Auth##
The assembly references the interface `HMS.Auth.IHttpClient`. If you want to use it without `HMS.Auth`, you have to define the interface as follows:

    using System.Net.Http;
    using System.Threading.Tasks;

    namespace HMS.Auth
    {
        public interface IHttpClient
        {        
            Task<HttpResponseMessage> SendAsyncX(HttpRequestMessage request, HttpClientHandler handler);
        }
    }

 