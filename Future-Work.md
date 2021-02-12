### Subscribe to Newsletter Feature
* The success case first **must have a cleaning phase** (unsubscribe) in order to be able to use the same email on each execution. This cleaning step could be implemented via **API call**.

### Cart Feature
In order to test the Cart Feature, many other scenarios should be included. Here follows a **small subset** of them:
* Increase the quantity of the item from the cart
* Remove some items from the cart
* Remove all items from the cart
* Click on an item in the cart and verify that the user is redirected to the product detail page
* Check that the price of the cart is discounted when we apply a valid coupon
* Verify that the user is able to mark his order as a gift

### Framework Related
* A **log-rotate feature** could be useful for the results folder. **Each run will overwrite the previous results**, if they're not moved manually to other folder.

### Error Messages
* Each messages copy could be validated independently. Two solutions for it could be:
- These could be passed individually as a step parameter. (Worst solution, since a change in the copy cost be a larger refactor)
- Centralise the copies in the already developed data.properties file. (Best Solution)