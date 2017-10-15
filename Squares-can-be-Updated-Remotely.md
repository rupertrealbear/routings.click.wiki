### 100% Timely Clicks
Being able to trust that the display is up to date means
* pickers can decide which is the best order to take next 

    ( to fulfill vans in the right sequence ) 
* packed orders can be lined up for up to **two** vans

    ( in the sequence they are going on the van )
* gaps can be left for larger orders that are taking too long
* orders in the correct sequence can be loaded on the van as soon as possible

    ( leaving much more space in the warehouse )

If the "guns" have arrived then then you _could_ have their supporting system them [and the packing software] update **routings.click** - rather than resorting to constant reminders to everyone about remembering to "click".

#### Coded Instructions
Click on the large wording under the colour key and it will reveal coded "instruction"s on their way in <<< and out >>> as clicks on orders are shared will other open screens. 
![ajax](http://routings.click/github-img/Ajax.png) 

Your screen shares its "instructions" simply by posting them to  

http://localhost/ajx  or   http://routings.click/ajx  

This puts the "click" on the server [for the next ten seconds].  
Other open screens "receive" any clicks remaining on the server [every five seconds] through Ajax.

The above URLs are not suitable for **any** external program to post to.  

Instead, there is
  
http://localhost/access  or   http://routings.click/access

where "instructions" can be posted, one at a time - whereas **routings.click** can queue up its [slightly different] "instructions" between spaces.

An external "instruction" begins with
1. an order number or [van]/[drop]
2. a single character describing a change in status for that order
3. the number of that new status, 
4. if starting a new pick - the picker's name or initials.

Rather than all the latest "instructions" from the server, a completed post returns a result number: 
* either a new status number for the order in question or
* some kind of error number [external input can never be trusted]

#### Posting Demos
Posting from a simple web page to  http://locahost/access  is shown by

`post.htm`

Posting to  http://routings.click/access  is shown by

http://routings.click/post.html

Posting from an MS Excel book is demonstrated through

`Remote_Update_Routing.xlsm`  

which posts synchronously ( waiting until post is finished ) clearly unsuitable for production.

Posting via an MS Access database is demonstrated through

`Remote_Update_Routing.accdb`  

which posts asynchronously and logs [numeric] responses in a rudimentary fashion - to indicate, generally, what could be involved. 
