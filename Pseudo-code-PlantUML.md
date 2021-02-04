Pseudo-code du fonctionnement général du panier et des fonctions associées

@startuml
start
:session_start();
if (Not exist $_session[‘cart’]) then
:initCart();
endif
repeat : ;
repeat while (bouton not activated)
:fakeCart();
:MAJ header avec totalCart();
stop



start
:function initCart();
:variable $_SESSION['cart'] : tableau;
stop


start
:function fakeCart($pdo);
:tableau $product1 = [1, 4];
:tableau $product2 = [3, 2];
:tableau $product3 = [2, 6];
:$_SESSION['cart'][0] = $product1;
:$_SESSION['cart'][1] = $product2;
:$_SESSION['cart'][2] = $product3;
stop


start
:function totalCart($pdo);
:$total = 0;
:foreach($_SESSION['cart'] as $product);
:$price & $vat = query(price, vat);
:$total = $total + $product['$quantity'] * priceWithVat($price, $vat);
:end foreach;
:return $total;
stop
@enduml