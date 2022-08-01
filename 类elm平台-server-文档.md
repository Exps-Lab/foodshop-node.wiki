> 通用common接口
  
````
````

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
商铺的分类：/noauth/shop/category
商铺列表：/auth/shop/list
商铺删除：/auth/shop/delete
商铺添加：/auth/shop/add
商铺更新：/auth/shop/update
商铺详情：/auth/shop/detail
````

````
商品种类管理
商品种类列表：/auth/foodCategory/list
商品种类添加：/auth/foodCategory/add
````

````
商品管理
商品列表：/auth/food/list
商品删除：/auth/food/delete
商品添加：/auth/food/add
商品更新：/auth/food/update
商品详情：/auth/food/detail
````

> 用户端的接口分为3类：
* main-common
* main-user
* main-sale

每一类都按对应类的开头产出接口

