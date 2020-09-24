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