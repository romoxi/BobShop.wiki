# Required Trackers

## bobshop_config
Global config for the shop

Fields
- shop_name, Text Field
- active, Text field
- add_to_cart_button_text, Text Field
- cashierbutton, Text Field
- shippingCostCat1, numeric (shipping costs for articel with shipping cat 1)
- shippingCostCat2
- taxrateCat1;
- taxrateCat2;
-

## bobshop_orders
Orders per session
 
Fields
- order_number
- session_id
- user

## bobshop_order_items
The items per order

Fields
- article_number
- order_number
- quantity

## bobshop_products
The products to be sold.

Fields:
- articleId (text); unique Id for the article
- name (text); name of the product
- description (textarea); 
- price (number); price without VAT
- taxrateCat (number); tax rate from the config tracker (0 if no tax)
- shippingCat (number); category from the config tracker for calculate the shipping costs
- category (text); product category
- pic1 (files); picture
- wikipage (wiki page); the first line is the name of a wikipage

