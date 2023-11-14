## 简介

**MIUI Task** 是一个适用于 社区4.0 自动完成 KPI 任务的脚本


## 使用方法

脚本在首次执行后将自动生成相应的配置文件供用户配置，执行过后配置文件为脚本所在目录下的 `data/config.yaml`  
您也可以自行按照下方配置文件样例进行配置后放入对应目录后使用  
请务必在正确配置后开始使用，与配置有关的部分请参照 [配置文件](#配置文件)

### 手动执行
1. 安装依赖  
    `pip install -r requirements.txt`  
2. 执行  
    `python miuitask.py`

**注意**：确保当前安装的 Python 版本 >= 3.8

### Docker
1. 拉取镜像  
    `docker pull o1si/miui-auto-tasks:latest`
2. 编辑 `config.yaml` 配置文件，挂载到容器 `/srv/config.yaml` 并运行  
    2.1 若使用 `config.env` 作为配置文件，需要挂载到容器 `/srv/config.env`
```
docker run -d \
-v /path/to/config.yaml:/srv/data/config.yaml \
o1si/miui-auto-tasks:latest
```
**注意**：默认将于每天 04:00 进行签到  

**定时任务**  
若有自定义执行时间的需求，创建一个 LINUX `crontab` 文件，其格式为  
`* * * * * python /srv/miuitask.py`

创建 Docker 容器时挂载到容器路径 `/var/spool/cron/crontabs/root`

``` Docker
docker run -d \
-v /path/to/config.yaml:/srv/config.yaml \
-v /path/to/crontab:/var/spool/cron/crontabs/root \
o1si/miui-auto-tasks:latest
```

**Crontab 在线工具**
- [crontab guru](https://crontab.guru/)

### 青龙面板
1. 确保你已安装并配置好[青龙面板](https://github.com/whyour/qinglong)  

2. 在青龙面板的`订阅管理`中点击 `新建订阅` ，将下方命令参数复制到新建订阅窗口的 `名称` 中后手动设置定时规则，指定类型为 `interval` `每 1 天` 后点击确定，然后运行订阅并禁用订阅的自动运行，如不禁用将导致配置文件被覆盖。

```
ql repo https://github.com/0-8-4/miui-auto-tasks.git miuitask|firstrun utils|init utils|config master py|yaml|sh
```

3. 在青龙面板的`定时任务`中运行名称为 `MIUI-Auto-Task 环境配置` 的任务，查看日志检查确定成功后即可**禁用**然后进行下一步

4. 在青龙面板的`脚本管理`中点击 `0-8-4_miui-auto-tasks_master` 文件夹，选中位于 `data` 下的 `config.yaml` 文件，参照本Wiki的配置文件释义进行编辑并保存

5. 在青龙面板的`定时任务`中运行名称为 `MIUI-Auto-Task` 的任务，查看日志检查确定成功运行即可

## 配置文件
**MIUI Task** 从 v1.4 开始采用 [YAML](https://yaml.org/) 作为默认配置文件，自 v1.6 开始不再兼容旧版的 `config.env` 配置文件

`config.yaml` 支持为多账号进行配置，可根据以下配置文档进行配置。

默认配置文件的结构如下：  
``` YAML
accounts:
-   uid: '<string>'
    password: <string>
    cookies: <string>
    user_agent: <string>
    Check_In: <bool>
    Browse_User_Page: <bool>
    Browse_Post: <bool>
    Thumb_Up: <bool>
    Browse_Special_Page: <bool>
    Board_Follow: <bool>
    carrot_pull: <bool>
ONEPUSH:
    notifier: <string>
    params:
        title: <string>
        sctkey: <string>

```

选项含义：
- uid  
  账户ID，并非账户用户名或手机号
- password  
  账户的密码，也可以是其 MD5 哈希
- cookies  
  账户的Cookie，可以自己手动抓取填写，也可以由程序在登陆后获取
- user_agent  
  登录小米账户的浏览器 User-Agent  
  可用此 [工具](https://tool.chinaz.com/useragent) 查看当前浏览器的 User-Agent  
- Check_In  
  社区成长值签到，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- Browse_User_Page  
  社区浏览个人主页10秒，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- Browse_Post  
  社区浏览帖子10秒，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- Thumb_Up  
  点赞帖子，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- Browse_Special_Page  
  社区在活动期间可能会出现限时的“浏览指定专题页”任务，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- Board_Follow  
  社区可能会出现限时的“加入圈子”任务，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- carrot_pull  
  社区拔萝卜，启用功能意味着你愿意自行承担相关风险。如需启用，将 `false` 改为 `true`
- ONEPUSH  
  推送相关配置，详情请见 [推送参数](#推送参数)

**注意**：一般情况下，本脚本只会执行登录账号和社区的基本操作。根据社区相关规定，使用脚本功能有可能导致封号

若要为多个小米账号进行配置，参考以下配置：  
``` YAML
accounts:
    # 账号 1
  - uid: 100000
    password: abc123
    cookies: aabbcc123456
    user-agent: 'Mozilla/5.0 (Android 11; Mobile; rv:95.0) Gecko/95.0 Firefox/95.0'
    check-in: false
    browse-user-page: false
    browse-post: false
    thumb-up: false
    browse-specialpage: false
    board-follow: false
    carrot-pull: false
    # 账号 2
  - uid: 100001
    password: abc123
    cookies: aabbcc123456
    user-agent: 'Mozilla/5.0 (Android 11; Mobile; rv:95.0) Gecko/95.0 Firefox/95.0'
    check-in: false
    browse-user-page: false
    browse-post: false
    thumb-up: false
    browse-specialpage: false
    board-follow: false
    carrot-pull: false
```

### 推送参数
推送基于onepush

推送名称 / notifier: bark

参数大全 / params: {'required': ['key'], 'optional': ['title', 'sound', 'isarchive', 'icon', 'group', 'url', 'copy', 'autocopy']}

推送名称 / notifier: custom

参数大全 / params: {'required': ['url'], 'optional': ['method', 'datatype', 'data']}

推送名称 / notifier: dingtalk

参数大全 / params: {'required': ['token'], 'optional': ['title', 'secret', 'markdown']}

推送名称 / notifier: discord

参数大全 / params: {'required': ['webhook'], 'optional': ['title', 'username', 'avatar_url', 'color']}

推送名称 / notifier: pushplus

参数大全 / params: {'required': ['token'], 'optional': ['title', 'topic', 'markdown']}

推送名称 / notifier: qmsg

参数大全 / params: {'required': ['key'], 'optional': ['title', 'mode', 'qq']}

推送名称 / notifier: serverchan

参数大全 / params: {'required': ['sckey', 'title'], 'optional': []}

推送名称 / notifier: serverchanturbo

参数大全 / params: {'required': ['sctkey', 'title'], 'optional': ['channel', 'openid']}

推送名称 / notifier: telegram

参数大全 / params: {'required': ['token', 'userid'], 'optional': ['title', 'api_url']}

推送名称 / notifier: wechatworkapp

参数大全 / params: {'required': ['corpid', 'corpsecret', 'agentid'], 'optional': ['title', 'touser', 'markdown']}

推送名称 / notifier: wechatworkbot

参数大全 / params: {'required': ['key'], 'optional': ['title', 'markdown']}

required为必填参数，optional为选填参数   

配置参考：
``` YAML
ONEPUSH:
    notifier: telegram
    params:
      title:
      markdown: false
      token: 123456789:XXXXXXXXXXXXXXXXXXXXXXXX
      userid: 114514
```
``` YAML
ONEPUSH:
    notifier: pushplus
    params:
      title:
      token: XXXXXXXXXXXXXXXXXXXXXXXX
      markdown: false
```
``` YAML
ONEPUSH:
    notifier: serverchanturbo
    params:
        title: 
        sctkey: XXXXXXXXXXXXXXXXXXXXXXXX
```

## License
``` LICENSE
MIT License

Copyright (c) 2021 東雲研究所

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```