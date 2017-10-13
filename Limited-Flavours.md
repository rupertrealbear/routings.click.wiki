# Limited Flavours
### Complete Click Freedom is Dangerous
Ahead of any further system integration in the warehouse, access to **routings.click** can be shared on several screens (assuming the URL is white-listed by IT).

The colouring of the squares is shared [every 5 seconds] with other screens which self-update automatically.

This allows more than one person to be responsible for updating the display ( leading to possible omissions ).

However, a new person could click something with no idea where or what to do - or a curious person could click away, merrily, just to see what happens.

### Restricting Access according to "job"
The index of http://locahost is one of the "limited" flavours of the routing ( which will only work on a van square on the first row - once all its drops, underneath, have progressed to status "packed" ).

"limited" flavours can be provided for specific groups of people - and prevent "unauthorised" clicking of squares not in the relevant range of status:-

* http://locahost/gun will only work on drop squares of status "printed" | "picking" ( relevant to pickers ).  When a drop of status "printed" is clicked, a prompt appears for the picker's name [which is added to the square's HTML title attribute].

* http://locahost/pack will only work on drop squares of status "picked" | "packing" ( relevant to packers )

* http://locahost/god is for "God mode" ( NOT "limited", as such ) and will work on drop squares of status "printed" . . "packing" and also on van squares of status "waiting" | "loading".   This will be useful:-
    * to a supervisor, who needs to tidy up omissions and fix "mistakes" that other aren't sure how to fix.
    * where only one display is being used - maybe with routings.click on a single un-networked machine, ahead of white-listing by IT (or if the internet goes down)
    One or a few people can progress the squares for pickers|packers|loaders who call out the orders they are starting|finishing.
