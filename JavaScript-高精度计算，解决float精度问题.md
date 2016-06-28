JavaScript中的float运算的时候，会有精度问题。那么怎么办呢？

这里的解决办法是，自己写运算方法来解决，简单的加，减，乘，除：

    <script type=”text/javascript”>
    var MathEx = {};
    //除法
    MathEx.Division = function (num1, num2) {
    var t1 = 0, t2 = 0, r1, r2;
    try {
    t1 = num1.toString().split(‘.’)[1].length;
    }
    catch (e) { }
    try {
    t2 = num2.toString().split(‘.’)[1].length;
    }
    catch (e) { }
    with (Math) {
    r1 = Number(num1.toString().replace(‘.’, ”));
    r2 = Number(num2.toString().replace(‘.’, ”));
    return (r1 / r2) * pow(10, t2 – t1);
    }
    }
    //乘法
    MathEx.Multiplication = function (num1, num2) {
    var m = 0, s1 = num1.toString(), s2 = num2.toString();
    try {
    m += s1.split(‘.’)[1].length;
    } catch (e) { }
    try {
    m += s2.split(‘.’)[1].length;
    } catch (e) { }
    return Number(s1.replace(‘.’, ”)) * Number(s2.replace(‘.’, ”)) / Math.pow(10, m);
    }
    //加法
    MathEx.Addition = function (num1, num2) {
    var r1 = 0, r2 = 0, m;
    try {
    r1 = num1.toString().split(‘.’)[1].length;
    } catch (e) { }
    try {
    r2 = num2.toString().split(‘.’)[1].length;
    } catch (e) { }
    m = Math.pow(10, Math.max(r1, r2));
    return (num1 * m + num2 * m) / m;
    }
    //减法
    MathEx.Subtraction = function (num1, num2) {
    var r1 = 0, r2 = 0, m, n;
    try {
    r1 = num1.toString().split(‘.’)[1].length;
    } catch (e) { }
    try {
    r2 = num2.toString().split(‘.’)[1].length;
    } catch (e) { }
    m = Math.pow(10, Math.max(r1, r2));
    n = (r1 >= r2) ? r1 : r2;
    return ((num1 * m – num2 * m) / m).toFixed(n);
    }
    </script>