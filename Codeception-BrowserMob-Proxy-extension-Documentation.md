## Table of Contents

* [BrowserMob](#browsermob)
    * [_open](#_open)
    * [_close](#_close)
    * [_newHar](#_newhar)
    * [_newPage](#_newpage)
    * [_blacklist](#_blacklist)
    * [_whitelist](#_whitelist)
    * [_basicAuth](#_basicauth)
    * [_headers](#_headers)
    * [_responseInterceptor](#_responseinterceptor)
    * [_requestInterceptor](#_requestinterceptor)
    * [_limits](#_limits)
    * [_timeouts](#_timeouts)
    * [_remapHosts](#_remaphosts)
    * [_waitForTrafficToStop](#_waitfortraffictostop)
    * [_clearDnsCache](#_cleardnscache)
    * [_rewriteUrl](#_rewriteurl)
    * [_retry](#_retry)
    * [getProxyPort](#getproxyport)
    * [setProxyPort](#setproxyport)
    * [openProxy](#openproxy)
    * [closeProxy](#closeproxy)
    * [startHar](#starthar)
    * [addPage](#addpage)
    * [getHar](#gethar)
    * [setHeaders](#setheaders)
    * [redirectUrl](#redirecturl)
    * [filterRequest](#filterrequest)
    * [filterResponse](#filterresponse)

## BrowserMob





* Full name: \Codeception\Extension\BrowserMob
* Parent class: 


### _open



```php
BrowserMob::_open(  ): void
```

Open a new proxy using the PHPBrowserMobProxy_Client method





---

### _close



```php
BrowserMob::_close(  ): void
```

Close current proxy using the PHPBrowserMobProxy_Client method





---

### _newHar



```php
BrowserMob::_newHar( string $label='' ): \Requests_Response
```

Start new HAR using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label=''` | **string** |  |




---

### _newPage



```php
BrowserMob::_newPage( string $label='' ): \Requests_Response
```

Start new HAR page using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label=''` | **string** |  |




---

### _blacklist



```php
BrowserMob::_blacklist( string $regexp, integer $status_code ): \Requests_Response
```

Blacklist URLs using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$regexp` | **string** |  |
| `$status_code` | **integer** |  |




---

### _whitelist



```php
BrowserMob::_whitelist( string $regexp, integer $status_code ): \Requests_Response
```

Whitelist URLs using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$regexp` | **string** |  |
| `$status_code` | **integer** |  |




---

### _basicAuth



```php
BrowserMob::_basicAuth( string $domain, array<mixed,string> $options ): \Requests_Response
```

Set HTTP authentication headers using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$domain` | **string** |  |
| `$options` | **array<mixed,string>** |  |




---

### _headers



```php
BrowserMob::_headers( array<mixed,string> $options ): \Requests_Response
```

Override requests HTTP headers using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<mixed,string>** |  |




---

### _responseInterceptor



```php
BrowserMob::_responseInterceptor( string $js ): \Requests_Response
```

Intercept HTTP responses using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$js` | **string** |  |




---

### _requestInterceptor



```php
BrowserMob::_requestInterceptor( string $js ): \Requests_Response
```

Intercept HTTP requests using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$js` | **string** |  |




---

### _limits



```php
BrowserMob::_limits( array<mixed,string> $options ): \Requests_Response
```

Set proxy limits using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<mixed,string>** |  |




---

### _timeouts



```php
BrowserMob::_timeouts( array<mixed,string> $options ): \Requests_Response
```

Set proxy timeouts using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$options` | **array<mixed,string>** |  |




---

### _remapHosts



```php
BrowserMob::_remapHosts( string $address, string $ip_address ): \Requests_Response
```

Map hosts to IP using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$address` | **string** |  |
| `$ip_address` | **string** |  |




---

### _waitForTrafficToStop



```php
BrowserMob::_waitForTrafficToStop( integer $quiet_period, integer $timeout ): \Requests_Response
```

Wait for traffic before stopping proxy using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$quiet_period` | **integer** |  |
| `$timeout` | **integer** |  |




---

### _clearDnsCache



```php
BrowserMob::_clearDnsCache(  ): \Requests_Response
```

Flux proxy DNS cache using the PHPBrowserMobProxy_Client method





---

### _rewriteUrl



```php
BrowserMob::_rewriteUrl( string $match, string $replace ): \Requests_Response
```

Rewrite URLs using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$match` | **string** |  |
| `$replace` | **string** |  |




---

### _retry



```php
BrowserMob::_retry( integer $retry_count ): \Requests_Response
```

Set proxy retries using the PHPBrowserMobProxy_Client method


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$retry_count` | **integer** |  |




---

### getProxyPort

Return current proxy port opened on BrowserMobProxy

```php
BrowserMob::getProxyPort(  ): integer
```


**Return Value:**

Proxy port


---

### setProxyPort

Set current proxy port to use on BrowserMobProxy

```php
BrowserMob::setProxyPort( integer $port ): integer
```


**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$port` | **integer** | Proxy port |




---

### openProxy

Open a new proxy on BrowserMobProxy

```php
BrowserMob::openProxy( array<mixed,mixed>|null, $capabilities = null ): integer
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$capabilities` | **array<mixed,mixed>\|null** | Array of capabilities. Use extension configuration if null |


**Return Value:**

Proxy port


**See Also:**

* BrowserMob::__setProxyCapabilities 

---

### closeProxy

Close the current proxy opened BrowserMobProxy
Not supported by library chartjes/php-browsermob-proxy

```php
BrowserMob::closeProxy(  ): void
```







---

### startHar

Start to capture the HTTP archive

```php
BrowserMob::startHar( string|null $label = '' ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **string\|null** | Title of first HAR page |


**Return Value:**

Command status



---

### addPage

Add a new page to the HTTP archive

```php
BrowserMob::addPage( string|null $label = '' ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$label` | **string\|null** | Title of new HAR page |


**Return Value:**

Command status



---

### getHar

Get the HTTP archive captured

```php
BrowserMob::getHar(  ): array<mixed,mixed>
```





**Return Value:**

HTTP archive



---

### setHeaders

Override HTTP request headers

```php
BrowserMob::setHeaders( array<string,string> $headers ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$headers` | **array<string,string>** |  |


**Return Value:**

Command status



---

### redirectUrl

Rewrite URLs with regex

```php
BrowserMob::redirectUrl( string $match, string $replace ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$match` | **string** | Matching URL regular expression |
| `$replace` | **string** | Replacement URL |


**Return Value:**

Command status



---

### filterRequest

Run Javascript against requests before sending them

```php
BrowserMob::filterRequest( string $script ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$script` | **string** | Javascript code |


**Return Value:**

Command status



---

### filterResponse

Run Javascript against responses received

```php
BrowserMob::filterResponse( string $script ): boolean
```




**Parameters:**

| Parameter | Type | Description |
|-----------|------|-------------|
| `$script` | **string** | Javascript code |


**Return Value:**

Command status



---


--------
> This document was automatically generated from source code comments on 2016-07-17 using [phpDocumentor](http://www.phpdoc.org/) and [cvuorinen/phpdoc-markdown-public](https://github.com/cvuorinen/phpdoc-markdown-public)
