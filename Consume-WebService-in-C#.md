```
var endpoint = new EndpointAddress(url);
return url.StartsWith("https:") ?
  new Bows.Service_backofficeSoapClient(new BasicHttpsBinding(), endpoint) :
  new Bows.Service_backofficeSoapClient(new BasicHttpBinding(), endpoint);
```