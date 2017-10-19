#### Normal Click
A normal [left] click will advance [increment] the status of the square - provided it actually can:-
* a drop can never increment past status "packed" (10)
* the "picker's screen" http://routings.click/gun  cannot increment past "picked" (8) 
    ( see "Tailored Versions" page of this Wiki )
* a van cannot increment past "loaded" (4)

#### Right Click
A Right click will decrement "roll back" the status to the previous one in the natural progress - provided it is within range and allowed:-
* vans cannot "roll back"
    ( each click forwards requires the clicker to confirm )
* a drop cannot decrement from "printed" to "short"
    ( that requires a "force" - see below )

#### Force
Sometimes you want to "force" the status to something without "going through the usual channels".

For now, two scenarios are identified:-
* when there is a problem with an order, requiring that you delay its picking.

    This might be a replenishment problem - probably one that the system didn't know about ( as printing is prevented if any lines on the order have insufficient items "on the pick face" ).
* a picked order is found and its status is showing as "printed".

    This means that if you click it [supplying the name on the paper as to "who is picking?"] and then click again, THAT PICKER HAS A SUPERFAST PICK RATE.   

To work around these issues, we have two special clicks available
* "force"

    Ctrl + Left Click

    When a drop is at status "printed", you can Ctrl + Left Click and "force" it to "short".

    You are prompted to confirm this is what you want.
* "revert"

    Ctrl + Right Click 

    When a drop is at status "short", you can Ctrl + Right Click and "force" it to back "printed".

    You are prompted to confirm this is what you want.

    ALSO:-

    When a picked order is found and its status is showing as "printed", you can Ctrl + Right Click it.

    This is not "revert"-ing anything - it is just "force"-ing a drop to a status other than "short".

    In the is case, we are "force"-ing it to "picked".

    This might be confusing but
    * it means that any valid click on a drop has only one outcome
    * devious pickers will have to know they have to "revert" a "printed" drop to "picked" if they want to quietly make some picks "anonymous":

    They could wait as long as possible to click their next order, but these long gaps would be very obvious.

    Ctrl + Right clicking takes the whole pick [and themselves] "out of the equation".



