Sushi-Runner

This is an application for sushi delivery services. Sushi Runner provides a solid tool purposed to accelerate the ordering process for client. In addition to the comfortable interface, the application has instruments for tracking employees and management of the entire system.

***
Subsystems

Moderator Management 

|  №  	|    Use Case 	| Role  	| Description 	| Action Method                     	|
|:---:	|------------:	|-------	|-------------	|-----------------------------------	|
| MM1 	|    Add meal 	| Moderator 	|             	| Add(AddMealViewModel model)       	|
| MM2 	|   Edit meal 	| Moderator	|             	| Edit(EditMealViewModel model)     	|
| MM3 	| Delete meal 	| Moderator	|             	| Delete(DeleteMealViewModel model) 	|

Chef Managment

|  №  	|                 Use Case 	| Role 	| Description 	| Action Method                                     	|
|:---:	|-------------------------:	|------	|-------------	|---------------------------------------------------	|
| OM1 	|    View order details    	| Chef 	|             	| ViewOrderDetails(ViewOrderDetailsViewModel model) 	|
| OM2 	|       Accept order       	| Chef 	|             	| AcceptOrder(AcceptOrderViewModel model)           	|
| OM3 	|       Reject order       	| Chef 	|             	| RejectOrder(RejectOrderViewModel model)           	|
| OM4 	| Change meal availability 	| Chef 	|             	| ChangeMealAVL(ChangeMealAVLViewModel model)       	|
| OM5 	|       Finish order       	| Chef 	|             	| FinishOrder(FinishOrderViewModel model)           	|

Customer Managment

|  №  	|          Use Case 	| Role     	| Description 	| Action Method                                 	|
|:---:	|------------------:	|----------	|-------------	|-----------------------------------------------	|
| CM1 	|    Search meal    	| Customer 	|             	| SearchMeal(SearchMealViewModel model)         	|
| CM2 	| Add meal to order 	| Customer 	|             	| AddMealToOrder(AddMealToOrderViewModel model) 	|
| CM3 	|    Place order    	| Customer 	|             	| PlaceOrder(PlaceOrderViewModel model)         	
    