MyMoney 手机安装包（安卓 / iPhone 通用）
==========================================

这是一个网页应用（PWA）。手机不能直接安装 zip 文件。
请先解压，再把文件夹放到一个网站空间（需要 HTTPS），或者用下面的方法在本机试运行。
然后在手机浏览器里打开网址，添加到主屏幕，就会像 App 一样使用，离线也能用。

一、iPhone（Safari）
1. 用 Safari 打开应用的网址（必须是 https:// 或 localhost）。
2. 点底部的“分享”按钮。
3. 选择“添加到主屏幕”，再点“添加”。
4. 主屏幕会出现 MyMoney 图标，点开即可全屏使用。

二、安卓（Chrome / Edge）
1. 用 Chrome 打开应用的网址。
2. 点右上角菜单，选择“安装应用”或“添加到主屏幕”。
3. 确认后，主屏幕会出现 MyMoney 图标。

三、本机试运行（电脑上）
- 需要安装 Bun（https://bun.sh）。
- 在解压后的文件夹里运行： bun tools/serve.js
- 电脑浏览器打开： http://127.0.0.1:48123
- iPhone / 安卓和电脑在同一个 Wi-Fi 时，可用电脑的局域网 IP 访问（端口 48123）。
  注意：手机访问 http:// 局域网地址时，部分浏览器不能安装或离线缓存，正式使用请放到 HTTPS 网站。

四、文件说明
- index.html            主程序（收入、支出、预算、债务、报表等）
- manifest.json         应用名称、图标、全屏显示设置
- sw.js                 离线缓存（Service Worker）
- vendor/chart.umd.min.js  图表库（已内置，离线可用）
- icons/                应用图标（192、512、maskable）
- tools/serve.js        本机测试用的小服务器
- tools/README-手机安装说明.txt  本文件

数据保存在浏览器本地（localStorage）。清除浏览器数据会丢失记录，请定期在应用内导出备份。

五、上传到网站空间
把解压后的 index.html、manifest.json、sw.js、vendor/、icons/ 放到网站根目录即可。
不需要数据库，不需要后台。
