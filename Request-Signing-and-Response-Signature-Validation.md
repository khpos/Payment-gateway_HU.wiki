### Initial integration on eAPI, signature verification

To connect the e-shop to eAPI, initiate an operation call `echo`. This will test the correct request signing and also the verification of the signature in the response received from the payment gateway. The call can be implemented via both `GET` and also the `POST` HTTP method. 

|Method|Description
|---|---
|[echo](Basic-methods#echo-operation)|Operations to verify the availability of the payment gateway, or also to verify the signature of the message for easier integration.

### Basic e-shop integration onto the payment gateway

The `payment/init` and `payment/process` operations are used for the basic integration of the e-shop onto the payment gateway:

|Method|Description
|---|---
|[payment/init](Basic-methods#payment-init-operation)|Payment initialisation ot the payment gateway
|[payment/process](Basic-methods#payment-process-operation)|Redirection to the payment gateway after the previous payment initialisation.

It is also necessary to implement the calls for the following operations, which can be used to manage the life cycle of the payment:

|Method|Description
|---|---
|[payment/status](Basic-methods#payment-status-operation)|Checking the status of the payment.
|[payment/reverse](Basic-methods#payment-reverse-operation)|The operation reverses an already authorised payment (it is cancelled prior to being sent to the settlement).
|[payment/close](Basic-methods#payment-close-operation)|The operation posts the authorised uncharged payment into clearing.
|[payment/refund](Basic-methods#payment-refund-operation)|The operation requests a full or partial return of funds back to the payer.

### Integration of methods for OneClick payment (oneclick@shop)

If the merchant will use *OneClick payment*, the following operations `oneclick/init` and `oneclick/process` must be implemented. Using the `oneclick/echo` operation, the merchant can check the status of the OneClick template, for example, when the status of the user’s "registered cards" is displayed.

|Method| Description
|---|---
|[oneclick/echo](Methods-for-OneClick-payment#oneclick-echo-operation)|The status of the OneClick template check.
|[oneclick/init](Methods-for-OneClick-payment#oneclick-init-operation)|Initialisation of the OneClick payment at payment gateway.
|[oneclick/process](Methods-for-OneClick-payment#oneclick-process-operation)|Start of OneClick payment processing.

### Integration of methods for Apple Pay payment (applepay@shop)

The Apple Pay payment method requires the merchant to implement the following operations:

|Method| Description
|---|---
|[applepay/echo](Methods-for-Apple-Pay#applepay-echo-operation)|Getting parameters for Apple Pay initialisation.
|[applepay/init](Methods-for-Apple-Pay#applepay-init-operation)|Initialisation of Apple Pay payments for applepay@shop.
|[applepay/process](Methods-for-Apple-Pay#applepay-process-operation)|Start of Apple Pay payment process.

### Integration of methods for Google Pay payment (googlepay@shop)

The Google Pay payment method requires the merchant to implement the following operations:

|Method| Description
|---|---
|[googlepay/echo](Methods-for-Google-Pay#googlepay-echo-operation)|Getting parameters for Google Pay initialisation.
|[googlepay/init](Methods-for-Google-Pay#googlepay-init-operation)|Initialisation of Google Pay payments for googlepay@shop.
|[googlepay/process](Methods-for-Google-Pay#googlepay-process-operation)|Start of Google Pay payment process.



### Auxiliary methods

The following operations are optional: 

|Method| Description
|---|---
|[echo/customer](Basic-methods#echo-customer-operation)|Operation to retrieve the stored customer data.


