### 4.3.7

`2017-10-30`

* 更新`chart`，新增[ECharts](https://github.com/ecomfe/echarts)，[highCharts](https://github.com/highcharts/highcharts)，[Recharts](https://github.com/recharts/recharts)演示。


### 4.3.5

`2017-09-09`

-     更新[dva](https://github.com/dvajs/dva)至`2.0.1`，感谢[@yangbin1994](https://github.com/yangbin1994)的[PR](https://github.com/zuiidea/antd-admin/pull/567)。

### 4.3.4

`2017-09-04`

-     更新[roadhog](https://github.com/sorrycc/roadhog)至`1.2.1`，修复闪屏问题。
-     修复build css未压缩[#529](https://github.com/zuiidea/antd-admin/issues/529)，classname未Hash[#477](https://github.com/zuiidea/antd-admin/issues/477)。
-     更新登录成功使用router跳转[#479](https://github.com/zuiidea/antd-admin/issues/479)。

### 4.3.0

`2017-07-30`

-     更新[roadhog](https://github.com/sorrycc/roadhog)至`1.0.0-beta.7`，得益于`webpack@3.4`，编译速度不减。
-     基于使用roadhog的dll插件，开发时编译耗时减半。
-     新增打包时按项目版本号生成文件目录。[#449](https://github.com/zuiidea/antd-admin/issues/449)
-     更新`eslint`，并适当修改了`.eslintrc`。

### 4.2.3

`2017-07-07`

-     新增用户按权限访问。[#384](https://github.com/zuiidea/antd-admin/issues/384)

### 4.2.2

`2017-06-01`

-     新增用户管理批量删除。[#320](https://github.com/zuiidea/antd-admin/issues/320)

### 4.2.1

`2017-05-12`

-     新增IconFont扩展方案,本地使用方案。[#270](https://github.com/zuiidea/antd-admin/issues/270) [Live](http://47.92.30.98:666/UIElement/iconfont)
-     新增常见场景使用loading。 [dva-loading](https://github.com/dvajs/dva-loading)

### 4.2

`2017-04-28`

-     修改user相关API使用`Restful`风格。
-     增加user页面多条件查询。[#266](https://github.com/zuiidea/antd-admin/issues/226)
-     修复菜单默认高亮。[#201](https://github.com/zuiidea/antd-admin/issues/201)

`2017-04-21`

-     重写Menu，Bread组件及配置文件。[说明](https://github.com/zuiidea/antd-admin/wiki/%E8%8F%9C%E5%8D%95%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6)

### 4.1

`2017-04-14`

-   升级开发工具为[roadhog](https://github.com/sorrycc/roadhog)。
-   使用`roadhog`的mock功能。
-   增强`utils/request.js`跨域处理能力。
