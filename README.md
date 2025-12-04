# 项目使用说明与打包指南

本项目为基于 FastAPI + SQLAlchemy + Jinja2 的轻量化生产追溯与看板应用，数据库为 SQLite（`app.db`）。可直接以源码运行，也可打包为单文件 Windows 可执行程序（.exe）。

## 一、运行环境
- 操作系统：Windows
- Python：建议 3.10 或 3.11
- 依赖：见 `requirements.txt`

## 二、开发模式运行（源码）
1. 安装依赖：
   ```powershell
   python -m pip install --upgrade pip
   pip install -r requirements.txt
   ```
2. 运行服务：
   ```powershell
   python .\main.py
   ```
3. 访问：在浏览器打开 `http://127.0.0.1:8000/dashboard` 查看页面，或使用 `http://127.0.0.1:8000` 测试 API。

默认会自动创建并初始化 SQLite 数据库 `app.db`，同时种子一个管理员账号：
- 用户名：`admin`
- 密码：`admin123`

登录接口：`POST /auth/login`

## 三、打包为单文件 EXE
项目提供了打包脚本 `build_exe.py`，基于 PyInstaller 生成单文件 exe，并自动处理静态资源与模板。步骤如下：

1. 安装打包依赖：
   ```powershell
   pip install pyinstaller
   ```

2. 运行打包脚本：
   ```powershell
   python .\build_exe.py
   ```

3. 生成产物：
   - `dist\main.exe` 为单文件可执行程序
   - 同时会将 `static\` 与 `templates\` 复制到 `dist\`，保证页面渲染与静态资源可用

说明：打包脚本已加入 `passlib.handlers.pbkdf2` 的隐藏导入，避免加密依赖在 exe 中缺失。

## 四、以 EXE 运行
1. 进入 `dist\` 目录，双击 `main.exe` 或在终端运行：
   ```powershell
   .\dist\main.exe
   ```
2. 服务启动后访问：
   - 浏览器打开 `http://127.0.0.1:8000/dashboard`
   - API 根路径 `http://127.0.0.1:8000`

首次运行会在 `dist\` 同级或工作目录下创建/使用 `app.db`。

## 五、常见问题
- 端口被占用：修改 `main.py` 底部 `uvicorn.run(app, host="127.0.0.1", port=8000)` 的端口号后重新打包或以源码运行。
- 运行目录：EXE 在 `dist\` 下运行时，已复制 `static`、`templates`，确保页面资源可用。
- 密钥与安全：默认 `SECRET_KEY` 为占位值，生产环境请改为安全随机值并重新打包。

## 六、项目结构说明
- `main.py`：FastAPI 应用入口与路由
- `models.py`：数据库模型与 Pydantic 读模型
- `db_clients.py`：数据库会话相关封装（如有）
- `templates/`：Jinja2 模板（页面）
- `static/`：静态资源（CSS 等）
- `app.db`：SQLite 数据库文件
- `build_exe.py`：PyInstaller 打包脚本
- `requirements.txt`：依赖清单

## 七、接口测试
可使用 `test_main.http` 或任意 REST 客户端测试：
- 登录获取 Token：`POST /auth/login`（表单字段：`username`, `password`）
- 携带 `Authorization: Bearer <token>` 访问需要管理员权限的写入、删除接口

祝使用顺利！
