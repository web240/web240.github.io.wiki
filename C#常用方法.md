##获取上一个页面的url
>string url = HttpContext.Current.Request.UrlReferrer.ToString();

##获取当前页面的url
>string url = HttpContext.Current.Request.Url.ToString();