进入IIS控制台，进入 处理程序映射 ，找到 ExtensionlessUrlHandler-Integrated-4.0 ，双击它，点击 请求限制... ，选择谓词，在下列谓词之一中输入 GET,HEAD,POST,DEBUG,DELETE,PUT  
若是2008服务器及以下，那就移除webDav角色和移除WebDAVModule模块解决  
```
<system.webServer>
  <modules>
    <remove name="WebDAVModule" />
  </modules>
  <handlers>
    <remove name="WebDAV" />
  </handlers>
</system.webServer>
```
Go to Handler Mappings in your IIS Manager. Find ExtensionlessUrlHandler-Integrated-4.0, double click it. Click Request Restrictions... button and on Verbs tab, add both DELETE and PUT. enter GET,HEAD,POST,DEBUG,DELETE,PUT

EDIT: Possible WebDav Publisher issue

You've mention on a deleted post you were running on a 2008 server right? Try removing webDav role, or disable it from your site config: on system.webServer -> modules section, remove WebDAVModule module:

<system.webServer>
  <modules>
    <remove name="WebDAVModule" />
  </modules>
  <handlers>
    <remove name="WebDAV" />
  </handlers>
</system.webServer>