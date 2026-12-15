# 校友活动与捐赠项目管理系统

**项目编号** `028`  
**技术栈** Spring Boot / Vue / MySQL

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 028，校友活动与捐赠项目管理系统」。具体材料以回复为准。

## 项目简介

系统面向高校校友工作部门，管理校友档案、班级/地区组织、活动、报名签到、志愿服务、捐赠项目、线下捐赠登记、凭证与项目进展公开。不接入线上支付，不公开敏感校友资料。

系统把捐赠项目目标拆成阶段里程碑，关联线下收款登记、支出凭证和成果图片，按完成度生成公开进度，不接入在线支付。

结果页同时展示“推荐结果、主要影响因素、未满足条件、可改进项”，不能只显示红黄绿标签。

看板统计推荐采纳率、人工调整率和后续业务结果，用于验证创新模块是否有效。

#### 适用角色

- **校友**　申请认证、更新联系信息、报名活动、登记捐赠意向和查看项目进展。
- **校友联络员**　维护班级/地区组织、发起活动、审核成员和管理签到。
- **校友办管理员**　认证校友、审核活动和捐赠项目、发布进展、处理证书。
- **财务登记员**　核对线下捐赠、凭证、资金用途和收据状态。

#### 核心功能

- **校友认证**　学号、姓名、入学/毕业年、院系、专业、班级和证明，审核后建立档案。
- **校友组织**　管理班级、年级、地区、行业组织、负责人、成员申请和公告。
- **活动管理**　名称、时间、地点、人数、日程、报名表单、审核方式和海报。
- **感谢证书**　核对成功的捐赠记录，生成编号、电子证书和发放记录。

所有列表使用服务端分页，默认每页 10 条，可切换 20/50 条。切换筛选条件后页码回到第 1 页。

普通业务人员仅查看本人创建、本人负责或被明确共享的数据。部门负责人查看本部门范围。管理员按授权组织范围查看。

图表颜色从主色、辅助色、强调色和中性灰派生，同一含义在不同页面保持一致。状态不能只靠颜色表达，必须同时显示中文标签或图标。

**关键页面设计**

- **捐赠项目详情**　采用状态标签与任务列表组合，待办操作固定在行末，批量操作仅在勾选数据后出现。
- **线下捐赠登记**　顶部展示编号、状态和负责人，中部使用分组信息，底部用时间轴呈现审批、执行和异常记录。
- **执行公示时间轴**　单独呈现“捐赠目标与执行里程碑公开”的输入依据、计算结果、等级说明和人工调整记录，不能只显示一个分数。

**移动端适配**

低于 768px 时侧边栏改为抽屉，筛选条件折叠为底部筛选面板，主要按钮固定在安全区域内。移动端优先支持查询、审批、签到、现场录入、拍照上传和查看消息。复杂统计与批量配置保留桌面端入口。

接口统一返回业务码、提示信息、数据和请求编号。分页接口返回总数、页码、每页条数和数据列表。金额、数量、评分等重要值均由后端校验和计算。

#### 业务流程与规则

**状态规则**

- **认证**　待审核→已认证/已驳回。活动：待审核→报名中→进行中→已归档。
- 活动人数满后新报名进入候补，取消后按时间顺序转正。
- 匿名捐赠在公开端隐藏姓名，但内部财务记录保留必要信息。

- **主流程**　项目立项→校友参与/捐赠登记→执行公示→阶段验收→结项。

#### 系统设计

**技术要求**

认证材料、活动海报、现场照片、捐赠凭证、项目进展和证书使用文件上传。公开端和管理端使用不同接口，公开端只返回经授权信息。

#### 可演示的业务场景

**统计与验收**

统计校友年级/地区、活动报名与到场率、组织活跃度、捐赠趋势、项目进度和证书发放。验收覆盖校友认证、隐私变更、候补转正、签到、活动归档、线下捐赠核对、匿名展示和项目进展。

## 界面截图

[![项目界面 1](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/01.jpg)
[![项目界面 2](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/02.jpg)

[![项目界面 3](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/03.jpg)
[![项目界面 4](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/2b6afb7cef83df430e975e0ee2db5cc88d9e5084/assets/project-details/028/10.jpg)

### 演示视频

原项目包含演示视频。联系时发送「领取项目 028」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
