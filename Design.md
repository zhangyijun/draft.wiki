# 设计文档
## 功能清单
(需要讨论排序)
### 交易合约
### Token合约
### 交易UI
### 交易backend
### 管理费回购
### 营销
- 空投计划
- 早期交易激励
- 用户推荐激励
- 社区贡献激励
- 其他激励

### 开放API
x 自动交易与做市
x 开放撮合机制

### 可定制收费策略
### dapp入口
### 钱包操作入口
### 期货杠杆交易
### 交易升级扩展规划

### 社区功能
- 币提交维护流程
- github用户帐户规范
- 功能提议决策规范
- 其他贡献提交证明
- 管理：实现自动化手段支付收入
- 贡献积分与支付


## 概要设计

## 交易合约 (ex.sol)
交易合约提供给用户所有操作入口，包括：充值、提现、下单、交易、取消操作。同时也通过合约状态、事件等，保存、发布相关信息。确保用户所有操作都是安全地在合约上实现，只能由用户自己掌控。
### 充值 （deposit）
  充值和提现，都必须本帐户操作，无法由其他人代操作，*内部也无法支持相互间的转让*。充值成功后，都会发出Deposit事件。其中eth的Token地址为address('\\x0');
```
  /**
   * 另外，也支持直接钱包转账
   */
  function deposit() payable 

  /**
   * Token充值，这个操作前必须先发起Token.approve操作
   * @token Token合约address，非eth
   * @amount 充值数量，根据Token.decimals确定
   */
  function depositToken(address token, uint amount) 

  /**
   * 充值成功时发出此事件
   */
  event Deposit(address token, address user, uint amount, uint balance);
```

### 提现 （withdraw）
TODO 是否应该合并为同一个接口？
```
  /**
   * 提现eth
   * @amount 提现eth数量
   */
  function withdraw(uint amount) 
  /**
   * 提现Token
   * @token Token合约address，非eth
   * @amount 提现数量，根据Token.decimals确定
   */
  function withdrawToken(address token, uint amount) 

  event Withdraw(address token, address user, uint amount, uint balance);
```

### 下单 （order）
```
  /**
   * 发起一个兑换交易：tokenGive（amountGive）兑换 tokenGet（amountGet）
   * 需要注意的是，订单发起时，并补锁定give token的余额。用户甚至可以超额度发起交易
   * @tokenGet  希望兑换获取的Token
   * @amountGet 希望兑换获取的数量
   * @tokenGive 支付的Token类别
   * @amountGive 支付的数量
   * @expires  指定超时blockNumber，之后order过期失效
   * @nonce  随机数，防止重复交易
   */
  function order(address tokenGet, uint amountGet, address tokenGive, uint amountGive, uint expires, uint nonce) 

  event Order(address tokenGet, uint amountGet, address tokenGive, uint amountGive, uint expires, uint nonce, address user);
```

### 交易 （trade）
```
  /**
   * 发起Take指定数量amount的交易。
   */
  function trade(address tokenGet, uint amountGet, address tokenGive, uint amountGive, uint expires, uint nonce, address user, uint amount)

  event Trade(address tokenGet, uint amountGet, address tokenGive, uint amountGive, address orderUser, address takeUser);
```

### 取消 （cancel）
```
function cancelOrder(address tokenGet, uint amountGet, address tokenGive, uint amountGive, uint expires, uint nonce){}

event Cancel(address tokenGet, uint amountGet, address tokenGive, uint amountGive, uint expires, uint nonce, address user, uint remainAmount);
```
### _撮合_ （make）
### 链上主要存储结构

#### 用户Tokens余额
这个结构里，首先是Token，再是User，好处是每个Token都只有部分用户有，链上存储结构较合理，单需要offchain做索引，方便获取用户帐户全部信息
 `// (token => (user => balance)) `
```
  mapping (address => mapping (address => uint)) public tokens;
```

#### 订单执行余额（tokenGive）
*注意：订单*
```
  mapping (bytes32 =>  uint) public orderRemains; // (order-hash => RemainAmount (Give token amount))
```
```
  mapping (address => mapping (address => uint)) public tokens; // (token => (user => balance)) (token=0 means Ether)
```

### 管理与参数、策略
```
  address public admin; //the admin address
  address public feeAccount; //the account that will receive fees
  uint public feeMake; //percentage times (1 ether)
  uint public feeTake; //percentage times (1 ether)
  uint public matchRate; //percentage times (1 ether)
  uint public matchGasRate; //percentage times (1 ether)
```
### Todo
  1 关于match的讨论
  2 关于make/take策略讨论
  3 关于存储结构的讨论


## 关于安全的考虑
### 帐户安全
  所有充值、提现操作必须*本人*执行，合约在转账确认后，按msg.sender纪录余额，不支持任何用户间帐户的资金转移，除非交易发生。没有任何例外。订单、交易都比照这个原则操作，确保绝对的合约安全，不依赖合约发布人或管理者。
  但这样也带来副作用：如有人错误转币，将无任何可能退还。合约拥有人也无能为力。（即使是只加不减也不行：一旦有人非法添加提取走，则导致合约整体币不足，造成用户损失）
### 交易安全
  由于链上并没有存储完整数据，交易环节有几个安全点，还需要专家确认与论证。
  1）订单是否要记录到个人、Token。目前由外部调用指定订单Owner（扣减对应币余额），安全靠sha256不碰撞保证，理论有风险。
  2）订单发起不做币锁定，因此用户可以发起超过余额的订单，或发起订单后提现。最终控制只在交易环节，因此需要offchain做相关状态计算、异常订单删除维护操作
  3）Review交易过程
### 运营安全

## 附：与以德对比
与以德相比，主要做以下调整。
### 功能层面，增加match-make接口，支持地方撮合，并予以分成
  由于撮合时，可能存在价差，会是最大利润驱动点。初步考虑管理费分成 30%，差价分成 10%。
### 支持直接转eth充值 （但Token转账无解）
  可以考虑支持手工充值，在系统外验证tx，但这样就会留下严重的安全漏洞。
### 策略上，make方也必须收费，但必须比take低
  初步考虑设置为千分之 0.5 与 2。
### 简化存储结构，直接用户order-hash与remain-amount作为纪录交易状态
  待进一步讨论，是否改为按定价token分多个markets来管理？未来DAI、USDT都可以是非常好的定价token，包括我们自己的币。
  如果这样调整，需要考虑引入market（base token）、side（buy/sell）。但这样更加符合标注交易所模型。也可以有更好的分层mapping结构，也许性能更好
### 把用户加入order hash内容
  由于前一个变化，必须把user加入hash内容，确保安全地操作对应用户帐户
### 删除多余的sig的校验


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
1）是否要有baseToken概念
2）订单是否要有买卖（side）
3）K线/深度在客户端计算？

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
      hash: '', // eth 交易 hash ？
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
  // 格式与上orders相同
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

### 接口详细


### Layout
### i18n

### Token选择、介绍
### 帐户选择引导

### 市场总览
### 我的帐户

### 我的订单
### 我的交易
### 当前订单
### 成交K线
### 交易历史
### 交易汇总

### 社区相关
### 营销相关功能
- 用户推荐
- 交易激励计算
- 用户贡献激励
- 公示与公告
- 行为跟踪分析类
- 广告等附加


## 用户UI

### Layout 设计
  需要考虑使用hash，支持推荐人；直接跳转到token交易页面；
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


## Token管理合约

### 回购与销毁
### 社区贡献支付
### 营销空投
### 用户推荐激励
### 交易激励
