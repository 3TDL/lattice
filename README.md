# LATTICE（晶格）

**LATTICE（晶格）是智能组织的智能工作平台。** 它连接企业现有系统、数据、知识和业务能力，让人和数字员工都能够基于企业真实资源开展工作。

本仓库是晶格的公开介绍与文档门面，**不包含**产品商业源码，也不提供源码安装或自助部署包。

与 [FORGE（智铸）](https://github.com/3TDL/forge) 协同，构建能够组织、管理、协作并持续完成实际工作的企业智能组织：**FORGE 管组织，LATTICE 管工作能力。** 统一桌面客户端见 [desktop](https://github.com/3TDL/desktop)。

## 晶格做什么

在智能组织里，人与数字员工都要办事，而不能只在对话里空转。晶格把企业已经拥有的系统、数据、知识和业务能力接进来、治理好，成为双方开展工作的共同工作平台。

它不是普通 OA，也不是又一个办公套件或聊天窗口：不替代 ERP、MES、OA 等业务系统，而是连接这些已有资源，让工作在企业真实环境中发生、被记录、被复用。

## 工作能力（概览）

以下能力服务于「基于企业真实资源开展工作」，供人和数字员工共同使用：

- **连接现有系统与业务能力**：经适配将企业与工业系统以及开放接口，纳入可治理的业务能力；调用可按权限进行，写入类动作需经确认。
- **连接数据与知识**：接入企业资料与知识，使结论可引用、可追溯；讨论、文稿、分发与分享可以在工作过程中沉淀，供后续复用。
- **开展实际工作**：统一工作入口汇集待办与日常安排；支持探讨、写稿、例行事项、研判简报与成果分发（如邮件与企业协作渠道）。
- **按场景使用与复用**：将已审定的取数、分析与办事方式沉淀为可复用的场景与技能；在制造等场景中，也可支撑智能工厂等对标与评估工作。
- **进入其他工作环境**：在开通范围内，相关工作能力可被门户、OA 或 Agent 调用，而不是把人锁在单一界面里。

组织如何被构建和运营——数字岗位、数字员工与数字团队——由 [FORGE（智铸）](https://github.com/3TDL/forge) 负责。晶格提供这些组织成员开展工作时所依赖的工作能力。

## 把企业业务系统接到「能用」（以 ERP 为例）

把企业自己的业务系统接到晶格、做到在工作台里能用，属于晶格的工作能力，而不是由智铸去对接 ERP。官方顺序是：**适配 → 接入为全员共享服务 → 能力发布 → 在业务系统中开窗验证。** 以下压缩到「能用」为止，不涉及技能卡片生成。依据：《系统管理员手册》第 2.7 节和第 5 章（第 5.4 节以 Odoo 为例），以及《产品功能手册》第 16 章。其它带 OpenAPI 的企业系统按同一顺序。

1. 管理员打开 **应用配置 → IMCPS 适配**，确认适配服务显示为已连接。
2. 选择 **发布新适配**，用来源「OpenAPI 规范」上传文件或填写规范 URL 后预览（手册建议不要用「标准 REST」导入接口清单，以免丢掉入参结构）。填写标识、显示名称与上游地址，在预览中勾选接口后发布。对 Odoo 这类 ERP，因其接口均为 POST，需勾选「含写操作」才能发布；发布后进入该包 **修改**，按手册配置上游凭证（选用 API Key 方式，不要选用会被当成用户令牌的 Bearer 方式），并把查询类工具的风险改回「只读」，写入类工具保持为写入。
3. **复制 URL**，到 **应用配置 → MCP 服务** 添加服务：填写用户能看懂的名称与业务域，粘贴地址，按适配页是否启用了授权码选择认证方式，勾选「系统级（全员共享）」与「启用」后保存。平台会立即同步工具清单。已声明风险的能力会自动发布；未声明风险的，须在 **能力目录** 中确认风险等级后再发布。
4. 打开顶栏或「更多」中的 **业务系统**，选择 **新建会话**，在 **选择系统** 中勾选刚接入的服务。从功能目录点一个只读能力，或用一句话说出查询目的（手册示例：「查一下销售订单」），应返回结果卡。写入类操作会先出现确认卡，经确认后才会执行。

业务系统权限默认开启。连接中心用于把企业文件源同步进材料柜，不用于直连业务接口。

## 内置制造业系统接入，供体验

在已灌装、可供体验的环境中，系统内置制造业主要系统接入，便于直接体验「基于企业真实资源形态开展工作」。下列名称来自《产品功能手册》的实测说明、服务列表与附录 D「制造企业系统接入全景」（1.61），以及《系统初始数据基线》中的制造演示栈与适配包；它们是演示用业务系统与演示数据，不是客户生产环境，也不表示已内置用友、金蝶、SAP 等厂商套件。

- **综合ERP**（Odoo 19）：CRM、销售、采购、库存、生产、PLM、设备维修、质量
- **MES**（OpenMES）
- **PLC**（OpenPLC Runtime）
- **SCADA**（FUXA）
- **IOT**（ThingsBoard）
- **RELIAFY可靠性**（Reliafy）
- **维保系统**（Perdura）
- **FMEA**（FMEA 台账）
- **LIMS**（SENAITE）
- **能源管理EMS**（OpenEMS Edge）
- **演示-JQHC**（金桥焊材数据平台 / 金桥焊材工作台）

体验时，在 **业务系统** 中新建会话并勾选相应系统即可查询；写入类能力调用前需确认。

## 私有化部署与源码备案

支持私有化部署，以保障客户安全。产品资料与官网写明：提供公有云、混合云独立业务主机、全栈独立专享托管、工业本地/内网私有化等交付模式；私有化部署下，业务数据可完全留在客户自有环境。

企业私有化交付可按约定办理源码备案，以保障客户安全。源码备案不是开源，也不会把商业源码放到公开 GitHub。本仓库是介绍与文档门面，**不包含**产品商业源码。

## 如何体验

- 官网：[https://www.3tdl.cn/](https://www.3tdl.cn/)
- 在线工作台：[https://lattice.3tdl.top](https://lattice.3tdl.top)
- 桌面客户端「3TDL」：一次登录可进入晶格与智铸。可从 [GitHub Releases](https://github.com/3TDL/desktop/releases)、[官网](https://www.3tdl.cn/) 或 [https://dl.3tdl.top](https://dl.3tdl.top) 下载 `.dmg` 与 `.exe`（当前版本 1.0.13；支持 macOS Apple silicon 与 Windows x64）。客户端自动更新仍走官方下载服务 `https://dl.3tdl.top`，不以 GitHub Releases 作为自动更新源。公开分发需要代码签名与 macOS 公证；若尚未完成签名，首次打开可能被系统拦截，请以当时官网或 Release 说明为准。说明见 [desktop](https://github.com/3TDL/desktop)。
- 联系：微信 `T3DLVision`

如需私有化部署、源码备案或商务沟通，请通过官网或微信联系。

## 相关仓库

- [FORGE（智铸）](https://github.com/3TDL/forge) — 智能组织的运营管理平台
- [desktop](https://github.com/3TDL/desktop) — 统一桌面客户端「3TDL」

---

## English

# LATTICE

**LATTICE is the intelligent work platform for an intelligent organization.** It connects an enterprise’s existing systems, data, knowledge, and business capabilities, so that both people and digital employees can work with the organization’s real resources.

This repository is a public introduction and documentation facade. It does **not** include commercial source code and does not provide source-based install or self-serve deployment packages.

Together with [FORGE](https://github.com/3TDL/forge), it helps build an enterprise intelligent organization that can organize, manage, collaborate, and continuously get real work done. **FORGE manages the organization; LATTICE manages work capabilities.** The unified desktop client is in [desktop](https://github.com/3TDL/desktop).

Lattice is not a conventional OA suite, office package, or chat window. It does not replace systems such as ERP, MES, or OA. It connects those existing resources so that work can happen, be recorded, and be reused in the enterprise’s real environment.

**Work capabilities (overview)**

- Connect existing systems and business capabilities, with permissioned access and confirmation for write actions.
- Connect data and knowledge so that conclusions can be cited and traced, and so that discussions, documents, and deliveries can accumulate for later reuse.
- Get real work done: a unified work entry point, conversations, writing, routines, analysis briefs, and delivery through channels such as email and enterprise collaboration tools.
- Reuse proven ways of fetching data, analyzing, and completing work as scenarios and skills; in manufacturing contexts, this can also support smart-factory assessment work.
- Where enabled, work capabilities can be invoked from portals, OA, or agents, rather than being locked to a single interface.

How the organization itself is built and operated—digital positions, digital employees, and digital teams—is the responsibility of [FORGE](https://github.com/3TDL/forge). Lattice provides the work capabilities those members use.

**Making a business system usable (ERP example)**

Connecting an enterprise’s own business systems so they can be used in Lattice is a Lattice work capability; Forge does not connect the ERP. The official sequence is: **adapt → add as a system-wide shared service → publish capabilities → try it in Business Systems.** The steps below stop at “usable” and do not cover generating skill cards. They follow the *System Administrator Manual*, sections 2.7 and 5 (section 5.4 uses Odoo as the example), and the *Product Function Manual*, chapter 16. Other enterprise systems that provide OpenAPI follow the same order.

1. As an administrator, open **Application Configuration → IMCPS Adaptation** and confirm that the adaptation service shows as connected.
2. Choose **Publish new adaptation**, select **OpenAPI specification**, and upload a file or enter a specification URL to preview (the manual advises against importing an interface list via “Standard REST”, which drops parameter structure). Fill in the identifier, display name, and upstream address, select the interfaces in the preview, and publish. For an ERP such as Odoo, whose interfaces are all POST, select **Includes write operations** so the package can be published; then open **Edit** on the package, configure upstream credentials as described in the manual (use the API Key method, not the Bearer method, which would be treated as a user token), set query tools back to **Read-only**, and leave write tools as write.
3. **Copy URL**, then go to **Application Configuration → MCP Services** and add a service: enter a clear name and business domain, paste the address, choose the authentication method according to whether an authorization code is enabled on the adaptation page, select **System-level (shared with everyone)** and **Enable**, and save. The platform will immediately synchronize the tool list. Capabilities that already declare a risk level are published automatically; those that do not must be confirmed in the **Capability catalog** before they are published.
4. Open **Business Systems**, choose **New session**, and in **Select systems** check the service just added. Pick a read-only capability from the catalog, or ask in one sentence (the manual’s example: “look up sales orders”). A result card should appear. Write actions show a confirmation card and run only after confirmation.

Business Systems permission is on by default. Connector Center is for synchronizing enterprise file sources into the materials cabinet; it does not connect business APIs directly.

**Built-in manufacturing system connections for experience**

In an environment that has already been seeded for experience, major manufacturing systems are built in so that users can try working against realistic resource shapes. The names below come from the *Product Function Manual* (observed setup, service list, and Appendix D as of 1.61) and the manufacturing demo stack in the *System Initial Data Baseline*. They are demonstration systems and sample data, not a customer production environment, and they do not mean that vendor suites such as Yonyou, Kingdee, or SAP are built in.

- **Integrated ERP** (Odoo 19): CRM, sales, purchasing, inventory, manufacturing, PLM, maintenance, and quality
- **MES** (OpenMES)
- **PLC** (OpenPLC Runtime)
- **SCADA** (FUXA)
- **IOT** (ThingsBoard)
- **RELIAFY reliability** (Reliafy)
- **Maintenance** (Perdura)
- **FMEA** (FMEA register)
- **LIMS** (SENAITE)
- **Energy management EMS** (OpenEMS Edge)
- **Demo-JQHC** (Jinqiao welding-consumables data platform / workbench)

In **Business Systems**, create a session, select the relevant system, and query; write capabilities require confirmation before they run.

**Private deployment and source-code filing**

Private deployment is supported to help protect customer security. Product materials and the official website describe delivery modes including public cloud, hybrid dedicated business hosts, fully isolated managed stacks, and on-premises / industrial-intranet private deployment; in a private deployment, business data can remain entirely in the customer’s own environment. Source-code filing may be arranged as agreed for private-deployment customers. Source-code filing is not open source, and commercial source code is not placed on public GitHub. This repository is an introduction and documentation facade and does **not** include commercial source code.

**Get started**

- Website: [https://www.3tdl.cn/](https://www.3tdl.cn/)
- Workbench: [https://lattice.3tdl.top](https://lattice.3tdl.top)
- Desktop client “3TDL”: one sign-in for Lattice and Forge. Download the `.dmg` or `.exe` from [GitHub Releases](https://github.com/3TDL/desktop/releases), the [website](https://www.3tdl.cn/), or [https://dl.3tdl.top](https://dl.3tdl.top) (current version 1.0.13; macOS Apple silicon and Windows x64). Automatic updates still come from `https://dl.3tdl.top`, not from GitHub Releases. Public distribution requires code signing and macOS notarization; if signing is not yet complete, the first launch may be blocked by the system. Follow the website or Release notes at the time. See [desktop](https://github.com/3TDL/desktop).
- WeChat: `T3DLVision`
