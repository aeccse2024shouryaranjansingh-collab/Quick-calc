<!DOCTYPE html>
<html>
<head>
    <title>Calculator</title>
</head>
<body>

<h2 align="center">Calculator Using HTML & JavaScript</h2>

<form name="calc" align="center">
    <input type="text" name="display" size="20"><br><br>

    <table border="1" align="center" cellpadding="10">
        <tr>
            <td><input type="button" value="7" onclick="calc.display.value+='7'"></td>
            <td><input type="button" value="8" onclick="calc.display.value+='8'"></td>
            <td><input type="button" value="9" onclick="calc.display.value+='9'"></td>
            <td><input type="button" value="/" onclick="calc.display.value+='/'"></td>
        </tr>

        <tr>
            <td><input type="button" value="4" onclick="calc.display.value+='4'"></td>
            <td><input type="button" value="5" onclick="calc.display.value+='5'"></td>
            <td><input type="button" value="6" onclick="calc.display.value+='6'"></td>
            <td><input type="button" value="*" onclick="calc.display.value+='*'"></td>
        </tr>

        <tr>
            <td><input type="button" value="1" onclick="calc.display.value+='1'"></td>
            <td><input type="button" value="2" onclick="calc.display.value+='2'"></td>
            <td><input type="button" value="3" onclick="calc.display.value+='3'"></td>
            <td><input type="button" value="-" onclick="calc.display.value+='-'"></td>
        </tr>

        <tr>
            <td><input type="button" value="0" onclick="calc.display.value+='0'"></td>
            <td><input type="button" value="." onclick="calc.display.value+='.'"></td>
            <td><input type="button" value="=" onclick="calc.display.value=eval(calc.display.value)"></td>
            <td><input type="button" value="+" onclick="calc.display.value+='+'"></td>
        </tr>

        <tr>
            <td colspan="4" align="center">
                <input type="button" value="Clear" onclick="calc.display.value=''">
            </td>
        </tr>
    </table>
</form>

</body>
</html>
