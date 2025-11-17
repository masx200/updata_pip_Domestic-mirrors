# pip 国内镜像源一键切换工具

一款基于 Python + PySimpleGUI 开发的可视化工具，帮你一键配置 Windows 系统的 pip 国内镜像源，告别手动修改`pip.ini`的繁琐操作，大幅提升 Python 包下载速度。



🔧 安装依赖
由于工具基于 PySimpleGUI 开发，且其 5.0 及以上版本开始收费，需先安装指定的免费版本依赖：
在命令行（CMD/PowerShell）中执行以下命令：
``` pip install PySimpleGUI==4.60.5```


## 🌟 核心功能



* **可视化操作**：无需记忆命令，通过图形界面（GUI）点选即可完成配置，新手友好。

* **多源覆盖**：内置 9 个国内主流 pip 镜像源，涵盖教育机构、大厂节点，选择灵活。

* **自动配置**：自动识别 Windows 系统的 pip 配置路径（`%APPDATA%/pip`），自动生成 / 覆盖`pip.ini`文件，无需手动找路径。

* **结果反馈**：配置成功 / 失败均有弹窗提示，操作结果清晰可见。

## 📋 支持的镜像源



| 镜像源名称 | 对应 URL                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| ----- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 清华源   | [https://pypi.tun](https://pypi.tuna.tsinghua.edu.cn/simple/)[a.tsi](https://pypi.tuna.tsinghua.edu.cn/simple/)[nghua](https://pypi.tuna.tsinghua.edu.cn/simple/)[.edu](https://pypi.tuna.tsinghua.edu.cn/simple/)[.cn/si](https://pypi.tuna.tsinghua.edu.cn/simple/)[mple/](https://pypi.tuna.tsinghua.edu.cn/simple/)                                                                                                                                                                                     |
| 阿里源   | [https://mirrors.aliy](https://mirrors.aliyun.com/pypi/simple/)[un.co](https://mirrors.aliyun.com/pypi/simple/)[m/pyp](https://mirrors.aliyun.com/pypi/simple/)[i/sim](https://mirrors.aliyun.com/pypi/simple/)[ple/](https://mirrors.aliyun.com/pypi/simple/)                                                                                                                                                                                                                                              |
| 中科大源  | [https://pypi.mirr](https://pypi.mirrors.ustc.edu.cn/simple/)[ors](https://pypi.mirrors.ustc.edu.cn/simple/)[.ustc](https://pypi.mirrors.ustc.edu.cn/simple/)[.edu.cn](https://pypi.mirrors.ustc.edu.cn/simple/)[/simp](https://pypi.mirrors.ustc.edu.cn/simple/)[le/](https://pypi.mirrors.ustc.edu.cn/simple/)                                                                                                                                                                                            |
| 豆瓣源   | [http://pypi.douba](http://pypi.douban.com/simple/)[n.com](http://pypi.douban.com/simple/)[/simp](http://pypi.douban.com/simple/)[le/](http://pypi.douban.com/simple/)                                                                                                                                                                                                                                                                                                                                      |
| 腾讯源   | [http://mirrors.cl](http://mirrors.cloud.tencent.com/pypi/simple)[oud](http://mirrors.cloud.tencent.com/pypi/simple)[.tencen](http://mirrors.cloud.tencent.com/pypi/simple)[t.com](http://mirrors.cloud.tencent.com/pypi/simple)[/pypi](http://mirrors.cloud.tencent.com/pypi/simple)[/simp](http://mirrors.cloud.tencent.com/pypi/simple)[le](http://mirrors.cloud.tencent.com/pypi/simple)                                                                                                                |
| 华为源   | [https://repo.huawe](https://repo.huaweicloud.com/repository/pypi/simple)[iclou](https://repo.huaweicloud.com/repository/pypi/simple)[d.com](https://repo.huaweicloud.com/repository/pypi/simple)[/repo](https://repo.huaweicloud.com/repository/pypi/simple)[sitor](https://repo.huaweicloud.com/repository/pypi/simple)[y/pyp](https://repo.huaweicloud.com/repository/pypi/simple)[i/sim](https://repo.huaweicloud.com/repository/pypi/simple)[ple](https://repo.huaweicloud.com/repository/pypi/simple) |
| 北大源   | [https://mirrors.pku.ed](https://mirrors.pku.edu.cn/pypi/web/simple/)[u.cn/](https://mirrors.pku.edu.cn/pypi/web/simple/)[pypi/](https://mirrors.pku.edu.cn/pypi/web/simple/)[web/s](https://mirrors.pku.edu.cn/pypi/web/simple/)[imple](https://mirrors.pku.edu.cn/pypi/web/simple/)[/](https://mirrors.pku.edu.cn/pypi/web/simple/)                                                                                                                                                                       |
| 哈工大源  | [https://mirrors.hit](https://mirrors.hit.edu.cn/pypi/web/simple/)[.edu](https://mirrors.hit.edu.cn/pypi/web/simple/)[.cn/pyp](https://mirrors.hit.edu.cn/pypi/web/simple/)[i/web](https://mirrors.hit.edu.cn/pypi/web/simple/)[/simp](https://mirrors.hit.edu.cn/pypi/web/simple/)[le/](https://mirrors.hit.edu.cn/pypi/web/simple/)                                                                                                                                                                       |
| 大连东软源 | [https://mirrors.neu](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[soft](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[.edu](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[.cn/pyp](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[i/web](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[/simp](https://mirrors.neusoft.edu.cn/pypi/web/simple/)[le/](https://mirrors.neusoft.edu.cn/pypi/web/simple/)                                                                                        |





1. **获取工具**：从 Gitee 仓库下载工具脚本（默认脚本名可设为`pip_mirror_switch.py`）：

   [仓](https://gitee.com/shenzhiwuyan/updata_pip_Domestic-mirrors)[库地址](https://gitee.com/shenzhiwuyan/updata_pip_Domestic-mirrors)

## 🚀 使用方法


1. **选择镜像源**：在弹出的 GUI 窗口中，点击单选按钮选中目标镜像源（如 “清华源”“阿里源”）。

2. **确认配置**：点击窗口中的 “确定” 按钮，工具将自动完成`pip.ini`文件的生成 / 更新。

3. **查看结果**：

* 配置成功：弹出提示框 “pip 源更新完成 -->XX 镜像源”（XX 为选中的源名称）。

* 未选源：弹出提示框 “至少选择一个源”，需返回重新选择。

## ⚠️ 注意事项



1. **系统限制**：仅支持 Windows 系统（配置路径依赖 Windows 的`%APPDATA%`环境变量）；Linux/Mac 用户需手动修改对应配置文件（Linux：`~/.config/pip/pip.conf`；Mac：`~/.pip/pip.conf`）。

2. **权限问题**：若运行时弹出 “权限不足”“无法写入文件” 等提示，右键点击脚本文件，选择 “以管理员身份运行” 即可解决。

3. **配置覆盖**：工具会直接覆盖已存在的`%APPDATA%/pip/pip.ini`文件，若需保留原有配置，建议先手动备份该文件（复制到其他文件夹）。

4. **源有效性**：若某镜像源暂时不可用（如下载包超时），可重新运行工具切换至其他源（推荐优先选择 “清华源”“阿里源”，稳定性较高）。

5. **Python 环境**：若 CMD 中执行`python`命令提示 “不是内部或外部命令”，需先配置 Python 的系统环境变量（重新安装 Python 时勾选 “Add Python to PATH” 可自动配置）。

## 📄 免责声明



1. 本工具仅用于简化 pip 镜像源的配置操作，不修改 Python 核心文件、系统注册表或其他关键系统环境，无恶意功能。

2. 镜像源的可用性、稳定性由第三方提供方（如清华大学、阿里云等）负责，若源失效 / 卡顿，需联系对应镜像源的维护方，工具作者不承担相关责任。

3. 建议仅从官方 Gitee 仓库下载工具脚本，避免使用未知来源的修改版脚本，以防包含恶意代码。

## 🤝 反馈与贡献



1. **问题反馈**：若使用中遇到 bug（如 GUI 窗口异常、配置后 pip 仍用默认源、弹窗报错等），可通过 Gitee 仓库的 “Issues” 功能提交反馈，提交时建议附带：系统版本（如 Windows 10/11）、Python 版本、报错截图（若有）。

2. **功能贡献**：欢迎 Fork 本仓库进行二次开发（如新增镜像源、支持 Linux/Mac 系统、添加配置备份功能等），开发完成后可提交 Pull Request，审核通过后将合并到主分支。

> （注：文档部分内容可能由 AI 生成）