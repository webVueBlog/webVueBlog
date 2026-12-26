<div align="center">
  <img src="./assets/architecture-banner.svg" width="100%" alt="Jeskson — Full-stack Architect" />
</div>

# 你好，我是哪吒（Jeskson）

全栈架构师，专注物联网、分布式系统和 AI 应用。我做过 SaaS 和电商平台，负责从架构设计到上线后的持续优化，积累了服务百万级用户与设备、支撑亿级营收的系统建设经验。

**[3D 交互式作品集 · 代码小屋](https://webvueblog.github.io/dev-room-portfolio/)** · [大模型实战指南](https://webvueblog.github.io/llm-practice/) · [JavaPlus 技术文档](https://webvueblog.github.io/JavaPlusDoc/) · [掘金文章](https://juejin.cn/user/1451011081249175) · [全部仓库](https://github.com/webVueBlog?tab=repositories)

[![代码小屋动态预览，点击进入 Jeskson 的 3D 交互式作品集](./assets/dev-room.gif)](https://webvueblog.github.io/dev-room-portfolio/)

## 跟着一条消息读源码

设备发出一条消息，网关怎么接收，服务端怎么应答，应用又怎么推送？下面三个独立项目分别展示其中一个环节。

1. **设备接入** · 从 [IoT 网关](https://github.com/webVueBlog/Springboot-IOT-Gateway) 的 [UDP 启动入口](https://github.com/webVueBlog/Springboot-IOT-Gateway/blob/master/src/main/java/gate/Entrance4UDP.java) 看端口如何绑定，再看配置如何决定报文发往 Kafka 还是 MQTT。
2. **协议应答** · 在 [da-mqtt](https://github.com/webVueBlog/da-mqtt) 里对照[订阅处理](https://github.com/webVueBlog/da-mqtt/blob/master/az-mqtt-service/src/main/java/com/azq/mqtt/serivce/protocol/SubscribeHandler.java)和[发布处理](https://github.com/webVueBlog/da-mqtt/blob/master/az-mqtt-service/src/main/java/com/azq/mqtt/serivce/protocol/PublishHandler.java)，看服务端收到不同报文后，如何选择确认消息。
3. **消息分发** · 在 [分布式推送服务](https://github.com/webVueBlog/springboot-cloud-push) 里对比同一个 `send` 接口的两种实现。一个[发起 HTTP 请求](https://github.com/webVueBlog/springboot-cloud-push/blob/master/dada-portal/src/main/java/com/dada/cloudpushportal/service/messagedispatch/HttpDispatchServiceImpl.java)，另一个[把消息交给队列](https://github.com/webVueBlog/springboot-cloud-push/blob/master/dada-portal/src/main/java/com/dada/cloudpushportal/service/messagedispatch/MQDispatchServiceImpl.java)。

## 用两个案例练习和 AI 协作

- **[合并 20 份门店销售表](https://webvueblog.github.io/llm-practice/start.html)** · 如果一开口就让 AI 写脚本，会漏掉哪些更简单的办法？
- **[两小时内同步商品目录](https://webvueblog.github.io/llm-practice/batch.html)** · 目录有 1.2 亿条记录，今天只改了 120 万条。先算出每秒要写多少条，再判断是否需要加机器。

## 按方向浏览项目

<details>
<summary><strong>🤖 AI、数据与自动化</strong> · 4 个仓库</summary>

- [github-skills-daily](https://github.com/webVueBlog/github-skills-daily) — 每日追踪热门 AI Agent Skills 与行业应用
- [go](https://github.com/webVueBlog/go) — Go LLM 工具与 AI 聊天助手
- [llm-practice](https://github.com/webVueBlog/llm-practice) — 大模型实战指南源码、提问模板与离线练习
- [bing-wallpaper](https://github.com/webVueBlog/bing-wallpaper) — Deno 与 GitHub Actions 自动化壁纸任务

</details>

<details>
<summary><strong>📡 IoT、Netty 与实时通信</strong> · 18 个仓库</summary>

- **IoT 平台与网关：** [Springboot-IOT-Platform](https://github.com/webVueBlog/Springboot-IOT-Platform) · [Springboot-IOT-Gateway](https://github.com/webVueBlog/Springboot-IOT-Gateway) · [IOTData](https://github.com/webVueBlog/IOTData) · [gd-official-protocol](https://github.com/webVueBlog/gd-official-protocol)
- **MQTT：** [da-mqtt](https://github.com/webVueBlog/da-mqtt) · [mqtt-client-java](https://github.com/webVueBlog/mqtt-client-java)
- **Netty 实践：** [netty-iot](https://github.com/webVueBlog/netty-iot) · [springboot-netty-iot](https://github.com/webVueBlog/springboot-netty-iot) · [spring-iot-server](https://github.com/webVueBlog/spring-iot-server) · [Netty-study](https://github.com/webVueBlog/Netty-study) · [springboot-netty](https://github.com/webVueBlog/springboot-netty)
- **WebSocket 与推送：** [springboot-cloud-push](https://github.com/webVueBlog/springboot-cloud-push) · [websocketNetty](https://github.com/webVueBlog/websocketNetty) · [netty-websocket-spring-boot](https://github.com/webVueBlog/netty-websocket-spring-boot) · [websocket-chat](https://github.com/webVueBlog/websocket-chat) · [dadawebsocket](https://github.com/webVueBlog/dadawebsocket)
- **Netty + Kafka：** [netty-kafka](https://github.com/webVueBlog/netty-kafka) · [webVueBlog-netty-kafka](https://github.com/webVueBlog/webVueBlog-netty-kafka)

</details>

<details>
<summary><strong>☕ Java、微服务与分布式架构</strong> · 21 个仓库</summary>

- **微服务架构：** [springcloud-alibaba-ddd](https://github.com/webVueBlog/springcloud-alibaba-ddd) · [microservice](https://github.com/webVueBlog/microservice) · [java-cloud](https://github.com/webVueBlog/java-cloud)
- **消息与延迟任务：** [delayqueue-redission-kafka](https://github.com/webVueBlog/delayqueue-redission-kafka) · [redis-delay-queue](https://github.com/webVueBlog/redis-delay-queue) · [kafka-send-message](https://github.com/webVueBlog/kafka-send-message)
- **分布式能力：** [spring-boot-sharding-sphere](https://github.com/webVueBlog/spring-boot-sharding-sphere) · [spring-boot-distributed-redisson](https://github.com/webVueBlog/spring-boot-distributed-redisson) · [Springboot-Redis-IpLimiter](https://github.com/webVueBlog/Springboot-Redis-IpLimiter)
- **数据访问：** [spring-boot-mongodb-crud](https://github.com/webVueBlog/spring-boot-mongodb-crud) · [spring-boot-cassandra-crud](https://github.com/webVueBlog/spring-boot-cassandra-crud) · [Cassandra](https://github.com/webVueBlog/Cassandra)
- **认证与开放能力：** [jwt-auth-service](https://github.com/webVueBlog/jwt-auth-service) · [Springboot-WeChat-Login](https://github.com/webVueBlog/Springboot-WeChat-Login) · [Springboot-WeChat-Pay](https://github.com/webVueBlog/Springboot-WeChat-Pay) · [springboot-vxapp](https://github.com/webVueBlog/springboot-vxapp) · [sms](https://github.com/webVueBlog/sms) · [spring-maven-limit-sendcode](https://github.com/webVueBlog/spring-maven-limit-sendcode)
- **Python API：** [fastapi_plus](https://github.com/webVueBlog/fastapi_plus) · [fastapi_gd](https://github.com/webVueBlog/fastapi_gd) · [fastapi_template_gd](https://github.com/webVueBlog/fastapi_template_gd)

</details>

<details>
<summary><strong>🏢 业务系统与行业解决方案</strong> · 6 个仓库</summary>

- [Charging-pile-cloud-platform](https://github.com/webVueBlog/Charging-pile-cloud-platform) — 充电桩云平台
- [Mall-system-Java-Vue-Uni-app](https://github.com/webVueBlog/Mall-system-Java-Vue-Uni-app) — Java、Vue 与 UniApp 商城系统
- [benben](https://github.com/webVueBlog/benben) — 社区系统
- [admin_house](https://github.com/webVueBlog/admin_house) — 租房平台
- [springboot-bookadmin](https://github.com/webVueBlog/springboot-bookadmin) — 图书管理系统
- [egg-blog-server](https://github.com/webVueBlog/egg-blog-server) — 博客后台服务

</details>

<details>
<summary><strong>🎨 前端工程、可视化与 3D</strong> · 27 个仓库</summary>

- **工程模板：** [vue3-vite-pinia-template](https://github.com/webVueBlog/vue3-vite-pinia-template) · [Vite-Vue3-TypeScript](https://github.com/webVueBlog/Vite-Vue3-TypeScript) · [vue3-vite2-ts4](https://github.com/webVueBlog/vue3-vite2-ts4) · [website](https://github.com/webVueBlog/website) · [webpack-studying](https://github.com/webVueBlog/webpack-studying)
- **组件与底层：** [gd-ui-comonents](https://github.com/webVueBlog/gd-ui-comonents) · [uui](https://github.com/webVueBlog/uui) · [mini-vue](https://github.com/webVueBlog/mini-vue) · [write-vue-js](https://github.com/webVueBlog/write-vue-js) · [promise](https://github.com/webVueBlog/promise) · [jsda](https://github.com/webVueBlog/jsda)
- **数据可视化：** [low-code-digital-big-screen](https://github.com/webVueBlog/low-code-digital-big-screen) · [Visual-Screen-Vue3](https://github.com/webVueBlog/Visual-Screen-Vue3) · [charging-station-large-screen](https://github.com/webVueBlog/charging-station-large-screen)
- **Three.js / VR：** [three-vue3-room-car-land](https://github.com/webVueBlog/three-vue3-room-car-land) · [three-vr-viewHouse](https://github.com/webVueBlog/three-vr-viewHouse) · [vue-three-360-house](https://github.com/webVueBlog/vue-three-360-house)
- **应用与实验：** [vue-ts-netease-cloud-music](https://github.com/webVueBlog/vue-ts-netease-cloud-music) · [umi-poster](https://github.com/webVueBlog/umi-poster) · [web-audio-video](https://github.com/webVueBlog/web-audio-video) · [file-breakpoint-continue](https://github.com/webVueBlog/file-breakpoint-continue) · [static-html](https://github.com/webVueBlog/static-html) · [todolist-vue](https://github.com/webVueBlog/todolist-vue) · [todolist-react](https://github.com/webVueBlog/todolist-react)
- **Node.js：** [express-node](https://github.com/webVueBlog/express-node) · [express-mysql-back](https://github.com/webVueBlog/express-mysql-back) · [koa2-login-registration](https://github.com/webVueBlog/koa2-login-registration)

</details>

<details>
<summary><strong>📱 跨端、Flutter 与桌面应用</strong> · 10 个仓库</summary>

- **跨端框架：** [unida](https://github.com/webVueBlog/unida) · [uniapp-h5](https://github.com/webVueBlog/uniapp-h5) · [taro-master](https://github.com/webVueBlog/taro-master) · [taro_gift_send](https://github.com/webVueBlog/taro_gift_send)
- **Flutter：** [Flutter](https://github.com/webVueBlog/Flutter) · [egg-flutter-templates](https://github.com/webVueBlog/egg-flutter-templates) · [flutter_login_ui](https://github.com/webVueBlog/flutter_login_ui) · [tomato_clock](https://github.com/webVueBlog/tomato_clock) · [socket_im_flutter](https://github.com/webVueBlog/socket_im_flutter)
- **桌面端：** [electron-vue](https://github.com/webVueBlog/electron-vue)

</details>

<details>
<summary><strong>📚 算法、面试与知识库</strong> · 14 个仓库</summary>

- **算法专题：** [LeetCode-HOT-100](https://github.com/webVueBlog/LeetCode-HOT-100) · [Bytedance-campus-59-Leetcode](https://github.com/webVueBlog/Bytedance-campus-59-Leetcode) · [Tencent-50-Leetcode](https://github.com/webVueBlog/Tencent-50-Leetcode) · [Quick-Hand-Algorithm](https://github.com/webVueBlog/Quick-Hand-Algorithm)
- **算法合集：** [Leetcode](https://github.com/webVueBlog/Leetcode) · [leetcode-javascript](https://github.com/webVueBlog/leetcode-javascript) · [nice-js-leetcode](https://github.com/webVueBlog/nice-js-leetcode)
- **面试与学习：** [JavaGuideInterview](https://github.com/webVueBlog/JavaGuideInterview) · [WebGuideInterview](https://github.com/webVueBlog/WebGuideInterview) · [learn-web](https://github.com/webVueBlog/learn-web) · [JavaScript-standard-library](https://github.com/webVueBlog/JavaScript-standard-library)
- **文档与社区：** [JavaPlusDoc](https://github.com/webVueBlog/JavaPlusDoc) · [tailwindcss-chinese](https://github.com/webVueBlog/tailwindcss-chinese) · [english](https://github.com/webVueBlog/english)

</details>

<details>
<summary><strong>🛠️ DevOps、工具与收藏</strong> · 7 个仓库</summary>

- **DevOps：** [docker-config](https://github.com/webVueBlog/docker-config)
- **GitHub 自动化：** [awesome-stars-webVueBlog](https://github.com/webVueBlog/awesome-stars-webVueBlog) · [nice-my-friend](https://github.com/webVueBlog/nice-my-friend)
- **收藏整理：** [awesome-collection](https://github.com/webVueBlog/awesome-collection)
- **参与项目（Fork）：** [qiankun](https://github.com/webVueBlog/qiankun) · [umi](https://github.com/webVueBlog/umi) · [docs-zh-cn](https://github.com/webVueBlog/docs-zh-cn)

</details>

<details>
<summary><strong>🧰 常用技术与探索方向</strong></summary>

| 领域 | 技术 |
| --- | --- |
| 后端与架构 | `Java` `Go` `Spring Boot` `Spring Cloud` `Netty` `MySQL` `Redis` `Kafka` `RabbitMQ` `Elasticsearch` |
| 前端与客户端 | `Vue 3` `TypeScript` `Vite` `Node.js` `UniApp` `Flutter` |
| 云原生与效能 | `Docker` `Kubernetes` `Jenkins` `GitHub Actions` `Prometheus` `Grafana` `Nginx` |
| 正在探索 | `IoT` `分布式系统` `可观测性` `AI Agent` `RAG` `AI 应用工程化` |

</details>

---

欢迎在对应仓库的 Issues 里交流。如果你遇到了问题，可以附上复现步骤、预期结果和实际结果。
