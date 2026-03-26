---
name: api-docs
description: API 文档生成技能，自动生成和维护 API 文档
version: 1.0.0
---

# API 文档生成技能

根据代码自动生成和维护 API 文档。

## 功能

- 从代码注释生成 API 文档
- 生成 OpenAPI/Swagger 规范
- 生成请求/响应示例
- 更新文档版本历史

## 使用方式

```bash
# 生成 API 文档
/api-docs generate [目录路径]

# 更新现有文档
/api-docs update [文档路径]

# 验证文档完整性
/api-docs validate
```

## 文档格式

- 支持 Markdown
- 支持 OpenAPI 3.0
- 支持 Swagger 2.0

## 注意事项

- 确保代码注释完整准确
- 及时更新文档版本
- 包含认证和错误码说明
