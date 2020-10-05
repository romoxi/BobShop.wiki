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

**2. we need a REST API app**
- [My Apps & Credentials] > [Create app]
     - this app have to be joined to one of the account from step 1. 
     - the provided 'Client ID' and 'Secret' will be used later

**3. transfer money from account to account** 
 
**3.1 PayPal want us to create an 'order'**
- the order contains a ammount, currency and some info about the payee (merchant)
- there is **not** reference to the payer (buyer, customer) at this time
- as a response we get an 'id' and a 'status' and some other stuff
     - status is 'CREATED'
     - now we can let us show the order and get the approval-Link

**3.2 the payer have to approve the 'order'**
- for this there is a spezial URL > the approval-link vom 3.1
- the payer (buyer, customer) have to login with that link
     - status is now 'APPROVED'
     - in addition the name and address from the payer are set

**3.3 finally we can capture the order**
- again we let us show the order
     - status is 'APPROVED'
     - name and address are set (should we check this with our data?)
     - the approval-link is removed
- if the status is 'APPROVED' we can capture the order
     - status changes to 'ELIGIBLE'
     - and after a new show order statement status becomes 'COMPLETED'



