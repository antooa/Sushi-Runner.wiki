#### Efficient solution for comfortable delivery systems management
Application for sushi delivery services accelerating the ordering process. System is divided into Administrator, Moderator, Customer, and Delivery subsystems. Customer can easily order several products listed in the application, Moderator specifies detailes and confirms orders and then, order is being delivered. Administration subsystem allows to manage available meals and track the status of the orders. Convinient tools provided by Sushi Runner simplifies order processing for the whole sushi delivery business.

--------------------------------

### Subsystems

#### Moderator Management 

|№  |Use Case        |Role     |Description|Action Method                            |
|:-:|:---------------|:-------:|-----------|:----------------------------------------|
|MM1|Review order    |Moderator|    Reviews order details       |ReviewOrder(ReviewOrderViewModel model)  |
|MM2|Change order    |Moderator|     Edits order details      |ChangeOrder(ChangeOrderViewModel model)  |
|MM3|Confirm order   |Moderator|     Comfirms that all order details are correct and valid and is applicable for processing      |ConfirmOrder(ConfirmOrderViewModel model)|


#### Chef Managment

|№  |Use Case                |Role|Description|Action Method                                    |
|:-:|:-----------------------|:--:|-----------|:------------------------------------------------|
|OM1|View order details      |Chef|    Sees and checks order details to get the list of meals       |ViewOrderDetails(ViewOrderDetailsViewModel model)|
|OM2|Accept order            |Chef|     Accepts order and starts processing it      |AcceptOrder(AcceptOrderViewModel model)          |
|OM3|Reject order            |Chef|     Rejects order for a valid reason      |RejectOrder(RejectOrderViewModel model)          |
|OM4|Change meal availability|Chef|     Change meal availability depending on the fact whether it is pesent and available      |ChangeMealAVL(ChangeMealAVLViewModel model)      |
|OM5|Finish order            |Chef|     Finishes order and notifies manager about it      |FinishOrder(FinishOrderViewModel model)          |


#### Customer Management

|№  |Use Case         |Role    |Description|Action Method                                |
|:-:|:----------------|:------:|:----------|:--------------------------------------------|
|CM1|Search meal      |Customer|     Searches if the specific meal is present and available      |SearchMeal(SearchMealViewModel model)        |
|CM2|Add meal to order|Customer|      Adds meal to order     |AddMealToOrder(AddMealToOrderViewModel model)|
|CM3|Place order      |Customer|    Confirms the list of meals in order and places it       |PlaceOrder(PlaceOrderViewModel model)        |


### 1. Use case diagrams

#### 1.1. General use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/GeneralUseCaseDiagram.png)

#### 1.2. Customer use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/CustomerUseCaseDiagram.png)

#### 1.3. Chef use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/KitchenUseCaseDiagram.png)


#### 1.4. Moderator use case diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/ModeratorUseCaseDiagram.png)

#### 2. Sequence diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/SequenceDiagram.png)

#### 3. Class diagram

![](https://raw.githubusercontent.com/antooa/Sushi-Runner/dev/Diagrams/DomainModel.png)
