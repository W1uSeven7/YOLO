# YOLO

**看世界，也找自己。**  
**Go beyond, grow within.**

一款面向留学生活的情景式 AI 英语口语陪练产品，通过沉浸式对话、真实沟通任务和个性化反馈，提高用户的实际英语沟通能力。

YOLO 面向即将出国或正在海外留学的中国学生。用户在模拟情景中开口完成沟通任务，练习结束后可按需查看反馈，再次练习。产品形态为响应式网页应用。

当前处于 **MVP V1.0 产品需求梳理与低保真原型设计阶段**，优先推进 PC 网页端。首轮 Demo 在桌面浏览器演示从首页进入「机场值机」、完成英语语音练习并查看报告的流程。移动端适配随后推进。MVP V1.0 开放「出行与入境」中的「机场值机」和「海关入境」。[YOLO Figma 原型](https://www.figma.com/design/UPwmEEP6YFEgvTUn0iCfYA/YOLO%E5%8E%9F%E5%9E%8B?node-id=0-1)

## 产品资料

| 文件 | 内容 |
| --- | --- |
| [PRD](docs/PRD.md) | 产品范围、业务规则、页面及语音交互 |
| [Product Flow](docs/Product-Flow.md) | 用户操作、页面状态流转和异常恢复 |
| [Acceptance Criteria](docs/Acceptance-Criteria.md) | 沟通任务完成条件及功能验收标准 |
| [Base Prompt](prompts/base.md) | 通用角色扮演规范 |
| [Airport Check-in Prompt](prompts/airport-checkin.md) | 机场值机角色、航班事实与沟通任务 |
| [Immigration Prompt](prompts/immigration.md) | 海关入境角色、身份事实与沟通任务 |
| [Evaluation Prompt](prompts/evaluation.md) | 任务判断、学习反馈及报告输出 |
| [Flight Info](data/flight-info.json) | 模拟航班、行李政策与座位 |
| [Student Profiles](data/student-profiles.json) | 十套虚拟留学生练习身份 |

仓库里的航班、行李政策及留学生身份均为虚拟教学资料。
