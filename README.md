<div align="center">

# 咚咚鸡

<img width="1024" height="1024" alt="logo" src="https://github.com/user-attachments/assets/4731abaa-798e-4299-bc38-5b5a73951db4" />

**DongDongJi · AI 原生 Web 安全工作台**

把 HTTP 流量、自动化验证、AI Agent 与证据管理放进同一套工作台，  
帮助安全人员从目标梳理一路走到可信交付。

[下载最新正式版](https://github.com/Hfirstxlovef/DongDongJi/releases/latest) · [官方下载页](https://dongdongji.chaitin.cn/download/)

</div>

> 仅限在获得明确授权的目标和环境中使用。

## 产品介绍

咚咚鸡是一款面向授权安全测试场景的 **AI 原生 Web 安全工作台**。它以桌面代理、HTTP 流量分析、安全扫描、Agent 协作和证据管理为核心，覆盖从目标梳理、请求验证到证据沉淀与报告导出的完整测试链路。

咚咚鸡围绕事实和边界组织测试过程：Agent 不只是给出答案，还要留下过程、证据和清晰的终态。授权范围、审批门禁、运行隔离与审计贯穿每一次执行，让安全测试在提升效率的同时保持可控、可复核、可交付。

## 核心能力

- **HTTP / HTTPS 流量工作台**：代理、MITM、请求拦截、历史检索与 Repeater 重放；支持 HTTP wire / display 双视图及 gzip、deflate、Brotli、Zstandard 内容解压。
- **安全专家 Agent**：AI Agent CLI、独立上下文、并行会话、会话恢复、权限审批和工具执行轨迹，围绕目标与上下文组织安全专家协作。
- **扫描与参数化验证**：被动指纹识别与主动扫描，覆盖 Shiro、Fastjson、Log4j2、Swagger、Actuator 等常见场景；Intruder 支持参数化攻击、字典生成、并发控制和结果分析。
- **证据、Finding 与报告**：目标画像、资产关系、Finding 证据链、漏洞管理和报告导出；将请求、响应、工具结果与专家结论关联为可复核的证据。
- **移动端流量协同**：同一局域网手机代理接入、设备批准、证书指引和按设备检索；咚咚鸡手机端提供 iOS / Android VPN 接入。
- **扩展与内置靶场**：官方扩展、Runtime 组件和 Skill 通过统一契约装配；内置轻量靶场可直接下载、安装，作为本地授权目标交给 Agent。
- **百智办公本机 MCP 联动**：通过本机 stdio MCP 连接器，在百智办公中提交评估、查询进度、继续原会话并获取报告，无需打开桌面窗口。
- **本地优先**：项目数据、会话、模型凭据与签名证书保存在本机；桌面端内置 Chrome for Testing、代理接入与 CA 信任管理。

<img width="1399" height="872" alt="image" src="https://github.com/user-attachments/assets/503b2e43-0518-4504-91e1-bcb7c0ea2e46" />

## 工作方式

1. **定义目标与作用域** —— 确认授权边界、测试入口和条件。
2. **采集流量与建立基线** —— 从真实请求中理解应用和认证状态。
3. **编排专家与受控验证** —— 按风险、预算和依赖关系推进任务，在审批与作用域约束内执行。
4. **沉淀证据与交付** —— 关联 Finding、复核结果并生成可交付报告。

## 支持平台

| 平台 | 安装包格式 |
| --- | --- |
| macOS Apple Silicon | DMG |
| macOS Intel | DMG |
| Windows x64 | Setup EXE |
| Linux x86_64 | AppImage |

## 下载与校验

前往 [GitHub Releases](https://github.com/Hfirstxlovef/DongDongJi/releases/latest) 选择最新正式版和对应平台安装包，或访问[官方下载页](https://dongdongji.chaitin.cn/download/)。

每个版本的 Release 说明会列出安装包文件名、字节数和 SHA-256。下载后可核对：

```sh
shasum -a 256 <安装包文件名>
```

Windows PowerShell：

```powershell
Get-FileHash <安装包文件名> -Algorithm SHA256
```

## 关于本仓库

本仓库用于介绍咚咚鸡产品并发布官方正式版安装包，**不托管产品源代码**。每个正式版只通过 GitHub Releases 附件提供安装包；官方下载页提供同一份正式版文件。

咚咚鸡仅用于已获得明确授权的安全测试目标与环境，请在授权范围内使用。
