##获取上一个页面的url
>string url = HttpContext.Current.Request.UrlReferrer.ToString();

##获取当前页面的url
>string url = HttpContext.Current.Request.Url.ToString();

##获取路径
>string path=System.Web.HttpContext.Current.Server.MapPath();

##服务器控件页面获取
>var shipmentNumber=$("#<%=TextBoxShipmentNumber.ClientID %>");

##服务器跨域
>context.Response.AppendHeader("Access-Control-Allow-Origin", "*");