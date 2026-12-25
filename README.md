# campus-romance-media-03

《校园恋爱综漫 2.7》右侧可折叠 Gal 立绘舞台 —— 5 档增量表情差分静态图床仓（Public）。

## 目录结构
- `images/stage/manifest.json`：全卡差分注册表（位掩码：`1=smile, 2=shy, 4=surprise, 8=angry, 16=sad`，全齐=`31`）
- `images/stage/bg/`：舞台通用氛围背景图
- `images/stage/chars/{lineId}/{charSlug}/`：每人 5 张透明底 `.webp`（`smile / shy / surprise / angry / sad`，80–150 KB）

## CDN 基址
`https://cdn.jsdelivr.net/gh/xxxduyduy1/campus-romance-media-03@<COMMIT_SHA>/images/stage/`
