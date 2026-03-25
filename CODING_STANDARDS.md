# 智扫通机器人智能客服项目编码标准

## 1. 通用原则

- **代码可读性优先**：编写清晰、易于理解的代码
- **一致性**：整个项目保持一致的编码风格
- **简洁性**：代码应简洁明了，避免不必要的复杂性
- **可维护性**：代码应易于维护和扩展
- **安全性**：注意数据安全和异常处理

## 2. 命名规范

### 2.1 类名
- 使用 PascalCase 命名法
- 类名应清晰表达其职责
- 示例：`ReactAgent`、`BaseModelFactory`

### 2.2 函数名
- 使用 snake_case 命名法
- 函数名应动词开头，清晰表达其功能
- 示例：`load_rag_config`、`get_weather`

### 2.3 变量名
- 使用 snake_case 命名法
- 变量名应清晰表达其用途
- 示例：`rag_conf`、`external_data`

### 2.4 常量
- 使用全大写字母，单词间用下划线分隔
- 示例：`GAODE_BASE_URL`、`GAODE_TIMEOUT`

### 2.5 私有函数和变量
- 使用前导下划线表示私有
- 示例：`_is_valid_ipv4`、`_get_public_ip`

## 3. 代码格式

### 3.1 缩进
- 使用 4 个空格进行缩进
- 避免使用制表符

### 3.2 空行
- 类之间和函数之间使用两个空行
- 函数内部逻辑块之间使用一个空行
- 导入语句与代码之间使用一个空行

### 3.3 行长度
- 代码行长度一般不超过 80 字符
- 长行应适当换行，保持可读性

### 3.4 引号
- 字符串使用双引号
- 示例：`"智能客服思考中..."`

### 3.5 括号
- 函数调用和定义时，括号与参数之间无空格
- 示例：`def generator(self) -> Optional[Embeddings | BaseChatModel]:`

## 4. 导入结构

### 4.1 导入顺序
1. 标准库导入
2. 第三方库导入
3. 本地模块导入

### 4.2 导入方式
- 按字母顺序排序
- 避免使用 `from module import *`
- 示例：
  ```python
  import time
  
  import streamlit as st
  from agent.react_agent import ReactAgent
  ```

## 5. 注释风格

### 5.1 文档字符串
- 类和函数使用文档字符串
- 文档字符串使用三引号
- 文档字符串应描述功能、参数和返回值
- 示例：
  ```python
  def generate_external_data():
      """
      {"user_id": {"month": {"特征": xxx, "效率": xxx, ...}}}
      :return:
      """
  ```

### 5.2 单行注释
- 使用 `#` 开头
- 注释应简洁明了，解释代码的关键逻辑
- 示例：`# 第三个参数context就是上下文runtime中的信息`

### 5.3 注释语言
- 使用中文注释，与项目整体语言保持一致

## 6. 类型提示

### 6.1 类型注解
- 使用类型注解标注函数参数和返回值
- 示例：`def load_rag_config(config_path: str=get_abs_path("config/rag.yml"), encoding: str="utf-8") -> dict:`

### 6.2 类型导入
- 从 `typing` 或 `collections.abc` 导入必要的类型
- 示例：`from typing import Optional`

## 7. 错误处理

### 7.1 异常处理
- 使用 try-except 捕获异常
- 针对不同类型的异常进行适当处理
- 示例：
  ```python
  try:
      resolved_city, adcode = _resolve_city_to_adcode(city.strip())
      # 业务逻辑
  except Exception as e:
      logger.error(f"[get_weather]天气查询失败 city={city} err={str(e)}")
      return f"城市{city}天气查询失败，请稍后重试"
  ```

### 7.2 日志记录
- 使用 logger 记录错误和警告信息
- 日志信息应包含足够的上下文
- 示例：`logger.error(f"[get_weather]天气查询失败 city={city} err={str(e)}")`

### 7.3 错误返回
- 提供友好的错误信息给调用者
- 避免直接暴露内部错误细节

## 8. 文件结构

### 8.1 目录组织
- 按功能模块组织代码
- 主要目录结构：
  - `agent/`：智能体相关代码
  - `model/`：模型相关代码
  - `rag/`：检索增强生成相关代码
  - `utils/`：工具函数
  - `config/`：配置文件
  - `data/`：数据文件
  - `logs/`：日志文件

### 8.2 文件命名
- 使用 snake_case 命名文件
- 文件名应清晰表达其内容
- 示例：`config_handler.py`、`agent_tools.py`

## 9. 函数设计

### 9.1 函数长度
- 函数应保持简短，单个函数不应超过 50 行
- 复杂逻辑应拆分为多个小函数

### 9.2 函数参数
- 函数参数应保持在合理数量（一般不超过 5 个）
- 对于多个参数，考虑使用数据类或字典

### 9.3 函数返回值
- 函数应明确返回类型
- 对于可能失败的操作，应返回适当的错误信息或状态

## 10. 工具和装饰器

### 10.1 工具函数
- 使用 `@tool` 装饰器标记工具函数
- 工具函数应提供清晰的描述
- 示例：
  ```python
  @tool(description="获取指定城市的天气，以消息字符串的形式返回")
  def get_weather(city: str) -> str:
      # 实现逻辑
  ```

### 10.2 中间件
- 中间件函数用于增强功能
- 中间件应保持简洁，专注于单一职责

## 11. 配置管理

### 11.1 配置文件
- 使用 YAML 格式存储配置
- 配置文件放在 `config/` 目录
- 示例：`rag.yml`、`agent.yml`

### 11.2 配置加载
- 使用统一的配置加载函数
- 配置加载应处理异常情况
- 示例：
  ```python
  def load_rag_config(config_path: str=get_abs_path("config/rag.yml"), encoding: str="utf-8"):
      with open(config_path, "r", encoding=encoding) as f:
          return yaml.load(f, Loader=yaml.FullLoader)
  ```

## 12. 最佳实践

- **模块化**：将代码分解为可重用的模块
- **测试**：为关键功能编写测试
- **文档**：为复杂功能编写文档
- **版本控制**：使用 Git 进行版本控制，提交信息应清晰明了
- **代码审查**：定期进行代码审查，确保代码质量

## 13. 代码审查清单

- [ ] 代码是否符合命名规范
- [ ] 代码是否符合格式要求
- [ ] 代码是否有适当的注释
- [ ] 错误处理是否完善
- [ ] 函数是否简洁明了
- [ ] 代码是否有潜在的性能问题
- [ ] 代码是否有安全隐患

## 14. 结论

本编码标准旨在确保项目代码的一致性、可读性和可维护性。所有团队成员应遵循这些标准，以提高代码质量和开发效率。

标准应根据项目的发展和团队的反馈进行定期更新和改进。