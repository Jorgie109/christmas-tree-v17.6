# 照片槽位使用说明

把照片命名为 `1.jpg` ~ `4.jpg` 放进这个文件夹，页面上的树会自动换成你的照片。

- 横图竖图都可以，页面会按原比例显示（不会裁人），长边 640 以上，单张建议小于 300 KB
- 支持 `1.jpg` / `1.png` / `1.jpeg`，按这个顺序优先
- 只放 1 ~ 3 张也可以，没放的槽位会自动显示内置的圣诞占位图以维持树下照片墙的观感
- 替换后页面会自动按顺序读取，无需改任何代码

## 在 GitHub 网页上传（不用命令行）

1. 打开仓库 `Jorgie109/christmas-tree-v17.6`
2. 进入 `assets/photos/`
3. 点右上 **Add file → Upload files**
4. 把照片拖进去，文件名改成 `1.jpg`、`2.jpg` …（大小写要一致）
5. 点 **Commit changes**，等 1–2 分钟 Pages 自动更新

## 本地替换

```bash
cp ~/我的照片1.jpg assets/photos/1.jpg
git add assets/photos && git commit -m "update photos" && git push
```
