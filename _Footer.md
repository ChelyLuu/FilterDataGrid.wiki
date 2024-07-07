欢迎使用FilterDataGrid自定义控件，本控件源码完全开源，仅供参考、学习使用。本控件是基于Material Design In XAML第三方材质库创建的DataGrid。同时参考了其他大神的源码，在此表示感谢！

使用方法：

1、将源码里FilterDataGrid.dll文件复制到自己的项目，并在自己项目里引用。

2、将源码里的多语言文件夹也复制到自己项目里。

3、在NuGet管理器安装MaterialDesignThemes(推荐4.9.0版）

4、App.xml引用资源

 <Application.Resources>

     <ResourceDictionary>

         <ResourceDictionary.MergedDictionaries>

             <materialDesign:BundledTheme

                 BaseTheme="Light"

                 PrimaryColor="Red"

                 SecondaryColor="Lime" />

             <ResourceDictionary Source="pack://application:,,,/MaterialDesignThemes.Wpf;component/Themes/MaterialDesignTheme.Defaults.xaml" />

             <ResourceDictionary Source="pack://application:,,,/FilterDataGrid;component/Themes/Generic.xaml" />

         </ResourceDictionary.MergedDictionaries>

     </ResourceDictionary>

 </Application.Resources>

5、窗口使用

<Window
 ......
 xmlns:filterDG="clr-namespace:FilterDataGrid;assembly=FilterDataGrid"
 ......>
