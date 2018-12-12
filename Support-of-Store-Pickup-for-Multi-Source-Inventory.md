## How does Store Pickup work from Customer point of view 

Customer place the order and wait to receive a "Ready for pickup" e-mail. (This is a separate e-mail from the order confirmation.) Bring his ID, credit card, and order number to the store and pick up the ordered items. 

At the time when the order is being placed on the **"Shipping"** step we introduce an ability to choose "Store Pickup" out of allowed shipping methods. 

![](https://i.imgur.com/LsxFDfr.png)

**We apply an assumption that each order should be fulfilled just from the only pickup location (which is considered as shipping address).**

****Note**: if some need to specify different pickup locations per cart item(-s), internally that could lead to functionality similar to Multi-Shipping (or integration with Multi-Shipping) when several orders created, for each corresponding pickup location.

In MVP functionality it's proposed to avoid integration with Multi-Shipping and provide an ability to choose single Store Pickup location from Drop-Down box:
![](https://i.imgur.com/7MT67gH.png)