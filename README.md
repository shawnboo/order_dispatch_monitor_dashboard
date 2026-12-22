# 订单量及执行进度监控看板

基于 Flask、pandas、Oracle 的本地业务监控工具，前端使用 Tailwind CSS 与 ECharts。

## 功能
- 指定日期看板：今日应发、次日应发及有数据的历史日期。
- 唯一订单数、唯一订单行数与 OrderProfile。
- 订单类型、来源、状态、单/多订单行、FlatPack 分类与交叉统计。
- 历史分类趋势，跨维度交叉筛选；总量趋势不随分类筛选改变。
- 筛选明细展示前 500 条；Excel 导出全部筛选明细。
- 默认每 180 秒后台拉取数据库；手动刷新。

## 快速启动
建议使用 Python 3.11/3.12 的独立虚拟环境；依赖范围是安装约束，不是已验证的锁定版本。

```bash
python -m venv .venv
# Windows PowerShell
.venv\Scripts\Activate.ps1
# macOS / Linux 使用：source .venv/bin/activate
python -m pip install -r requirements.txt
```

将 `.env.example` 复制为 `.env`，在本地填写授权的 Oracle 连接信息。

```bash
# Windows PowerShell
Copy-Item .env.example .env
# macOS / Linux 使用：cp .env.example .env
python Dispatch_Orders_Statistics.py
```

默认访问 `http://127.0.0.1:8058`，启动时会尝试自动打开浏览器。
数据库需在运行机器上可达，并有 SQL 所涉及对象的只读查询权限。
本项目没有离线演示数据模式。前端样式、图表和字体依赖外部 CDN 网络访问。

## 配置
|变量|说明|默认|
|---|---|---|
|DB_DSN|Oracle 主机、端口、服务名|空，必须配置|
|DB_USER|只读账号|空，必须配置|
|DB_PASSWORD|密码|空，必须配置|
|REFRESH_SECONDS|后台刷新间隔（正整数秒）|180|
|HOST|服务监听地址|127.0.0.1|
|PORT|服务端口|8058|

系统环境变量优先于 `.env`。前端轮询仍固定为 180 秒，不随 REFRESH_SECONDS 改变。

## 统计口径与限制
详见 `docs/METRICS.md`、`docs/OPERATIONS.md`。
此版本保留上传脚本的业务 SQL 和界面，主要变更是移除硬编码连接信息。
没有登录认证；默认仅供本机使用，不应直接公开暴露。
GitHub 仓库用于托管源码，不能靠上传文件运行此 Python/Oracle 后端。
未经公司许可，不应公开公司业务 SQL、内部资源地址或运行截图。

## 验证状态
本次完成 Python 静态语法检查及原连接信息移除检查。
未连接实际 Oracle，未验证数据库权限、浏览器显示或真实 Excel 下载。
未自动赋予开源许可证；请由代码权利人确认发布范围和许可。


## 工具预览
- 首页，在当日、次日和历史13天间切换
  
![首页-今日应交订单](./工具预览/首页-今日应交订单.png)

- 看板主体中，图表中的元素可与左侧的复选框一样能够点击，做不同类型订单筛选
  
![看板主体](./工具预览/看板主体.png)

- 历史订单量（可细化分类）查询
  
![历史订单及分类量](./工具预览/历史订单及分类量.png)


