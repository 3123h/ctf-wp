- 平台：new star
- 分类：Web
- 难度：简单
- 日期：26/12/3

## dirseach信息搜集
![alt text](image.png)
1.使用dirseach扫描，发现并没有接口。
2.再单独扫描常见高危端口发现两个入口www.zip和robots.txt
3.

## 踩坑
使用dirseach只用了-u，没有用-e单独扫描www后缀。

## 迁移
1、crul.exe扫描防止软404
（curl.exe -I）
2、扫描时加 -e(替换%EXT%) -f(每个词追加后缀) -r N（递归N层）