@startuml
start
:session_start();
if (Not exist $_session[‘cart’]) then
:initCart();
endif
repeat : ;
repeat while (bouton not activated)
:addProductCart();
:MAJ header avec totalCart();
:updateProductCart();
stop



start
:function initCart();
:variable $_SESSION['cart'] : tableau;
stop


start
:function addProductCart($postNumber, $postId);
if (exist $postId in $_SESSION['cart']) then 
:quantity = exquantity + newquantity;
else
:create new $postId & $postNumber in $_SESSION['cart'];
endif

start
:function updateProductCart()
foreach ($_SESSION['cart'] as $product)
:$product = postNumber;
:end foreach;
stop
@enduml