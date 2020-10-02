This is a basic introduction in the payment system of PayPal. 

BobShop use paypal just for sending and receiving money. Additional features like cart etc are not used.

Paypal offers a sandbox for testing our scripts.

## Set up PayPal (here we will setup the sandbox)
- First you need a PayPal Account
- Developers use this URL https://developer.paypal.com
- Log into Dashboard

**1. we need some Accounts**
- [SANDBOX] > [Accounts] you can create some accounts for testing (we need at least 1 for the payer and 1 for the payee)
- Take a look at the Account details:
     - The 'Account ID'  is later called 'merchant_id' (in case the account is the merchant)
     - Password: Change the password and you can try to login with https://sandbox.paypal.com

**2. we a REST API app**
- [My Apps & Credentials] > [Create app]
     - this app have to be joined to one of the account from step 1. 
     - the provided 'Client ID' and 'Secret' will be used later

**3. transfer money from account to account**
- PayPal want us to create an 'order'
     - the order contains a ammount, currency and some info about the payee (merchant)
     - there is no reference to the payer (customer)
     - when we create the order we will get an ID
- the payer have to authorize the 'order'
     - for this there is a spezial URL
- finally we can 

