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