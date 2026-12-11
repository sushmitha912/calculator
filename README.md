# Ex.No:06 JavaScript Calculator
## Date:11-12-2026
## AIM

To design and develop a simple calculator using HTML, CSS, and JavaScript to perform basic arithmetic operations such as addition, subtraction, multiplication, and division.

## ALGORITHM

1. Create an HTML page to design the calculator interface.
2. Create a display field to show the numbers and calculation results.
3. Create buttons for digits from 0 to 9 and arithmetic operators.
4. Use CSS to arrange and style the calculator buttons and display.
5. Write JavaScript functions to handle button clicks.
6. Store the entered numbers and operators in the calculator display.
7. Use JavaScript to evaluate the arithmetic expression.
8. Display the calculated result on the calculator screen.
9. Provide a clear button to reset the calculator.
10. Test the calculator with different arithmetic operations.

## PROGRAM
~~~

<!DOCTYPE html>
<html>
<head>
    <title>My Calculator</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <div class="calculator">

        <h2>My Calculator</h2>

        <input type="text" id="display" readonly>

        <div class="buttons">

            <button class="clear" onclick="clearDisplay()">C</button>
            <button class="delete" onclick="deleteNumber()">DEL</button>
            <button class="operator" onclick="appendValue('/')">÷</button>
            <button class="operator" onclick="appendValue('*')">×</button>

            <button onclick="appendValue('7')">7</button>
            <button onclick="appendValue('8')">8</button>
            <button onclick="appendValue('9')">9</button>
            <button class="operator" onclick="appendValue('-')">−</button>

            <button onclick="appendValue('4')">4</button>
            <button onclick="appendValue('5')">5</button>
            <button onclick="appendValue('6')">6</button>
            <button class="operator" onclick="appendValue('+')">+</button>

            <button onclick="appendValue('1')">1</button>
            <button onclick="appendValue('2')">2</button>
            <button onclick="appendValue('3')">3</button>
            <button class="equal" onclick="calculate()">=</button>

            <button class="zero" onclick="appendValue('0')">0</button>
            <button onclick="appendValue('.')">.</button>

        </div>

        <p>Simple & Easy Calculator</p>

    </div>

    <script src="script.js"></script>

</body>
</html>

body {
    background: linear-gradient(135deg, #fbc2eb, #a6c1ee);
    font-family: Arial, sans-serif;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
    margin: 0;
}

.calculator {
    background: white;
    width: 300px;
    padding: 25px;
    border-radius: 20px;
    text-align: center;
    box-shadow: 0 8px 25px rgba(0, 0, 0, 0.2);
}

h2 {
    color: #7b2cbf;
    margin-bottom: 20px;
}

#display {
    width: 95%;
    height: 55px;
    margin-bottom: 20px;
    border: 2px solid #d8b4fe;
    border-radius: 10px;
    font-size: 24px;
    text-align: right;
    padding-right: 10px;
    box-sizing: border-box;
}

.buttons {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 10px;
}

button {
    height: 55px;
    font-size: 20px;
    border: none;
    border-radius: 10px;
    background: #eee5ff;
    cursor: pointer;
}

button:hover {
    background: #d8b4fe;
}

.operator {
    background: #c084fc;
    color: white;
}

.clear {
    background: #ff6b81;
    color: white;
}

.delete {
    background: #ffb86c;
    color: white;
}

.equal {
    background: #7b2cbf;
    color: white;
    grid-row: span 2;
    height: auto;
}

.zero {
    grid-column: span 2;
}

p {
    color: gray;
    font-size: 13px;
    margin-top: 20px;
}

let display = document.getElementById("display");

function appendValue(value) {

    if (display.value === "Error" ||
        display.value === "Invalid Operation") {
        display.value = "";
    }

    display.value += value;
}

function clearDisplay() {
    display.value = "";
}

function deleteNumber() {
    display.value = display.value.slice(0, -1);
}

function calculate() {

    try {

        if (display.value === "") {
            return;
        }

        let result = eval(display.value);

        if (!isFinite(result)) {
            display.value = "Invalid Operation";
        }
        else {
            display.value = result;
        }

    }

    catch {
        display.value = "Error";
    }
}
~~~



## OUTPUT
<img width="1213" height="892" alt="Screenshot 2026-12-11 193453" src="https://github.com/user-attachments/assets/ac09497a-eb92-4ec1-8c2c-338f37d74da0" />
<img width="1218" height="856" alt="Screenshot 2026-12-11 193516" src="https://github.com/user-attachments/assets/ebbb93a5-56a6-4177-bee2-8ef38af9286d" />


## RESULT

Thus, a JavaScript-based calculator was successfully designed and developed to perform basic arithmetic operations using HTML, CSS, and JavaScript.

