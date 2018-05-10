## Exceptionless JavaScript / Node.js Client Configuration

## Index
* [Installation](#installation)
  * [JavaScript](#javascript)
  * [Node.js](#nodejs)
* [Configuration](#configuration)
  * [JavaScript](#javascript-1)
  * [Node.js](#nodejs-1)
  * [General Data Protection Regulation](#general-data-protection-regulation)
* [Versioning](#versioning)

***
***

## Installation

### JavaScript

#### Via Bower

1. Install the package by running `bower install exceptionless`
1. Add the script to your html page. We recommend placing this as the very first script.

```javascript
<script src="bower_components/exceptionless/dist/exceptionless.min.js"></script>
```

### Node.js

1. Install the package by running `npm install exceptionless --save-dev`. 
1. Add the Exceptionless client to your app:

```javascript
var client = require('exceptionless').ExceptionlessClient.default;
```

***

## Configuration

_NOTE: The only required setting that you need to configure is the client's `apiKey`._

### JavaScript

1 - Configure the `apiKey` as part of the script tag. This will be applied to all new instances of the ExceptionlessClient

```javascript
<script src="bower_components/exceptionless/dist/exceptionless.min.js?apiKey=API_KEY_HERE"></script>
```

2 - Set the `apiKey` on the default ExceptionlessClient instance.

```javascript
exceptionless.ExceptionlessClient.default.config.apiKey = 'API_KEY_HERE';
```

3 - Create a new instance of the ExceptionlessClient and specify the `apiKey`, `serverUrl` or [configuration object](https://github.com/exceptionless/Exceptionless.JavaScript/blob/master/src/configuration/IConfigurationSettings.ts).

```javascript
var client = new exceptionless.ExceptionlessClient('API_KEY_HERE');
// or with a api key and server url.
var client = new exceptionless.ExceptionlessClient('API_KEY_HERE', 'http://localhost:50000');
// or with a configuration object
var client = new exceptionless.ExceptionlessClient({
apiKey: 'API_KEY_HERE',
serverUrl: 'http://localhost:50000',
submissionBatchSize: 100
});
```

### Node.js

1 - Set the `apiKey` on the default ExceptionlessClient instance.

```javascript
var client = require('exceptionless').ExceptionlessClient.default;
client.config.apiKey = 'API_KEY_HERE';
```

2 - Create a new instance of the ExceptionlessClient and specify the `apiKey`, `serverUrl` or [configuration object](https://github.com/exceptionless/Exceptionless.JavaScript/blob/master/src/configuration/IConfigurationSettings.ts).

```javascript
var exceptionless = require('exceptionless');

var client = new exceptionless.ExceptionlessClient('API_KEY_HERE');
// or with a api key and server url.
var client = new exceptionless.ExceptionlessClient('API_KEY_HERE', 'http://localhost:50000');
// or with a configuration object
var client = new exceptionless.ExceptionlessClient({
apiKey: 'API_KEY_HERE',
serverUrl: 'http://localhost:50000',
submissionBatchSize: 100
});
```

### General Data Protection Regulation
Coming soon.

## Versioning
By specifying an application version you can [enable additional functionality](https://github.com/exceptionless/Exceptionless/wiki/Versioning). It's a good practice to specify an application version if possible using the code below.

### JavaScript
```javascript
exceptionless.ExceptionlessClient.default.config.setVersion("1.2.3");
```

### Node.js
```javascript
var exceptionless = require('exceptionless');
exceptionless.ExceptionlessClient.default.config.setVersion("1.2.3");
```