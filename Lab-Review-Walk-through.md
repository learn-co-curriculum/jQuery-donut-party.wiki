# Review Walkthrough

1. First define `DonutCounter`
	
	```javascript
	function DonutCounter (){
	}
	
	```
2. Now `InspectElement` for `Guests` `+` button.
3. The `+` button has a `add` class we can use.
4. Actually `Guests` and `Donuts` have a `+` button with the same class name.
5. Lets create an EventListener for both buttons.

	```javascript
	DonutCounter.prototype.addListenerForPlus = function() {
     $('.add').click(function(){
       debugger;
     });
   };	
```

	**HINT :** Put a `debugger` to your `click` function to see what `this` is.

	**Make mistake**  Go to your browser and try to hit debugger, you want be able, because your `DonutCounter()` is not calling that prototype.

6. Add the prototype `addListenerForPlus()` to `DonutCounter()`

	```javascript
	  function DonutCounter (){
       this.addListenerForPlus();
     }
	```
7. Now in our `addListenerForPlus` function we need to find the `currentCount` and set it equal to a variable.
	`var currentCount = $(this).parent().find('h3 span').text();`
8. The object is a String before we can add anything to it we need to turn it into an Integer then increase the Count and assign it to a new variable `newCount`.
	`var newCount = parseInt(currentCount) + 1;`
	
9. And last step for this Listener is to change the Text for the Count. This is how your prototype should look:
	
	```javascript
	$('.add').click(function(){
     var currentCount = $(this).parent().find('h3 span').text();
     var newCount = parseInt(currentCount) + 1;
     $(this).parent().find('h3 span').text(newCount);
   });
	```
10. Create a new prototype for the `-` button
	
	```javascript
	DonutCounter.prototype.addListenerForMinus = function() {
     $('.remove').click(function(){
        var currentCount = $(this).parent().find('h3 span').text();
        var newCount = parseInt(currentCount) - 1;
        $(this).parent().find('h3 span').text(newCount);
     });
   };
	```
	**NOTE** This will not pass the test because we need to add an `if-clause` for when the count is already 0.
	
	```javascript
	DonutCounter.prototype.addListenerForMinus = function() {
     $('.remove').click(function(){
       var currentCount = $(this).parent().find('h3 span').text();
       if (currentCount > 0){
         var newCount = parseInt(currentCount) - 1;
         $(this).parent().find('h3 span').text(newCount);
       } 
     });
    };
```
11. Now we need to change the Message that will show in the `#status` when clicked on the `Check` button.
	
	```javascript
	DonutCounter.prototype.getOutcome = function(){
    $('#check button').click(function(){
 
    });
   };
	```
12. We need to find out what the `guestCount` and `donutCount` is.
	
	```javascript
	DonutCounter.prototype.getOutcome = function(){
    $('#check button').click(function(){
 		var guestCount = $('.guest-count').text();
      var donutCount = $('.donut-count').text();
    });
   };
	```
	
13. Now we can add add the `if-clauses` we need to pass the test
	
	```javascript
	DonutCounter.prototype.getOutcome = function(){
    $('#check button').click(function(){
 		var guestCount = $('.guest-count').text();
      var donutCount = $('.donut-count').text();
      
      if (guestCount === "0"){
        $('#status').text('Invite someone you jerk!');
      } else if (guestCount > donutCount){
        $('#status').text('Guests are sad :(');
      } else if(donutCount/guestCount > 4){
        $('#status').text('ARE YOU TRYING TO KILL US ALL!?');
      } else if (donutCount >= guestCount){
        $('#status').text('Guests are having a blast!');
      }
    });
   };
	```
	**NOTE:** The `ARE YOU TRYING.. ` needs to be before the `donutCount >= guestCount` this would be a good time to make a mistake.