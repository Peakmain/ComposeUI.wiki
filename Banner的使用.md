#### 属性
```
/**
 * @param data 数据来源
 * @param onImagePath 设置图片的url
 * @param pagerModifier HorizontalPager的Modifier
 * @param ratio 图片宽高压缩比
 * @param contentScale 图片裁剪方式
 * @param isShowPagerIndicator 是否显示指示器
 * @param pagerIndicatorModifier 指示器Row的整个样式
 * @param activeColor 选中的指示器样式
 * @param inactiveColor 未选中的指示器样式
 * @param isLoopBanner 是否自动播放轮播图
 * @param loopDelay 任务执行前的延迟（毫秒）
 * @param loopPeriod 连续任务执行之间的时间（毫秒）。
 * @param horizontalArrangement 指示器Row中文本和指示器的排版样式
 * @param desc 文本内容
 * @param onBannerItemClick Banner的item点击事件
 */
@OptIn(ExperimentalPagerApi::class)
@Composable
fun <T> Banner(
    data: List<T>,
    onImagePath: (Int) -> String,
    pagerModifier: Modifier = Modifier,
    ratio: Float = 7 / 3f,
    contentScale: ContentScale = ContentScale.Crop,
    isShowPagerIndicator: Boolean = true,
    pagerIndicatorModifier: Modifier = Modifier,
    activeColor: Color = Color.White,
    inactiveColor: Color = Color(0xFF999999),
    isLoopBanner: Boolean = true,
    loopDelay: Long = 3000,
    loopPeriod: Long = 3000,
    horizontalArrangement: Arrangement.Horizontal = Arrangement.SpaceBetween,
    desc: @Composable ((Int) -> Unit)? = null,
    onBannerItemClick: ((Int) -> Unit)? = null,
)
```
#### 不显示指示器
![1](https://user-images.githubusercontent.com/26482737/167075706-8adc19b2-3973-41c9-9cdb-543ac265bbaf.gif)

```
 Banner(
     data = viewModel.bannerData,//设置数据
     onImagePath = {//设置图片的url地址
         viewModel.bannerData[it].imagePath
     },
     isShowPagerIndicator = false
 ) {
     //设置item的点击事件
     Log.e("TAG", viewModel.bannerData[it].imagePath)
 }
```
#### 不自动轮播
```
 Banner(
     data = viewModel.bannerData,//设置数据
     onImagePath = {//设置图片的url地址
         viewModel.bannerData[it].imagePath
     },
     isShowPagerIndicator = false,
     isLoopBanner = false,
 ) {
     //设置item的点击事件
     Log.e("TAG", viewModel.bannerData[it].imagePath)
 }
```
#### 显示指示器不显示标题并设置指示器的modifier
<img width="344" alt="image" src="https://user-images.githubusercontent.com/26482737/167076561-3b934dbc-aaad-448c-bd60-568ab9e83d15.png">

```
Banner(
    data = viewModel.bannerData,//设置数据
    onImagePath = {//设置图片的url地址
        viewModel.bannerData[it].imagePath
    },
    isShowPagerIndicator = true,
    pagerIndicatorModifier=Modifier.padding(bottom= 10.dp),
    isLoopBanner = false,
) {
    //设置item的点击事件
    Log.e("TAG", viewModel.bannerData[it].imagePath)
}
```
#### 修改和未选中指示器的颜色
<img width="347" alt="image" src="https://user-images.githubusercontent.com/26482737/167076844-900eef64-4c62-4f9b-bd31-052793d7adc6.png">

```
 Banner(
     data = viewModel.bannerData,//设置数据
     onImagePath = {//设置图片的url地址
         viewModel.bannerData[it].imagePath
     },
     isShowPagerIndicator = true,
     pagerIndicatorModifier = Modifier
         .padding(bottom = 10.dp)
         .padding(horizontal = 10.dp),
     activeColor=Color.Red,
     inactiveColor=Color.Yellow,
     isLoopBanner = false,
     ) {
     //设置item的点击事件
     Log.e("TAG", viewModel.bannerData[it].imagePath)
 }
```
#### 修改HorizontalPager的样式
<img width="345" alt="image" src="https://user-images.githubusercontent.com/26482737/167077195-4bb44b56-f9e0-40fb-b857-2cdbe3049688.png">

```
Banner(
    data = viewModel.bannerData,//设置数据
    onImagePath = {//设置图片的url地址
        viewModel.bannerData[it].imagePath
    },
    isShowPagerIndicator = true,
    pagerIndicatorModifier = Modifier
        .padding(bottom = 10.dp)
        .padding(horizontal = 10.dp),
    activeColor = Color.Red,
    inactiveColor = Color.Yellow,
    isLoopBanner = false,
    pagerModifier = Modifier
        .padding(horizontal = 10.dp)
        .clip(RoundedCornerShape(18.dp))
) {
    //设置item的点击事件
    Log.e("TAG", viewModel.bannerData[it].imagePath)
}
```
#### 设置指示器居右
<img width="340" alt="image" src="https://user-images.githubusercontent.com/26482737/167077777-74fe5750-2329-4e4f-8110-9b84cb505cd4.png">

- horizontalArrangement=Arrangement.End居右
- horizontalArrangement=Arrangement.Center 居中
```
 Banner(
     data = viewModel.bannerData,//设置数据
     onImagePath = {//设置图片的url地址
         viewModel.bannerData[it].imagePath
     },
     isShowPagerIndicator = true,
     pagerIndicatorModifier = Modifier
         .padding(bottom = 10.dp)
         .padding(horizontal = 10.dp),
     activeColor = Color.Red,
     inactiveColor = Color.Yellow,
     isLoopBanner = false,
     pagerModifier = Modifier
         .padding(horizontal = 10.dp)
         .clip(RoundedCornerShape(18.dp)),
     horizontalArrangement=Arrangement.End
 ) {
     //设置item的点击事件
     Log.e("TAG", viewModel.bannerData[it].imagePath)
 }
```
#### 指示器显示文本并设置指示器背景颜色
<img width="345" alt="image" src="https://user-images.githubusercontent.com/26482737/167078179-1574fb31-329a-493b-a43a-d0b944f981af.png">

```
Banner(
    data = viewModel.bannerData,//设置数据
    onImagePath = {//设置图片的url地址
        viewModel.bannerData[it].imagePath
    },
    isShowPagerIndicator = true,
    pagerIndicatorModifier = Modifier
        .background(Color(0x90000000))
        .padding(horizontal = 10.dp)
        .padding(top = 10.dp, bottom = 10.dp),//指示器Row的整个样式,
    activeColor = Color.Red,
    inactiveColor = Color.Yellow,
    isLoopBanner = false,
    pagerModifier = Modifier
        .padding(horizontal = 10.dp)
        .clip(RoundedCornerShape(18.dp)),
    desc = {
        Text(text = "desc",color=Color.White)
    }
) {
    //设置item的点击事件
    Log.e("TAG", viewModel.bannerData[it].imagePath)
}
```
#### 设置文本和指示器样式
- horizontalArrangement = Arrangement.SpaceAround：两者平分
<img width="340" alt="image" src="https://user-images.githubusercontent.com/26482737/167078405-27ae8abd-59f8-467d-b8f7-54d32c795b0f.png">

- horizontalArrangement=Arrangement.Center居中
<img width="347" alt="image" src="https://user-images.githubusercontent.com/26482737/167078537-9a67316c-3206-406a-b26f-e1104b59469e.png">

-  horizontalArrangement = Arrangement.SpaceBetween
<img width="337" alt="image" src="https://user-images.githubusercontent.com/26482737/167078671-8b106846-88b9-44db-b72d-453ea997ac0b.png">

