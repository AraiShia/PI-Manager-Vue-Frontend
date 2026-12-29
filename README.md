# PI Manager Vue Frontend

PI Manager 的 Vue 3 界面和配套 FastAPI 服务。桌面客户端见 [PI Manager System](https://github.com/AraiShia/PI-Manager-System)。

## 本地配置

前端默认请求同源的 `/api`、`/images` 和 `/data` 路径。开发时，Vite 通过 `VITE_API_TARGET` 将这些路径代理到 `http://127.0.0.1:8000`。如需调整，在 `frontend/.env.development.local` 中设置代理目标。

生产部署建议使用同源反向代理。单独部署图片服务时，可在后端设置 `PI_ASSET_BASE_URL`。`VITE_API_BASE_URL` 和 `VITE_ASSET_BASE_URL` 用于指定公开地址。所有 `VITE_` 变量都可能写入浏览器可读的构建产物，请勿存放密钥。

本地数据库目录可通过 `PI_MANAGER_DATA_DIR` 指定。签章列表初始为空。应用会通过静态路径提供 `backend/data/signatures/` 中的图片，请仅在受控环境中使用，并在部署时限制文件访问权限。

## 单据与数据

公开版本只包含示例数据和空白表格。导出前请在本地配置公司信息、收款资料及单据映射。不要将填写后的工作簿、客户订单、个人签章、上传文件或生产配置提交到 Git。采购单的内部型号字段使用 `internal_code`。

## 许可

本项目原创代码采用 [MIT + NO CLAUDE License（MITNC-1.0）](LICENSE)。该许可证对部分使用方设有限制，完整条款见许可证正文。第三方组件和依赖保留各自的许可证。例如 `frontend/public/qwebchannel.js` 保留文件头列出的 Qt 授权条款。
