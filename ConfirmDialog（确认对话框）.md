# ConfirmDialog（确认对话框）
## 构造：
```
class ConfirmDialog(
	context: Context
)
```
## 使用方法

### 1、创建对象
```
var dialog: ConfirmDialog = ConfirmDialog(context)
```
### 2、设置属性

设置标题
```
dialog.setTitleText = "XXX" 
```

设置内容
```
dialog.setContentText = "XXX"
```

设置个性化内容
```
dialog.setContentSpannable = XXX
```

设置左边内容文字
```
dialog.setCancelText = "XXX"
```

设置左右边内容文字
```
dialog.setConfirmText = "XXX"
```

设置标题对齐方式
```
dialog.setTitleGravity = Gravity.START / Gravity.CENTER / Gravity.END
```

设置内容对齐方式
```
dialog.setContentGravity = Gravity.CENTER / Gravity.START / Gravity.END
```

左边按钮点击事件
```
dialog.setOnCancelListener = {
	//触发点击事件
}
```

右边按钮点击事件
```
dialog.setOnCancelListener = {
	//触发点击事件
}
```

是否显示按钮
```
dialog.setBtnVisible = View.VISIBLE / VISIBLE.GONE
```

左边按钮是否显示
```
dialog.setCancelBtnVisible = View.VISIBLE / VISIBLE.GONE
```

右边按钮是否显示
```
dialog.setConfirmBtnVisible = View.VISIBLE / VISIBLE.GONE
```
### 3、显示
```
dialog.show()
```
## 其他方法和属性与Android原生Dialog使用方法一致