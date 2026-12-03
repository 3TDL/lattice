# LATTICE（晶格）

**LATTICE（晶格）是智能组织的智能工作平台：** 连接企业系统、数据、知识与业务能力。

本仓库是晶格的公开介绍与文档门面，**不包含**产品商业源码，也不提供源码安装或自助部署包。这不是开源项目。

与 [FORGE（智铸）](https://github.com/3TDL/forge) 一起，构成企业智能组织：**FORGE 管组织，LATTICE 管工作能力。** 统一桌面客户端「3TDL」一次登录即可进入两个产品，见 [desktop](https://github.com/3TDL/desktop)。

## 晶格做什么

智能组织的智能工作平台：连接企业系统、数据、知识与业务能力，支撑探讨、办事、写稿、分发、例行与研判简报；材料柜与场景供给让知识与能力越用越强；智能工厂对标可落地——一次接入、统一治理、全员按权限共用，支持私有化与工业本地部署。

晶格不是普通 OA，也不是又一个办公套件或聊天窗口。它不替代 ERP、MES、OA，而是连接这些已有资源，形成可理解、可调用、可验证的工作能力。

把数字岗位、数字员工与数字团队构建和运营起来，由 [FORGE（智铸）](https://github.com/3TDL/forge) 负责。晶格提供这些组织成员开展工作时所依赖的工作能力。

## 能力要点

- **一次接入，全员按权限共用**：系统接一次、能力审一次，办事、技能、业务工具箱与场景按权限复用。
- **从回答问题到受控完成工作**：在已授权动作中执行并留痕；写入类操作经确认门闩，真人掌握关键决策权。
- **知识与场景越用越强**：讨论、文稿、发出与分享持续入柜；场景供给把口径审定后的取数与分析固化为可复用场景与技能。
- **智能工厂与工业系统可落地**：经适配包与连接中心接入 MES、ERP、PLM、CRM、PLC、SCADA、IoT、LIMS、EMS 等系统；智能场景、能力、数据与成效按指标组织，支撑对标自评与申报草稿。

官网所列能力范围：工作门户 · 研判简报 · 业务系统 · 企业资料 · 材料柜 · 成果分发 · 探讨 · 写稿 · 例行事项 · 知识网络 · 小组 · 岗位广场 · 场景供给 · 智能工厂 · 连接中心 · 资产接入 · 系统治理。

统一认证与角色权限 · 写前确认与全程审计 · 按功能点计量的能量中心 · 私有化 / 专属部署可选。

## 把企业业务系统接到「能用」（以 ERP 为例）

把企业自己的业务系统接到晶格、做到在工作台里能用，属于晶格的工作能力，而不是由智铸去对接 ERP。官方顺序是：**适配 → 接入为全员共享服务 → 能力发布 → 在业务系统中开窗验证。** 以下压缩到「能用」为止，不涉及技能卡片生成。依据：《系统管理员手册》第 2.7 节和第 5 章（第 5.4 节以 Odoo 为例），以及《产品功能手册》第 16 章。其它带 OpenAPI 的企业系统按同一顺序。

1. 管理员打开 **应用配置 → IMCPS 适配**，确认适配服务显示为已连接。
2. 选择 **发布新适配**，用来源「OpenAPI 规范」上传文件或填写规范 URL 后预览（手册建议不要用「标准 REST」导入接口清单，以免丢掉入参结构）。填写标识、显示名称与上游地址，在预览中勾选接口后发布。对 Odoo 这类 ERP，因其接口均为 POST，需勾选「含写操作」才能发布；发布后进入该包 **修改**，按手册配置上游凭证（选用 API Key 方式，不要选用会被当成用户令牌的 Bearer 方式），并把查询类工具的风险改回「只读」，写入类工具保持为写入。
3. **复制 URL**，到 **应用配置 → MCP 服务** 添加服务：填写用户能看懂的名称与业务域，粘贴地址，按适配页是否启用了授权码选择认证方式，勾选「系统级（全员共享）」与「启用」后保存。平台会立即同步工具清单。已声明风险的能力会自动发布；未声明风险的，须在 **能力目录** 中确认风险等级后再发布。
4. 打开顶栏或「更多」中的 **业务系统**，选择 **新建会话**，在 **选择系统** 中勾选刚接入的服务。从功能目录点一个只读能力，或用一句话说出查询目的（手册示例：「查一下销售订单」），应返回结果卡。写入类操作会先出现确认卡，经确认后才会执行。

业务系统权限默认开启。连接中心用于把企业文件源同步进材料柜，不用于直连业务接口。

## 私有化部署与源码备案

支持私有化部署。官网写明的交付模式包括：公有云 + 机构准入密钥、混合云独立业务主机、全栈独立专享托管、工业本地 / 内网私有化。私有化部署下，业务数据可完全留在客户自有环境。

企业私有化交付可按约定办理源码备案，以保障客户安全。**源码备案不是开源**，也不会把商业源码放到公开 GitHub。本仓库是介绍与文档门面，**不包含**产品商业源码。

## 如何体验

- 官网：[https://www.3tdl.cn/products/#lattice](https://www.3tdl.cn/products/#lattice)（English：[https://www.3tdl.cn/en/products/#lattice](https://www.3tdl.cn/en/products/#lattice)）
- 在线工作台：[https://lattice.3tdl.top](https://lattice.3tdl.top)（自助，无需填表）
- 桌面客户端「3TDL」：一次登录可进入晶格与智铸。当前版本 **1.0.13**（macOS Apple 芯片 `.dmg`，Windows x64 便携版 `.exe`）。可从 [GitHub Release v1.0.13](https://github.com/3TDL/desktop/releases/tag/v1.0.13) 或官方源 [https://dl.3tdl.top](https://dl.3tdl.top) 下载。安装后，自动更新仍走官方源 `https://dl.3tdl.top`。当前构建尚未完成代码签名与 macOS 公证。说明见 [desktop](https://github.com/3TDL/desktop)。
- 联系：见[官网联系页](https://www.3tdl.cn/contact/)；微信 `T3DLVision`

如需私有化部署、源码备案或商务沟通，请通过官网或微信联系。

## 相关仓库

- [FORGE（智铸）](https://github.com/3TDL/forge) — 智能组织的运营管理平台
- [desktop](https://github.com/3TDL/desktop) — 统一桌面客户端「3TDL」

命名说明：官网主推 Lattice（晶格）。Minerva / 知了是 Lattice 的另一套前端品牌皮，后端能力与 Lattice 一致。

---

## English

# LATTICE

**LATTICE is the intelligent work platform for an intelligent organization:** it connects enterprise systems, data, knowledge, and business capabilities.

This repository is a public introduction and documentation facade. It does **not** include commercial source code and does not provide source-based install or self-serve deployment packages. This is not an open-source project.

Together with [FORGE](https://github.com/3TDL/forge), it forms an enterprise intelligent organization. **FORGE runs the organization; LATTICE runs work capability.** One desktop client, “3TDL”, signs you into both; see [desktop](https://github.com/3TDL/desktop).

## What Lattice does

The intelligent work platform for an intelligent organization: connect enterprise systems, data, knowledge, and business capabilities; support discussion, tasking, writing, delivery, routines, and briefs; material cabinets and scenario supply compound knowledge and skills; smart-factory benchmarking that ships — one integration, unified governance, shared by permission; private or on-premise deployable.

Lattice is not conventional OA, and it is not another office suite or chat window. It does not replace ERP, MES, or OA. It connects those existing resources into work capability that can be understood, called, and verified.

How the organization itself is built and operated — digital positions, digital employees, and digital teams — is the responsibility of [FORGE](https://github.com/3TDL/forge). Lattice provides the work capability those members use.

## Capabilities

- **Integrate once, share by permission.** Connect systems and approve capabilities once — tasking, skills, toolboxes, and scenarios reuse them across the organization.
- **From answers to controlled work.** Authorized actions execute with audit trails; writes require human confirmation gates.
- **Knowledge and scenarios compound.** Discussion, drafts, delivery, and sharing land in cabinets; scenario supply turns reviewed data semantics into reusable scenes and skills.
- **Smart factory and industrial systems that ship.** Adapter packs and the connector center integrate MES, ERP, PLM, CRM, PLC, SCADA, IoT, LIMS, EMS, and other mainstream systems; scenarios, capabilities, data, and outcomes can be organized for benchmarking and filing drafts.

Capability scope on the official site: Work portal · Analytics & briefs · Business systems · Enterprise materials · Delivery center · Discuss · Compose · Routines · Knowledge network · Groups · Job plaza · Scenario supply · Smart Factory · Connectors · Asset access · System governance.

Unified auth and roles · write confirmation and full audit · metered energy center · private or dedicated deployment.

## Making a business system usable (ERP example)

Connecting an enterprise’s own business systems so they can be used in Lattice is a Lattice work capability; Forge does not connect the ERP. The official sequence is: **adapt → add as a system-wide shared service → publish capabilities → try it in Business Systems.** The steps below stop at “usable” and do not cover generating skill cards. They follow the *System Administrator Manual*, sections 2.7 and 5 (section 5.4 uses Odoo as the example), and the *Product Function Manual*, chapter 16. Other enterprise systems that provide OpenAPI follow the same order.

1. As an administrator, open **Application Configuration → IMCPS Adaptation** and confirm that the adaptation service shows as connected.
2. Choose **Publish new adaptation**, select **OpenAPI specification**, and upload a file or enter a specification URL to preview (the manual advises against importing an interface list via “Standard REST”, which drops parameter structure). Fill in the identifier, display name, and upstream address, select the interfaces in the preview, and publish. For an ERP such as Odoo, whose interfaces are all POST, select **Includes write operations** so the package can be published; then open **Edit** on the package, configure upstream credentials as described in the manual (use the API Key method, not the Bearer method, which would be treated as a user token), set query tools back to **Read-only**, and leave write tools as write.
3. **Copy URL**, then go to **Application Configuration → MCP Services** and add a service: enter a clear name and business domain, paste the address, choose the authentication method according to whether an authorization code is enabled on the adaptation page, select **System-level (shared with everyone)** and **Enable**, and save. The platform will immediately synchronize the tool list. Capabilities that already declare a risk level are published automatically; those that do not must be confirmed in the **Capability catalog** before they are published.
4. Open **Business Systems**, choose **New session**, and in **Select systems** check the service just added. Pick a read-only capability from the catalog, or ask in one sentence (the manual’s example: “look up sales orders”). A result card should appear. Write actions show a confirmation card and run only after confirmation.

Business Systems permission is on by default. Connector Center is for synchronizing enterprise file sources into the materials cabinet; it does not connect business APIs directly.

## Private deployment and source-code filing

Private deployment is supported. The official website describes four delivery modes: public cloud with an enterprise Org-Key, hybrid dedicated host, full-stack dedicated hosting, and industrial on-premise / intranet. In a private deployment, business data can remain entirely in the customer’s own environment.

Source-code filing may be arranged as agreed for private-deployment customers, to help protect customer security. **Source-code filing is not open source**, and commercial source code is not placed on public GitHub. This repository is an introduction and documentation facade and does **not** include commercial source code.

## Get started

- Official site: [https://www.3tdl.cn/en/products/#lattice](https://www.3tdl.cn/en/products/#lattice) (Chinese: [https://www.3tdl.cn/products/#lattice](https://www.3tdl.cn/products/#lattice))
- Workbench: [https://lattice.3tdl.top](https://lattice.3tdl.top) (self-serve, no form)
- Desktop client “3TDL”: one sign-in for Lattice and Forge. Current version **1.0.13** (macOS Apple silicon `.dmg`, Windows x64 portable `.exe`). Download from [GitHub Release v1.0.13](https://github.com/3TDL/desktop/releases/tag/v1.0.13) or the official source [https://dl.3tdl.top](https://dl.3tdl.top). After install, auto-update still uses `https://dl.3tdl.top`. Current builds are not yet signed or notarized. See [desktop](https://github.com/3TDL/desktop).
- Contact: the [contact page](https://www.3tdl.cn/en/contact/); WeChat `T3DLVision`

For private deployment, source-code filing, or business inquiries, use the official site or WeChat.

## Related repositories

- [FORGE](https://github.com/3TDL/forge) — the operating platform for an intelligent organization
- [desktop](https://github.com/3TDL/desktop) — the unified desktop client “3TDL”

Naming note: this site and these repositories lead with Lattice. Minerva / ZhiLiao is another frontend brand skin of Lattice with the same backend capabilities.
