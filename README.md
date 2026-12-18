# 网课工具箱 · Online Course Toolkit

[雨课堂倍速](yuketang/README.md) 和 [智慧树助手](zhihuishu/README.md) 在同一仓库维护。请按各自说明核对环境和使用限制，遵守所在平台的规则。

## 安装与本地资料

克隆 https://github.com/Maltts/online-course-toolkit.git 后，进入对应子目录。Windows 需要 Microsoft Edge 与 Node.js 18 或以上版本。两个启动器使用相同的调试端口，请一次只开一个。

| 工具 | 入口 | 新版浏览器资料位置 |
| --- | --- | --- |
| 雨课堂 | [启动脚本](yuketang/启动.bat) | `%LOCALAPPDATA%\OnlineCourseToolkit\yuketang\profile` |
| 智慧树 | [启动脚本](zhihuishu/启动.bat) | `%LOCALAPPDATA%\OnlineCourseToolkit\zhihuishu\profile` |

更新后可能需要重新登录。原子目录里的 `profile/` 不会被搬移或清空，切勿提交或分享浏览器资料。两个目录有独立的忽略规则，样例仍可跟踪。

[MIT 许可证](LICENSE)
