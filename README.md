# 课堂助手 ReTeacher

在 Windows 上点名、计分、展示随堂练习，也可以配合遥控器和 PPT 授课。

## 下载安装包

<!-- reteacher:downloads -->
**当前版本 0.7.29**　按教室电脑的系统类型，选择一行下载即可。无需登录 GitHub。

| 电脑系统 | 完整安装包 | GitHub 下载较慢时 |
| --- | --- | --- |
| Windows 64 位（x64） | **[下载 64 位 ZIP](https://github.com/ZhangQhhh/ReTeacher-Releases/releases/download/v0.7.29/ReTeacher-0.7.29-Windows-x64-Client.zip)** · 约 758 MiB | [官网 64 位](https://reteacher.zqsee.com/updates/ReTeacher-0.7.29-Windows-x64-Client.zip) |
| Windows 10 32 位（x86） | **[下载 32 位 ZIP](https://github.com/ZhangQhhh/ReTeacher-Releases/releases/download/v0.7.29/ReTeacher-0.7.29-Windows10-x86-Client.zip)** · 约 395 MiB | [官网 32 位](https://reteacher.zqsee.com/updates/ReTeacher-0.7.29-Windows10-x86-Client.zip) |

**本次更新**　谷歌 Chromecast Remote 在两组课堂和 PPT 授课中默认支持四键计分。YouTube、Netflix 分别给左、右组加分，电源、输入源分别减分，侧键照常调音量。保留自定义键位。按 Ctrl+Alt+P 可切换 PPT。64 位版听清并核对一致的 1 至 5 分小组口令可直接记分，5 秒内按返回撤销。改进放映中的点名、倒计时和讲题语音操作，修复倒计时不刷新、按话筒时画面跳动和未识别提示不准确的问题。

[查看 0.7.29 版本说明和文件校验值](https://github.com/ZhangQhhh/ReTeacher-Releases/releases/tag/v0.7.29)
<!-- /reteacher:downloads -->

**不知道选哪个？** 按 `Win + I` 打开 Windows 设置，进入「系统 → 关于」，查看「系统类型」中的操作系统位数。部分电脑上该页面叫「系统信息」。

> 首次使用需要联网和管理员分配的教师账号。当前版本供试用，尚未完成正式验收，请用虚构名单试讲。

## 安装步骤

1. 右键单击下载好的 ZIP，选择 **全部解压缩**，再打开解压后的文件夹。
2. 双击 **ReTeacher-Setup** 开头的安装程序，按向导选择安装位置。保留同目录的 `release.json`、`release.sig` 等文件，安装程序会自动校验。
3. 从桌面或开始菜单打开 **ReTeacher 课堂助手**，核对管理员提供的服务器地址并登录。首次使用可跟随引导试讲。

请直接使用上表中的下载链接。绿色 **Code → Download ZIP** 和发布页底部的 **Source code** 仅包含本站文档。

## 试讲第一节课

1. **准备名单**　在「班级」创建练习班，添加几名虚构学生。需要用遥控器时，先在「课前检查」试按按键。
2. **开始上课**　在首页选中练习班，点击「开始上课」。在「选人计分」中点击学生卡片，尝试加分、减分和撤销。
3. **课堂互动**　按回车打开互动菜单，试试点名和倒计时。打开「随堂练习」后，先展示题目，再按确认键揭晓答案。
4. **结束并保存**　在互动菜单选择「下课」，核对班级后选择「确认下课」。检查保存和同步状态，再到「记录」查看本节课。

[查看教师使用指南](GUIDE.md) · [查看历史版本](https://github.com/ZhangQhhh/ReTeacher-Releases/releases)

已安装的老师可在课后打开「工作台设置 → 账号与本机数据 → 检查软件更新」。遇到问题请联系学校管理员。
