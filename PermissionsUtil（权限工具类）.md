# PermissionsUtil（权限工具类）
## 构造
``` 
   class PermissionsUtil(
    	 private var permissionResult: PermissionResult,
         private var dialog: BasePermissionsDialog? = null
	)
```
## 使用方法

### 1、创建对象
```
    val permissionsUtil = PermissionsUtil(object:PermissionsUtil.PermissionResult{
        override fun onPermissionSuccess(permissions: List<String>) {
            LogUtil.i("成功获取权限啦:$it")       
        }

        override fun onPermissionFailed(permissions: List<String>) {
            LogUtil.i("获取权限失败啦:$it") 
        }
        })
```
### 2、请求权限

#### 单个权限
```
	permissionsUtil.requestPermissions(
            Manifest.permission.XXXX
        )
```
#### 多个权限
```
	permissionsUtil.requestPermissions(
            Manifest.permission.XXXX,
            Manifest.permission.XXXX
        )
```


### 3、工具类内置的默认的（获取权限失败后的）提示Diaolog 可以通过继承  BasePermissionsDialog 自定义样式并通过PermissionsUtil的构造方法传递Dialog对象

```
    dialog = object : BasePermissionsDialog(context) {

            override fun initLayout() = R.layout.xxxx

            override fun getPositiveTextView(): TextView {
                return getView(R.id.xxxx)
            }

            override fun getNegativeTextView(): TextView {
                return getView(R.id.xxxx)
            }

            override fun getMessageTextView(): TextView {
                return getView(R.id.xxxx)
            }

            override fun getTitleTextView(): TextView {
                return getView(R.id.xxxx)
            }
        }
```
