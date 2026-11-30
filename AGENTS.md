# MTGA 先后手统计面板接手指南

解析 MTGA 客户端日志，在本地展示对局、先后手胜率、赛事与套牌明细。

## 使用入口

先读 `README.md`、`docs/DESIGN.md` 和 `docs/PRIVACY.md`。Windows 使用 Python 3.11+，可以双击 `start.bat` 启动，或安装 `requirements.txt` 后执行 `python -m app.main`，打开 `http://127.0.0.1:8765`。用 `stop.bat` 停止。

## 维护地图

`app/` 负责解析、聚合、数据与本地服务，`web/` 是面板，`tools/` 放导入、脱敏和发布工具。改统计时连同样本量、过滤条件、BO1/BO3 和缺失资料的规则一起核对。

## 验证与数据边界

安装 `requirements-dev.txt` 后运行 `python -m pytest -q`。页面相关改动运行 `tests/` 中对应的 `.cjs` 用例。使用合成日志或测试夹具检查日志轮换、重复导入和未知先后手。`data/`、真实 `config.json`、客户端日志和个人对局记录留在本地。
