# 合约设计

### Todo
  1. 关于match的讨论
  2. 关于make/take策略讨论
  3. 关于存储结构的讨论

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
  function order(address tokenGet, uint amountGet, address tokenGive, 
    uint amountGive, uint expires, uint nonce) 

  event Order(address tokenGet, uint amountGet, address tokenGive, 
    uint amountGive, uint expires, uint nonce, address user);
```

### 交易 （trade）
```
  /**
   * 发起Take指定数量amount的交易。
   */
  function trade(address tokenGet, uint amountGet, address tokenGive, 
    uint amountGive, uint expires, uint nonce, address user, uint amount)

  event Trade(address tokenGet, uint amountGet, address tokenGive, 
    uint amountGive, address orderUser, address takeUser);
```

### 取消 （cancel）
```
function cancelOrder(address tokenGet, uint amountGet, address tokenGive, 
  uint amountGive, uint expires, uint nonce){}

event Cancel(address tokenGet, uint amountGet, address tokenGive, 
  uint amountGive, uint expires, uint nonce, address user, uint remainAmount);
```
### _撮合_ （make）
```
Todo
```

## 链上主要存储结构

#### 用户Tokens余额
这个结构里，首先是Token，再是User，好处是每个Token都只有部分用户有，链上存储结构较合理，单需要offchain做索引，方便获取用户帐户全部信息

```
  // (token => (user => balance))
  mapping (address => mapping (address => uint)) public tokens;
```

#### 订单执行余额（tokenGive）

```
  // (order-hash => RemainAmount (Give token amount))
  mapping (bytes32 =>  uint) public orderRemains; 

  // 其中 Order hash计算如下 (EtherDelta没有user)
  bytes32 hash = sha256(this, tokenGet, amountGet, tokenGive, amountGive, 
    expires, nonce, user);
```

### 附 以德的存储结构
```
  //mapping of token addresses to mapping of account balances (token=0 means Ether)
  mapping (address => mapping (address => uint)) public tokens; 

  //mapping of user accounts to mapping of order hashes to booleans (true = submitted by user, equivalent to offchain signature)
  mapping (address => mapping (bytes32 => bool)) public orders;

  //mapping of user accounts to mapping of order hashes to uints (amount of order that has been filled)
  mapping (address => mapping (bytes32 => uint)) public orderFills; 

  // 另外，每次Order操作都去检查Order的signature 是否必要？
  ecrecover(sha3("\x19Ethereum Signed Message:\n32", hash),v,r,s) == user)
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
