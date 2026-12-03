# GimmeProxyApi
Python wrapper for GimmeProxy. See the [API reference](https://gimmeproxy.com/docs) for supported filters and response fields.


# API Parameters
![gimmeproxyapi](https://user-images.githubusercontent.com/16267182/35398153-eb5e9374-01f9-11e8-9cf0-1bf646ae2732.PNG)


### Examples

Pass filters directly to `get_proxy()`. The constructor makes an initial request and nests its keyword arguments. The API can return an error body when no proxy matches, so check the response before calling a field accessor in application code.

### Choosing Country :
```
proxy = GimmeProxyAPI()
proxy.get_proxy(country="US,GB")
print(proxy.get_ip_port())
```
#### Result:
`200.21.21.157:8080`


### Choosing Protocol :
```
proxy = GimmeProxyAPI()
proxy.get_proxy(protocol="http")
print(proxy.get_curl())
```
#### Result:
`http://200.21.21.157:8080`


# Contribution
Want to contribute? What are you waiting for? Fork it and hit up with a pull request.
Mail me at contact@deyaa.me
