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
