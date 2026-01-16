# Python Crash Course 3rd Edition
 
 本仓库用于记录学习《Python Crash Course, Third Edition（Python 编程：从入门到实践 第三版）》的过程。
 
 ## 学习目的

 - **系统掌握 Python 基础**
   - 语法、数据结构、函数、类、文件与异常、测试等
 - **形成可复用的代码与练习沉淀**
   - 书中示例代码 + 课后练习代码 + 自己的扩展实验
 - **为后续项目章节打基础**
   - 项目开发时需要的依赖管理、运行方式、结构化组织代码
 
 ## 学习计划（不填具体日期）
 - **学习节奏**
   - 每天 1-2 章（根据章节难度与时间弹性调整）
 - **每章的标准流程**
   - 先通读与敲一遍书中示例代码（放入 `book/`）
   - 完成课后练习（放入 `exercises/`）
   - 用 Markdown 记录要点/踩坑/小结（放入 `notes/`）
   - 可选：做 1-2 个扩展小实验（同样归档到当章目录下）
 
 ## 仓库结构

 > 约定按“章节”组织代码与笔记，便于回顾与检索。
 
 ```text
 pcc_3/
   README.md
   daily_checkin.md
   .gitignore
   book/
     ch01/
     ch02/
     ...
   exercises/
     ch01/
     ch02/
     ...
   notes/
     ch01.md
     ch02.md
     ...
   projects/
     (项目章节相关代码，按项目名建目录)
   assets/
     (截图、资源文件等)
 ```
 
 目录说明：
 - **`book/`**
   - 书中示例代码（跟随章节整理，主要用于对照书本与复现）
 - **`exercises/`**
   - 课后练习代码（跟随章节整理，优先放可独立运行的小脚本）
 - **`notes/`**
   - 学习笔记（每章一个 Markdown 文件）
 - **`projects/`**
   - 项目章节代码（按项目名建目录）
 - **`assets/`**
   - 截图与其他资源
 - **`daily_checkin.md`**
   - 每日打卡记录

 命名建议：
 - 章节目录：`ch01`、`ch02` ...
 - 单文件脚本：`01_hello_world.py`、`02_variables.py` 等
 
 ## 是否需要 Python 虚拟环境？
 - **建议使用虚拟环境**（尤其是进入后面的项目章节时会安装第三方库）
 - 如果只做纯标准库语法练习，短期也可以不建，但为了后续平滑推进，推荐从一开始就使用。
 
 推荐方式：使用 `venv` 在仓库根目录创建 `.venv`：
 
 ```bash
 python -m venv .venv
 source .venv/bin/activate
 python -m pip install -U pip
 ```
 
 运行示例：
 
 ```bash
 python book/ch01/your_script.py
 ```
