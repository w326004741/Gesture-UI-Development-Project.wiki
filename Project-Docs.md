## About SplitView 
SplitView have two main elements, the **pane** and the **content**. The **pane** represents the menu that you want to be able to interact with, and **content** represents the main content of your page.
```C#
<SplitView>
       <SplitView.Pane>
             // Add your menu here...
       </SplitView.Pane>
       <SplitView.Content>
            // Add your content here...
       </SplitView.Content>
</SplitView>
```
A couple of properties to be familiar with...     
- **OpenPaneLength** - The "OpenPaneLength" sets the width of the menu when it is open.(设置菜单打开时的宽度)     
- **PanePlacement** - The "PanePlacement" property indicates on which side of the page the menu will appear(表示菜单将出现在页面的哪一侧)     
- **IsPaneOpen** - The menu is opened by setting the “IsPaneOpen” property to true, and closed when the property is set to false or the user taps outside. This can be changed dynamically from the code behind to open and close the menu.（动态的打开Menu）       
- **DisplayMode** - There are 4 different DisplayMode: Inline, Overlay, Compact Overlay, Compact Inline.
> **Inline** - When the menu pane is opened, it pushes the content over. When it's closed, the content goes back to its original location.(pane不打开是隐藏，打开的时候pane挤开content)    
 
> **Overlay** - When the menu pane is opened, it lay on top of the concent. When it's closed, it is invisible.(pane不打开是完全隐藏，打开的时候Pane覆盖掉Content)     

> **Compact Overlay( **I used**)** - When the menu pane is opened, it lays on top of the content. When it's closed, the pane is still visible in Compact Mode.(Pane不打开是不完全隐藏，留一点宽度，默认48px,可以用CompactPaneLength修改，打开时Pane覆盖掉Content(类似于Overlay))      

> **Compact Inline** - When the menu pane is opened, it pushes the content over. When it's closed, the content goes back to its original position but the pane is still visible in Compact Mode.(Pan不打开时不完全隐藏，留一点宽度，默认48px, 可以用CompactPaneLength修改，打开时Pane挤开Content(类似于Inline))
  


## ItemsBuilder.cs:
Create the menu item you need in hamburger menu and setting item function in MainPage.xaml.cs(在汉堡菜单栏内创建你所需要的菜单选项，并添加菜单选项按钮功能(跳转对应页面)).
```C#
namespace UWPMusicPlayer.Models
{
    /// <summary>
    /// create the want menus and setting menu buttom function
    /// 创建你所需要的菜单栏内容，添加菜单栏按钮功能。
    /// </summary>
    public static class ItemsBuilder
    {
        // 添加菜单栏底部功能：反馈 和设置
        // create the buttom of menu: Feedback and Setting.
        private static IList<NavItem> _footItems = null;
        private static IList<NavItem> _navItems = null;

        /// <summary>
        /// Build Menu Item Navigation : PlayList, Recently, Playing. 建立菜单项目导航
        /// </summary>
        /// <returns></returns>
        public static IList<NavItem> BuildNavItems()
        {
            if (_navItems == null)
            {
                _navItems = new List<NavItem>()
                {
                    new NavItem() {Icon = "\xE8D6", Title="PlayList", View=typeof(MyMusicPage)}, //View=typeof(MyMusicPage).
                    new NavItem() { Icon = "\xE121", Title="Recently", View=typeof(RecentlyPage)}, // 把null换成typeof(你想要跳转的页面，like RentlyPage).
                    new NavItem() { Icon = "\xE142", Title="Playing", View=typeof(PlayingPage)}, // View=typeof(PlayingPage)
                };
            }
            return _navItems;
        }


        /// <summary>
        /// Build Menu Foot Item Navigation: Setting, Feedback.   建立菜单底部项目导航
        /// </summary>
        /// <returns></returns>
        public static IList<NavItem> BuildFootItems()
        {
            if (_footItems == null)
            {
                _footItems = new List<NavItem>()
                {                                        // The two page setting is doesn't work????
                    new NavItem() { Icon = "\xE713", Title="Setting", View = typeof(SettingPage) }, //View=typeof(SettingPage)
                    new NavItem() { Icon = "\xE76E", Title="Feedback", View = typeof(FeedbackPage) }, // View=typeof(FeedbackPage)
                };
            }
            return _footItems;
        }

    }
}

```

## MainPage.xaml.cs
Use data binding to bind the menu to the panel.（使用数据绑定将菜单绑定到面板上)
```C#
        protected override void OnNavigatedTo(NavigationEventArgs e)
        {
            // NavControl,  FootControl in ItemsBuilder.cs
            this.NavControl.ItemsSource = ItemsBuilder.BuildNavItems();
            this.FootControl.ItemsSource = ItemsBuilder.BuildFootItems();
```
Hamburger button click event(汉堡按钮的点击事件):
```C#
        private void ToggleButton_Click(Object sender, RoutedEventArgs e)
        {
            this.MasterSplitView.IsPaneOpen = !this.MasterSplitView.IsPaneOpen;
        }
```

Menu Item & Foot Item Click Event(菜单项目和菜单底部按钮点击事件):
```C#
        
        private void NavControl_ItemClick(object sender, ItemClickEventArgs e)
        {
            NavItem item = e.ClickedItem as NavItem;
            if (item.View != null)
            {
                this.MasterFrame.Navigate(item.View, item.Title);
            }
        }

        private void FootControl_ItemClick(object sender, ItemClickEventArgs e)
        {
            NavItem item = e.ClickedItem as NavItem;
            if (item.View != null)
            {
                this.MasterFrame.Navigate(item.View, item.Title);
            }
        }
```

## References：
- [Windows 10 SplitView – Build Your First Hamburger Menu](https://blogs.msdn.microsoft.com/quick_thoughts/2015/06/01/windows-10-splitview-build-your-first-hamburger-menu/)        
- [Win 10 SplitView – Intro](https://blogs.msdn.microsoft.com/quick_thoughts/2015/05/22/win-10-splitview-intro/)    
- [Win 10 SplitView – Creating a Hamburger Button](https://blogs.msdn.microsoft.com/quick_thoughts/2015/05/22/win-10-splitview-creating-a-hamburger-button/)
- [SplitView详解与页面跳转](http://blog.csdn.net/u011033906/article/details/64920318)     
