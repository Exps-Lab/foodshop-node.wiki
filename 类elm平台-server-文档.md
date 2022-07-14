> admin的接口以 "admin/" 开头
  
````
登录页
登录：/admin/noauth/login
登出：/admin/noauth/logout
````

````
菜单管理
菜单列表：/admin/auth/getMenuList
菜单详情：/admin/auth/detail
添加菜单：/admin/auth/addMenu
修改菜单：/admin/auth/updateMenu
删除菜单：/admin/auth/deleteMenu
````

````
角色管理
角色列表：/admin/noauth/getRoleList
````

````
商铺管理
定位当前：/admin/noauth/getCityInfo
查找周围位置：/admin/noauth/place/search
````

> 用户端的接口分为3类：
* main-common
* main-user
* main-sale

每一类都按对应类的开头产出接口

