# 柯桥区数字化运维服务类项目方案

## 一、项目概况

## （一）项目名称

2026（2025-2026）年度绍兴市柯桥区人民法院“版权 AI 智审”系统全国法院推广运维项目

## （二）项目具体建设单位、项目负责人及联系方式

建设单位：绍兴市柯桥区人民法院

项目负责人：钱舟琳

联系电话：0575-855589390

（三）项目服务时间：2025年11月-2026年11月

## （四）项目维护服务的内容、预期目标

完成 2026 年 “版权 AI 智审” 系统的全国法院推广图片版权溯源比对工作运维服务内容：

1. 系统基础运维服务

2. 系统监控与告警管理

3. 软件系统运维

4. 数据运维服务

5. 安全管理服务

6. 运维服务管理

7.  $ 7 \times 24 $ 小时技术支撑服务

预期目标：

1、构建一个高效、稳定、安全的全国性推广服务支撑的技术运维服务体系，确保系统全年整体可用性不低于99.95%，核心业务模块达到99.99%的可用性。故障自动发现率不低于95%，平均故障定位时间控制在15分钟以内，重大故障恢复时间不超过4小时。

2、系统性能方面，保证正常业务顺序开展，一般故障响应时间不超过30分钟，重大问题处理时间不超过4小时。

3、数据安全保障方面，实现备份成功率 100%，漏洞修复率 100%，全年确保无重大安全事件发生。

4、服务质量上，服务请求响应时间不超过15分钟，问题解决率不低于95%。同时建立完善的应急响应机制和持续优化体系，为全国范围的业务推广提供坚实的技术支撑和保障。

（五）总投资及资金来源

项目总投资：80万元整

资金来源：区财政预算资金（信息化专项经费）

## 二、运维服务的主要内容

立足于信息系统运行的现状、业务中断可能造成的影响面和影响深度，结合组织结构和目前人力资源状况，从业务要求、重要性、安全性和效能等方面，提出详细的维护需求。

“版权 AI 智审”系统由最高人民法院于 2025 年 6 月 26

日发明传在全国法院进行推广（法「民三」民传「2025」3号）。系统为全国法院涉图案类著作权案件提供溯源和相似性比对技术服务支撑。目前系统服务运行正常，“版权 AI 智审”系统收到全国法院法官提交的技术服务申请后，以书面报告形式反馈查询比对结果。系统目前运行所用系统服务器、数据库以及业务功能、平台端口等各项技术运行指标均属正常。无论从业务要求、重要性、安全性和效能方面都具有客观且必要的系统维护需求，该系统的技术服务运维为我区乃至全国图片版权的溯源比对都提供了重要的技术支撑和业务保障。

（一）基础设施维护（硬件设施维护应描述所需维护设备的品牌型号、数量、配置、采购时间和使用情况，提出日常维护时间、要求、方法。通讯租赁需说明带宽、数据流量、租赁时间；带宽扩展需提供相关需求依据。机房环境维护、租用需描述所需维护机房类型、级别、大小、设备配置、机柜数量、布局、消防措施等，以及需维护内容、要求。）

本项目基础设施维护需求见下表云资源设施。本项目网络线路租赁类项目中日常网络通讯统一使用区电子政务外网线路，在公用经费中列支，不作为数字化项目单独申报。

### 1、云资源设施



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>服务器角色</td><td style='text-align: center; word-wrap: break-word;'>操作系统</td><td style='text-align: center; word-wrap: break-word;'>数量</td><td style='text-align: center; word-wrap: break-word;'>CPU/内存</td><td style='text-align: center; word-wrap: break-word;'>采购时间</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>Web 应用服务器</td><td style='text-align: center; word-wrap: break-word;'>银河麒麟 V10 SP3</td><td style='text-align: center; word-wrap: break-word;'>1 台</td><td style='text-align: center; word-wrap: break-word;'>8 核 32GB</td><td style='text-align: center; word-wrap: break-word;'>2025 年</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据处理服务器</td><td style='text-align: center; word-wrap: break-word;'>银河麒麟 V10 SP3</td><td style='text-align: center; word-wrap: break-word;'>1台</td><td style='text-align: center; word-wrap: break-word;'>8核 32GB</td><td style='text-align: center; word-wrap: break-word;'>2025年</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据库服务器</td><td style='text-align: center; word-wrap: break-word;'>银河麒麟 V10 SP3\nPolarDB MySQL版</td><td style='text-align: center; word-wrap: break-word;'>1台</td><td style='text-align: center; word-wrap: break-word;'>8核 16GB</td><td style='text-align: center; word-wrap: break-word;'>2025年</td></tr></table>





### 2、云服务器维护时间表



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>设备类型</td><td style='text-align: center; word-wrap: break-word;'>日常维护时间</td><td style='text-align: center; word-wrap: break-word;'>周度维护时间</td><td style='text-align: center; word-wrap: break-word;'>月度维护时间</td><td style='text-align: center; word-wrap: break-word;'>维护频率</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>Web 应用服务器</td><td style='text-align: center; word-wrap: break-word;'>工作日 08:30-09:00</td><td style='text-align: center; word-wrap: break-word;'>每周四 14:00-15:00</td><td style='text-align: center; word-wrap: break-word;'>月末周六 09:00-11:00</td><td style='text-align: center; word-wrap: break-word;'>每日巡检+周度维护+月度深度维护</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据处理服务器</td><td style='text-align: center; word-wrap: break-word;'>工作日 09:00-09:30</td><td style='text-align: center; word-wrap: break-word;'>每周一 22:00-23:00</td><td style='text-align: center; word-wrap: break-word;'>月末周六 10:00-12:00</td><td style='text-align: center; word-wrap: break-word;'>每日巡检+周度维护+月度深度维护</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据库服务器</td><td style='text-align: center; word-wrap: break-word;'>每日 08:00-08:30</td><td style='text-align: center; word-wrap: break-word;'>每周二 23:00-24:00</td><td style='text-align: center; word-wrap: break-word;'>月末周六 14:00-16:00</td><td style='text-align: center; word-wrap: break-word;'>实时监控+每日备份+月度演练</td></tr></table>

### 3、运维要求表



<table border="1" style="margin: auto; word-wrap: break-word;"><tr><td style="text-align: center; word-wrap: break-word;">设备类型</td><td style="text-align: center; word-wrap: break-word;">可用性要求</td><td style="text-align: center; word-wrap: break-word;">性能要求</td><td style="text-align: center; word-wrap: break-word;">安全要求</td><td style="text-align: center; word-wrap: break-word;">备份要求</td></tr><tr><td style="text-align: center; word-wrap: break-word;">Web应用服务器</td><td style="text-align: center; word-wrap: break-word;">可用性≥99.9% 故障恢复≤30分钟</td><td style="text-align: center; word-wrap: break-word;">CPU 使用率≤80%\n内存使用率≤85%\n响应时间≤3 秒</td><td style="text-align: center; word-wrap: break-word;">漏洞修复率100% 安全更新及时率100%</td><td style="text-align: center; word-wrap: break-word;">系统配置备份每日增量备份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">数据处理服务器</td><td style="text-align: center; word-wrap: break-word;">可用性≥99.9% 任务完成率≥99%</td><td style="text-align: center; word-wrap: break-word;">磁盘使用率≤80%\n处理延时≤5 分钟</td><td style="text-align: center; word-wrap: break-word;">数据加密传输访问权限控制</td><td style="text-align: center; word-wrap: break-word;">业务数据备份每周全量备份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">数据库服务器</td><td style="text-align: center; word-wrap: break-word;">可用性\n≥99.95%\nRTO≤4 小时</td><td style="text-align: center; word-wrap: break-word;">连接数≤800 慢查询≤10 个/分钟</td><td style="text-align: center; word-wrap: break-word;">数据脱敏处理\n审计日志完整</td><td style="text-align: center; word-wrap: break-word;">自动备份</td></tr></table>




<div style="text-align: center;"><div style="text-align: center;">4、维护方法细则表</div> </div>




<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>设备类型</td><td style='text-align: center; word-wrap: break-word;'>监控方法</td><td style='text-align: center; word-wrap: break-word;'>巡检方法</td><td style='text-align: center; word-wrap: break-word;'>优化方法</td><td style='text-align: center; word-wrap: break-word;'>应急处理方法</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>Web应用服务器</td><td style='text-align: center; word-wrap: break-word;'>云监控平台实时监控应用性能监控</td><td style='text-align: center; word-wrap: break-word;'>自动化脚本巡检系统健康检查</td><td style='text-align: center; word-wrap: break-word;'>性能参数调优缓存优化</td><td style='text-align: center; word-wrap: break-word;'>自动故障转移快速回滚机制</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据处理服务器</td><td style='text-align: center; word-wrap: break-word;'>流水线监控任务队列监控</td><td style='text-align: center; word-wrap: break-word;'>数据处理质量检查存储空间检查</td><td style='text-align: center; word-wrap: break-word;'>计算资源优化存储架构优化</td><td style='text-align: center; word-wrap: break-word;'>任务重试机制数据一致性校验</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>数据库服务器</td><td style='text-align: center; word-wrap: break-word;'>数据库监控平台慢查询分析</td><td style='text-align: center; word-wrap: break-word;'>备份完整性验证性能基线检查</td><td style='text-align: center; word-wrap: break-word;'>SQL优化索引优化</td><td style='text-align: center; word-wrap: break-word;'>主从切换数据恢复演练</td></tr></table>

（二）软件及信息资源维护（含网络安全维护）应用软件维护项目应描述所需维护的应用系统名称、建成时间、建设费用、运行状况、需维护内容和要求等。信息资源维护项目应描述所需维护资源的建成时间、内容、数据量及维护情况，明确日常维护时间、要求、方法、范围。系统软件、产品软件维护应描述产品的型号、数量、配置、采购时间，以及运维时间、要求。

所需维护的应用系统名称：““版权AI智审””系统。建成时间：2021年11月12日。建设费用总计412.28万，其中一期202.28万，二期210万。系统运行状态各项指标正常，经维护能满足全国法院推广版权图片溯源比对工作需求。维护具体包括以下表格内容：

### 1\. 应用系统软件维护项目明细表



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>应用系统名称</td><td style='text-align: center; word-wrap: break-word;'>维护项目</td><td style='text-align: center; word-wrap: break-word;'>建成时间</td><td style='text-align: center; word-wrap: break-word;'>运行状况</td><td style='text-align: center; word-wrap: break-word;'>需维护内容</td><td style='text-align: center; word-wrap: break-word;'>维护要求</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI 智审” 移动端 H5 页面</td><td style='text-align: center; word-wrap: break-word;'>前端应用维护</td><td style='text-align: center; word-wrap: break-word;'>2024年</td><td style='text-align: center; word-wrap: break-word;'>稳定运行</td><td style='text-align: center; word-wrap: break-word;'>界面显示检查、交互功能验证、兼容性测试、性能优化</td><td style='text-align: center; word-wrap: break-word;'>界面显示正常率 100%、交互动能响应时间≤3秒、主流设备兼容性 100%</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI 智审” 系统</td><td style='text-align: center; word-wrap: break-word;'>前后端系统维护</td><td style='text-align: center; word-wrap: break-word;'>2024年</td><td style='text-align: center; word-wrap: break-word;'>稳定运行</td><td style='text-align: center; word-wrap: break-word;'>业务流程验证、功能模块检查、接口服务监控、系统日志分析</td><td style='text-align: center; word-wrap: break-word;'>业务流程畅通率 100%、功能模块可用性≥99.9%、接口响应时间≤2秒</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI 智审” 数据服务层</td><td style='text-align: center; word-wrap: break-word;'>数据服务维护</td><td style='text-align: center; word-wrap: break-word;'>2024年</td><td style='text-align: center; word-wrap: break-word;'>稳定运行</td><td style='text-align: center; word-wrap: break-word;'>数据接口验证、数据格式检查、服务可用性监控、性能优化</td><td style='text-align: center; word-wrap: break-word;'>数据服务可用性≥99.9%、数据格式规范率 100%、响应时间≤1秒</td></tr></table>

### 2. 系统运行状况维护要求表



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>应用系统名称</td><td style='text-align: center; word-wrap: break-word;'>可用性要求</td><td style='text-align: center; word-wrap: break-word;'>性能要求</td><td style='text-align: center; word-wrap: break-word;'>质量要求</td><td style='text-align: center; word-wrap: break-word;'>安全要求</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI 智审”移动端</td><td style='text-align: center; word-wrap: break-word;'>月度可用性≥99.9% 故障恢复时间≤30分钟</td><td style='text-align: center; word-wrap: break-word;'>页面加载时间≤3 秒 接口响应时间≤2 秒 交互流畅度≥95%</td><td style='text-align: center; word-wrap: break-word;'>功能正确率100% 数据准确率≥99.9%用户体验满意度≥90%</td><td style='text-align: center; word-wrap: break-word;'>安全漏洞修复率100% 隐私保护合规性100%</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI 智审”系统</td><td style='text-align: center; word-wrap: break-word;'>月度可用性≥99.95% 故障恢复时间≤15分钟</td><td style='text-align: center; word-wrap: break-word;'>事务处理响应时间≤2 秒并发处理能力达标 系统资源利用率≤80%</td><td style='text-align: center; word-wrap: break-word;'>业务流程准确率100% 数据处理正确率100% 系统稳定性≥99.9%</td><td style='text-align: center; word-wrap: break-word;'>访问控制有效性100% 操作审计完整性100% 数据安全保护达标</td></tr></table>

### 3. 软件功能维护内容明细表



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>应用系统名称</td><td style='text-align: center; word-wrap: break-word;'>维护类别</td><td style='text-align: center; word-wrap: break-word;'>具体维护内容</td><td style='text-align: center; word-wrap: break-word;'>维护频率</td><td style='text-align: center; word-wrap: break-word;'>验收标准</td><td style='text-align: center; word-wrap: break-word;'>问题处理时限</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI智审”移动端H5页面</td><td style='text-align: center; word-wrap: break-word;'>功能验证维护</td><td style='text-align: center; word-wrap: break-word;'>业务流程测试、功能模块验证、用户权限检查</td><td style='text-align: center; word-wrap: break-word;'>每日巡检周度全面检查</td><td style='text-align: center; word-wrap: break-word;'>功能正常率100%
业务流程畅通率100%</td><td style='text-align: center; word-wrap: break-word;'>功能异常2小时内处理</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI智审”系统</td><td style='text-align: center; word-wrap: break-word;'>性能优化维护</td><td style='text-align: center; word-wrap: break-word;'>响应时间监控、资源使用分析、性能调优</td><td style='text-align: center; word-wrap: break-word;'>实时监控月度优化</td><td style='text-align: center; word-wrap: break-word;'>性能指标达标率100%
用户体验满意度达标</td><td style='text-align: center; word-wrap: break-word;'>性能问题4小时内分析</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI智审”数据服务层</td><td style='text-align: center; word-wrap: break-word;'>兼容性维护</td><td style='text-align: center; word-wrap: break-word;'>多终端适配测试、浏览器兼容验证、版本兼容检查</td><td style='text-align: center; word-wrap: break-word;'>月度测试</td><td style='text-align: center; word-wrap: break-word;'>兼容性通过率100%</td><td style='text-align: center; word-wrap: break-word;'>兼容性问题24小时</td></tr><tr><td style='text-align: center; word-wrap: break-word;'></td><td style='text-align: center; word-wrap: break-word;'></td><td style='text-align: center; word-wrap: break-word;'></td><td style='text-align: center; word-wrap: break-word;'>版本更新时验证</td><td style='text-align: center; word-wrap: break-word;'>适配覆盖率≥95%</td><td style='text-align: center; word-wrap: break-word;'>时内响应</td></tr></table>





### 4. 系统接口维护明细表



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>应用系统名称</td><td style='text-align: center; word-wrap: break-word;'>接口类型</td><td style='text-align: center; word-wrap: break-word;'>维护内容</td><td style='text-align: center; word-wrap: break-word;'>维护要求</td><td style='text-align: center; word-wrap: break-word;'>监控方式</td><td style='text-align: center; word-wrap: break-word;'>故障处理</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI智审”移动端H5页面</td><td style='text-align: center; word-wrap: break-word;'>内部数据接口</td><td style='text-align: center; word-wrap: break-word;'>接口连通性测试、数据传输验证、性能监控</td><td style='text-align: center; word-wrap: break-word;'>可用性≥99.9%\n响应时间≤1 秒\n数据准确率 100%</td><td style='text-align: center; word-wrap: break-word;'>实时监控+定时检测</td><td style='text-align: center; word-wrap: break-word;'>5分钟发现，30分钟解决</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>“版权AI智审”系统</td><td style='text-align: center; word-wrap: break-word;'>外部服务接口</td><td style='text-align: center; word-wrap: break-word;'>服务可用性检查、数据格式验证、安全认证</td><td style='text-align: center; word-wrap: break-word;'>服务可用性≥99.5% 协议符合性 100% 安全合规性 100%</td><td style='text-align: center; word-wrap: break-word;'>定时检测+异常报警</td><td style='text-align: center; word-wrap: break-word;'>按 SLA要求处理</td></tr></table>

## （三）其他内容与服务

其他综合管理、运维咨询、运维监理、安全服务运维服务项目应描述具体运维服务内容与要求。

1、综合管理服务：网站运维管理制度建设与执行、运维流程标准化。

2、运维咨询服务：信创云改造运维、网站性能优化方案咨询、容灾备份方案设计与实施、新技术应用评估与引入。

3、运维监理服务：用户满意度调查与分析、运维绩效评

估与改进建议。

4、专项安全服务：系统上线渗透服务协助、网络安全等级保护2.0测评协助、全面渗透测试整改、安全培训与意识教育、重大活动期间专项安全保障。

## 三、项目预算

（一）总投资预算

总投资预算：80万元整。

（二）基础设施维护的资金预算无。

（三）软件及信息资源维护服务的资金预算（含网络安全维护服务的资金预算）

资金总预算80万元整，详见以下表格：



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>实施阶段名称</td><td style='text-align: center; word-wrap: break-word;'>技术运维服务工作内容</td><td style='text-align: center; word-wrap: break-word;'>工作量（人月）</td><td style='text-align: center; word-wrap: break-word;'>单价（万元/人月）</td><td style='text-align: center; word-wrap: break-word;'>金额（万元）</td></tr><tr><td rowspan="2">一. 常规性技术运维支撑和技术资料准备工作</td><td style='text-align: center; word-wrap: break-word;'>1、梳理系统整体架构设计、服务器资源现有部署情况、功能开发详细技术文档、平台拓展端口设置、网络安全防护产品配置等系统全面情况；</td><td rowspan="2">2</td><td rowspan="2">1.5</td><td rowspan="2">3</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>2、整理信息化项目资产配置情况，详细记录系统各项信息资产、版本配置、性能评估等内容。</td></tr><tr><td rowspan="2">二. 完成系统整体运行指标及各功能单元、平台端口、安全组件等内容的</td><td style='text-align: center; word-wrap: break-word;'>1、完成服务器资源运行指标（CPU性能使用率、内存使用率、OSS容量占用率等指标）测试工作；</td><td rowspan="2">3</td><td rowspan="2">1.5</td><td rowspan="2">4.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>2、完成数据库、网络安全组件、中间件的配置版本核查、测试和维护工作；</td></tr></table>



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td style='text-align: center; word-wrap: break-word;'>全面测试，保证系统平稳运行</td><td style='text-align: center; word-wrap: break-word;'>3、完成系统各功能模块、拓展端口的单元测试和联调测试工作。</td><td rowspan="3">4</td><td style='text-align: center; word-wrap: break-word;'>6</td></tr><tr><td colspan="2">1、完成“版权AI智审”系统主要功能模块的日常运行维护工作；主要功能模块包括：“版权AI智审”移动端H5页面、溯源比对系统、数据服务层。</td><td style='text-align: center; word-wrap: break-word;'>15</td></tr><tr><td colspan="2">2、溯源核心模块一维护：互联网数据全自动采集运维；通过自动化程序化维护互联网数据图片及属性信息自动抓取，更新维护包括主流图片网站数量不少于20个。</td><td rowspan="2">15</td></tr><tr><td colspan="2">3、溯源核心模块二维护：互联网数据采集整理、清洗、分类、标注、管理、数据安全隐私反爬升级响应采集服务；</td><td style='text-align: center; word-wrap: break-word;'>10</td></tr><tr><td colspan="2">4、完成各管理功能模块日常运行维护工作；</td><td style='text-align: center; word-wrap: break-word;'>4</td><td style='text-align: center; word-wrap: break-word;'>6</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>三、软件应用（功能、端口、组件）运行维护工作</td><td colspan="2">作；主要管理功能模块包括：溯源比对数申请数据流转功能、溯源比对结果上传汇总管理功能、案件图片管理功能、源数据管理功能、数据审查日志管理功能等。</td><td style='text-align: center; word-wrap: break-word;'>1.5</td></tr><tr><td colspan="2">日常运行维护工作；</td><td rowspan="2">2</td><td rowspan="2">3</td></tr><tr><td colspan="2">主要包括：“版权AI智审”移动端H5页面、溯源比对系统、数据服务层各主要功能模块间内部数据接口：接口连通性测试、数据传输验证、性能监控。外部服务接口：与浙江省法院办案办公平台接口，全国法院“一张网”接口、绍兴市柯桥区“纺织品花样数治”系统等端口对接更新和维护服务，确保可用性检查、数据格式验证、安全认证。</td></tr><tr><td colspan="2">6、完成软件应用的组件模块的日常运行维护工作。主要包括：“浙政钉”用户身份认证组件、全国法院地域名称信息组件、短信通知功能组件、全省法院办案办公平台案件管理</td><td style='text-align: center; word-wrap: break-word;'>2</td><td style='text-align: center; word-wrap: break-word;'>3</td></tr></table>



<table border=1 style='margin: auto; word-wrap: break-word;'><tr><td rowspan="2">四、电子政务云服务器运行维护、升级工作</td><td rowspan="2">1、服务器日常运行各项指标的巡检、维护工作；\n主要包括主机、内存、OSS等资源的使用情况及占用率的日常巡检工作（每季度一次或按需定期开展）\n2、服务器资源运行插件、中间件的升级更新、补丁修复工作；\n3、服务器资源信创国产化兼容性适配bug修复维护工作。\n1、完成数据库性能指标日常定期监测工作；\n主要包括数据库CPU利用率、内存利用率、磁盘空间利用率，通过性能监控工具及时发现排查潜在性能问题并及时进行优化，同时定期完成冗余数据的清洗工作，提高数据库的响应速度和吞吐量；\n2、完成数据库定期备份、恢复工作；按照业务及数据安全需求做好全量备份和增量备份，并测试备份的可用性；同时当数据库发生故障或数据丢失时，及时做好数据恢复及故障修复操作。</td><td style='text-align: center; word-wrap: break-word;'>1</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td rowspan="3">1.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>1</td><td style='text-align: center; word-wrap: break-word;'>1.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>五、数据库性能监控及优化、数据备份恢复、故障修复工作</td><td style='text-align: center; word-wrap: break-word;'>1</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td style='text-align: center; word-wrap: break-word;'>1.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>六、系统服务器安全设置日常监测维护、网络安全产品配置、升级等安全防护工作</td><td style='text-align: center; word-wrap: break-word;'>完成服务器资源（主机、数据库、堡垒机等资源）安全设置日常监测维护：包括用户安全权限管理、数据库数据加密、访问控制以及安全策略的定期排查管理；网络安全产品配置更新升级维护工作。</td><td style='text-align: center; word-wrap: break-word;'>2</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td style='text-align: center; word-wrap: break-word;'>3</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>七、浙江省统一信息化资源管理平台（IRS）等政务平台的项目信息备案、数据归集等维护工作</td><td style='text-align: center; word-wrap: break-word;'>完成技术运维合同期间的在浙江省统一信息化资源管理平台（IRS）等政务平台的项目信息备案、数据归集等维护工作；主要包括项目信息注册更新、运营商员工信息的录入关联维护、系统业务数据资源归集、存储服务器资源及组件的申请对接维护等工作。</td><td style='text-align: center; word-wrap: break-word;'>1</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td style='text-align: center; word-wrap: break-word;'>1.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>八. 系统运行正常性、突发性等各项系统故障的修复保障工作</td><td style='text-align: center; word-wrap: break-word;'>完成解决修复系统日常运行出现的正常性功能bug、突发性故障等各项系统故障事件；\n主要第一时间完成相关故障排查、评估、上报工作，以及做好相关用户的业务通知工作，切实保证用户良好的系统使用感受；同时尽快完成故障修复工作，保障系统平均不可用时长小于6小时/月或根据任务重要紧急程度按需灵活调整。</td><td style='text-align: center; word-wrap: break-word;'>3</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td style='text-align: center; word-wrap: break-word;'>4.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>九. 系统运行日常技术支持、售后培训等售后服务工作</td><td style='text-align: center; word-wrap: break-word;'>完成技术运维合同期间的日常技术运维支持客服和售后在线培训服务工作，保障7*24小时在线；\n主要包括全国法官用户、“版权AI智审”工作人员、市场用户等用户的技术支持、售后客服和在线培训和协助服务。</td><td style='text-align: center; word-wrap: break-word;'>13</td><td style='text-align: center; word-wrap: break-word;'>0.5</td><td style='text-align: center; word-wrap: break-word;'>6.5</td></tr><tr><td style='text-align: center; word-wrap: break-word;'>十. 完成技术运维服务项目工作总结及后期升级迭代及运维工作优化</td><td style='text-align: center; word-wrap: break-word;'>梳理技术运维服务项目工作，并作出系统后期升级迭代及运维工作优化意见，系统性能分析、瓶颈识别、运维技术和服务优化方案制定。</td><td style='text-align: center; word-wrap: break-word;'>1</td><td style='text-align: center; word-wrap: break-word;'>1.5</td><td style='text-align: center; word-wrap: break-word;'>1.5</td></tr><tr><td colspan="5">合计： 总工作量 62 人月 ，费用总金额：80万元</td></tr></table>





## （四）其他内容与服务的资金概算

无。

## 四、其他附件材料清单（包括原项目采购合同、原项目验收意见、往年运维服务合同等）



<table border="1" style="margin: auto; word-wrap: break-word;"><tr><td style="text-align: center; word-wrap: break-word;">序号</td><td style="text-align: center; word-wrap: break-word;">附件文档名称</td><td style="text-align: center; word-wrap: break-word;">数量</td></tr><tr><td style="text-align: center; word-wrap: break-word;">1</td><td style="text-align: center; word-wrap: break-word;">“版权 AI 智审”获最高院全国推广文件</td><td style="text-align: center; word-wrap: break-word;">1 份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">2</td><td style="text-align: center; word-wrap: break-word;">《中国轻纺城法庭版权 AI 智审技术开发》技术开发合同书</td><td style="text-align: center; word-wrap: break-word;">1 份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">3</td><td style="text-align: center; word-wrap: break-word;">《中国轻纺城法庭版权 AI 智审技术开发》项目验收意见</td><td style="text-align: center; word-wrap: break-word;">1 份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">4</td><td style="text-align: center; word-wrap: break-word;">《绍兴市柯桥区人民法院版权 Ai智审系统二期开发项目》技术开发合同书</td><td style="text-align: center; word-wrap: break-word;">1份</td></tr><tr><td style="text-align: center; word-wrap: break-word;">5</td><td style="text-align: center; word-wrap: break-word;">《绍兴市柯桥区人民法院版权 Ai智审系统二期开发项目》项目验收意见</td><td style="text-align: center; word-wrap: break-word;">1份</td></tr></table>




