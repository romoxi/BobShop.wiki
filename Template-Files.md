Smarty template files are used for layout.

The template files (*.tpl) are located in:

     `\templates\wiki-plugins\`

and are named as followed

     `wikiplugin_bobshop_*.tpl`

where * is the name of the template

## shop.tpl
Shows all products.

A button links to the detailpage is provided


## shop_article_detail.tpl
Shows one product in Detail. 

The add to cart button is displayed.

If there is a wikipage stored in the products tracker, it will be displayed.


## cart.tpl
Shows the shopping cart


## cashierpage.tpl
Summary of the cart, shippment and userdata
Userdata is included (userdetail_inc.tpl)
Cart is included (cartdetail_inc.tpl)
Selection for payment is provided

**Required FORM action is:**
- action="tiki-index.php?page=bobshop_checkout"

**Required FORM fields are:**
- payment > itemId from tracker payment
- revocation > time
- tos > time
- action > checkout (hidden)

