@startuml
if (isset($_POST[idProduct])) then
:fuction addProductCart;
endif

if (isset($_Post[updateCart])) then
:fuction updateProductCart;
endif

if (isset($_GET[delete])) then 
:fuction deleteProductCart;
endif

:afficher panier;
@enduml

![](http://www.plantuml.com/plantuml/png/XS-n2i90383X_PuYWqFx2krI476qOBSY4fg41kfTkSkzlwTIH1GSmvzya2uPHiktnQb0fIcnLRjhVpeFer8V0-N9BdKDDhDtZPH9WmUahUtBTUlOauhx94AoCQ-4ne-TR-FL_Z77mp0IBsoy2V0cdk4dqQ28JZD7MD4hnzPrfPGtxm00)