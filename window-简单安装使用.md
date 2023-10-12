## 下载window压缩包

* 进入[Release](https://github.com/tangyoha/telegram_media_downloader/releases)界面

* 点击如图所示的压缩包下载

![a1](https://github.com/tangyoha/telegram_media_downloader/assets/39958403/f046604e-cc21-4a3f-93ac-6fff945c5fd9)


## 创建机器人
与 https://t.me/BotFather 对话
1. 输入 /start
2. 输入 /newbot
3. 输入 你想创建的机器人名称
4. 保存BotToken,替换下一个步骤里面的bot_token

### 配置配置文件
> 这里的api_hash，api_id是可以直接使用的

```yaml
api_hash: 6dc06adcb5961d617c347d7776d2ec76
api_id: 21722171
bot_token: 上一步的填这里，注意删除中文，注意:后面留一个空格
file_formats:
  audio:
  - all
  document:
  - all
  video:
  - all
file_path_prefix:
- chat_title
- media_datetime
media_types:
- audio
- photo
- video
- document
- voice
- video_note
- animation #gif
```

#### 配置代理

如果需要配置代理访问，则需要向config.yaml加入

```yaml
proxy:
  scheme: socks5
  hostname: 代理ip
  port: 代理端口
  username: 代理用户名
  password: 代理密码
```

如果您的代理不需要授权，您可以省略用户名和密码。然后代理将自动启用。

使用步骤2安装的`v2rayN`

根据软件左下角显示的端口可以改为
```yaml
proxy:
  hostname: 127.0.0.1
  port: 10808
  scheme: socks5
```

如果使用的是`clash`默认参数

```yaml
proxy:
  scheme: socks5
  hostname: 127.0.0.1
  port: 7890
```

和之前的拼接一下



```yaml
api_hash: 6dc06adcb5961d617c347d7776d2ec76
api_id: 21722171
bot_token: 上一步的填这里，注意删除中文，注意:后面留一个空格
file_formats:
  audio:
  - all
  document:
  - all
  video:
  - all
file_path_prefix:
- chat_title
- media_datetime
media_types:
- audio
- photo
- video
- document
- voice
- video_note
- animation #gif
proxy:
  scheme: socks5
  hostname: 127.0.0.1
  port: 7890
```

#### 运行程序


1. 运行程序

![image](https://github.com/tangyoha/telegram_media_downloader/assets/39958403/91783292-7a38-49c9-800d-a41884e00a3e)


2. 运行后
>如果运行后没有出现下面这个图的提示，请检查你的代理是否有问题

<img src="https://user-images.githubusercontent.com/39958403/227468189-724c81cf-9f68-43bb-9b63-169b3b595bc2.png" width = "50%" height = "30%" alt="图片名称" align=center />


* 需要输入你的账号 如果是`+86` 的账号

* 需要输入为 `+86 19xxxxxx`

* 输入后回车

* 输入收到的验证码

3. 运行卡住

<img src="https://user-images.githubusercontent.com/39958403/227467338-014c1f03-2cbe-4e8c-9738-ddd6aa264117.jpg" width = "50%" height = "30%" alt="图片名称" align=center />

如果出现这个，说明你的vpn有问题，需要更换`节点`
`pyrogram` 的 `Ping` 默认超时时间为`1s`，如果你的vpn延长很高，请换节点后重试

如果卡住什么都没有则说明你的`代理配置`有问题，需要调整vpn软件的规则，如开启`全局代理`


## 对话你的机器人
输入 /help


## 部分命令
### 下载
```python
# 1.下载普通群组所有消息
/download https://t.me/fkdhlg 1 0

# 2.私密群组(频道) 链接为随便复制一条群组消息链接

# 3.下载从第1条消息开始的所有消息
/download https://t.me/12000000 1 0

# 4.下载从第10条消息开始
/download https://t.me/12000000 10 0

# 5.下载从第10条消息开始,100结束
/download https://t.me/12000000 10 100

# 6.直接下载，直接转发消息给你的机器人

# 7.直接下载单条消息
https://t.me/12000000/1
```
### 转发
> 可转发给任意人
* 1.转发群a到群b
```python
# 全部转发
/forward https://t.me/c/a https://t.me/c/b 1 0
# 转发1-100条
/forward https://t.me/c/a https://t.me/c/b 1 100
# 全部转发，添加过滤条件
/forward https://t.me/c/a https://t.me/c/b 1 0 file_size > 10KB
```
* 2.转发群a到群b