# 基于SpringBoot+Vue的校园心理预警与危机干预系统

**项目编号** `NEW-020`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 NEW-020，基于SpringBoot+Vue的校园心理预警与危机干预系统」。具体材料以回复为准。

## 项目简介

把心理测评、风险分级、日常观察、预约咨询、危机干预串成闭环，测评异常自动分级并推送对应责任人，干预全过程留痕且严格按权限可见。

高校心理中心每年测评几千人，量表结果躺在 Excel 里，谁是高风险、谁需要跟进，靠辅导员凭印象。一旦出现危机事件，干预过程没有记录，责任边界模糊。

#### 适用角色

- **学生**　参加测评、预约咨询、查看心理科普。
- **辅导员**　查看所辖学生预警、日常观察上报、陪同转介。
- **心理咨询师**　接诊、咨询记录、风险评估。
- **中心管理员**　量表管理、分级规则、危机处置与统计。

#### 核心功能

**测评管理**

- **任务发布**　选量表、定人群、设时限。
- **在线作答**　分页作答，支持暂存。
- **自动分级**　按常模与阈值分为四级。

**预警跟进**

- **分级推送**　红色即时、橙色 24 小时、黄色一周。
- **约谈记录**　辅导员填写情况与处置。
- **转介**　转咨询中心或医院，附转介单。

**危机干预**

- **应急预案**　一键通知中心、学院、家长。
- **干预记录**　严格权限，仅中心与责任辅导员可见。
- **跟踪期**　结案后 3 个月跟踪，异常可重新升级。

#### 业务流程与规则

**核心业务流程**

中心发布测评任务，学生在限定时间内完成量表。系统按常模计分并分级（红/橙/黄/绿）。红色预警即时推送辅导员与中心，橙色 24 小时内跟进。辅导员约谈并记录，需要时转介咨询中心。咨询师评估后制定干预方案，必要时联系家长与医院。干预结束归档，跟踪期结束后降级或结案。

**关键业务规则**

红色预警必须 2 小时内响应，超时自动上报中心负责人。干预记录默认保密，仅中心管理员与责任辅导员可见。匿名测评不关联学生身份，不生成预警。结案后 3 个月内同一学生再次触发预警，自动升级一级。

#### 系统设计

- **分层约定**　Controller 只做参数校验与协议转换，业务规则全部落在 Service，Mapper 只负责数据访问。跨表事务在 Service 层用 @Transactional 声明，禁止在 Controller 中开启事务。

#### 业务数据

- **心理量**　相关记录包括类型、题目 JSON、计分与分级规则、启用、停用。
- **测评任务**　相关记录包括量表、任务名、目标人群、开始、结束、是否匿名。
- **测评结果**　相关记录包括任务、学生、总分、1 绿 2 黄 3 橙 4 红、维度分、提交时间。
- **预警单**　相关记录包括学生、测评、辅导员观察、同学报告、咨询发现、情况描述、责任人、待跟进、跟进中、已转介、已结案、处理时限。
- **干预记录**　相关记录包括预警、约谈、咨询、转介医院、联系家长、休学建议、干预内容、执行人、时间、是否保密。

#### 技术栈与数据关联

案例采用 Spring Boot、MyBatis-Plus、Vue 3、Element Plus 和 MySQL。前端按角色提供操作页面、详情和查询入口，后端集中处理数据校验和业务状态，数据库保存流程各阶段产生的记录。阅读项目时可以先用测评任务、测评结果、预警单定位核心数据，再对照页面操作前后的记录变化。查看业务页面时，可以把当前状态、提交人和处理结果放在一起核对。同一条记录从办理页面进入汇总查询之后，可以继续按对应业务条件回查详情，便于解释统计结果来自哪些操作。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/new-020/10.jpg)

### 功能要点

- 测评管理

- 预警跟进

- 危机干预

### 演示视频

原项目包含演示视频。联系时发送「领取项目 NEW-020」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
