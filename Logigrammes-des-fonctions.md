Function initCart()
@startuml
start
:$_SESSION['cart'] = tableau[];
stop
@enduml

Function AddProductCart(int $postId, int $postNumber)
@startuml
start
if (exist $postId in $_SESSION['cart']) then 
:quantity = exquantity + newquantity;
else
:create new $postId & $postNumber in $_SESSION['cart'];
endif
@enduml

Function deleteProductCart(int $idProduct)
@startuml
start
:unset($_SESSION['cart'][$idProduct]);
stop
@enduml

Function updateProductCart()
@startuml
start
repeat :
if ($_POST[$id] == 0) then
:deleteProductCart($id);
else
:$_SESSION['cart'][$id] = $_POST[$id];
endif
repeat while (foreach($_SESSION['cart'] as $id => $quantity))
@enduml