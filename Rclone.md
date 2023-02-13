#### first change your `config.yaml`
```
upload_drive:
    enable_upload_file: true
```

#### install rclone
you can install rclone in [https://rclone.org/downloads/](https://rclone.org/downloads/)

#### Google Drvie
**note**: If you don't have access to the Google Drive console, then you should set the proxy before calling any rclone commands
* in window
```
set https_proxy=https://127.0.0.1:your_port
```
* in linux
```
export https_proxy=https://127.0.0.1:your_port
```

**Check this youtube video (not mine, credits to author):** 
<p><a href="https://www.youtube.com/watch?v=Sp9lG_BYlSg"> <img src="https://img.shields.io/badge/See%20Video-black?style=for-the-badge&logo=YouTube" width="160""/></a></p>