# 🎄 互动圣诞树 · Interactive Christmas Tree

一个单文件（`index.html`）实现的 3D 互动圣诞树：把照片挂在发光的粒子圣诞树上，可旋转缩放、点开看大图、放烟花，还支持摄像头手势控制。无构建、无后端、纯静态，丢到任意 HTTPS 服务器就能用。

**在线示例：<https://wenxixixi-miao.github.io/interactive-christmas-tree/>**

![互动圣诞树预览](./docs/preview.jpg)

> 手机建议用系统浏览器（Safari / Chrome）打开；手势控制需要 HTTPS 并授权摄像头。

## 功能

- **3D 圣诞树**：Three.js 粒子圣诞树，顶部星星、彩球、礼物盒、飘雪、极光夜空
- **照片挂树**：照片以拍立得卡片形式挂在树上，点击打开大图，可左右切换
- **多模式**：圣诞树 / 星河散落 / 照片画廊；可一键放烟花、回放开场动画、自动旋转、重置视角
- **手势控制**：MediaPipe Hands（本地 WebAssembly 推理）——握拳聚树、张掌旋转、捏合看照片、三指放烟花；摄像头画面只在浏览器本地处理，不上传
- **背景音乐**：Web Audio 实时合成的铃声音乐（默认关闭，可点按钮打开 / 切歌）
- **保存海报**：把当前画面导出为 PNG
- **开场加载门**：资源加载完成、进度到 100% 后才开门进入
- **移动端适配**：触控旋转、双指缩放、深色玻璃质感 UI

## 本地运行

必须有 HTTPS 或 localhost，摄像头相关的 API 才会被浏览器开放：

```bash
python3 -m http.server 8080
# 然后打开 http://localhost:8080
```

也可以直接双开 `index.html`，但 `file://` 下浏览器会限制部分能力（建议用上面的本地 HTTP 服务）。

## 换成自己的照片

1. 把照片放到 `photos/` 目录（建议压缩到每张 200KB 以内，或转成 WebP）；
2. 在 `index.html` 里搜 `SERVER_PHOTOS`，把自己的照片按下面格式填进去：

```js
const SERVER_PHOTOS = [
  { url: './photos/01.webp', caption: '初雪', meta: '2026-12-01' },
  { url: './photos/02.webp', caption: '暖灯微光', meta: '2026-12-02' },
];
```

留空（`[]`）时会自动使用内置的 16 张示例拍立得。

## 部署（nginx 静态站）

把整个目录（`index.html`、`libs/`、`photos/`）丢到站点根目录即可。手势模型的 wasm 比较大，建议开 gzip 预压缩和长缓存：

```nginx
server {
    listen 443 ssl;
    server_name example.com;
    root /var/www/christmas-tree;

    # 想用摄像头/手势必须配 HTTPS，证书自行申请
    ssl_certificate     /etc/nginx/ssl/fullchain.pem;
    ssl_certificate_key /etc/nginx/ssl/privkey.pem;

    gzip on;
    gzip_static on;
    gzip_types text/css application/javascript application/json image/svg+xml application/wasm application/octet-stream;

    location /libs/ {
        expires 30d;
        add_header Cache-Control "public, max-age=2592000, immutable";
    }

    location = /index.html {
        add_header Cache-Control "no-cache";
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

- 可选：对 `libs/mediapipe/` 里的 `.wasm`、`.data`、`.tflite` 执行 `gzip -9 -k` 生成同名 `.gz`，配合 `gzip_static on` 能明显缩小首次下载体积。
- 手势模型文件合计约 24MB（其中 lite 模型 + SIMD wasm + 资源包约 12MB，首次点「手势控制」时下载）。页面会在这之前空闲时后台预热，模型走浏览器缓存。

## 目录结构

```
index.html                 # 整个应用：HTML + CSS + JS 全部内联
libs/
  three.min.js             # Three.js r128
  mediapipe/               # MediaPipe Hands 的 JS / wasm / tflite 模型（手势控制用）
photos/                    # 你自己的照片（本仓库不带示例照片）
```

## 用到的开源库

- [Three.js](https://threejs.org/) r128 — MIT
- [MediaPipe Hands](https://developers.google.com/mediapipe/solutions/vision/hand_landmarker) — Apache-2.0

## License

[MIT](./LICENSE)
