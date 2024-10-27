
# Prefix

- /betterbundle OR /bbundle

---

# Basic command

- upgrade | Open upgrade menu (Bundle in MainHand)

# OP/Console command

###  get [<1>] [<2>] [<3>] [<4>] || 给予 玩家 一个收纳袋

   - <1> 填入基础格数类型: `Mini`(9格) `Tiny`(18格) `Medium`(27格) `Large`(36格) `Huge`(45格) `Massive`(54格 <无法升级>)
   - <2> 填入 `true/false` | 类型为`Massive`时无法为true
   - <3> 填入一个数值 必须 大于 基础个数, 且只能为9的倍数
   - <4> 填入需要给予的玩家 留空则默认为玩家自身


###  give [<1>] [<2>] [<3>] || 给予玩家 某ID的收纳袋/一定数值的点数

   - <1> 给予类型: `bundle`(收纳袋) `coin`(升级点数)
   - <2> 填入离线/在线玩家名称
   - <3> 数值必须为数字 

### check [收纳袋ID] || 查询相应ID的收纳袋内容 (✘Console)

### info [离线/在线玩家] || 查询玩家持有的收纳袋信息及细节 

### reload || 重载插件