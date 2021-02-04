@startuml
start
:Demarrage session[];
if (No $_session[‘cart’]) then
:Create $_session[‘cart’];
endif
repeat : ;
repeat while (bouton not activated)
:remplir panier;
:MAJ panier header;
stop
@enduml