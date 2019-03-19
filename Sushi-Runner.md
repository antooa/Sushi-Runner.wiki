Application for sushi delivery services accelerating the ordering process.
It provides tools for tracking customer orders and quickly responding to them.
The system allows to manage available meals, track the status of the order.

--------------------------------

### Subsystems

#### Moderator Management 

|№  |Use Case        |Role     |Description|Action Method                            |
|:-:|:---------------|:-------:|-----------|:----------------------------------------|
|MM1|Review order    |Moderator|           |ReviewOrder(ReviewOrderViewModel model)  |
|MM2|Change order    |Moderator|           |ChangeOrder(ChangeOrderViewModel model)  |
|MM3|Confirm order   |Moderator|           |ConfirmOrder(ConfirmOrderViewModel model)|


#### Chef Managment

|№  |Use Case                |Role|Description|Action Method                                    |
|:-:|:-----------------------|:--:|-----------|:------------------------------------------------|
|OM1|View order details      |Chef|           |ViewOrderDetails(ViewOrderDetailsViewModel model)|
|OM2|Accept order            |Chef|           |AcceptOrder(AcceptOrderViewModel model)          |
|OM3|Reject order            |Chef|           |RejectOrder(RejectOrderViewModel model)          |
|OM4|Change meal availability|Chef|           |ChangeMealAVL(ChangeMealAVLViewModel model)      |
|OM5|Finish order            |Chef|           |FinishOrder(FinishOrderViewModel model)          |


#### Customer Management

|№  |Use Case         |Role    |Action Method                                |
|:-:|:----------------|:------:|:--------------------------------------------|
|CM1|Search meal      |Customer|SearchMeal(SearchMealViewModel model)        |
|CM2|Add meal to order|Customer|AddMealToOrder(AddMealToOrderViewModel model)|
|CM3|Place order      |Customer|PlaceOrder(PlaceOrderViewModel model)        |
