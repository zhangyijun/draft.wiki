# 前端设计

### 整体设计
界面直接发布在 https://xxx.github.io
1. API HOST 需要https支持
2. CDN选择
3. 前端构建与打包，考虑未来dapps重用

### Layout/Style 设计
移动端或者大小屏幕的自适应
考虑设计2个大的界面，但都使用SPA设计，采用前端技术切换。
1. 市场总览 （默认页面）
2. 具体Token交易

### i18n
  全部文案需要i18n，可以采用jquery i18n插件

### Token选择、介绍
  在github的tokens子项目中管理，构建出相关json资源，供展示。界面上也支持用户自行指定合约地址。
```
{

}
```
github中提交的格式
```
```

### 钱包与帐户入口
    检测钱包是否安装、打开。显示帐户列表

###



### 市场总览
TODO later
### 我的帐户（metamask &合约）

### 我的订单
### 我的交易

### 当前订单
### 成交K线
### 交易历史
backend支持K线数据合并计算，前台直接获取支持展示。咱考虑Jcharts组件。可以先不支持深度图，精度调节等。
```

:subToken(token, options)
{
  orderbooks:
}
```
