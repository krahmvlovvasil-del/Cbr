
![IMG_20260304_205335](https://github.com/user-attachments/assets/a7c86382-c5e1-4d61-aa88-e5d745e012dd)



<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
    <style>
        input[type="text"] {
            width: 100%;
            text-align: right;
            padding: 10px;
            font-size: 20px;

          
        }
        button {
            width: 25%;
            padding: 10px;
            font-size: 20px;
        }
    </style>
</head>
<body>
    <h1>Simple Calculator</h1>
    <input type="text" id="result" disabled />
    <br />
    <button onclick="clearResult()">C</button>
    <button onclick="appendToResult('1')">1</button>
    <button onclick="appendToResult('2')">2</button>
    <button onclick="appendToResult('3')">3</button>
    <button onclick="appendToResult('+')">+</button>
    <br />
    <button onclick="appendToResult('4')">4</button>
    <button onclick="appendToResult('5')">5</button>
    <button onclick="appendToResult('6')">6</button>
    <button onclick="appendToResult('-')">-</button>
    <br />
    <button onclick="appendToResult('7')">7</button>
    <button onclick="appendToResult('8')">8</button>
    <button onclick="appendToResult('9')">9</button>
    <button onclick="appendToResult('*')">*</button>
    <br />
    <button onclick="calculateResult()">=</button>
    <button onclick="appendToResult('0')">0</button>
    <button onclick="appendToResult('/')">/</button>
    
    <script>
        function clearResult() {
            document.getElementById('result').value = '';
        }

        function appendToResult(value) {
            document.getElementById('result').value += value;
        }

        function calculateResult() {
            var result = eval(document.getElementById('result').value);
            document.getElementById('result').value = result;
        }
    </script>
</body>
</html>
