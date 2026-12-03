# [示例] 备份文件泄露

> 这是一篇示例，用来说明每一段该写什么。正式写题时复制 `writeup.md`，不要复制这篇。

## 基本信息
- 平台：BUUCTF
- 分类：Web
- 难度：入门
- 日期：2026-12-03

## 一句话结论
网站根目录留了 `www.zip`，下载解压后拿到源码和 flag。

## 环境与入口
- 地址：http://example.com
- 入口：首页 `/`
- 现象：一个登录框，标题 Welcome，没有其他功能

## 解题过程
1. 看首页源码，无注释、无隐藏字段
2. 试 `robots.txt` → 404
3. 按备份字典试：`www.zip` → 200，下载成功
4. 解压得到 `index.php`、`flag.php`
5. `flag.php` 的注释里就是 flag

## 关键 payload
```bash
curl -O http://example.com/www.zip
unzip www.zip
```

## 原理
开发者打包备份时把压缩包放在了 web 根目录，Web 服务器把 `.zip` 当静态文件直接返回，没有任何鉴权。

## 踩坑
- 先试了 `backup.zip`、`www.rar`，都没中
- 文件名不能瞎猜，要按字典来

## 迁移
同类还有：`.git/`、`.svn/`、`.DS_Store`、`index.php.bak`、`www.tar.gz`。
