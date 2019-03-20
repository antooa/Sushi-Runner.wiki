#### Efficient solution for comfortable delivery systems management
Application for sushi delivery services accelerating the ordering process. System is divided into Administrator, Moderator, Customer, and Delivery subsystems. Customer can easily order several products listed in the application, Moderator specifies detailes and confirms orders and then, order is being delivered. Administration subsystem allows to manage available meals and track the status of the orders. Convinient tools provided by Sushi Runner simplifies order processing for the whole sushi delivery business.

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

|№  |Use Case         |Role    |Description|Action Method                                |
|:-:|:----------------|:------:|:----------|:--------------------------------------------|
|CM1|Search meal      |Customer|           |SearchMeal(SearchMealViewModel model)        |
|CM2|Add meal to order|Customer|           |AddMealToOrder(AddMealToOrderViewModel model)|
|CM3|Place order      |Customer|           |PlaceOrder(PlaceOrderViewModel model)        |


### Use case diagrams

#### General use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/GeneralUseCaseDiagram.png)

#### Customer use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/CustomerUseCaseDiagram.png)

#### Chef use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/KitchenUseCaseDiagram.png)


#### Moderator use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/ModeratorUseCaseDiagram.png)

#### Sequence diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/SequenceDiagram.png)

#### Class diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/DomainModel.png)
