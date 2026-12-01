---
title: "AI Agent 研发平台面试讲义"
menu_id: interview
---

## 从哪里开始

- [自我介绍](/interview-notes/introduction/) 有 45 秒、90 秒与 3 分钟口述稿。先练 90 秒，再准备支付与取消、叁壹 CLI、VBrain 计费三个分支。
- [项目与工作追问](/interview-notes/project-questions/) 有 8 组 80 道业务题，覆盖早期全渠道 CRM、SaaS 商城、营销中台、品牌数据交付、叁壹健康、VBrain 以及技术负责人经历。
- **[简历技能八股 · 底层原理](/interview-notes/fundamentals/)**：按简历七条技能整理的底层原理速记（HashMap/AQS、G1、Redisson 看门狗、TTL+DLX、MVCC、Dubbo/Nacos、订单聚合与补偿），面试前优先过这一篇。
- 技术讲义有 20 章、200 个知识点、1000 道自测。每节从机制、实例和取舍展开，再接项目应用、异常边界与验证。答案在同节正文，可遮住正文闭卷复述。

- [Java 与 AI Agent 五天面试冲刺](/interview-notes/five-day-review/)

## 阅读顺序

先读第 18、20 章，对齐研发平台岗位；接着读第 14、11、12 章，准备商城交易与消息；结合第 16、19 章讲健康 Agent；最后用第 8、9、15 章复习品牌数据与数据库。基础不稳可以从第 1 章顺读。

## 技术讲义目录

1. [Java基础与对象模型](/interview-notes/lectures/01/)（T0001–T0050）
2. [Java集合与泛型](/interview-notes/lectures/02/)（T0051–T0100）
3. [Java并发与线程池](/interview-notes/lectures/03/)（T0101–T0150）
4. [JVM与线上排查](/interview-notes/lectures/04/)（T0151–T0200）
5. [Spring容器与Web](/interview-notes/lectures/05/)（T0201–T0250）
6. [Spring事务与JPA](/interview-notes/lectures/06/)（T0251–T0300）
7. [Dubbo与Nacos微服务](/interview-notes/lectures/07/)（T0301–T0350）
8. [MySQL索引与SQL调优](/interview-notes/lectures/08/)（T0351–T0400）
9. [MySQL事务与锁](/interview-notes/lectures/09/)（T0401–T0450）
10. [Redis数据结构与缓存](/interview-notes/lectures/10/)（T0451–T0500）
11. [Redis并发与一致性](/interview-notes/lectures/11/)（T0501–T0550）
12. [RabbitMQ可靠消息](/interview-notes/lectures/12/)（T0551–T0600）
13. [Nginx与HTTP线上排查](/interview-notes/lectures/13/)（T0601–T0650）
14. [DDD多租户与分布式一致性](/interview-notes/lectures/14/)（T0651–T0700）
15. [Doris数据中台与批处理](/interview-notes/lectures/15/)（T0701–T0750）
16. [Python FastAPI与TypeScript工程](/interview-notes/lectures/16/)（T0751–T0800）
17. [LLM提示词与RAG](/interview-notes/lectures/17/)（T0801–T0850）
18. [Agent编排工具与多Agent](/interview-notes/lectures/18/)（T0851–T0900）
19. [Agent评测可观测与可靠性](/interview-notes/lectures/19/)（T0901–T0950）
20. [AI研发平台与工程交付](/interview-notes/lectures/20/)（T0951–T1000）

## 在语雀里使用

建议建一个个人知识库，先导入本页、自我介绍与项目问答，再按编号导入技术讲义。可用「Java 后端」「数据与中间件」「AI Agent 与研发平台」将章节分组。导入后用知识库目录建立文档导航，后续更新对应章节。

## 项目口径

叁壹工作台的客户资料、检测文档与指标通过业务 CLI 交换。报告对比、治疗时间轴、Skill 配置库按方案设计介绍。平台累计覆盖 30 多家商户、800 万会员，与品牌项目百万级会员、千万级订单是两套口径。VBrain 是基于 FastGPT 的项目 SaaS 改造。多 Agent 研发协作、CI 强制门禁、Outbox 等题目中的扩展方案用于技术讨论。
