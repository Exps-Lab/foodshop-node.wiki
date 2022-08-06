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
商品种类列表：/auth/foodCategory/list （参数：pageNum、pageSize、name-种类名称关键字、shop_id-关联商铺id-必填）
商品种类删除：/auth/foodCategory/delete （参数：id-种类id）
````

````
商品管理
商品列表：/auth/food/list （参数：pageNum、pageSize、name-商品名称关键字、shop_id-关联商铺id、food_category_id-关联商品种类id）
商品详情：/auth/food/detail （参数：id-商品id）
商品添加：/auth/food/add （参数：表单数据，包括 food_category_name-新建的商品种类名称、food_category_desc-新建的商品种类描述）
商品更新：/auth/food/update （参数：表单数据、id-商品id、food_category_id_old-修改前商品关联的商品种类id）
商品删除：/auth/food/delete （参数：id-商品id）
````

> 用户端的接口分为3类：
* main-common
* main-user
* main-sale

每一类都按对应类的开头产出接口

