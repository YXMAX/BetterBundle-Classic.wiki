# 说明
Config.yml文件为主要配置文件
设置不同功能的开/关

---

# 指南针
- [前缀设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#前缀设置)
- [语言设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#语言设置)
- [DEBUG模式](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#Debug模式)
- [收纳袋设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#收纳袋设置)
- [GUI设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#GUI设置)
- [升级菜单设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#升级菜单设置)
- [收纳袋升级模式](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#设置升级时的点数变化模式)
- [MySQL设置](https://gitee.com/yxmax_w/better-bundle-classic/wikis/%E9%85%8D%E7%BD%AE%E6%96%87%E4%BB%B6/Config.yml#MySQL设置)

---

# 前缀设置
```
Prefix: '&f[&eBetterBundle&f] '
```

---

# 语言设置
  - 所填名称对应`locale`文件夹内的文件名
  - 默认拥有两种语言文件: `en-US`(英文) `zh-CN`(简体中文)
  - 欢迎各个对插件感兴趣的腐竹 制作其他语言的文件
  - 翻译好的语言文件放入`locale`文件夹内 并设置和`reload`即可
```
Language: zh-CN
```

---

# Debug模式
  - 若插件无任何BUG且非开发者 不建议开启该模式!
  - 该模式仅供开发者用于监测插件运行状态

```
Debug-mode: false
```

---

# 收纳袋设置
```
Bundle:
  # 收纳袋头颅皮肤
  Head-textures: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZX...
  # 是否开启收纳袋时的提示信息
  Open_message: true
  # 是否允许收纳袋(非自身收納袋)放入收纳袋中
  AllowBundleIn: false
  # 是否允许收纳袋放入头盔槽中
  AllowBundlePutInHelmet: false
  # 收纳袋开启时音效
  Sound:
    # 是否启用
    Enabled: true
    # 音效数值
    Value: UI_BUTTON_CLICK:1:1
```

---

# GUI设置
  - 该项可设置打开GUI时的是否发送提示信息
  - 以及设置不同菜单的打开时的音效
```
GUI:
  # 收纳袋升级菜单
  Upgrade_menu:
    Open_message: true
    Sound:
      Enabled: true
      Value: UI_BUTTON_CLICK:1:2
```

---

# 升级菜单设置
  - 该项设置升级 成功/失败 时播放的音效
  - 可自由控制音效数值和音效开关
```
Upgrade_menu:
  Sound_enabled: true
  # 升级成功时的音效
  Success_value: ENTITY_PLAYER_LEVELUP:1:1.1
  # 未成功升级的音效
  Failed_value: ENTITY_SHULKER_HURT_CLOSED:1:0.9
```

---

# 设置升级时的点数变化模式
  - 本插件给予了两个选择: 静态(Static) 以及 递增(Normal)
  - 递增模式(Normal): 会以Value值为升级第1级的最小值 往后的每一等级向上递增1个点数
  - 静态模式(Static): 以Value值为固定数值 每一等级都需要固定数量的点数升级
```
Slot_upgrade:
  Settings:
    # 模式为Normal时, 将以value值作为最小值 每一等级逐渐递增+1点数
    # 模式为Static时, 将以value值作为固定值 每级消耗固定的点数
    Mode: Normal
    Value: 1
```

---

# MySQL设置
  - MySQL禁用时 默认使用SQLite存储 (即插件配置文件夹内的Databases.db文件 可通过NaviCat等软件进行数据库管理)
  - allowPublicKeyRetrieval 仅用于一些高版本Paper端时控制台报错未开启公共钥匙(publickey) 若有报错则开启
```
Databases:
  MySQL: false
  host: localhost
  port: 3306
  user: root
  password: root
  database: betterbundle
  allowPublicKeyRetrieval: false
```













