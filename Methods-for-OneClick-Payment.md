### A brief overview

|Method| Description
|---|---
|[oneclick/echo](Methods-for-OneClick-payment#oneclick-echo-operation)|OneClick template status validation.
|[oneclick/init](Methods-for-OneClick-payment#oneclick-init-operation)|OneClick template initialisation on the payment gateway.
|[oneclick/process](Methods-for-OneClick-payment#oneclick-process-operation)|OneClick payment processing start.


The following diagram shows the progress of a OneClick payment if the payment is made in the presence of the customer:

[[img/hu_HU/oneclick-at-shop-highlevel-en.png | height=850px]]

The customer pays for his order on the e-shop. The merchant shows the customer the option to pay using Oneclick payments based on a previously created Oneclick template, and can optionally validate the template using the `oneclick/echo` (0) operation.

After the customer selects a OneClick payment, the e-shop initiates a payment on the payment gateway using the `oneclick/init` operation. 
In response, it gets the payment identification `payId` (1). 

Unlike a standard card payment at the gateway, the customer stays at the merchant's e-shop when making a OneClick payment; the necessary payment data (card number and expiration) are retrieved from the OneClick template as part of the payment gateway payment processing.

The payment gateway performs so-called _(Device) fingerprint_ (2) for some payments. This is the sending of data from the customer's browser to the card issuer, who then uses this data for subsequent _payment authentication_. The merchant starts further processing by calling operation `oneclick/process` (3). The merchant is obliged to make the device fingerprint read on the e-shop side within a 1px iframe.

For some payments during the _authentication_, the customer is required to _payment confirmation_ (5). As with the device fingerprint, the merchant is obliged to confirm the payment on the e-shop side, opening the iframe or redirecting to top.location based on the parameters received from the payment gateway.

The merchant continuously detects the status of the payment by calling the operation `payment/status` (4). In case that the _payment confirmation_ is required, after completing the authentication and payment authorization the customer is redirected via `returnMethod` to e-shop’s `returnUrl`. After completing the authentication and completing the payment authorization, the merchant displays the payment result to the customer.

If the OneClick payment is made without the customer presence, the merchant will call the above mentioned operations `oneclick/echo`,`oneclick/init` (`clientInitiated` =` false`, see below) and `oneclick/process`. In this case, neither _fingerprint_ nor _payment confirmation_ is required. The merchant detects the status of the payment by calling the operation `payment/status`.


The parameters in **bold** are mandatory for calls.

--------
### <i class="icon-refresh"></i>`oneclick/echo` method <a name="oneclick-echo-operation">&nbsp;</a>

```POST https://api.khpos.hu/api/v1.0/oneclick/echo```

The operation detects the status of the OneClick template. It is recommended to use the template status check before offering OneClick payment in the cart or when viewing saved cards in the customer account ([more information in the general description of OneClick payment](OneClick-fizetés#oneclick-checking-template-status)). Use this operation to check the status of the template, do not call the status of the initial OneClick payment.

| Item | Type | Description
|---|---|---
|**merchantId**|*String*|Merchant ID is vPOS Terminal ID / Gateway ID. (eg. M1TEST1234).
|**origPayId**|*String*|payID *Oneclick template*.
|**dttm**|*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|**signature**|*String*|Request signature, encoded in BASE64.

***Example of request:***
```JSON
{
  "merchantId":"M1MIPS0000",
  "origPayId":"0e92dd54b133@HA",
  "dttm":"20220125131559",
  "signature":"base64-encoded-request-signature"
}
```

#### Return values <a name="oneclick-echo-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**origPayId**|*String*|payID *Oneclick template* (contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|**signature**|*String*|Response signature, encoded in BASE64.


***Example of return values for oneclick/echo operation - OneClick template is active:***
```JSON
{
  "origPayId":"0e92dd54b133@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "signature":"base64-encoded-response-signature"
 }
```


***Example of return values for oneclick/echo operation - OneClick template has not been found:***
```JSON
{
  "origPayId":"0e92dd54b133@HA",
  "dttm":"20220125131601",
  "resultCode": 700,
  "resultMessage":"Oneclick template not found",
  "signature":"base64-encoded-response-signature"
 }
```

Return values relevant for the `oneclick/echo` operation (codes 700-750) are listed [in the return code list](API-Integration#operation-return-code).


In response to the `oneclick/echo` call the payment gateway may return an extension [Card data for OneClick Payment](Adatok-Oneclick-fizetéshez).

--------
### <i class="icon-refresh"></i>`oneclick/init` method <a name="oneclick-init-operation">&nbsp;</a>

```POST https://api.khpos.hu/api/v1.0/oneclick/init```

The operation initiates a OneClick payment. The precondition is the existence of the OneClick template, which was previously created on the payment gateway. 

| Item | Type | Description
|---|---|---
|**merchantId** |*String*|Merchant ID is vPOS Terminal ID / Gateway ID. (eg. M1TEST1234).
|**origPayId** |*String*|PayID of previously created *Oneclick template*.
|**orderNo** |*String*|The reference number of the order used for matching payments, which will also be stated on the bank statement. Numeric value, maximum length is 10 digits. 
|**dttm** |*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|payMethod|*String*|The type of implicit payment method to be offered to the customer. Allowed values:  `card` = card payment, `card#LVP` = card payment with _low value payment_. Optional parameter since 06/2024, default value: `card`.
|clientIp |*String*|IP address of the customer (his browser) accessing the merchant's e-shop, ipv4 or ipv6 format. If the  `clientInitiated` = true, then it is a mandatory parameter.
|totalAmount |*Number*|Total price in hundredths of the base currency. If not filled in, the value is taken from *Oneclick template*. If `totalAmount` is filled in, the `currency` parameter must also be filled in. For 'HUF' currency the total amounts are accepted only in forints (value must be rounded to the whole forints, i.e. fillers are always set to 0). Examples: for USD 100.50 set up value 10050 (total amount is in minor units = in cents), for HUF 201 set up value 20100 (total amount is also in minor units, the value is rounded to the whole forints, so fillers are set to 0, the total amount value ends for HUF with "00" suffix).
|currency |*String*|Currency code. Allowed values: `HUF`, `EUR`, `USD`. If not filled in, the value is taken from *Oneclick template*.  If the `currency` parameter is completed then the `totalAmount` parameter must also be filled in.
|closePayment |*Boolean*|Indicates whether the payment should be automatically included in the closing and paid. Allowed values: `true` / `false`. If not filled in, the value is taken from *Oneclick template*.
|**returnUrl** |*String*|URL address to which the customer will be redirected back to the e-shop after payment is completed if the payment requires confirmation within the payment authentication. Maximum length 300 characters. When redirecting back to the e-shop, the same [parameter set](Basic-methods#eshop-return-params) is passed as in the case of returning from the payment gateway when paying by card.
|**returnMethod** |*String*|The method of returning to the e-shop URL. Allowed values `POST`, `GET`. Recommended method is `POST`.
|customer   |*Object*|Additional purchase data related to the customer. See detailed description of the structure [`customer`](Purchase-metadata#customer).
|order   |*Object*|Additional purchase data related to the order. See detailed description of the structure  [`order`](Purchase-metadata#order).
|clientInitiated |*Boolean*|Indicates whether it is possible to _payment authentication_ in the presence of the customer. Allowed values: `true` / `false`. Default value: `true`.
|sdkUsed |*Boolean*|Indicates whether payment authentication is performed via 3DS SDK (in case of mobile application) or not (payment via browser). Allowed values: `true` / `false`. Default value: `false`.
|merchantData|*String*|Any auxiliary data that the merchant passes to the gateway must be encoded in BASE64. The maximum length after encoding is 255 characters.
|language|*String*|Preferred language version to be used in case the payment confirmation is required. Allowed values: `hu`,`en`,`de`,`fr`,`cs`,`it`,`ja`,`pl`,`pt`,`ro`,`ru`,`sk`,`es`,`tr`,`vi`,`hr`,`sl`,`sv`.
|ttlSec	|*Number*|Payment life setting, in seconds, min. allowed value 300, max. allowed value 1800 (5-30 min). Default value: 1800. Payment lifetime is calculated from the moment of `oneclick/init` call.
|**signature**|*String*|Request signature, encoded in BASE64.


------

***Example of request:***
```JSON
{
  "merchantId":"M1MIPS0000",
  "origPayId":"0e92dd54b133@HA",
  "orderNo":"51966",
  "dttm":"20220125131559",
  "clientIp":"192.0.2.2",
  "returnUrl":"https://shop.example.com/return",
  "returnMethod":"POST",
  "customer": {
    "name":"Jan Novák",
    "email":"email@example.com",
    "mobilePhone":"+420.800300300"
  },
  "order": {
    "Type":"purchase",
    "availability":"now",
    "delivery":"digital",
    "deliveryMode": "0",
    "deliveryEmail": "delivery@example.com"
  },
  "signature":"base64-encoded-request-signature"
}
```

#### Return values <a name="oneclick-init-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in operation `oneclick/init`, contains a 15-character string).
|**dttm**|*String*|Date and time of the response in the format `YYYYMMDDHHMMSS`.
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code).
|**resultMessage**|*String*|Text description of the operation result.
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Fizetés-életciklus#trx-life-cycle).
|statusDetail|*String*|Detailed status of payment, contains, for example, the reason for the rejection of the payment, see [description](Fizetés-életciklus#status-detail).
|actions|*Object*|Structure for transmitting the necessary data for performing _device fingerprint_. See structure [actions](Methods-for-OneClick-payment#actions).
|**signature**|*String*|Response signature, encoded in BASE64.


--------
### <i class="icon-refresh"></i>`actions` data <a name="actions">&nbsp;</a>

General structure for passing the necessary data for performing _device fingerprint_ or for performing _confirmation_ within the scope of the _payment authentication_ for `@shop` payment methods.

| Item | Type | Description
|---|---|---
|fingerprint|*Object*|Data transmission structure for _device fingerprint_. See structure [actions.fingerprint](Methods-for-OneClick-payment#actions-fingerprint).
|authenticate|*Object*|The structure for executing the _confirmation_ within _payment authentication_. See structure [actions.authenticate](Methods-for-OneClick-payment#actions-authenticate).

--------
### <i class="icon-refresh"></i>`actions.fingerprint` data <a name="actions-fingerprint">&nbsp;</a>

Data transmission structure for _device fingerprint_. If a fingerprint is required, this data is returned in response to a `*/init` call within `oneclick@shop`, `applepay@shop` or`googlepay@shop`.

| Item | Type | Description
|---|---|---
|browserInit|*Object*|Data for performing _device fingerprint_ in the customer's browser. See structure [endpoint](Methods-for-OneClick-payment#endpoint).
|sdkInit|*Object*|Data for _device fingerprint_in the customer's mobile application with integrated 3DS SDK. See structure [sdkInit](Methods-for-OneClick-payment#sdkInit).

If the payment is made using the customer's browser (ie. the `sdkUsed` parameter is set to `false` in the init method) and at the same time a device fingerprint is required (the payment gateway returns the filled-in `actions.fingerprint.browserInit` structure in response), the merchant is obliged to create a 1px iframe on the e-shop side and open the relevant url in it.  

If the payment is made on a mobile device using the SDK (ie. the `sdkUsed` parameter is set to `true` in the init method), the payment gateway returns the parameters for the initialization of the SDK in response to the init call (see parameters `actions.fingerprint.sdkInit`). The merchant passes the initialization result back to the payment gateway by calling `oneclick/process` using the `fingerprint.sdk` structure (see below). If necessary, the payment is confirmed by the SDK as part of its authentication; the transmitted parameters are used to ensure a secure communication channel between the customer's mobile application and the card issuer's server, which performs its own authentication.

--------
### <i class="icon-refresh"></i>`actions.authenticate` data <a name="actions-authenticate">&nbsp;</a>

If _payment authentication_ is required as part of _confirmation_, the `actions.authenticate` structure contains the necessary parameters to execute _confirmation_ in the browser or using the 3DS SDK. This data is returned within the `oneclick@shop`, `applepay@shop` or `googlepay@shop` in response to a `*/process` call, or in response to a `payment/status` call.

| Item | Type | Description
|---|---|---
|browserChallenge|*Object*|Parameters to run _confirmation_ as part of _payment authentication_ in the customer's browser. See structure [endpoint](Methods-for-OneClick-payment#endpoint).
|sdkChallenge|*Object*|Parameters to run _confirmation_ within _payment authentication_ using the 3DS SDK in the customer's mobile application. See structure [sdkChallenge](Methods-for-OneClick-payment#sdkChallenge).

If the payment is made using the customer's browser (ie. the `sdkUsed` parameter is set to `false` in the init method) and at the same time a payment confirmation is required (the filled-in `actions.authenticate.browserChallenge` structure is returned), the merchant is obliged to open the relevant url from `browserChallenge` (within iframe or top.location). The payment gateway page is loaded in the customer's browser, which contains the appropriate code for making your own payment confirmation. The customer is shown (within the iframe or top.location) the card issuer's page, where he confirms the payment. After the payment confirmation is completed, the customer is shown the progress of further payment processing (payment authentication and authorization result), after processing is finished, the user is redirected to the `returnUrl` (in case iframe is used, it is closed after redirecting to `returnUrl`), the merchant displays the payment result to the customer.

If the payment is made on a mobile device using the SDK (ie the `sdkUsed` parameter is set to `true` in the init method) and confirmation of the payment is required (the completed structure `actions.authenticate.sdkChallenge` is returned), it is the merchant is obliged to pass the obtained parameters and run the payment authentication using the SDK.


--------
### <i class="icon-refresh"></i>`endpoint` data <a name="endpoint">&nbsp;</a>

General structure containing parameters for opening (displaying) a given endpoint, or for performing redirection to a given endpoint. It is used either to execute _device fingerprint_ or to run _confirmation_ within _payment authentication_.

| Item | Type | Description
|---|---|---
|**url**|*String*|URL address of endpoint.
|method|*String*|Method to go to the given `url`. Allowed values `POST`, `GET`. Default value is `GET`.
|vars|*Object*|Structure for passing parameters in key-value format, f.e. `{"key1": "value1", ...}`. In case of `GET` request the merchant is obliged to encode the url parameters as a _query string_, in case of `POST` request parameters must be passed in the request body in the format `application/x-www-form-urlencoded`.


Although both methods (`GET` and `POST`) are listed in the endpoint specification, the payment gateway currently uses to execute _device fingerprint_ or to run _confirmation_ within _payment authentication_ only `GET` method (the `url` is always returned without `vars` parameters). 

--------
### <i class="icon-refresh"></i>`actions.fingerprint.sdkInit` data <a name="sdkInit">&nbsp;</a>

Data to execute _device fingerprint_ in the customer's mobile application with integrated 3DS SDK. The merchant will use these parameters to initialise the SDK.

| Item | Type | Description
|---|---|---
|**directoryServerID**|*String*|The identifier of the directory server that processes the payment authentication request.
|**schemeId**|*String*|The card association to which the customer's payment card belongs.
|**messageVersion**|*String*|The version of the 3DS2 protocol that will be used to verify the payment.

--------
### <i class="icon-refresh"></i>`actions.authenticate.sdkChallenge` data <a name="sdkChallenge">&nbsp;</a>

Parameters to run _confirmation_ within _payment authentication_ using the 3DS SDK in the customer's mobile application.

| Item | Type | Description
|---|---|---
|**threeDSServerTransID**|*String*|Payment authentication identifier.
|**acsReferenceNumber**|*String*|Identifier of the card issuer's system used for payment authentication.
|**acsTransID**|*String*|Payment authentication identifier registered with the card issuer.
|**acsSignedContent**|*String*|Signed data for confirmation within the payment authentication.


***Example of return values for oneclick/init operation -- payment successfully initialised:***
```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for oneclick/init operation -- payment successfully initialised, including parameters for device fingerprint:***
```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "actions": {
    "fingerprint": {
      "browserInit": {
        "url":"https://example.com/3ds-method-endpoint"
      }
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for oneclick/init operation -- payment successfully initialised, including parameters for initialising the 3DS SDK for payment authentication:***
```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131601",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 1,
  "actions": {
    "fingerprint": {
      "sdkInit": {
        "directoryServerID":"A000000003",
        "schemeId":"Visa",
        "messageVersion":"2.2.0"
      }
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```

In the event of an invalid request, the payment gateway returns a response containing a description of the error. A detailed description can be found on the page [API Integration](API-Integration).

If the error `"resultCode":900,"resultMessage":"Unable to load card for oneclick/init"` is returned in the response,
please try repeating the operation after a few seconds. This is a temporary unavailability of the downstream system.

--------
### <i class="icon-refresh"></i>`oneclick/process` method <a name="oneclick-process-operation">&nbsp;</a>



```POST https://api.khpos.hu/api/v1.0/oneclick/process```

The operation starts processing the OneClick payment.

| Item | Type | Description
|---|---|---
|**merchantId**|*String*|Merchant ID is vPOS Terminal ID / Gateway ID. (eg. M1TEST1234).
|**payId**|*String*|payID of *OneClick payment* created in the previous step using the `oneclick/init` operation.
|**dttm**|*String*|Date and time the request was sent in the format `YYYYMMDDHHMMSS`.
|fingerprint|*Object*|Additional data for payment authentication. If the `clientInitiated` = true in `oneclick/init`, then it is a mandatory parameter. See structure of [fingerprint](Methods-for-OneClick-payment#fingerprint).
|**signature**|*String*|Request signature, encoded in BASE64.


--------
### <i class="icon-refresh"></i>`fingerprint` data <a name="fingerprint">&nbsp;</a>

Additional data for payment authentication.

| Item | Type | Description
|---|---|---
|browser|*Object*|Structure for passing parameters obtained from the customer browser. See structure of [fingerprint.browser](Methods-for-OneClick-payment#fingerprint-browser). The merchant is obliged to fill in the data if the `*/init` method was filled in `sdkUsed` = `false` (authentication is performed in the customer's browser).
|sdk|*Object*|Structure for passing parameters obtained after initialization of 3DS SDK integrated into the customer's mobile application. See structure of [fingerprint.sdk](Methods-for-OneClick-payment#fingerprint-sdk). The merchant is obliged to fill in the data if the `*/init` method was filled in `sdkUsed` = `true` (authentication is performed in the customer's mobile application using the 3DS SDK).


--------
### <i class="icon-refresh"></i>`fingerprint.browser` data <a name="fingerprint-browser">&nbsp;</a>

A structure for passing customer browser parameters that will be used for payment authentication.

| Item | Type | Description
|---|---|---
|**userAgent**|*String*|The content of the HTTP header `User-Agent` as received by the e-shop from the customer's browser. Maximum length 2048 characters.
|**acceptHeader**|*String*|The content of the HTTP header `Accept` as received by the e-shop from the customer's browser. Maximum length 2048 characters.
|**language**|*String*|Customer browser language according to the `IETF BCP 47` specification. Allowed length is 1-8 characters. The value must be taken from the `navigator.language` browser parameter.
|**javascriptEnabled**|*Boolean*|Indication of whether the customer's browser is enabled to run javascript. Allowed values: true, false.
|colorDepth|*Number*|Supported colour depth of the customer's browser for displaying images, in bits per pixel. Mandatory parameter in case `javascriptEnabled=true`. The value must be taken from the `screen.colorDepth` browser parameter.<br/>Allowed values:<br/>`1` -> 1 bit<br/>`4` -> 4 bits<br/>`8` -> 8 bits<br/>`15` -> 15 bits<br/>`16` -> 16 bits<br/>`24` -> 24 bits<br/>`32` -> 32 bits<br/>`48` -> 48 bits.
|screenHeight|*Number*|The height of the display or screen in pixels. Mandatory parameter in case `javascriptEnabled=true`. The value must be taken from the `screen.height` parameter of the customer's browser.
|screenWidth|*Number*|The width of the display or screen in pixels. Mandatory parameter in case `javascriptEnabled=true`. The value must be taken from the `screen.width` parameter of the customer's browser.
|timezone|*Number*|The difference between UTC time and the customer's local time in minutes. Mandatory parameter in case `javascriptEnabled=true`. The value must be read using `new Date (). GetTimezoneOffset ()` from the customer's browser.
|javaEnabled|*Boolean*|Indication of whether the customer's browser supports the Java programming language. Mandatory parameter in case `javascriptEnabled=true`. The value must be taken from the `navigator.javaEnabled` browser parameter. Allowed values: `true`, `false`.
|challengeWindowSize|*String*|Dimensions of the window in which the authentication will be performed.  The card issuer adapts the displayed content to this dimension.<br/>Allowed values:<br/>`01` -> 250 x 400<br/>`02` -> 390 x 400<br/>`03` -> 500 x 600<br/>`04` -> 600 x 400<br/>`05` -> Full screen.<br/>Default value: `05`.

--------
### <i class="icon-refresh"></i>`fingerprint.sdk` data <a name="fingerprint-sdk">&nbsp;</a>

Structure for passing parameters obtained after initialization of the 3DS SDK integrated into the customer's mobile application, which will be used for payment authentication.

| Item | Type | Description
|---|---|---
|**appID**|*String*|The identifier of the integrated 3DS SDK merchant application.
|**encData**|*String*|Encrypted device data needed for authentication.
|**ephemPubKey**|*String*|Public key for communication security generated by 3DS SDK in `JWE` format.
|**maxTimeout**|*Number*|Timeout in minutes to complete authentication, value must be greater than or equal to 5.
|**referenceNumber**|*String*|Identifikátor použitého 3DS SDK. Mandatory value, max. 32 characters.
|**transID**|*String*|payment request processing identifier within the 3DS SDK. Mandatory value, max. 36 characters.


***Example of request: (oneclick@shop, payment performed from the customer's browser)***

The merchant passes the customer's browser parameters in the request.

```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131615",
  "fingerprint": {
    "browser": {
      "userAgent":"Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/97.0.4692.99 Safari/537.36",
      "acceptHeader":"text/html,application/xhtml+xml,application/xml;",
      "language":"en",
      "javascriptEnabled":false
    }
  },
  "signature":"base64-encoded-request-signature"
}
```

***Example of request: (oneclick@shop, payment performed from a mobile application with integrated 3DS SDK)***

The merchant passes parameters in the request after the SDK has been initialised.

```JSON
{
  "merchantId":"M1MIPS0000",
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131615",
  "fingerprint": {
    "sdk": {
      "appID":"198d0791-0025-4183-b9ae-900c88dd80e0",
      "encData":"encrypted-data",
      "ephemPubKey": "encoded-public-key",
      "maxTimeout": 5,
      "referenceNumber":"sdk-reference-number",
      "transID":"7f101033-df46-4f5c-9e96-9575c924e1e7"
    }
  },
  "signature":"base64-encoded-request-signature"
}
```

#### Return values <a name="oneclick-process-return-values">&nbsp;</a>

| Item | Type | Description
|---|---|---
|**payId**|*String*|Unique payment ID (assigned by the payment gateway in operation `oneclick/init`, contains a 15-character string)
|**dttm**|*String*|the date and time of the response in the format `YYYYMMDDHHMMSS`
|**resultCode**|*Number*|The result of the operation, [see list](API-Integration#operation-return-code)
|**resultMessage**|*String*|text description of the operation result
|paymentStatus|*Number*|Payment status, see [payment lifecycle](Fizetés-életciklus#trx-life-cycle)
|statusDetail|*String*|Detailed status of payment, contains, for example, the reason for the rejection of the payment, see [description](Fizetés-életciklus#status-detail).
|actions|*Object*|The structure for transmitting the necessary data for the execution of _confirmation_ within _payment authentication_. See structure [actions](Methods-for-OneClick-payment#actions).
|**signature**|*String*|response signature, encoded in BASE64

***Example of return values for oneclick/process operation (no need to confirm payment authentication)***

```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131618",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for oneclick/process operation (including parameters for confirmation within the payment authentication in the customer's browser)***

```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131618",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "actions": {
    "authenticate": {
      "browserChallenge": {
        "url":"https://example.com/challenge-endpoint"
      }
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```

***Example of return values for oneclick/process operation (including parameters for confirmation within the payment authentication in the customer's mobile application using the 3DS SDK)***

```JSON
{
  "payId":"7624c5e60252@HA",
  "dttm":"20220125131618",
  "resultCode": 0,
  "resultMessage":"OK",
  "paymentStatus": 2,
  "actions": {
    "authenticate": {
      "sdkChallenge": {
        "threeDSServerTransID":"eeddda80-6ca7-4b22-9d6a-eb8e84791ec9",
        "acsReferenceNumber":"3DS_LOA_ACS_201_13579",
        "acsTransID":"7f3296a8-08c4-4afb-a3e2-8ce31b2e9069",
        "acsSignedContent":"base64-encoded-acs-signed-content"
      }
    }
  },
  "signature":"base64-encoded-response-signature"
 }
```

The result of authentication and subsequent authorisation must be found by a subsequent call to `payment/status`. Processing time may vary depending on whether a payment confirmation is required as part of the authentication: 
- if no confirmation is required, the recommended call time is 2-3 seconds after the `oneclick/process` call, if the payment status is still `2` (payment in progress), it is recommended calling periodically at intervals of 5 seconds (the total authorisation time depends on the processing of the request in VISA / MC systems and can be up to 60 seconds in the worst case).
- if confirmation is required, it may take several minutes for the customer to confirm the payment and the card issuer completes the authentication. In this case, we recommend calling `payment/status` periodically at longer intervals, e.g. 30 seconds.

If the error `"resultCode":900,"resultMessage":"Unable to load card for oneclick/process"` is returned in the response,
please try repeating the operation after a few seconds. This is a temporary unavailability of the downstream system.