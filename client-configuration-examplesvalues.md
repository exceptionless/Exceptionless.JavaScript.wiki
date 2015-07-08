## Exceptionless JavaScript Client Configuration Values

## Index

* [About](#about)
* [Usage Example](#usage-example)
* [Subscribing to Setting Changes](#subscribing-to-setting-changes)

***
***

## About
[Read about Client Configuration Values on the UI Documentation Page](https://github.com/exceptionless/Exceptionless.UI/wiki/Project-Settings#client-configuration-values)

## Usage Example

The below example demonstrates **how we would turn on or off log event submissions at runtime** without redeploying the app or changing server config settings.

First, we add a (completely arbitrary for this example) `enableLogSubmission` client configuration value key with value `true` in the Project's Settings in the Exceptionless dashboard.

![Exceptionless Client Configuration Value](https://camo.githubusercontent.com/8899b8a64c5b30ea58bb30ffc8a3d0f063e3293b/687474703a2f2f657863657074696f6e6c6573732e636f6d2f6173736574732f70726f6a6563742d73657474696e67732d706167652e706e67)

Then, we register a new client side plugin that runs each time an event is created. If our key (`enableLogSubmission`) is set to false and the event type is set to log, we will discard the event.

```javascript
exceptionless.ExceptionlessClient.default.config.addPlugin('Conditionally cancel log submission', 100, function (context, next) {
    var enableLogSubmission = context.client.config.settings['enableLogSubmission'];
 
    // only cancel event submission if it’s a log event and
    // enableLogSubmission is set to a value and the value is not true.
    if (context.event.type === 'log' && (!!enableLogSubmission && enableLogSubmission !== 'true')) {
       context.cancelled = true;
    }
 
    next();
});
```

***

## Subscribing to Settings Changes

To be notified when client configuration settings change, subscribe to them using the below code.

```javascript
exceptionless.SettingsManager.onChanged(function(configuration)  {
   // configuration.settings contains the new settings
});
```