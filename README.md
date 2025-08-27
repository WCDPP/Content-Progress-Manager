# 📖 Content Progress Manager

 **学习不是农活，而是通关。**
 
✨ 为什么不是“农活”？

学习常被类比为种田：每天播种、浇水、收成。
但这种类比其实有问题：

农作物会随着时间自动成长，即使你不在场，它也会发芽、抽穗、成熟。

学习却不会凭时间流逝自动增加知识量，必须靠一次次主动的推进。

田里的麦子需要每天照料，学习任务却不必“每日签到”，只要完成某个阶段，就像通关一样，存档不会丢失。

因此，学习更像 闯关游戏 而不是 种植农活：

不依赖日历，而是依赖内容进度。

不必焦虑“今天没去田里就荒废了”，而是“我存档在第3关，随时可以继续”。
> 一个让学习像打单机游戏一样自由存档、无惩罚、可分享的开源工具。

---

## ✨ 为什么存在？

传统学习计划大多围绕「时间」：

* 每天学习 1 小时
* 每天背 20 个单词

但在拖延症、碎片化时间和信息过载的社会环境下，这种方法往往适得其反：

* 一旦错过一天，就有“破功焦虑”，导致彻底放弃。
* 时间记录了“付出”，却没法直观显示“完成”。

**Content Progress Manager 翻转逻辑 → 学习以「内容」为中心。**

* 你不必每天打卡，而是随时推进关卡。
* 你不必害怕中断，随时读档继续。
* 学习进度像游戏进度一样用百分比显示。

---

## 🕹️ 核心理念

* **单机存档**：学习进度就是一个存档，不会因为暂停而归零。
* **关卡机制**：学习目标被拆解成「项目 → 关卡 → 任务」。
* **进度条**：以百分比而非天数衡量学习。
* **无惩罚**：中断多久都能回来继续。
* **随机下一步**：像游戏提示一样，帮你决定下一个行动。
* **副本共享（愿景）**：存档 JSON 就是「学习副本」，可以互相分享导入。

---

## 🚀 功能一览

* 项目管理（创建 / 编辑 / 删除 / 归档）
* 关卡与任务（拆解学习目标）
* 百分比进度条（直观可见）
* 全局存档 / 快照（随时回档）
* 导入导出 JSON（学习路线可分享）
* 随机下一步推荐
* 本地持久化（AsyncStorage）

---

## 📦 技术栈

* [Expo](https://expo.dev/) + [React Native](https://reactnative.dev/)
* [TypeScript](https://www.typescriptlang.org/)
* [expo-router](https://expo.github.io/router/)（页面路由）
* [Zustand](https://zustand-demo.pmnd.rs/)（状态管理）
* AsyncStorage（本地存档）

---

## 🛠️ 快速开始

```bash
# 1) 创建 Expo 项目
npx create-expo-app@latest content-progress -t expo-template-blank-typescript
cd content-progress

# 2) 安装依赖
npm i expo-router @react-native-async-storage/async-storage zustand zod expo-clipboard

# 3) 覆盖/复制本仓库文件到项目目录

# 4) 启动
npm run start
```

---

## 🌍 愿景与路线图

* ✅ **阶段1**：本地项目/关卡/任务 + 存档机制
* 🔜 **阶段2**：PWA/Web 版 + 桌面版打包
* 🔜 **阶段3**：云端同步（可选加密）
* 🔜 **阶段4**：副本市场（共享学习路线 JSON）
* 🔜 **阶段5**：统计与可视化（累计通关数、卡关热力图）

---

## 🤝 如何贡献

* Fork 仓库并创建分支 (`git checkout -b feature/xxx`)
* 提交修改 (`git commit -m "feat: 新功能"`)
* 推送分支并提交 PR (`git push origin feature/xxx`)

任何意见、Bug 报告、功能提议都欢迎在 [Issues](../../issues) 里提出。


