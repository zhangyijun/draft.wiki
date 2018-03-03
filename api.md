# 接口设计

### 辅助后台
尽管全部操作都是在智能合约完成，但由于合约的执行限制，我们需要辅助一些offchain功能，帮助用户展示、交易。主要是建立一个offchain的orderbook。这些都是利用以太坊的合约接口，获取公共数据（实际上第三方都可以自由实现）。

*注意*
- Order的状态需要线下维护：expires、其他订单成交、提现等都会导致额度不够
- 需要构建User为索引的数据，币、订单、交易
- Token列表（最新价格、成交总计、挂单量/充值总计等）需要单独计算
- 是否需要按市场组织列表 （如支持多Token计价）
- 用户推荐、流量来源需要offchain保存、计算
- 交易激励需要offchain计算
- 用户自助内容，如收藏？

为快速实现可先用ES实现，并在其上做计算服务，供用户展示，但从长期看，还是要建立交易数据表，对用户、Token、交易做精细分析，做更好的运营与营销。

### 接口设计
统一使用流接口推送（？），所有流接口都需要支持实现snapshot（第一次接入）与update两种模式。由前端做好订阅控制。

### 待讨论
1. 是否要有baseToken概念
2. 订单是否要有买卖（side）
3. K线/深度在客户端计算？

### userInfo(user) 订阅用户信息 
```
{
  /**
   *  当前用户的帐户余额变化，用于维护帐户余额
   */
  balances: [
    {address: '', balance: ''}
  ],

  /**
   *  充值事件，用于维护显示用户充值历史
   */
  deposits: [
    {
      hash: '', // eth 交易 hash ？
      token: '',  // token 地址
      amount: '', // 发生金额
      user: '',    // 用户地址
      balance: '',  // 余额
      timestamp: '' // 发生时间，区块的时间
    }
  ],
  /**
   *  提现事件，用于维护显示用户提现历史
   */
  withdraws: [
    {
      hash: '', // eth 交易 hash ？
      token: '',  // token 地址
      amount: '', // 发生金额
      user: '',    // 用户地址
      balance: '',  // 余额
      timestamp: '' // 发生时间，区块的时间
    }
  ],
  /**
   * 订单变化事件，用于维护显示用户订单。注意，由于交易、Expired等订单状态变化时也
   * 触发 此事件，因此前端需要分布处理订单，包括新增、更新和删除。
   * 这个事件与token订单事件会同时都发生（重复推送），因此各自订阅处理即可
   */
  orders: [ // orders update?
    {
      hash: '', // eth 交易 hash ？etherscan
      orderhash: '', // 交易hash
      tokenGet: '',  // token 地址
      amountGet: '',  // token 数量
      tokenGive: '',  // token 地址
      amountGive: '',  // token 数量
      expires: '',  // token 数量
      nonce: '',  // 交易随机数
      user: '',    // 用户地址
      remaining: '',    // 订单有效剩余金额(give)
      comments: '',   // 变更信息
      timestamp: '' // 发生时间，区块的时间
    }
  ],
  /**
   * 交易事件，用于维护显示用户交易
   * 这个事件与token交易事件会同时都发生（重复推送），因此各自订阅处理即可
   */
  tradings:[
    {
      hash: '', // eth 交易 hash ？
      orderhash: '', // target 交易hash
      tokenGet: '',  // 交易方Get token 地址
      amountGet: '',  // 实际交易数量
      tokenGive: '',  // token 地址
      amountGive: '',  // 实际交易数量
      orderUser: '',    // 用户地址
      tradingUser: '',  // 发起交易方
      timestamp: '' // 发生时间，区块的时间
    }
  ]
}
```

### trading (token) 订阅指定Token的交易信息
注意：这里的事件，与userinfo独立发生，各自关注即可，不用交叉处理
```
{
  ticker: {
      token: "0x1183f92a5624d68e85ffb9170f16bf0443b4c242",
      orderVolumes: "",
      orderCounts: "",
      counts24h: "",
      volumes24h: "",  // trading
      // 市场信息？？？？
      open: "", close: "", high: "", low: ""
      "last":"0.0006200000002",
      "bid":"0.00062",
      "ask":"0.001428",
      "updated":"2018-02-28T17:26:11.686344"
    },
  orders: [
  // 格式与上orders相同，但是前端展示要做不同处理，结束的、失效、非法的Order要从列表删除
  ],
  trades: [{
  // 格式与上tradings相同
    }],
}
```

### market 订阅市场汇总信息

```
{
  tokens: [
    // 与ticker信息相同
  ],
  stats: {
    // todo
  }
}
```

### 币信息
这部分内容是wiki维护的静态信息，应该自动化构建出JSON脚本。`getTokenInfo(tokeAddr);`
(TODO: 从链上获取标准Token信息？后端定期收集市场信息，如价格)

```
{
  address: {
    name: '',
    description: '',
    website: '',
    coinmarket: ''
  }
}
```
