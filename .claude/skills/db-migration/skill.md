---
name: db-migration
description: 数据库迁移技能，用于生成和管理数据库迁移脚本
version: 1.0.0
---

# 数据库迁移技能

自动生成和管理数据库迁移脚本。

## 功能

- 根据模型变更生成迁移脚本
- 检查迁移脚本的安全性
- 生成回滚脚本
- 验证迁移前后数据一致性

## 使用方式

```bash
# 生成迁移脚本
/db-migration create [描述]

# 检查迁移脚本
/db-migration check [文件路径]

# 生成回滚脚本
/db-migration rollback [迁移ID]
```

## 注意事项

- 生产环境迁移需要备份
- 大表迁移需要分批执行
- 避免在高峰期执行迁移
