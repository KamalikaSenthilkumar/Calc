# Ex.06 Design of a Standard Calculator
## Date:30/11/2026

## AIM:
To design a web application for a standard calculator with minimum five operations using JavaScript.

## DESIGN STEPS:

### Step 1:
Clone the github repository and create Django admin interface.

### Step 2:
Change settings.py file to allow request from all hosts.

### Step 3:
Use CSS for creating attractive colors.

### Step 4:
Write JavaScript program for implementing five different operations.

### Step 5:
Validate the HTML and CSS code.

### Step 6:
Publish the website in Localhost.

## PROGRAM :
calc.html:

```

<html>
<head>
    <title>Document</title>
    <link rel="stylesheet" href="calc.css">
</head>
<body>
    <h2>S Kamalika 26011027</h2>
    <div class="calc">
        <div class="dipslay">
            <div class="inputbox">
                <input type="text" disabled id="screen">
            </div>
            <div class="row1">
                <button onclick="append('7')">7</button>
                <button onclick="append('8')">8</button>
                <button onclick="append('9')">9</button>
                <button onclick="append('*')">*</button>
            </div>
            <div class="row2">
                <button onclick="append('4')">4</button>
                <button onclick="append('5')">5</button>
                <button onclick="append('6')">6</button>
                <button onclick="append('-')">-</button>
            </div>
            <div class="row3">
                <button onclick="append('1')">1</button>
                <button onclick="append('2')">2</button>
                <button onclick="append('3')">3</button>
                <button onclick="append('+')">+</button>
            </div>
            <div class="row4">
                <button onclick="append('0')">0</button>
                <button onclick="append('.')">.</button>
                <button onclick="clearDisplay()">AC</button>
                <button onclick="Result()">=</button>
                <button onclick="append('/')">/</button>

            </div>
        </div>
    </div>
<script>
    function append(x)
{
    document.getElementById('screen').value += x;
}

    function Result()
{
    var expr = document.getElementById('screen').value;

    document.getElementById('screen').value = eval(expr);
}

    function clearDisplay()
{
    document.getElementById('screen').value = "";
}   
</script>
</body>
</html>
```
calc.css

```
.calc{
    border: 1px black solid;
    height: 250px;
    width: 200px;
    background-color: rgba(85, 83, 83, 0.381);
    margin-top: 150;
    margin-left: 600;
}
.row1{
    border: 1px rgba(0, 0, 0, 0) solid;
    margin: 10px;
    margin-top: 30;
}
.row2{
    border: 1px rgba(0, 0, 0, 0) solid;
    margin: 10px;
}
.row3{
    border: 1px rgba(0, 0, 0, 0) solid;
    margin: 10px;
}
.row4{
    border: 1px rgba(0, 0, 0, 0) solid;
    margin: 10px;
}
.inputbox{
    border: 1px black solid;
    margin-top: 20px;
    padding: 5px;
    width: 170;
    margin-left: 9px;
    background-color: rgba(75, 74, 74, 0.653);  
}
.row1 button{
    margin-left: 10;
}
.row2 button{
    margin-left: 10;
}
.row3 button{
    margin-left: 10;
}
.row4 button{
    margin-left: 5;
}
h2{
    margin-left: 600;
    margin-top: 100;
}
```
## OUTPUT:
![alt text](image-1.png)
![alt text](image.png)

## RESULT:
The program for designing a standard calculator using HTML, CSS and JavaScript is executed successfully.
