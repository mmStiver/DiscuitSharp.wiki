```using DiscuitSharp.Core;
using DiscuitSharp.Core.Auth;
using DiscuitSharp.Core.Content;
using System.Net;

var baseAddress = new Uri("https://discuit.net/api/");

var cookieContainer = new CookieContainer();
var Handler = new HttpClientHandler() { CookieContainer = cookieContainer };
var Client = new HttpClient(Handler)
{
    BaseAddress = baseAddress
};

var client = new DiscuitClient(Client);
_ = await client.GetInitial();
_ = await client.Authenticate(new Credentials("mmstiver", "XfPF*;-^h/OA4wWs"));

var devCommunity = (await client.GetCommunities(searchQuery: "programming"))
    ?.SingleOrDefault();

string postContent = File.ReadAllText(@".\intro.md");
string githubContent = await (new HttpClient()).GetStringAsync("https://github.com/mmStiver/DiscuitSharp/blob/main/README.md");


if (devCommunity is not null && !String.IsNullOrEmpty(devCommunity.Name)) { 
    var newPost = new TextPost("DiscuitSharp: A .Net Client Library for the Discuit API", devCommunity.Name, $"{postContent} + {githubContent}");

    newPost = null;//await client.Create(newPost);
    if (newPost is not null && newPost.PublicId is not null)
    {
        Comment? newComment = new("");
        newComment =  await client.Create(newPost.PublicId.Value, newComment);

    }
}
```