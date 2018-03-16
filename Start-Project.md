# 2018-03-08
1. Create Project & Hamburger Menus
2. Remove System Diagnostics Debugger Code:
```C#
     protected override void OnLaunched(LaunchActivatedEventArgs e)
        {
#if DEBUG
            //if (System.Diagnostics.Debugger.IsAttached)
            //{
            //    this.DebugSettings.EnableFrameRateCounter = true;
            //}
#endif
```
3. Add Model folder and add ItemsBuilder.cs & NavItem.cs in Model folder, create the buttom of menu(`Feedback` and `Setting`) in ItemBuilder.cs, menu class(setting `icon`, `title`, `view`) in NavItem.cs.
4. MainPage.xaml:    
   SplitView   ( SplitView Properity setting)   
SplitView.Resources   
SplitView.Pane (ToggleButton, RelativePanel(ListView: NavControl,FootControl))  
SplitView.Content

References:     
- [SplitView Control](https://docs.microsoft.com/en-us/windows/uwp/design/controls-and-patterns/split-view)   
- [SplitView Control Chinese docs](http://lib.csdn.net/article/csharp/32756)
- [RelativePanel Chinese docs](https://www.jianshu.com/p/338d9046a872)


# 2018-03-09 
1. Add Song.cs file in Models, include basic information of MP3 file.
2. Name is MP3 file name, Title is MP3 song name, Title属性是从MP3文件中读取出来的，可能不存在或者为“ ”， 所以当_name 不为空切不为“ ”，去除_name中的后缀名，然后return, 否则return "No name Music"

# 2018-03-13
1. StackPanel是一个容器：StackPanel作为我们所有按钮的容器

# 2018-03-16 
1. Installed MyoSDK 2.1.0 in Solution Project References
2. Myo UWP tutorial: https://elbruno.com/2016/08/02/myo-windows-10-uwp-apps-myo-and-visual-studio-2015/