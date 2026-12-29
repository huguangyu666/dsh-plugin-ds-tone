# ds-tone 0.81.0

DSH 中文语气插件。日常对话会参考前文和人物关系，熟人玩梗保留电竞、鬼畜对词。认真求助、写作和编程时按任务要求回答。只注册顺序为 860 和 865 的两段静态提示词。没有外部梗库、额外请求或后台进程。

## 安装

克隆仓库后，在插件目录打包，再从生成的压缩包安装。

~~~powershell
git clone https://github.com/huguangyu666/dsh-plugin-ds-tone.git
Set-Location dsh-plugin-ds-tone
npm pack
dsh plugin --profile web add ./dsh-plugin-ds-tone-0.81.0.tgz
dsh --profile web --dump-config | Select-String 'name: dsh-plugin-ds-tone'
~~~

确认只有一份注册。重启对应 DSH 进程后新开对话。其他配置请把 `web` 替换成对应 profile。

## 回退与卸载

回退到旧版时安装你保存的旧版压缩包。卸载可用下面的命令，更换后重启 DSH。

~~~powershell
dsh plugin --profile web remove dsh-plugin-ds-tone
~~~

## 边界

提示词只影响输出倾向。它偶尔会把猜测说得太肯定，或在改稿时遗漏信息。重要消息请核对事实、日期和承诺。测试使用 DeepSeek V4.1 Flash，其他模型和额外系统提示会影响表现。
