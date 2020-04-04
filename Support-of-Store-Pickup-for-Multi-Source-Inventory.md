## Table of Contents
* [How does Store Pickup work from a Customer point of view](#how-does-Store-Pickup-work-from-a-Customer-point-of-view)
* [How does Store Pickup work from a Merchant point of view](#How-does-Store-Pickup-work-from-a-Merchant-point-of-view)
* [Grooming meeting notes](#Grooming-meeting-notes)
* [Race condition between orders](#Race-condition-between-orders)
* [Video resources](#video-resources)
* [Reading resources](#reading-resources)
* [UI mockups](#UI-Mockups)
* [GitHub tickets](#github-tickets)

## How does Store Pickup work from a Customer point of view 

Customer places an order and waits to receive a "Ready for pickup" e-mail. (This is a separate e-mail from the order confirmation.) Bring his ID, credit card, and order number to the store and pick up the ordered items. 

At the time when the order is being placed on the **"Shipping"** step, we introduce an ability to choose "Store Pickup" out of allowed shipping methods. 

![](https://i.imgur.com/LsxFDfr.png)

**We apply an assumption that each order should be fulfilled just from the only pickup location (which is considered as shipping address).**

****Note**: if some need to specify different pickup locations per cart item(-s), internally that could lead to functionality similar to Multi-Shipping (or integration with Multi-Shipping) when several orders created, for each corresponding pickup location.

In MVP functionality it's proposed to avoid integration with Multi-Shipping and provide an ability to choose a single Store Pickup location from Drop-Down box:
![](https://i.imgur.com/7MT67gH.png)

When Customer chooses pickup location Magento as before creates reservations for global stock (not to specific Source).

****Note**: Maybe makes sense to add extension attribute to Order object and specify Source which should be used to fulfill the order OR we can detect the Source checking whether Shipping address matches the addresses of our Sources.

****Note**: If there are not enough Qty on specified Source to fulfill the Order, an internal transportation from other sources should be made to the selected one. 
Say, our "Salable Quantity" on "Custom Stock" is 10 for SKU-1. "Custom Stock" consists of three sources:
- Source A, which contains 5 items of SKU-1
- Source B, which contains 4 items of SKU-1
- Source C, which contains 1 item of SKU-1

Altogether it gives us 5 + 4 + 1 = 10
If Customer has ordered 8 items of SKU-1 and chosen "Source A" for Store Pickup:
- the system will create Reservation for -8 for SKU-1 on "Custom Stock" (not Source A)
- merchant has to move 3 items of SKU-1 from Source B -> Source A to fulfill the order
- when required 3 items are moved to Source A (so, the order is fulfillable) merchant initiate delivery of "Ready for pickup" e-mail, which notifies Customer that he can come to the store to grab all ordered items.

## How does Store Pickup work from a Merchant point of view 

A merchant should have the ability to specify which Sources support Store Pickup. To do so we have to introduce corresponding Extension Attribute for **Source** entity and provide an ability to specify one via both Admin UI on the Source editing page and Web APIs. Based on the attribute value (whether it set) we will add the corresponding Source to the Store Pickup Drop-Down list.

For orders placed with Store Pickup shipping method, we have to skip the Source Selection Algorithm step, as this information known in advance. 
But merchant has to be informed that there is not enough Qty to fulfill the order and internal shipping should be done to fulfill one, in the case when the selected source does not allocate all requested product Qty. 

## Grooming meeting notes

- It was decided that the described mechanism is good enough for Store Pickup MVP implementation
- Also we will add "Ready for Pickup" button to Order Admin page for orders created with Store Pickup method, click on this button will initiate email notification to customer if there are enough Qty on selected source to fulfill the order, if not merchant would be provided to use Source Selection algorithm to make **Internal Transition** (from Source B -> Source A in example above). Shipping address in this case is Selected Source (Source A).
- This internal shipment **should NOT** lead to compensational reservations to be created. 
- Thinking in UX, it would be nice to customer choose if he will pickup product before fill the shipping address otherwise the customer will fill all shipping information that will be hide and replaced by store address.
- If the customer chooses store pickup, the billing address should be always different from the shipping address.
- It would be more accurate with Store Pickup support to call the step ["Delivery Method" instead of "Shipping"](https://twitter.com/DouglasPlumley/status/1073901164905857025).  Also would be a more applicable name for digital assets as well.
- About the dropdown to choose the store, the suggestion is to be like:
![](https://i.imgur.com/wcqGFii.png)
search field and each option should display the store address with pickup time window
so the customer can search by store address or name for example

## Race condition between orders

To prevent a race condition between orders. Which could happen in a next case:

The "Salable Quantity" on "Custom Stock" is 10 for SKU-1. "Custom Stock" consists of three sources:
- Source A, which contains 5 items of SKU-1
- Source B, which contains 4 items of SKU-1
- Source C, which contains 1 item of SKU-1

Altogether it gives us 5 + 4 + 1 = 10
Now there are 2 Customers coming to the site to place orders:
- Customer 1 orders 2 items of SKU-1 and choose a general delivery method (NOT Store Pickup)
- Customer 2 orders 4 items of SKU-1 and choose as a delivery method Store Pickup

With current behaviour of Source Selection Algorithm it could happen that if Customer's 1 order would be processed first, the SSA may suggest to make Source deduction from "Source A" which will lead to insufficient Quantity of SKU-1 (`5 - 2 < 4`) to fulfill the order placed by Customer 2.

To prevent this situation it's proposed to apply a rule that Store Pickup orders have higher priority than others, and SSA should work not with Source Availability Quantity, but with `Source Availability Quantity minus all store pickup ordered quantities`. In the case above it means that SSA for Customer 1 order should take Order placed by Customer 2 into account even so Order 2 was placed later, and the inbound data for SSA would be:
- `Source A: 5 - 4 = 1` (subtract all store pickup items for this Source)
- Source B: 4
- Source C: 1

## Video resources

* [Magento MSI Open Grooming. December 12, 2018 Store Pickup support for MSI](https://www.youtube.com/watch?v=S23tExfo4Mk)
* [Magento MSI Open Grooming. March 21, 2019 Store Pickup support for MSI](https://www.youtube.com/watch?v=6GXMQGEpVg0)
* [Magento MSI Open Demo. March 22, 2019](https://www.youtube.com/watch?v=f4m92oKLlGs)
     - [2:00](https://youtu.be/f4m92oKLlGs?t=120) - presentation of [#2030: Add an ability to Mark Orders placed with Store Pickup](https://github.com/magento/inventory/issues/2030)
     - [28:06](https://youtu.be/f4m92oKLlGs?t=1686) - Brief summary of March 21 Grooming session
* [Magento MSI Open Demo. April 13, 2019](https://www.youtube.com/watch?v=T83mAuZbgP8)
     - [47:20](https://youtu.be/T83mAuZbgP8?t=2840) - presentation & discussion of [#2034: Add "Ready for Pickup" button on the Order page in Admin Panel which notifies Customer that Order could be picked up](https://github.com/magento/inventory/issues/2034)
* [Magento MSI Open Demo. May 24, 2019](https://www.youtube.com/watch?v=U8Ealhtn92Y)
     - [5:30](https://youtu.be/U8Ealhtn92Y?t=330)
        - presentation of [Store pickup orders race condition: reserve source items QTY #2032](https://github.com/magento/inventory/issues/2032)
        - presentation of [Source Entity expansion with Pickup Location attributes #2182](https://github.com/magento/inventory/issues/2182)
* [Magento MSI Open Demo. June 7, 2019](https://youtu.be/QTASdKWtY3E)
     - [4:00](https://youtu.be/QTASdKWtY3E?t=240) - presentation of [Shipping / Pick In Store switcher on Checkout #2227](https://github.com/magento/inventory/issues/2227)
* **[MageCONF 2019 - Oleksandr Kravchuk& Maksym Novik: The story of one contribution: In-Store Pickup](https://www.youtube.com/watch?v=3JfvNhhHgi0)**     
* **[MSI In-Store Pickup Demo, 7 Feb 2020](https://www.youtube.com/watch?v=-na0X-357Dk)**
    - General In-Store Pickup overview  
* [MSI Bundle Product Support & In-Store Pickup, 20 Mar 2020](https://www.youtube.com/watch?v=_AGJXAscWhw)
     - **[16:00](https://youtu.be/_AGJXAscWhw?t=960) - feature presentation:**
        - [On checkout flow show sources where all cart products are available for pickup #2834](https://github.com/magento/inventory/issues/2834)
        - [Hide store pickup during order submissions if one of the products is not available for pickup #2826](https://github.com/magento/inventory/issues/2826)
        - [Hide store pickup on the Checkout if one of the products in cart is not available for pickup #2825](https://github.com/magento/inventory/issues/2825)     

## Reading resources
* [Magento 2 In-Store Pickup](https://medium.com/@swnsma/magento-2-in-store-pickup-82b8f69676db), May 2019, by [Oleksandr Kravchuk](https://github.com/swnsma)

## UI Mockups

Mockups - https://magento.invisionapp.com/share/MGPPI7MRJYN#/screens/337877902

Shipping page:
![](https://i.imgur.com/n65okfX.png)

![](https://i.imgur.com/z8TWlVD.png)

![](https://i.imgur.com/bG9rGsa.png)

## GitHub Tickets

Label to find all In-Store Pickup related tickets - [Store Pickup](https://github.com/magento/inventory/issues?q=is%3Aissue+is%3Aopen+label%3A%22Store+Pickup%22)