```
function onlyNumber(obj){       
      //得到第一个字符是否为负号  
      var t = obj.value.charAt(0);    
      //先把非数字的都替换掉，除了数字和.   
      obj obj.value = obj.value.replace(/[^\d\.]/g,'');     
       //必须保证第一个为数字而不是.     
       obj obj.value = obj.value.replace(/^\./g,'');     
       //保证只有出现一个.而没有多个.     
       obj obj.value = obj.value.replace(/\.{2,}/g,'.');     
       //保证.只出现一次，而不能出现两次以上     
       obj obj.value = obj.value.replace('.','$#$').replace(/\./g,'').replace('$#$','.');  
       //如果第一位是负号，则允许添加  
       if(t == '-'){  
         obj.value = '-'+obj.value;  
       }    
}  
只能输入数字的文本框：<input onkeyup="this.value=this.value.replace(/\D/g,'')"  onblur="this.value=this.value.replace(/\D/g,'')"/>  
只能输入数字和小数点的文本框：<input onkeyup="value=value.replace(/[^\d\.]/g,'')" onblur="value=value.replace(/[^\d\.]/g,'')"/>  
只能输入数字且只能有一个小数点的文本框（小数点不能在开头，可以在结尾，第一位允许添加负号即浮点数）：<input onkeyup="onlyNumber(this)"  onblur="onlyNumber(this)"  />  
```
##写法二
```
$("#amount").on('keyup', function (event) {
    var $amountInput = $(this);
    //响应鼠标事件，允许左右方向键移动 
    event = window.event || event;
    if (event.keyCode == 37 | event.keyCode == 39) {
        return;
    }
    //先把非数字的都替换掉，除了数字和. 
    $amountInput.val($amountInput.val().replace(/[^\d.]/g, "").
        //只允许一个小数点              
        replace(/^\./g, "").replace(/\.{2,}/g, ".").
        //只能输入小数点后两位
        replace(".", "$#$").replace(/\./g, "").replace("$#$", ".").replace(/^(\-)*(\d+)\.(\d\d).*$/, '$1$2.$3'));
            });
$("#amount").on('blur', function () {
    var $amountInput = $(this);
    //最后一位是小数点的话，移除
    $amountInput.val(($amountInput.val().replace(/\.$/g, "")));
});
```

##方法二
```
$(document).on('keypress', '#id', function (e) {
    // 在 keypress 事件中拦截错误输入

    var sCharCode = String.fromCharCode(e.charCode);
    var sValue = this.value;

    if (/[^0-9.]/g.test(sCharCode) || __getRegex(sCharCode).test(sValue)) {
        return false;
    }

    /**
     * 根据用户输入的字符获取相关的正则表达式
     * @param  {string} sCharCode 用户输入的字符，如 'a'，'1'，'.' 等等
     * @return {regexp} patt 正则表达式
     */
    function __getRegex (sCharCode) {
        var patt;
        if (/[0]/g.test(sCharCode)) {
            // 判断是否为空
            patt = /^$/g;
        } else if (/[.]/g.test(sCharCode)) {
            // 判断是否已经包含 . 字符或者为空
            patt = /((\.)|(^$))/g;
        } else if (/[1-9]/g.test(sCharCode)) {
            // 判断是否已经到达小数点后两位
            patt = /\.\d{2}$/g;
        }
        return patt;
    }
}).on('keyup paste', '#id', function () {
    // 在 keyup paste 事件中进行完整字符串检测

    var patt = /^((?!0)\d+(\.\d{1,2})?)$/g;

    if (!patt.test(this.value)) {
        // 错误提示相关代码，边框变红、气泡提示什么的
        console.log('输入格式不正确！');                
    }
});
--- 
^((?!0)\d+(.\d{1,2})?)$

^ 表示开头
(?!0) 不能以 0 开头
\d+ 整数部分
(\.\d{1,2})? 小数部分，其中 (\.\d{1,2}) 表示小数点后两位，? 表示匹配零次或一次
$ 表示结尾
```

##三
var reg = /^[1-9]\d*(?:\.\d{1,2}|\d*)$/;

reg.test('0'); // false
reg.test('0.'); // false
reg.test('1.'); // false
reg.test('.12'); // false
reg.test('1.234') // false
reg.test('1.23') // true
reg.test('12.34') // true
reg.test('1234') // true

##四
(^((?!0[0-9])\d+(\.\d{1,2})?)$)