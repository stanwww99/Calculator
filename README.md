Features of the Arduino Calculator
1. Basic Two-Operand Arithmetic
•	Addition (+)
•	Subtraction (−)
•	Multiplication (×)
•	Division (÷)
•	Exponentiation (^)
2. Single-Operand Scientific Functions
•	Sine (sin)
•	Cosine (cos)
•	Tangent (tan)
•	Logarithm base 10 (log₁₀)
3. Decimal Number Support
•	Allows entry of integer and decimal parts separately.
•	Supports calculations with floating-point values.
4. Positive and Negative Number Input
•	# selects a positive number.
•	* selects a negative number.
•	Works for both operands.
5. Scientific Angle Conversion
•	Automatically converts degrees to radians before performing: 
o	sin
o	cos
o	tan
6. LCD User Interface
•	16×2 I2C LCD display.
•	Shows prompts and instructions for each input step.
•	Displays calculation results clearly.
7. 4×4 Keypad Input
•	Used to enter numbers and choose operations.
•	A, B, C, D keys select arithmetic operations.
•	# and * used for confirmations and sign selection.
8. Separate Function Buttons
Dedicated buttons for:
•	Sin
•	Cos
•	Tan
•	Log₁₀
9. Negative Result Indicator
•	LED turns ON when the result is negative.
•	LED turns OFF for positive results and errors.
10. Absolute Value Display
•	Results are displayed as absolute values on the LCD.
•	LED indicates whether the original result was negative.
11. Overflow Protection
•	Detects results with magnitude ≥ 10¹⁶.
•	Displays "Out of Range" or "Overflow Error" instead of invalid values.
12. Division-by-Zero Protection
•	Prevents division by zero.
•	Displays "Div 0 Error".
13. Exponent Error Handling
Detects invalid exponent expressions such as:
•	0⁰
•	0 raised to a negative power
•	Negative base raised to a fractional exponent
Displays "Invalid Exp" when detected.
14. Tangent Domain Checking
•	Detects undefined tangent angles: 
o	90°
o	270°
o	450°
o	etc.
•	Displays "Invalid tan".
15. Logarithm Domain Checking
•	Prevents log₁₀(0)
•	Prevents log₁₀ of negative numbers
•	Displays "Log10 Error"
16. Digit Limit Protection
•	Maximum of 16 digits per entered number part.
•	Displays "Max 16 digits!" if exceeded.
17. Input Clearing Feature
•	Press * while entering a number part to clear and re-enter it.
18. Precision Output
•	Uses double-precision calculations.
•	Displays results with up to 16 decimal places (limited by LCD size).
19. Mode Selection
•	Two-Operand Mode (#) 
o	Arithmetic calculations involving two numbers.
•	Single-Operand Mode (*) 
o	Scientific functions involving one number.
20. Error Recovery System
•	After any result or error message, the user can press * to: 
o	Reset the calculator
o	Return to the main menu
o	Start a new calculatio
Parts are shown in the document.


<img width="975" height="803" alt="image" src="https://github.com/user-attachments/assets/a0b800a7-acd6-4777-9071-c6fc8e8f6ef8" />
