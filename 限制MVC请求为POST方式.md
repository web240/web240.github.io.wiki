## 一、HttpPostAttribute特性

　　大家首先想到时的，MVC提供了HttpPostAttribute特性，是用于限制HTTP请求必须POST方式来提交。  

```
1   public class HomeController : Controller
2   {        
3         [HttpPost]
4         public ActionResult Index()
5         {
6             return View();
7         }
8   }
```
　　这个特性只能在Action方法上面做标记，需要我们在每一个Action方法上面做标记，做一个Coder，这种方式，我们肯定接收不了。 


```
1     //
2     // 摘要:
3     //     表示一个特性，该特性用于限制操作方法，以便该方法仅处理 HTTP POST 请求。
4     [AttributeUsage(AttributeTargets.Method, AllowMultiple = false, Inherited = true)]
5     public sealed class HttpPostAttribute : ActionMethodSelectorAttribute
6     {
7 
8     }
```
 ##  二、使用HttpModule
　　Asp.Net管线中，可以通过 HttpModule 对 HttpApplication 对象中的事件注册自己的事件处理程序，来控制所有的HTTP请求。

```
 1     public class HttpMethodModule : IHttpModule
 2     {
 3         public void Init(HttpApplication context)
 4         {
 5             context.PostMapRequestHandler += Context_PostMapRequestHandler;
 6         }
 7 
 8         private void Context_PostMapRequestHandler(object sender, EventArgs e)
 9         {
10             HttpApplication httpApplication = (HttpApplication) sender;
11             HttpContext httpContext = httpApplication.Context;
12 
13 
14             //判断当前是否使用的是 MVC 框架来处理请求，其它的请示不做控制。
15             MvcHandler mvcHandler = httpContext.Handler as MvcHandler;
16 
17             if (mvcHandler != null && httpContext.IsPostMethod() == false) {
18                 throw new HttpException(404, "访问的资源不存在。");
19             }
20         }
21 
22         public void Dispose()
23         {
24 
25         }
26     }
```
　　在Web.config增加相关的配置。

```
1 <?xml version="1.0" encoding="utf-8"?>
2 <configuration>
3   <system.webServer>
4     <modules>
5       <add name="HttpMethod" type="HttpPostWebApp.Web.HttpMethodModule, HttpPostWebApp"/>
6     </modules>
7   </system.webServer>
8 </configuration>
```
 　　经过测试，是可以达到我们的要求（关于测试结果不在做演示）。

## 三、MVC过滤器
　　在MVC中，可以通过全局的过滤器来控制请求。 

```
 1     public class HttpPostFilter : IAuthorizationFilter
 2     {
 3         public void OnAuthorization(AuthorizationContext filterContext)
 4         {
 5             if (filterContext.HttpContext.IsPostMethod() == false) {
 6 
 7                 //如果不是POST请求，则返回404。
 8                 filterContext.Result = new HttpNotFoundResult();
 9             }
10         }
11     }
```
   在程序启动时，注册为全局过滤器。

```
1     public class FilterConfig
2     {
3         public static void RegisterGlobalFilters(GlobalFilterCollection filters)
4         {
5             filters.Add(new HttpPostFilter());
6         }
7     }
```
## 四、路由约束
　　在注册路由时，可以定义路由的约束。通过如下方式，可以将请求方式限制为POST请求。

```
 1     public class RouteConfig
 2     {
 3         public static void RegisterRoutes(RouteCollection routes)
 4         {
 5             routes.MapRoute(
 6                 name: "Default",
 7                 url: "{controller}/{action}/{id}",
 8                 defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
 9                 //限制请求方式必须是POST
10               , constraints:new { httpMethod =  new HttpMethodConstraint("POST")}
11             );
12         }
13     }
```
## 五、重写Controller方法
　　在MVC中，所有控制器默认继承于Controller。

　　我们可以定义一个BaseController的抽象类，重写OnActionExecuting，其它的控制器都继承于BaseController。

```
 1     public abstract class BaseController : Controller
 2     {
 3         protected override void OnActionExecuting(ActionExecutingContext filterContext)
 4         {
 5             
 6             if (filterContext.HttpContext.IsPostMethod() == false) {
 7                 //如果不是POST请求，则返回404。
 8                 filterContext.Result = new HttpNotFoundResult();
 9             }
10             else {
11                 base.OnActionExecuting(filterContext);
12             }
13         }
14     }
```
　　这种方法，需要修改所有控制器的基类，不推荐。

　　当然如果你已经定义了自己的控制器基类，这种方式的工作量也是非常小的。

## 总结
　　上述五种方法中，二、三、四方法都非常简单，但是我比较推荐方法四，因为如果需求发生变化，维护工作量是最小的。

　　如果大家有其它的方式，请留言，谢谢！