### 属性
```
/**
 * @param title 标题
 * @param modifier Modifier，设置后会和已经设置好Modifier进行合并
 * @param navigationIcon 左边图标
 * @param backgroundColor 背景颜色
 * @param actions 右边图标
 * @param isImmersive 是否是沉浸式
 * @param darkIcons 状态栏的文字图标颜色是黑色还是白色，默认是false（白色）
 * @param content 内容区域
 */
@Composable
fun TopAppBarCenter(
    title: @Composable () -> Unit,
    modifier: Modifier = Modifier,
    navigationIcon: @Composable (() -> Unit)? = null,
    backgroundColor: Color = MaterialTheme.colors.primarySurface,
    actions: @Composable RowScope.() -> Unit = {},
    isImmersive: Boolean = false,
    darkIcons: Boolean = false,
    content: @Composable (PaddingValues) -> Unit,
) 
```
### 沉浸式情况
沉浸式的时候，对应的Activity需要设置
```
WindowCompat.setDecorFitsSystemWindows(window, false)
```
#### 只有标题
***

<img width="344" alt="image" src="https://user-images.githubusercontent.com/26482737/167072145-e231f0db-1ea5-4337-9232-4d22207ff2fd.png">

- 代码实现
```
@Composable
fun MineFragment() {
   TopAppBarCenter(title = {
       Text(text = "我的",color= Color.White)
   },isImmersive = true) {
         Text(text = "内容页面")
   }
}
```
#### 修改背景颜色为渐变
<img width="340" alt="image" src="https://user-images.githubusercontent.com/26482737/167072803-1eabf493-4f96-4e9a-9b98-460e59549931.png">

- 代码实现
```
@Composable
fun MineFragment() {
    TopAppBarCenter(
        title = {
            Text(text = "我的", color = Color.White)
        },
        isImmersive = true,
        //改变的是这里
        modifier = Modifier.background(Brush.linearGradient(listOf(Color_149EE7, Color_2DCDF5)))
    ) {
        Text(text = "内容页面")
    }

}
```
#### 添加左边图标
<img width="343" alt="image" src="https://user-images.githubusercontent.com/26482737/167073366-6addc429-9870-40ca-ab51-236d12c431d3.png">

- 代码实现
```
@Composable
fun MineFragment() {
    val context: Context
    with(LocalContext.current) {
        context = this
    }
    TopAppBarCenter(
        title = {
            Text(text = "我的", color = Color.White)
        },
        isImmersive = true,
       //改变的是这里
        navigationIcon = {
            Icon(imageVector = Icons.Default.ArrowBack,
                contentDescription = null,
                modifier = Modifier.clickable {
                    Toast.makeText(context, "点击了返回", Toast.LENGTH_LONG).show()
                })
        },
        modifier = Modifier.background(Brush.linearGradient(listOf(Color_149EE7, Color_2DCDF5)))
    ) {
        Text(text = "内容页面")
    }

}
```
#### 添加右边图标
<img width="339" alt="image" src="https://user-images.githubusercontent.com/26482737/167073670-3f1291db-e8c3-42c9-98c9-98c3d5268dab.png">

- 代码实现
```
@Composable
fun MineFragment() {
    val context: Context
    with(LocalContext.current) {
        context = this
    }
    TopAppBarCenter(
        title = {
            Text(text = "我的", color = Color.White)
        },
        isImmersive = true,
        navigationIcon = {
            Icon(imageVector = Icons.Default.ArrowBack,
                contentDescription = null,
                modifier = Modifier.clickable {
                    Toast.makeText(context, "点击了返回", Toast.LENGTH_LONG).show()
                },tint=Color.White)
        },
        //改变的是这里
        actions={
            Icon(imageVector = Icons.Default.FontDownload, contentDescription = null,tint=Color.White)
        },
        modifier = Modifier.background(Brush.linearGradient(listOf(Color_149EE7, Color_2DCDF5)))
    ) {
        Text(text = "内容页面")
    }

}
```
#### 状态栏的文字图标颜色设置为黑色
<img width="342" alt="image" src="https://user-images.githubusercontent.com/26482737/167074212-baa4f4e4-2364-4882-81f3-342fb23a76cb.png">

- 代码实现
```
@Composable
fun MineFragment() {
    val context: Context
    with(LocalContext.current) {
        context = this
    }
    TopAppBarCenter(
        title = {
            Text(text = "我的", color = Color.White)
        },
        isImmersive = true,
        navigationIcon = {
            Icon(imageVector = Icons.Default.ArrowBack,
                contentDescription = null,
                modifier = Modifier.clickable {
                    Toast.makeText(context, "点击了返回", Toast.LENGTH_LONG).show()
                }, tint = Color.White)
        },
       
        actions = {
            Icon(imageVector = Icons.Default.FontDownload,
                contentDescription = null,
                tint = Color.White)
        },
        //改变的是这里
        darkIcons = true,
        modifier = Modifier.background(Brush.linearGradient(listOf(Color_149EE7, Color_2DCDF5)))
    ) {
        Text(text = "内容页面")
    }

}
```

### 非沉浸式状态栏
isImmersive默认为false，表示不是沉浸式状态栏,其他使用和沉浸式状态栏使用么有区别

