# 基于SpringBoot+Vue的企业进销存管理系统的设计与实现

**项目编号** `A-067`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-067，基于SpringBoot+Vue的企业进销存管理系统的设计与实现」。具体材料以回复为准。

## 项目简介

为管理员提供销售、商品、客户、供应商、部门、Back等后台管理能力，保证基础数据可维护、业务记录可追溯。

后端由 GoodsController、WebController 承载，对应前端页面 1 个。

后端由 SaleBackController、SaleController 承载，对应前端页面 1 个。

#### 适用角色

- **管理员**　系统最高权限，负责全局监管、用户管理、数据维护、统计分析。
- **普通用户**　注册登录后使用系统的核心业务功能。

#### 核心功能

**核心业务功能描述**

- **用户认证**　用户名 / 密码 / 角色三因子登录，附图形验证码（easy-captcha 生成），注册自动写入 staff 表，登录成功签发 JWT Token。
- **报表分析**　5 个 ECharts 图表分别展示库存、销售排名/趋势/支付占比、采购排名/趋势、利润趋势/构成、物流费用与状态。

系统操作流程贴合传统进销存业务习惯，菜单结构按业务自然划分。所有列表页均提供搜索、分页、新增、编辑、删除、批量删除按钮，普通业务员经简短培训即可上手。

**后台公共框架（Manager.vue）**

- **顶部 60px 渐变 Header**　左侧 LOGO + 系统名，右侧管理员头像、姓名、下拉菜单（个人信息 / 修改密码 / 退出登录）。
- **商品资料**　供应商管理 /manager/supplier、客户管理 /manager/customer、商品管理 /manager/goods。
- **商品销售管理**　商品销售 /manager/sale、销售退货 /manager/saleBack、物流配送 /manager/logistics。

- **字段**　原密码、新密码、确认新密码。校验通过后调用对应角色服务的 updatePassword。修改成功后强制重新登录（旧 token 因签名密钥变化而失效）。

通过 WebConfig 配置拦截路径，并放行 /login /register /getValidateCode /files/ 等。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

#### 业务流程与规则

**登录流程**

- 浏览器先调用 GET /getValidateCode?key=xxx 获取图形验证码（easy-captcha 生成 PNG/GIF）。
- **后端依次校验**　参数完整性 → 验证码 → 角色匹配的账号是否存在 → 密码是否一致。
- 校验通过后通过 TokenUtils.createToken 签发 JWT，载荷为 userId-role，签名密钥为该用户当前密码。

**销售下单流程**

选择客户、选择商品（从 goods.selectAll 拉取）。录入销售单价、数量、支付方式、规格 unit。

**业务规则**

选择供应商 + 商品 → 录入数量与单价 → 自动计算 total。进货退货同样位于 back 表，扣减 goods.num。

#### 系统设计

上述技术栈均为成熟开源方案，社区活跃，文档完善，技术风险低。

## 界面截图

[![演示视频 00:50](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/01.jpg)
[![演示视频 00:55](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/02.jpg)

[![演示视频 00:58](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/03.jpg)
[![演示视频 01:06](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/04.jpg)

[![演示视频 01:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/05.jpg)
[![演示视频 01:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/06.jpg)

[![演示视频 01:40](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/07.jpg)
[![演示视频 02:05](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/08.jpg)

[![演示视频 02:13](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/09.jpg)
[![演示视频 02:16](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-067/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-067」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
