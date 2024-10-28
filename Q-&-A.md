# Q: Is there some serious bugs in the plugin?
```
 A: Not yet,
    If serious bugs are found, we will promptly fix it.
```

# Q: Does the plugin support Hex color?
```
 A: 1.16+ version support Hex color
    Usage:
      display-name: '#8df7bb Bundle'
```

# Q: 插件的数据是否支持跨服同步
```
 A: 使用MySQL连接数据库
    并使需要同步的子服同时连接数据库即可同步
    收纳袋 蓝图 点数的内容数据会同步 但玩家仓库内的用于打开的收纳袋物品需辅助自行决定
```

# Q: 插件涉及那么多的数据检测和更新 容易卡服吗
```
 A: 插件设计之初 已考虑了一些压缩算法和加密算法的计算所需时间和数据同步到数据库的时间
    故大部分涉及到开关以及数据插入修改 都会在Bukkit层面的异步线程下进行 (即脱离主线程 在新的线程下进行数据更新)
    异步线程下执行不会影响主线程的运行 故而不会因为数据量大(如技能生效时)而导致卡服 
```

# Q: 插件支持Folia端和模组端吗
```
 A: 插件对Folia端作出了特定的支持
    模组端尚未做过测试 但相信插件对模组端仍然会支持且保持稳定的
```

