Required;

Node >= 10.10
Npm >= 1.6.7
Yarn >= 1.6.0

If Yarn isn't installed;

`npm install -g yarn`

For SSL issues;

https://www.hanselman.com/blog/DevelopingLocallyWithASPNETCoreUnderHTTPSSSLAndSelfSignedCerts.aspx

or, to run without SSL 

`dotnet run --urls=http://localhost:5000/`