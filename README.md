# HiForum 鸿蒙版（HiForum-Harmony）

多站论坛 HarmonyOS（鸿蒙）原生客户端发布与问题反馈仓库（本仓库仅用于 Releases 安装包分发与 Issues 反馈，不含源码）。

> 寻找安卓版？请前往 [HiForum (Android)](https://github.com/hiforum-community/HiForum)。

## 下载与安装
- 前往 [Releases](https://github.com/hiforum-community/HiForum-Harmony/releases/latest) 下载最新测试版 `.hap` 安装包。
- 系统要求：HarmonyOS NEXT / HarmonyOS 6-7（API 26 适配）。
- **安装说明**：当前发布包为未签名 HAP（`-unsigned.hap`），请通过以下任一方式安装到鸿蒙真机或模拟器：
  1. 使用本地签名工具（如 DevEco Studio / 自签名工具）完成个人签名后安装；
  2. 开启开发者模式后通过命令行覆盖安装（保留已有登录态与设置）：
     ```bash
     hdc install -r HiForum-Harmony-v0.1.4-api26-unsigned.hap
     ```

## 已支持社区
目前共支持 9 大论坛，可在「我的 → 多站账号与站点管理」中按需独立启用或关闭，并支持「综合」跨站聚合信息流：
- 4D4Y
- Chiphell
- NGA
- V2EX
- 烧饼社区
- 恩山无线论坛
- CCF 精品技术论坛
- Linux.do
- 虎扑

## 主要特性
- 鸿蒙原生 ArkTS + 液态玻璃悬浮底栏，支持浅色（含护眼纸感/豆沙绿/墨水屏）/ 深色（含摩卡/纯黑 OLED）双轨主题与自由主题色
- 帖内瀑布流无感加载下一页、列表提前预加载、双模式（经典楼层 / 楼中楼嵌套评论）、卡片方框风格开关与独立图文信息流开关
- 跨形态响应式适配：支持直板机、折叠屏、阔折叠与平板多栏阅读，提供「自动分栏 / 仅横屏分栏 / 关闭分栏」三档手动开关
- 鸿蒙专属交互：支持「智感握姿」左右手底栏自适应镜像、线性马达触感震动反馈、手势切版块、长按标题栏/列表直达最新楼层
- 完整多站体验：支持本地 Cookie 持久化防掉登录、NGA 全站多级子版块及全 9 站动态版块发现与搜索、全站引用回复、多站自动签到、帖内视频原地播放与自动横竖屏全屏、大图放大拖拽查看、远端表情与防盗链图片渲染、NGA 截断贴 HTML 兜底解析

## 问题反馈
使用过程中遇到问题或有功能建议，欢迎在 [Issues](https://github.com/hiforum-community/HiForum-Harmony/issues) 提交反馈。提交时建议附上：
- 机型（直板 / 折叠 / 平板）与鸿蒙系统版本
- HiForum 鸿蒙版版本号
- 复现步骤或截图（请注意遮挡个人论坛账号、头像等隐私信息）
