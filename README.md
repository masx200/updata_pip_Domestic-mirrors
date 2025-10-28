pip 国内镜像源一键切换工具
一款基于 Python + PySimpleGUI 开发的可视化工具，帮你一键配置 Windows 系统的 pip 国内镜像源，告别手动修改pip.ini的繁琐操作，大幅提升 Python 包下载速度。
🌟 核心功能
可视化操作：无需记忆命令，通过图形界面（GUI）点选即可完成配置，新手友好。
多源覆盖：内置 9 个国内主流 pip 镜像源，涵盖教育机构、大厂节点，选择灵活。
自动配置：自动识别 Windows 系统的 pip 配置路径（%APPDATA%/pip），自动生成 / 覆盖pip.ini文件，无需手动找路径。
结果反馈：配置成功 / 失败均有弹窗提示，操作结果清晰可见。
📋 支持的镜像源
镜像源名称
对应 URL
清华源
https://pypi.tuna.tsinghua.edu.cn/simple/
阿里源
https://mirrors.aliyun.com/pypi/simple/
中科大源
https://pypi.mirrors.ustc.edu.cn/simple/
豆瓣源
http://pypi.douban.com/simple/
腾讯源
http://mirrors.cloud.tencent.com/pypi/simple
华为源
https://repo.huaweicloud.com/repository/pypi/simple
北大源
https://mirrors.pku.edu.cn/pypi/web/simple/
哈工大源
https://mirrors.hit.edu.cn/pypi/web/simple/
大连东软源
https://mirrors.neusoft.edu.cn/pypi/web/simple/


获取工具：从 Gitee 仓库下载工具脚本



选择镜像源：在弹出的 GUI 窗口中，点击选中你需要的镜像源（如 “清华源”）。
确认配置：点击 “确定” 按钮，工具会自动生成pip.ini并完成配置。
查看结果：
若配置成功：弹窗提示 “pip 源更新完成 -->XX 镜像源”。
若未选择源：弹窗提示 “至少选择一个源”，需重新选择。
⚠️ 注意事项
系统限制：目前仅支持 Windows 系统（配置路径依赖%APPDATA%环境变量，Linux/Mac 用户需手动修改配置文件）。
权限问题：若弹出 “权限不足” 提示，右键点击脚本，选择 “以管理员身份运行” 即可。
配置覆盖：工具会直接覆盖已有的pip.ini文件（若存在），若需保留原配置，建议先备份%APPDATA%/pip/pip.ini。
源有效性：若某镜像源暂时不可用，可重新运行工具切换至其他源（如清华源、阿里源稳定性较高，优先推荐）。
📄 免责声明
本工具仅用于简化 pip 镜像源配置操作，不修改 Python 核心文件或系统环境。
镜像源的可用性由第三方提供方决定，若源失效请联系对应镜像源维护方，工具作者不承担相关责任。
建议仅从官方仓库（Gitee 链接）下载工具，避免使用未知来源的脚本，以防安全风险。
🤝 反馈与贡献
若使用中遇到 bug（如弹窗异常、配置失败），或需要新增镜像源，可通过 Gitee 仓库的 “Issues” 功能提交反馈，也欢迎 Fork 仓库进行二次开发。
要不要我帮你补充一份Windows 系统下的手动配置对比指南？可以直观展示用工具 vs 手动改文件的步骤差异，方便用户理解工具的优势。