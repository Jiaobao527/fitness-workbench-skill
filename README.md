# 减脂健身工作台（Fitness Workbench）

接入**小米智能健康数据（手环/体脂秤）**的减脂健身工作台：自动同步睡眠、体重、步数，配合 4 张云表记录身体、训练、饮食、习惯，按日估算营养与热量缺口并给建议。

## 界面预览

<table>
  <tr>
    <td><img src="ai.workbuddy/assets/screenshot-dashboard-dark.png" width="280" alt="今日总览 · 深色模式"></td>
    <td><img src="ai.workbuddy/assets/screenshot-dashboard-light.png" width="280" alt="今日总览 · 浅色模式"></td>
    <td><img src="ai.workbuddy/assets/screenshot-mobile.jpg" height="230" alt="手机端"></td>
  </tr>
</table>

## 包含组件

- **技能（skill）**：`fitness-workbench`
  - 一键部署工作台：建 4 张云表 + 部署页面看板 + 绑定 + 发布
  - 日常记录饮食/训练/体重/睡眠，估算营养与热量缺口，给建议
  - 接入小米智能健康数据（睡眠/体重/步数同步）

## 安装

1. 对 WorkBuddy 说「帮我安装减脂健身工作台这个 skill」，或在插件市场搜索「减脂健身工作台」安装。
2. 安装完成后，技能与「小米智能健康」连接器自动就绪。

## 使用

1. 对 WorkBuddy 说「帮我搭一个减脂健身工作台」。
2. 技能会自动建表、部署页面、绑定并发布，得到你自己的公开短链。
3. 在页面「设置」里填身高/体重/年龄/目标体重，驱动缺口计算。
4. 要同步小米手环/体脂秤数据，按 SKILL.md 的「接入小米健康数据」章节操作。

## 依赖

- 部署与写表依赖 WorkBuddy 内置「资料库」skill，无需额外授权。
- 接入小米健康数据依赖第三方 `mi-fitness-data-bridge`（AGPL-3.0，非本插件维护），详见 SKILL.md。

## License

MIT
