本页面基于开源项目 starlight-noel-3d（MIT License）修改：
https://github.com/liaoxing0220-crypto/starlight-noel-3d

修改内容：
- 默认自动聚成圣诞树、默认「星愿蔷薇」配色、默认飘雪与烟花、祝福语改为自定义
- 新增欢快圣诞音乐（Web Audio 实时合成，无外部音频文件）与音乐开关
- 移除摄像头手势识别与 MediaPipe（不请求摄像头权限，不含第三方遥测）
- 新增环绕圣诞树的拍立得照片。照片经 AES-256-GCM 加密后存放于 p/，解密密钥只存在于分享链接的 #k=... 片段中（片段不会被发送到服务器）。
