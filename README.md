# 《列传》· 中国历史人物志（附「詩史特輯」）

一期一人，按朝代归档的中国历史人物志期刊；第 62 期起辟「詩史特輯」——以名篇诗句为纲引出正史，诗与史合者以史证诗，不合者逐处标明诗家言。全部为**单文件 HTML**（插画、地图全部 base64 内嵌），
可离线打开、可打印成 PDF，**不依赖任何 CDN 或外链资源**。

线上站点：**http://139.196.5.123/history-magazine/**
本仓库即线上站点的**唯一源**：仓库根目录 = 站点根目录。

---

## 目录结构

```
.
├── index.html                  ← 刊库首页（按朝代分类 + 分页，内嵌各期封面缩略图）
├── _home.tpl.html              ← 刊库首页外壳 + 渲染脚本（占位符 5 个，便于日后直接改壳）
├── <主题>-<期号>/
│   └── index.html              ← 单期（整期一个文件，含全部插画与地图）
└── .github/workflows/deploy.yml ← CI/CD：push 即上线
```

期号从 `1` 起，不补零；`slug` 用英文，格式 `<主题>-<期号>`。

## 已出期数

| 期 | 辑题 | 人物 | 朝代 | slug |
|---|---|---|---|---|
| 01 | 太和 | 元宏 | 北朝 · 北魏 | `beiwei-taihe-1` |
| 02 | 气吞万里 | 刘裕 | 南朝 · 刘宋 | `nanchao-liusong-2` |
| 03 | 元嘉 | 刘义隆 | 南朝 · 刘宋 | `liuyilong-yuanjia-3` |
| 04 | 台城 | 萧衍 | 南朝 · 南梁 | `liangwu-xiaoyan-4` |
| 05 | 沧海 | 曹操 | 东汉末 · 曹魏 | `caocao-canghai-5` |
| 06 | 宣和 | 赵佶 | 北宋 | `songhuizong-xuanhe-6` |
| 07 | 昭烈 | 刘备 | 三国 · 蜀汉 | `liubei-zhaolie-7` |
| 08 | 河阴 | 尔朱荣 | 北朝 · 北魏 | `erzhu-heyin-8` |
| 09 | 轮台 | 刘彻 | 西汉 | `hanwudi-luntai-9` |
| 10 | 烏臺 | 苏轼 | 北宋 | `sushi-wutai-10` |
| 11 | 藍關 | 韩愈 | 唐 | `hanyu-languan-11` |
| 12 | 沙丘 | 秦始皇 | 秦 | `shihuang-shaqiu-12` |
| 13 | 朱仙 | 岳飞 | 南宋 | `yuefei-zhuxian-13` |
| 14 | 考成 | 张居正 | 明 | `zhangjuzheng-kaocheng-14` |
| 15 | 虎门 | 林则徐 | 清 | `linzexu-humen-15` |
| 16 | 開皇 | 杨坚 | 隋 | `yangjian-kaihuang-16` |
| 17 | 東山 | 谢安 | 东晋 | `xiean-dongshan-17` |
| 18 | 汨羅 | 屈原 | 战国 · 楚 | `quyuan-miluo-18` |
| 19 | 昆陽 | 刘秀 | 东汉 | `liuxiu-kunyang-19` |
| 20 | 捫蝨 | 王猛 | 十六国 · 前秦 | `wangmeng-menshi-20` |
| 21 | 顯德 | 柴荣 | 五代 · 后周 | `chairong-xiande-21` |
| 22 | 輕重 | 管仲 | 春秋 · 齐 | `guanzhong-qingzhong-22` |
| 23 | 墮淚 | 羊祜 | 西晋 | `yanghu-duolei-23` |
| 24 | 大都 | 忽必烈 | 元 | `hubilie-dadu-24` |
| 25 | 符命 | 王莽 | 新 | `wangmang-fuming-25` |
| 26 | 江東 | 孙权 | 三国 · 东吴 | `sunquan-jiangdong-26` |
| 27 | 澶淵 | 萧绰 | 辽 | `xiaochuo-chanyuan-27` |
| 28 | 月明 | 李煜 | 十国 · 南唐 | `liyu-yueming-28` |
| 29 | 賀蘭 | 李元昊 | 西夏 | `liyuanhao-helan-29` |
| 30 | 出河 | 完颜阿骨打 | 金 | `aguda-chuhe-30` |
| 31 | 制禮 | 周公旦 | 西周 | `zhougong-zhili-31` |
| 32 | 垓下 | 項羽 | 秦末 · 西楚 | `xiangyu-gaixia-32` |
| 33 | 玉壁 | 高欢 | 北朝 · 东魏 | `gaohuan-yubi-33` |
| 34 | 沙苑 | 宇文泰 | 北朝 · 西魏 | `yuwentai-shayuan-34` |
| 35 | 石頭 | 陈霸先 | 南朝 · 陈 | `chenbaxian-shitou-35` |
| 36 | 入陣 | 高长恭 | 北朝 · 北齐 | `gaochanggong-ruzhen-36` |
| 37 | 三矢 | 李存勖 | 五代 · 后唐 | `licunxu-sanchi-37` |
| 38 | 胡服 | 赵武灵王 | 战国 · 赵 | `zhaowulingwang-hufu-38` |
| 39 | 則聖 | 武则天 | 唐 · 武周 | `wuzetian-zesheng-39` |
| 40 | 徙木 | 商鞅 | 战国 · 秦 | `shangyang-ximu-40` |
| 41 | 平齊 | 宇文邕 | 北朝 · 北周 | `yuwenyong-pingqi-41` |
| 42 | 會稽 | 勾践 | 春秋 · 越 | `goujian-huiji-42` |
| 43 | 高平 | 司马懿 | 三国 · 曹魏 | `simayi-gaoping-43` |
| 44 | 踐土 | 重耳 | 春秋 · 晋 | `chonger-jiantu-44` |
| 45 | 襄國 | 石勒 | 十六国 · 后赵 | `shile-xiangguo-45` |
| 46 | 參合 | 慕容垂 | 十六国 · 后燕 | `murongchui-canhe-46` |
| 47 | 陌上 | 錢鏐 | 十国 · 吴越 | `qianliu-moshang-47` |
| 48 | 鹿臺 | 帝辛 | 商 | `dixin-lutai-48` |
| 49 | 竊符 | 魏无忌 | 战国 · 魏 | `xinlingjun-qiefu-49` |
| 50 | 白馬 | 朱温 | 五代 · 后梁 | `zhuwen-baima-50` |
| 51 | 建元 | 萧道成 | 南朝 · 齐 | `xiaodaocheng-jianyuan-51` |
| 52 | 昭關 | 伍子胥 | 春秋 · 吴 | `wuzixu-zhaoguan-52` |
| 53 | 燕雲 | 石敬瑭 | 五代 · 后晋 | `shijingtang-yanyun-53` |
| 54 | 鑄刑 | 子产 | 春秋 · 郑 | `zichan-zhuxing-54` |
| 55 | 拔齊 | 乐毅 | 战国 · 燕 | `yueyi-baqi-55` |
| 56 | 泓水 | 宋襄公 | 春秋 · 宋 | `songxianggong-hongshui-56` |
| 57 | 馬陵 | 孙膑 | 战国 · 齐 | `sunbin-maling-57` |
| 58 | 鹿耳 | 郑成功 | 南明 | `zhengchenggong-luer-58` |
| 59 | 獲麟 | 孔子 | 春秋 · 鲁 | `kongzi-huolin-59` |
| 60 | 問鼎 | 楚庄王 | 春秋 · 楚 | `chuzhuangwang-wending-60` |
| 61 | 甲申 | 李自成 | 明末 · 大顺 | `lizicheng-jiashen-61` |
| 62 | 長恨歌 | 白居易詩 | 唐 | `bai-juyi-changhenge-62` |

> 共 **62 期 / 58 个朝代**（商、西周、春秋 · 郑、春秋 · 齐、春秋 · 宋、春秋 · 鲁、春秋 · 楚、春秋 · 晋、春秋 · 吴、春秋 · 越、战国 · 楚、战国 · 赵、战国 · 魏、战国 · 燕、战国 · 齐、战国 · 秦、秦、秦末 · 西楚、西汉、新、东汉、东汉末 · 曹魏、三国 · 曹魏、三国 · 蜀汉、三国 · 东吴、西晋、东晋、十六国 · 后赵、十六国 · 前秦、十六国 · 后燕、北朝 · 北魏、南朝 · 刘宋、南朝 · 齐、南朝 · 南梁、北朝 · 东魏、北朝 · 西魏、北朝 · 北齐、北朝 · 北周、南朝 · 陈、隋、唐、唐 · 武周、五代 · 后梁、十国 · 吴越、辽、五代 · 后唐、五代 · 后晋、十国 · 南唐、五代 · 后周、北宋、西夏、金、南宋、元、明、清、明末 · 大顺、南明），
> 首页每页 3 期，共 21 页（62 = 3×20 + 2，末页 2 期：明末 · 大顺 / 南明）。

---

## 发布方式（CI/CD）

**不要手动 scp 上传。** 把改动 push 到 `main` 即可，GitHub Actions 会自动完成整条链路：

```
push 到 main
   ↓
配置 SSH（私钥来自仓库 Secrets）
   ↓
上传前先在服务器端 tar 备份到 /root/hm-backup/
   ↓
tar 管道上传到 /usr/share/nginx/html/history-magazine/
   ↓
服务器端 sha1sum 逐文件比对（本地 ≠ 线上则整个 job 失败）
   ↓
公网 curl 实测 HTTP 状态码
```

### 必须配置的 Secrets

| 名字 | 说明 |
|---|---|
| `DEPLOY_SSH_KEY` | 部署用 SSH 私钥（OpenSSH 格式，ed25519） |
| `DEPLOY_HOST` | 服务器 IP / 域名 |
| `DEPLOY_USER` | 登录用户 |
| `DEPLOY_PATH` | 站点根目录绝对路径 |

对应的**公钥**需加到服务器 `~/.ssh/authorized_keys`。密钥专用（`github-actions-deploy@liezhuan`），
不要复用个人登录密钥，便于随时吊销。

### 手动触发

`Actions` → `Deploy 到 ali-claw` → `Run workflow`（`workflow_dispatch`）。

---

## 新增一期的流程

1. 本地生成单期工程 → 产出 `index.html` 单文件 + 封面缩略图；
2. 把单期放进 `<slug>/index.html`；
3. 重跑刊库首页生成脚本（按朝代分组、排序、分页全自动）；
4. `git add -A && git commit -m "第 11 期《XX》· XXX" && git push`；
5. 等 Actions 变绿 —— sha1 比对不过就是红的。

## 校验哲学

- **不信上传工具的退出码**（`scp` 曾静默失败、`tar` 管道也可能只传一半），只信**服务器端算出来的 sha1**；
- **备份永远在上传之前**，且备份文件留在服务器 `/root/hm-backup/`；
- 部署失败**不写摘要**，宁可红着让人看见，也不要"看起来成功"。

## 许可

内容为历史科普写作，插画为 AI 生成。代码与页面结构可自由参考。
