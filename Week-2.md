### Objective : Introduce arithmetic and user input and output.  

### Project : Calculator 

### Lesson Plan
* Review basic variables
* Introduce concept of unsigned, signed ints
* Introduce overflow
	* Can cause significant errors in calculations due to capacity of the type
* User input / output
	* Examples of real life user input/output (vending machines, microwave)
* Executables
	* Python <name>
	* Very simply : something that the computer is able to run
* Introduce * / + -
* Flow charts
	* if statements
	* if else statements
	* while loops
	* for loops
* Simple calculator project
	* Prompt for, store and echo user input for first operand
		* Iterate for operation and second operand
		* Raw_input will take in an input as a string
	* Identify which operation is being specified
	* Calculate result and output 
		* What is casting? 
		* Because raw_input considers our operands as strings, we need to convert, or “cast” these into integer types in order to calculate our equation
	* But what happens if users put in an operation that isn’t valid? 
		* When we prompt for the operation, we can limit what characters we accept to the four operations we support
		* Reprompt if outside our scope
		* Introduce global and local variables
	* What else might go wrong in this program?
		* Encourage discussion leading towards non-numbers
			* How can we solve this? 
		* We can check to see if the user input is a sequence of numbers
			* isdigits() function helps us with this
				* But what about negative numbers? Isdigits does not handle this case
			* Use string indexing to solve this problem
				* Check for - sign and check to see that the rest of the number is made up of digits
			* Introduce ‘break’ concept
				* Allows us to “break” out of our loop because it passes our negative number check
			* But we must make sure that the string has at least two characters in order to check for both a negative sign and string
				* Introduce len() function
				* Introduce nested loops
			* What about divide by 0 errors?
				* Have a check in the divide function that checks if the second operand is 0 and output an error alert
