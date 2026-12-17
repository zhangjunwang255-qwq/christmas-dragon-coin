# Dragon Coin Shop 圣诞互动拆箱

拖动包裹、滑开封条，再转动圣诞树查看四款藏品。页面支持中英文切换，背景音乐默认静音。

## Railway 部署

1. 在 Railway 创建 **Website**，选择这个 GitHub 仓库和 `main` 分支。
2. 若 Railway 要求指定 **Output directory**，填写 `public`。页面是静态网站，无需构建命令、启动命令或环境变量。
3. 部署完成后打开 Railway 提供的 HTTPS 地址。添加 `?lang=en` 可直接打开英文版，添加 `?lite=1` 可测试 Blender 兼容模式。

[Railway Website 官方文档](https://docs.railway.com/websites)
