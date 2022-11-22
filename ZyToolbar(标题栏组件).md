# ZyToolbar(标题栏组件)

### 在布局中引用ZyToolbar:

```
    <com.sunny.zy.widget.ZyToolBar
        android:id="@+id/zyToolBar"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"/>
```

### 设置属性

#### 1.自定义左边菜单和右边菜单的标题栏
```
setTitle(
	leftMenu: List<MenuBean>, 
	title: String, 
	rightMenu: List<MenuBean>
) 
```

#### 2.带有返回按钮的标题栏
```
zyToolBar.setBackTitle(
	@DrawableRes backIcon: Int,
    backText: String,
    title: String,
    rightMenu: List<MenuBean> = arrayListOf()
)
```

#### 3.不包含左边菜单的标题栏-标题居左
```
setTitleSimple(
	title: String, 
	vararg menuItem: MenuBean
)
```

#### 4.不包含左边菜单的标题栏-标题居中
```
setTitleCenterSimple(
 	title: String, 
 	vararg menuItem: MenuBean
 )
```

#### 5.附带默认返回按钮的标题栏-标题居左
```
setTitleDefault(title: String, 
	vararg menuItem: MenuBean
)
```

#### 6.附带默认返回按钮的标题栏-标题居中
```
setTitleCenterDefault(title: String, 
	vararg menuItem: MenuBean
)
```

#### 7.自定义标题栏
```
setTitleCustom(
	@DrawableRes layoutRes: Int
)
```
#### 通过ID获取自定义布局view
```
getView(
	@IdRes id: Int
)
```

#### 设置Padding
```
setLeftPadding(
	left: Int
)
```

```
setRightPadding(
	right: Int
)
```

```
setTopPadding(
	right: Int
)
```

```
setBottomPadding(
	right: Int
)
```

```
setPadding(
	left: Int,
	right: Int
)

```

```
setPadding(
	left: Int,
	top: Int, 
	right: Int,
 	bottom: Int
)
```

#### 标题居左
```
leftTitle()
```

#### 标题居中
```
centerTitle()
```

#### 显示标题栏
```
showTitle()
```

#### 隐藏标题栏
```
hideTitle()
```