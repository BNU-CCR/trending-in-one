# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-30 23:14:07

<!-- END ZHIHUCOOKIE -->

## 相关项目

- [知乎热门视频](https://github.com/justjavac/zhihu-trending-hot-video)
- [知乎热搜榜](https://github.com/justjavac/zhihu-trending-top-search)
- [知乎热门话题](https://github.com/justjavac/zhihu-trending-hot-questions)
- [微博热搜榜](https://github.com/justjavac/weibo-trending-hot-search)

## 知乎 Cookie 维护

知乎热榜接口自 2025-05 起要求登录态，抓取依赖有效的 `z_c0` 会话 cookie。cookie 保存在 GitHub Actions Secret
`ZHIHU_COOKIE` 中（不写入代码库）。本仓库每小时抓取时都会自动检测 cookie 有效性，并在此 README 顶部显示状态：

- `✅ 有效` —— 热榜数据正常抓取；
- `❌ 已失效` —— 需要重新扫码获取新 cookie。

**刷新步骤**（每次 cookie 失效时执行一次）：

```bash
# 1. 扫码登录并验证新 cookie
deno run -A scripts/refresh-zhihu-cookie.ts

# 2. 把新 cookie 更新到仓库 Secret
gh secret set ZHIHU_COOKIE -R nateafish/trending-in-one \
  --body "$(cat /tmp/zhihu_new_cookie.txt)"

# 3. 手动触发一次抓取，验证 README 顶部状态变为 ✅
gh workflow run "zhihu-questions update" -R nateafish/trending-in-one
```

首次使用需安装 playwright 浏览器：`npx playwright install chromium`。

## 今日头条热搜

<!-- BEGIN TOUTIAO -->
<!-- 最后更新时间 Thu Dec 31 2026 01:57:02 GMT+0800 (China Standard Time) -->

1. [女子查出肺结节未复查2年后确诊肺癌](https://so.toutiao.com/search?keyword=女子查出肺结节未复查2年后确诊肺癌)
1. [人社部明确2027年工资发放要求](https://so.toutiao.com/search?keyword=人社部明确2027年工资发放要求)
1. [2026中国经济激活“大”的潜能](https://so.toutiao.com/search?keyword=2026中国经济激活“大”的潜能)
1. [金正恩：朝中关系发展目标“5个最”](https://so.toutiao.com/search?keyword=金正恩：朝中关系发展目标“5个最”)
1. [多国提醒民众备现金意味着什么](https://so.toutiao.com/search?keyword=多国提醒民众备现金意味着什么)
1. [优质蛋白食物第一名是什么](https://so.toutiao.com/search?keyword=优质蛋白食物第一名是什么)
1. [社保参保缴费的5个误区](https://so.toutiao.com/search?keyword=社保参保缴费的5个误区)
1. [洪磊任外交部副部长](https://so.toutiao.com/search?keyword=洪磊任外交部副部长)
1. [上海奉贤区发生2.0级地震](https://so.toutiao.com/search?keyword=上海奉贤区发生2.0级地震)
1. [AI黑客掀起“抢钱风暴”](https://so.toutiao.com/search?keyword=AI黑客掀起“抢钱风暴”)
1. [“湖南耒阳供水注入有害物质”系谣言](https://so.toutiao.com/search?keyword=“湖南耒阳供水注入有害物质”系谣言)
1. [明星集体卖惨为何公众不买账](https://so.toutiao.com/search?keyword=明星集体卖惨为何公众不买账)
1. [特朗普抱怨自己做什么都得不到认可](https://so.toutiao.com/search?keyword=特朗普抱怨自己做什么都得不到认可)
1. [英国对美动武公开说不](https://so.toutiao.com/search?keyword=英国对美动武公开说不)
1. [央视跨年晚会阵容公布](https://so.toutiao.com/search?keyword=央视跨年晚会阵容公布)
1. [新人在海底捞花2.2万办40桌婚宴](https://so.toutiao.com/search?keyword=新人在海底捞花2.2万办40桌婚宴)
1. [中国第三个800公里地铁城市来了](https://so.toutiao.com/search?keyword=中国第三个800公里地铁城市来了)
1. [福建省纪委原书记魏晓奎被查](https://so.toutiao.com/search?keyword=福建省纪委原书记魏晓奎被查)
1. [金正恩以最强烈措辞谴责美国](https://so.toutiao.com/search?keyword=金正恩以最强烈措辞谴责美国)
1. [兰州监狱服刑者被打后死亡案终审落槌](https://so.toutiao.com/search?keyword=兰州监狱服刑者被打后死亡案终审落槌)
1. [超强厄尔尼诺已进入峰值状态](https://so.toutiao.com/search?keyword=超强厄尔尼诺已进入峰值状态)
1. [多人对追梦和浓眉的交易回应](https://so.toutiao.com/search?keyword=多人对追梦和浓眉的交易回应)
1. [多国提醒民众备些现金](https://so.toutiao.com/search?keyword=多国提醒民众备些现金)
1. [BBA还能降多少](https://so.toutiao.com/search?keyword=BBA还能降多少)
1. [婚前隐瞒患双相情感障碍 婚姻被撤销](https://so.toutiao.com/search?keyword=婚前隐瞒患双相情感障碍%20婚姻被撤销)
1. [渐冻症患者参加新药试验后病情改善](https://so.toutiao.com/search?keyword=渐冻症患者参加新药试验后病情改善)
1. [台军两架F-16在美相撞损失有多大](https://so.toutiao.com/search?keyword=台军两架F-16在美相撞损失有多大)
1. [伊朗喊话向美国复仇](https://so.toutiao.com/search?keyword=伊朗喊话向美国复仇)
1. [美祭出芯片维修禁令有何影响](https://so.toutiao.com/search?keyword=美祭出芯片维修禁令有何影响)
1. [金正恩：日本已成为东北亚和平毒瘤](https://so.toutiao.com/search?keyword=金正恩：日本已成为东北亚和平毒瘤)
1. [蔡磊：曾痛苦到盼望昏迷](https://so.toutiao.com/search?keyword=蔡磊：曾痛苦到盼望昏迷)
1. [刘浩存方否认与王安宇恋情](https://so.toutiao.com/search?keyword=刘浩存方否认与王安宇恋情)
1. [美团外卖淘宝闪购分别被罚200万](https://so.toutiao.com/search?keyword=美团外卖淘宝闪购分别被罚200万)
1. [婚礼怎么操办不妨新人说了算](https://so.toutiao.com/search?keyword=婚礼怎么操办不妨新人说了算)
1. [关于年终奖的这些事你知道吗](https://so.toutiao.com/search?keyword=关于年终奖的这些事你知道吗)
1. [新一轮油价调整1月8日24时进行](https://so.toutiao.com/search?keyword=新一轮油价调整1月8日24时进行)
1. [古巴驻华大使谈美袭击中文说了6个字](https://so.toutiao.com/search?keyword=古巴驻华大使谈美袭击中文说了6个字)
1. [黄立行被证实彻底退休且无复出计划](https://so.toutiao.com/search?keyword=黄立行被证实彻底退休且无复出计划)
1. [GPT-6.3算出马航370位置系谣言](https://so.toutiao.com/search?keyword=GPT-6.3算出马航370位置系谣言)
1. [学者：中美博弈中方还有两王炸没出](https://so.toutiao.com/search?keyword=学者：中美博弈中方还有两王炸没出)
1. [邵永灵：万斯对袭击古巴保持距离](https://so.toutiao.com/search?keyword=邵永灵：万斯对袭击古巴保持距离)
1. [美国“90英里论”菲律宾好好听听](https://so.toutiao.com/search?keyword=美国“90英里论”菲律宾好好听听)
1. [俄称大规模打击乌军工和能源设施](https://so.toutiao.com/search?keyword=俄称大规模打击乌军工和能源设施)
1. [00后大学生转行养老护理](https://so.toutiao.com/search?keyword=00后大学生转行养老护理)
1. [媒体评电视剧《美顺与长生》](https://so.toutiao.com/search?keyword=媒体评电视剧《美顺与长生》)
1. [明年首批特别国债下达](https://so.toutiao.com/search?keyword=明年首批特别国债下达)
1. [医保个人账户在药店能买啥](https://so.toutiao.com/search?keyword=医保个人账户在药店能买啥)
1. [鄂尔多斯启动长期护理保险制度](https://so.toutiao.com/search?keyword=鄂尔多斯启动长期护理保险制度)
1. [纯电反超这一年 合资借混动杀回牌桌](https://so.toutiao.com/search?keyword=纯电反超这一年%20合资借混动杀回牌桌)
1. [美国卡住算力就能锁定AI胜负吗](https://so.toutiao.com/search?keyword=美国卡住算力就能锁定AI胜负吗)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Wed Dec 30 2026 22:15:40 GMT+0800 (China Standard Time) -->

1. [南大碎尸案](https://www.zhihu.com/search?q=%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88)
1. [2027年手机国补正式退出](https://www.zhihu.com/search?q=2027%E5%B9%B4%E6%89%8B%E6%9C%BA%E5%9B%BD%E8%A1%A5%E6%AD%A3%E5%BC%8F%E9%80%80%E5%87%BA)
1. [鸿茅药酒案当事人谭秦东医生去世](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E6%A1%88%E5%BD%93%E4%BA%8B%E4%BA%BA%E8%B0%AD%E7%A7%A6%E4%B8%9C%E5%8C%BB%E7%94%9F%E5%8E%BB%E4%B8%96)
1. [鸿茅药酒官网疑被黑](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E5%AE%98%E7%BD%91%E7%96%91%E8%A2%AB%E9%BB%91)
1. [上海奉贤发生2.0级地震](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E5%A5%89%E8%B4%A4%E5%8F%91%E7%94%9F2.0%E7%BA%A7%E5%9C%B0%E9%9C%87)
1. [外卖补贴十条落地](https://www.zhihu.com/search?q=%E5%A4%96%E5%8D%96%E8%A1%A5%E8%B4%B4%E5%8D%81%E6%9D%A1%E8%90%BD%E5%9C%B0)
1. [班主任用戒尺打伤学生致其缝针](https://www.zhihu.com/search?q=%E7%8F%AD%E4%B8%BB%E4%BB%BB%E7%94%A8%E6%88%92%E5%B0%BA%E6%89%93%E4%BC%A4%E5%AD%A6%E7%94%9F%E8%87%B4%E5%85%B6%E7%BC%9D%E9%92%88)
1. [美团外卖淘宝闪购京东外卖被约谈](https://www.zhihu.com/search?q=%E7%BE%8E%E5%9B%A2%E5%A4%96%E5%8D%96%E6%B7%98%E5%AE%9D%E9%97%AA%E8%B4%AD%E4%BA%AC%E4%B8%9C%E5%A4%96%E5%8D%96%E8%A2%AB%E7%BA%A6%E8%B0%88)
1. [冒充警察殴打少年案一审宣判](https://www.zhihu.com/search?q=%E5%86%92%E5%85%85%E8%AD%A6%E5%AF%9F%E6%AE%B4%E6%89%93%E5%B0%91%E5%B9%B4%E6%A1%88%E4%B8%80%E5%AE%A1%E5%AE%A3%E5%88%A4)
1. [孙怡回应与吴宜泽恋情](https://www.zhihu.com/search?q=%E5%AD%99%E6%80%A1%E5%9B%9E%E5%BA%94%E4%B8%8E%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%81%8B%E6%83%85)
1. [未成年女生汤泉过夜遭陌生人爬床](https://www.zhihu.com/search?q=%E6%9C%AA%E6%88%90%E5%B9%B4%E5%A5%B3%E7%94%9F%E6%B1%A4%E6%B3%89%E8%BF%87%E5%A4%9C%E9%81%AD%E9%99%8C%E7%94%9F%E4%BA%BA%E7%88%AC%E5%BA%8A)
1. [大黎曼猜想](https://www.zhihu.com/search?q=%E5%A4%A7%E9%BB%8E%E6%9B%BC%E7%8C%9C%E6%83%B3)
1. [普京确认俄导弹飞入芬兰](https://www.zhihu.com/search?q=%E6%99%AE%E4%BA%AC%E7%A1%AE%E8%AE%A4%E4%BF%84%E5%AF%BC%E5%BC%B9%E9%A3%9E%E5%85%A5%E8%8A%AC%E5%85%B0)
1. [特朗普称对古巴打击完全成功](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E5%AF%B9%E5%8F%A4%E5%B7%B4%E6%89%93%E5%87%BB%E5%AE%8C%E5%85%A8%E6%88%90%E5%8A%9F)
1. [Shams曝勇士奇才大交易](https://www.zhihu.com/search?q=Shams%E6%9B%9D%E5%8B%87%E5%A3%AB%E5%A5%87%E6%89%8D%E5%A4%A7%E4%BA%A4%E6%98%93)
1. [鸿茅药酒紧急下架多个线上产品](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E7%B4%A7%E6%80%A5%E4%B8%8B%E6%9E%B6%E5%A4%9A%E4%B8%AA%E7%BA%BF%E4%B8%8A%E4%BA%A7%E5%93%81)
1. [AI公司创始人黄斌香港酒店坠亡](https://www.zhihu.com/search?q=AI%E5%85%AC%E5%8F%B8%E5%88%9B%E5%A7%8B%E4%BA%BA%E9%BB%84%E6%96%8C%E9%A6%99%E6%B8%AF%E9%85%92%E5%BA%97%E5%9D%A0%E4%BA%A1)
1. [蒙古国79%国土遭白灾覆盖](https://www.zhihu.com/search?q=%E8%92%99%E5%8F%A4%E5%9B%BD79%25%E5%9B%BD%E5%9C%9F%E9%81%AD%E7%99%BD%E7%81%BE%E8%A6%86%E7%9B%96)
1. [谷歌两款AI模型代码被黑客窃取](https://www.zhihu.com/search?q=%E8%B0%B7%E6%AD%8C%E4%B8%A4%E6%AC%BEAI%E6%A8%A1%E5%9E%8B%E4%BB%A3%E7%A0%81%E8%A2%AB%E9%BB%91%E5%AE%A2%E7%AA%83%E5%8F%96)
1. [智界计时车海口马拉松赛道趴窝](https://www.zhihu.com/search?q=%E6%99%BA%E7%95%8C%E8%AE%A1%E6%97%B6%E8%BD%A6%E6%B5%B7%E5%8F%A3%E9%A9%AC%E6%8B%89%E6%9D%BE%E8%B5%9B%E9%81%93%E8%B6%B4%E7%AA%9D)
1. [米津玄师疑似发表不当言论](https://www.zhihu.com/search?q=%E7%B1%B3%E6%B4%A5%E7%8E%84%E5%B8%88%E7%96%91%E4%BC%BC%E5%8F%91%E8%A1%A8%E4%B8%8D%E5%BD%93%E8%A8%80%E8%AE%BA)
1. [古巴宣布将予以军事回应](https://www.zhihu.com/search?q=%E5%8F%A4%E5%B7%B4%E5%AE%A3%E5%B8%83%E5%B0%86%E4%BA%88%E4%BB%A5%E5%86%9B%E4%BA%8B%E5%9B%9E%E5%BA%94)
1. [网传宁波地铁发生爆炸](https://www.zhihu.com/search?q=%E7%BD%91%E4%BC%A0%E5%AE%81%E6%B3%A2%E5%9C%B0%E9%93%81%E5%8F%91%E7%94%9F%E7%88%86%E7%82%B8)
1. [如何看待大睡理论遭反感](https://www.zhihu.com/search?q=%E5%A6%82%E4%BD%95%E7%9C%8B%E5%BE%85%E5%A4%A7%E7%9D%A1%E7%90%86%E8%AE%BA%E9%81%AD%E5%8F%8D%E6%84%9F)
1. [美将长鑫存储移出涉军企业名单](https://www.zhihu.com/search?q=%E7%BE%8E%E5%B0%86%E9%95%BF%E9%91%AB%E5%AD%98%E5%82%A8%E7%A7%BB%E5%87%BA%E6%B6%89%E5%86%9B%E4%BC%81%E4%B8%9A%E5%90%8D%E5%8D%95)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Wed Dec 30 2026 23:14:07 GMT+0800 (China Standard Time) -->

1. [李阳街头下跪致敬环卫工人，网友质疑其博流量，为啥这件事会引起争议？这种 「致敬」算不算消费劳动者？](https://www.zhihu.com/question/2121570204727646000)
1. [2027年手机退出国补，深圳却宣布购买超 6000 元的手机补贴500元，为什么要专给高端手机发补贴？](https://www.zhihu.com/question/2121572756496181200)
1. [南京警方回应「南大碎尸案」仍在持续盯办，30 年命案积案通常如何「盯办」？还有哪些破案突破口？](https://www.zhihu.com/question/2121323967889928400)
1. [中公教育四连跌停，公司提示退市风险，何以至此？](https://www.zhihu.com/question/2121185778281870300)
1. [广东男子在漠河零下 36℃室外露营过夜被民警劝阻，嘴硬称自己能负责，极寒户外露营该注意什么？](https://www.zhihu.com/question/2119929023124001800)
1. [网友称妈妈在中日友好医院就诊后被大数据筛查出胰腺疾病风险，为什么 AI 能从胸部 CT 发现胰腺问题？](https://www.zhihu.com/question/2121202620434085000)
1. [台球厅里以赌球为生的人台球技术有多好？](https://www.zhihu.com/question/51635339)
1. [港媒报道香港禁止尊界 V800 入境，召回完成后重启审批，具体是什么情况？](https://www.zhihu.com/question/2121631586970101200)
1. [打假网红「铁头」敲诈勒索案二审维持原判获刑八年，该判罚的依据是什么？](https://www.zhihu.com/question/2120921583426590500)
1. [老版《西游记》好在哪里？为什么现在技术进步了反而拍不出经典来了？](https://www.zhihu.com/question/20527350)
1. [如何看待演员孙怡回应与吴宜泽恋情，称「我承认对他有过好感，当小三我不认」？](https://www.zhihu.com/question/2121673702240806000)
1. [怎么看《纽约时报》曝 Meta 首席 AI 官闭门录音，称人类太蠢了，AI 连创业者都能取代？](https://www.zhihu.com/question/2121516307178861000)
1. [怎么看 Anthropic 刚道歉下架数据收集，Claude 又被曝藏有两套设备指纹采集系统？](https://www.zhihu.com/question/2121624287287173600)
1. [你们经历最社死的事情是什么？](https://www.zhihu.com/question/484150077)
1. [美团外卖、淘宝闪购擅自修改商家价格、上架活动被罚200万，平台为何干预商家经营？普通消费者会受何影响？](https://www.zhihu.com/question/2121666964028520000)
1. [两架美军 F-16 在亚利桑那州机场碰撞起火，还有哪些信息值得关注？](https://www.zhihu.com/question/2121550843644229600)
1. [如何看待GTA6 演员称"成年人玩游戏浪费时间"，自己戏里用三年敬业演活反派、戏外坦言自己从不玩游戏？](https://www.zhihu.com/question/2120932030812796400)
1. [99%AI开发的国产独立游戏《装备大师》发售后卖了5w+份，对此你怎么看？](https://www.zhihu.com/question/2120909305524254000)
1. [2026 年 1-11 月中国汽车出口 1092 万辆增 49%，后续增长空间有多大？](https://www.zhihu.com/question/2119951116012106200)
1. [灭霸和奥丁谁更厉害？](https://www.zhihu.com/question/276588510)
1. [班主任用戒尺打伤学生眉部致其缝针，教育局已责令涉事教师道歉，将该生调到其他班，如何评价这一处理结果？](https://www.zhihu.com/question/2121657114259215000)
1. [AI都可以证明黎曼猜想了，人类还有必要学数学吗？](https://www.zhihu.com/question/2107894836246462700)
1. [如何评价周杰伦12月30日零点发布的新的单曲《摇滚圣徒》？](https://www.zhihu.com/question/2121402981476198100)
1. [GTA6发售后当地汽车盗窃报警降33%，同期抢劫降一半，游戏真能压住现实犯罪吗？](https://www.zhihu.com/question/2113236654504809000)
1. [足协提出 U17 国足 11 点统一收手机，不应对未成年球员网络宣泄情绪，这一做法合理吗？](https://www.zhihu.com/question/2120118122120271400)
1. [大疆前员工跳槽拓竹引发竞业纠纷，拓竹称承担违约金，这笔账双方是怎么算的？新东家替员工付违约金常见吗？](https://www.zhihu.com/question/2121021731863319600)
1. [如何评价2026年12月30日的《绝区零》3.5版本「在我们的时代里」前瞻特别节目？](https://www.zhihu.com/question/2119766189622796800)
1. [2027春晚分会场之一选在太原而非其他城市，如何评价？为何会选择太原？](https://www.zhihu.com/question/2121303012744356000)
1. [为什么阅览无数小说的我们写作能力却极其一般？](https://www.zhihu.com/question/512918268)
1. [为什么对敌人从来刻薄的武则天却十分欣赏骆宾王的檄文？](https://www.zhihu.com/question/2055007448096888300)
1. [如何看待北大院士团队 Nature 子刊论文 11285 个数据可被随机数生成器逐值复现？](https://www.zhihu.com/question/2120573827080115200)
1. [鸿门宴上樊哙生吃了一个彘肩（猪前腿），为何没有感染细菌寄生虫等？](https://www.zhihu.com/question/267314352)
1. [怎么看中国首条 8 英寸 90nm 硅光量产线正式通线，外媒称中国找到无需EUV的 AI 算力道路？](https://www.zhihu.com/question/2121011224519374300)
1. [如何看待乾隆皇帝多次给历代书画名作加以题跋并钤盖印玺？](https://www.zhihu.com/question/68121907)
1. [95岁劳尔·卡斯特罗放话宁死不被美军俘虏，他为何此时作出强硬表态？古巴正面临怎样的内外部压力？](https://www.zhihu.com/question/2121374384489358800)
1. [如何看待小明剑魔起诉前房管荔花猫一审判决被驳回全部请求，法院认定「明狗」与「炫狗」均属玩梗调侃？](https://www.zhihu.com/question/2121179904939258000)
1. [「最快女教师」韦洁婷福州马拉松再次击败张水华，如何评价本场比赛二人的表现？](https://www.zhihu.com/question/2120525179017246700)
1. [2027 年数码国补退出，会对数码消费市场产生怎样的影响？](https://www.zhihu.com/question/2121358134929273300)
1. [谷歌 Gemini 测试环境遭入侵、两款 AI 模型代码被窃，相关企业该如何强化防护？](https://www.zhihu.com/question/2121381224530850000)
1. [2027年「两新」政策公布，手机、电脑等数码补贴退出，如何解读该调整？哪些行业将迎来新机会？](https://www.zhihu.com/question/2121362846495930400)
1. [为什么动物是雄孔雀开屏雄狮有鬃毛，人类却是女性跳孔雀舞留长发？](https://www.zhihu.com/question/654150202)
1. [消息称中国大银行明年拟增加网络安全支出，工农建将提高约 10-15%，这笔投入能解决安全问题吗？](https://www.zhihu.com/question/2120984940494037800)
1. [字节跳动禁止员工从事经营性求职辅导活动，包括收费帮人改简历、指导投递等，公司有权限制员工干这些事吗？](https://www.zhihu.com/question/2121286323097034800)
1. [比亚迪李柯三称 「我不在乎」，回应马斯克 15 年前的嘲笑，两家新能源车企这十五年是否实现攻守转换？](https://www.zhihu.com/question/2121008516865574000)
1. [如果你是西游记中的一个角色，包括漫天神佛，取经团队，一路妖魔，你最想成为哪个角色？](https://www.zhihu.com/question/1991897614501835000)
1. [如何评价杨瀚森16中10砍22分6板2断3帽 混音大胜天空力量？](https://www.zhihu.com/question/2121540439182402000)
1. [人民日报评《复联 5》称「作品沦为自言自语，技术沦为机械表演」，你的观感一致吗？](https://www.zhihu.com/question/2121208133477590500)
1. [如何看待鸿茅药酒官网疑似被黑，内容页为「鸿茅药酒你们欠谭秦东一条命」？事到如今，鸿茅药酒是否应当道歉？](https://www.zhihu.com/question/2121588105279038000)
1. [当上领导之后，你们是不是也逐渐会发现，必须得去为难员工才可以？](https://www.zhihu.com/question/2120135802193823500)
1. [如何看待流失美国80年的子弹库战国帛书《四时令》回归祖国？](https://www.zhihu.com/question/2120180372860359200)
1. [特朗普称鲁比奥正与古巴代表谈判，进展十分顺利，是否意味美国古巴局势迎来新转机？](https://www.zhihu.com/question/2121531029588670200)
1. [为何不铸一个赵构的铁像，和秦桧夫妇一道，跪在岳飞祠前?](https://www.zhihu.com/question/2054292511603135500)
1. [说真的，你现在喝酒，还图什么？](https://www.zhihu.com/question/2121246623284123400)
1. [美国对古巴发动精确打击，古巴能扛得住吗？](https://www.zhihu.com/question/2120910868464640800)
1. [谭秦东家人发布讣告，称谭医生已经去世，为什么尿毒症进展会如此迅速？](https://www.zhihu.com/question/2121252336429548000)
1. [美军打击古巴并没有直接针对古巴领导层，为何选择有限军事打击？背后有哪些政治和战略考量？](https://www.zhihu.com/question/2121244743275509500)
1. [导演会不会觉得演员演技差？](https://www.zhihu.com/question/1977335473954373600)
1. [赵瑞龙为什么选择经商而不是从政？](https://www.zhihu.com/question/528158196)
1. [网传「南大碎尸案」疑告破，91岁男子被捕，警方称以官方通报为准，有哪些已证实信息？这类悬案侦破难在哪？](https://www.zhihu.com/question/2121283716538557400)
1. [如何评价刘强东启动京东「涅槃计划」，希望在AI时代尽可能保住员工岗位？这个计划能实现吗？](https://www.zhihu.com/question/2121281641649922000)
1. [勇士用追梦格林、波尔津吉斯、穆迪换奇才安东尼戴维斯，如何评价这笔交易？](https://www.zhihu.com/question/2121435111182948000)
1. [央视怒批狼性文化，国内最早带头推行狼性文化的是哪家公司？让国内的就业环境发生了怎样的变化？](https://www.zhihu.com/question/2120557990348592600)
1. [美国为什么要这个时间打击古巴？能从古巴获得什么收益？](https://www.zhihu.com/question/2120904139660195800)
1. [网友称《后会友期》中的嘉宾本来只是不来往，经过调解之后变成了仇人，真是这样吗？调解为何弄巧成拙了？](https://www.zhihu.com/question/2121230058362893300)
1. [如果让AI参加高考（满分750），AI可以取得多少分？](https://www.zhihu.com/question/2106001267780863500)
1. [7 岁姐姐推倒 2 岁妹妹，致其缝了四针，妈妈崩溃称「已是第二次」，这种情况应该怎么教育引导孩子？](https://www.zhihu.com/question/2120851035371717600)
1. [怎么看待 AI 公司创始人黄斌香港酒店坠楼身亡，生前疑投资亏损 1 亿港元?](https://www.zhihu.com/question/2120952702813353000)
1. [普京承认俄制导弹因技术故障偏离航线、进入芬兰领空，可能引发哪些安全风险？相关国家应承担怎样的责任？](https://www.zhihu.com/question/2121162524976604000)
1. [如何看待ChatGPT输入框能预测用户下一句话？ 它能猜到用户要修改什么，为什么不一开始就做好？](https://www.zhihu.com/question/2120977077507847400)
1. [芬兰如果坚决进攻，二战会如何演变？](https://www.zhihu.com/question/2119024411412058400)
1. [如何看待全球大模型周调用量TOP5中国占四席且DeepSeek过半，说明国产模型已经赢在使用量了吗？](https://www.zhihu.com/question/2120922892573660200)
1. [杜姆为什么要杀索尔，而不是收藏他？](https://www.zhihu.com/question/2116752908205176300)
1. [如果每天给你60000块，代价是一辈子要去学校上学，你愿意吗？](https://www.zhihu.com/question/2115755952972493600)
1. [老公没和我商量就给他爸买个新手机，还跟他爸说是我让买的，让我博个好名声，我该怎么看待和处理这件事？](https://www.zhihu.com/question/2120299048884293600)
1. [清末又没报纸广播，鸦片甲午等战争败了为啥清廷不封锁消息？](https://www.zhihu.com/question/2118403658647978800)
1. [比亚迪第三代秦 PLUS EV 上市 9.69 万元起，9 万级纯电家轿的价值标准是不是又被提高了？](https://www.zhihu.com/question/2119446991298107000)
1. [如何评价比亚迪在闪充速度排行榜中排名垫底？](https://www.zhihu.com/question/2120555393281803500)
1. [如何评价《明日方舟：终末地》2.0版本「苍白的终结者」版本前瞻特别节目？](https://www.zhihu.com/question/2121354064147633400)
1. [王传福给比亚迪高管立规矩，「不能评价同行和竞品，一定要说就去夸同行」，对此你怎么看？落地执行难度大吗？](https://www.zhihu.com/question/2120944728942434300)
1. [八部门发文支持民企牵头承担国家重大技术攻关任务，落地要扫清哪些现存参与障碍？](https://www.zhihu.com/question/2118897219910768000)
1. [如何看待继 OMG 后，NIP 英雄联盟战队宣布暂停参加 2027 赛季联赛？](https://www.zhihu.com/question/2119104021361451500)
1. [有没有什么好看的短剧推荐?](https://www.zhihu.com/question/645705638)
1. [如何理解比亚迪表示，当下销售的 L3 级架构车未来也无法通过 OTA 升级至 L3 级？](https://www.zhihu.com/question/2120793174608310500)
1. [有网友发现 2027 年日历和 2021 年一模一样，为啥会出现这种情况？有多罕见？](https://www.zhihu.com/question/2120417386193089800)
1. [如何评价奥匈帝国这个国家？](https://www.zhihu.com/question/377074079)
1. [美国为什么要打中途岛战役？](https://www.zhihu.com/question/2030444938282931000)
1. [2627赛季NBA常规赛森林狼 104:105 勇士，如何评价这场比赛？](https://www.zhihu.com/question/2120817423423218700)
1. [如何看待摩尔线程发布新消费级显卡 S180 ，国产通用 GPU 的产业路线会如何发展？](https://www.zhihu.com/question/2121200531624544000)
1. [专家们怎么知道断臂维纳斯雕像是维纳斯而不是其他女神，甚至连创作者都知道？](https://www.zhihu.com/question/527213458)
1. [你支持孩子读课外书吗？你觉得读课外书会影响孩子学习吗？](https://www.zhihu.com/question/1983542844078695200)
1. [李承乾要是忍忍，能忍到继位吗？](https://www.zhihu.com/question/1898153253767709400)
1. [为什么《西游记》里的妖怪都是占山为王，而不是像人类一样攻城掠地呢？](https://www.zhihu.com/question/664980406)
1. [用简单的食材可以做出哪些小众且美味的菜？](https://www.zhihu.com/question/2006097137507772000)
1. [比起年少时急于证明自己，现在的你更愿意安静藏起锋芒吗？](https://www.zhihu.com/question/2117554432363716900)
1. [校园跑前五名被人工智能学院包揽，有人「日行 5000 公里」，校方称已按作弊处理，如何看待这波操作？](https://www.zhihu.com/question/2121224237600068000)
1. [你有哪些值得长期坚持下去的好习惯呢？](https://www.zhihu.com/question/406471781)
1. [“10万元随便花”和“1亿元但只能花一次”，你选哪个？](https://www.zhihu.com/question/2119545611817112300)
1. [为什么很少有人考虑台式电脑费不费电？](https://www.zhihu.com/question/2120681396129773000)
1. [博物馆该不该为了吸引游客，把历史文物做成网红打卡摆件？](https://www.zhihu.com/question/2040049264097768000)
1. [人一生什么最值钱？](https://www.zhihu.com/question/1723788504)

<!-- END ZHIHUQUESTIONS -->

历史归档 [./archives/zhihu-questions](./archives/zhihu-questions)

## 知乎热门视频

> ⚠️ 知乎视频热榜已下线（2025-05 起停更），抓取已在 workflow 中停用；本节为历史数据。

<!-- BEGIN ZHIHUVIDEO -->
<!-- 最后更新时间 Tue May 06 2025 09:19:13 GMT+0800 (China Standard Time) -->

1. [赵心童夺得斯诺克世锦赛冠军，成为中国首位，也是亚洲首位斯诺克世锦赛冠军，如何评价他的比赛表现？](https://www.zhihu.com/question/1902560709012878096)
1. [2025 五一档票房 7.43 亿，不及去年同档期票房一半，这一现象原因是什么？](https://www.zhihu.com/question/1902835234510214480)
1. [南京明孝陵石兽遭涂鸦「到此一游」，景区称已进行修补保护，涉事游客可能出于什么心理？将受到哪些处罚？](https://www.zhihu.com/question/1902762657548821705)
1. [孩子幼儿园，早上起不来，是该强行拖起来，还是让她睡够了再去幼儿园？](https://www.zhihu.com/question/13172991603)
1. [阿诺德将在赛季结束后离开利物浦加盟皇家马德里，如何评价这一举措？](https://www.zhihu.com/question/1902785483890755051)
1. [如何看待阿维塔再回应网传「风阻系数造假」，称近期将根据国家专业机构实验室排期公开测试？](https://www.zhihu.com/question/1902316343816074282)
1. [SpaceX 星舰 S35 火箭在静态点火测试中发生爆炸，爆炸原因有哪些？](https://www.zhihu.com/question/1902415262592004400)
1. [我是行政，老板说不招保洁了，让我一个月打扫一次厕所和会议室，给我涨工资 500 元，我怎么回？](https://www.zhihu.com/question/1902315003505270826)
1. [五一假期结束了，如果真有「反方向的钟」，你最想把时间拨回到假期的哪一天？](https://www.zhihu.com/question/1902677957484443611)
1. [哪道菜一出现就知道是妈妈的「敷衍式做饭」？](https://www.zhihu.com/question/1899914369975957373)
1. [小米汽车将 SU7 新车定购页面中的「智驾」更名为「辅助驾驶」，这一调整是出于怎样的品牌定位考量？](https://www.zhihu.com/question/1902406018308211718)
1. [贵州游船侧翻致 10 死，当地称日常有执法检查，曾发天气预警，为何悲剧仍发生？暴露了哪些问题？](https://www.zhihu.com/question/1902679450086237352)
1. [DND 世界观下巨龙靠什么能活到成年?](https://www.zhihu.com/question/11292701270)
1. [孩子明明天天都在学习，可咋就不出成绩呢？](https://www.zhihu.com/question/1898247330764919030)
1. [你在热血传奇里面打到的最贵的东西是什么？](https://www.zhihu.com/question/33399354)
1. [学校为什么喜欢把食堂、宿舍等职能单位外包出去呢？](https://www.zhihu.com/question/1899419117401929649)
1. [历史上有哪些很冷的冷知识?](https://www.zhihu.com/question/1895916425392132635)
1. [日本的小学生上学、放学为什么不可以接送？](https://www.zhihu.com/question/5900994708)
1. [5 月是 2025 年牛市的起点吗？](https://www.zhihu.com/question/1898639747859079484)
1. [美国男子注射蛇毒 18 年血液产生抗体，蛇毒在血液中是怎么产生抗体的？他的抗体有哪些研究价值？](https://www.zhihu.com/question/1902414257561232264)
1. [巴菲特宣布年底退休，63 岁阿贝尔将接班，公司已囤积 3477 亿美元现金，哪些信息值得关注？](https://www.zhihu.com/question/1902313765539668566)
1. [湖北江陵一男子跑马拉松心脏骤停，30 秒急救捡回一命，反映出什么问题？普通人怎么判断身体条件是否合适？](https://www.zhihu.com/question/1902078766752170336)
1. [上班通勤在多久内可以接受啊？](https://www.zhihu.com/question/12996127786)
1. [怎样增加深度睡眠时间？](https://www.zhihu.com/question/23273243)
1. [孩子写作业不会，你教也听不懂，你会说孩子笨吗？](https://www.zhihu.com/question/1900219572537258288)
1. [吕布在三国正史里是不是第一猛将？](https://www.zhihu.com/question/605192875)
1. [金庸《笑傲江湖》中，同一本剑谱为什么采用两个命名？](https://www.zhihu.com/question/1896870169315353556)
1. [声音是怎么影响人的情绪的？](https://www.zhihu.com/question/1901017819027584504)
1. [《情深深雨濛濛》里方瑜为什么看上尔豪?](https://www.zhihu.com/question/663501446)
1. [为什么漫威要在《雷霆特攻队 *》里，让模仿大师两分钟暴毙？](https://www.zhihu.com/question/1901352690442831573)

<!-- END ZHIHUVIDEO -->

历史归档 [./archives/zhihu-video](./archives/zhihu-video)

## 微博热搜

<!-- BEGIN WEIBO -->
<!-- 最后更新时间 Thu Dec 31 2026 01:47:42 GMT+0800 (China Standard Time) -->

1. [习近平主席2026外交印记](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E5%B8%AD2026%E5%A4%96%E4%BA%A4%E5%8D%B0%E8%AE%B0%23&Refer=new_time)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=1&Refer=top)
1. [美顺与长生作者没等到开播](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E4%BD%9C%E8%80%85%E6%B2%A1%E7%AD%89%E5%88%B0%E5%BC%80%E6%92%AD%23&t=31&band_rank=2&Refer=top)
1. [2027年这些新规将影响你我](https://s.weibo.com//weibo?q=%232027%E5%B9%B4%E8%BF%99%E4%BA%9B%E6%96%B0%E8%A7%84%E5%B0%86%E5%BD%B1%E5%93%8D%E4%BD%A0%E6%88%91%23&t=31&band_rank=3&Refer=top)
1. [科技巨头承认破坏性扫描纸质书训练AI](https://s.weibo.com//weibo?q=%23%E7%A7%91%E6%8A%80%E5%B7%A8%E5%A4%B4%E6%89%BF%E8%AE%A4%E7%A0%B4%E5%9D%8F%E6%80%A7%E6%89%AB%E6%8F%8F%E7%BA%B8%E8%B4%A8%E4%B9%A6%E8%AE%AD%E7%BB%83AI%23&t=31&band_rank=4&Refer=top)
1. [越来越多攻击者尝试入侵银行系统](https://s.weibo.com//weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E6%94%BB%E5%87%BB%E8%80%85%E5%B0%9D%E8%AF%95%E5%85%A5%E4%BE%B5%E9%93%B6%E8%A1%8C%E7%B3%BB%E7%BB%9F%23&t=31&band_rank=5&Refer=top)
1. [董子健评论区现状](https://s.weibo.com//weibo?q=%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6&t=31&band_rank=6&Refer=top)
1. [爆料人还在锤孙怡](https://s.weibo.com//weibo?q=%23%E7%88%86%E6%96%99%E4%BA%BA%E8%BF%98%E5%9C%A8%E9%94%A4%E5%AD%99%E6%80%A1%23&t=31&band_rank=7&Refer=top)
1. [吴宜泽这是承认了吗](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E8%BF%99%E6%98%AF%E6%89%BF%E8%AE%A4%E4%BA%86%E5%90%97%23&t=31&band_rank=8&Refer=top)
1. [女子公筷吃散装区面食超市整盆销毁](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%85%AC%E7%AD%B7%E5%90%83%E6%95%A3%E8%A3%85%E5%8C%BA%E9%9D%A2%E9%A3%9F%E8%B6%85%E5%B8%82%E6%95%B4%E7%9B%86%E9%94%80%E6%AF%81%23&t=31&band_rank=9&Refer=top)
1. [这种后背痛不是肩周炎是心梗](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%A7%8D%E5%90%8E%E8%83%8C%E7%97%9B%E4%B8%8D%E6%98%AF%E8%82%A9%E5%91%A8%E7%82%8E%E6%98%AF%E5%BF%83%E6%A2%97%23&t=31&band_rank=10&Refer=top)
1. [导明](https://s.weibo.com//weibo?q=%E5%AF%BC%E6%98%8E&t=31&band_rank=11&Refer=top)
1. [蒙淇淇为孙怡发声](https://s.weibo.com//weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%AD%99%E6%80%A1%E5%8F%91%E5%A3%B0%23&t=31&band_rank=12&Refer=top)
1. [许晴快58岁了](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E6%99%B4%E5%BF%AB58%E5%B2%81%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [小米机器人洗衣叠衣超25分钟](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%B4%97%E8%A1%A3%E5%8F%A0%E8%A1%A3%E8%B6%8525%E5%88%86%E9%92%9F&t=31&band_rank=14&Refer=top)
1. [金价700多专柜1000多的原因](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=15&Refer=top)
1. [前经纪人回应金晨人品](https://s.weibo.com//weibo?q=%23%E5%89%8D%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%9B%9E%E5%BA%94%E9%87%91%E6%99%A8%E4%BA%BA%E5%93%81%23&t=31&band_rank=16&Refer=top)
1. [三星堆时间管理中](https://s.weibo.com//weibo?q=%E4%B8%89%E6%98%9F%E5%A0%86%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%AD&t=31&band_rank=17&Refer=top)
1. [日本85岁独居老太一天只吃一顿饭](https://s.weibo.com//weibo?q=%E6%97%A5%E6%9C%AC85%E5%B2%81%E7%8B%AC%E5%B1%85%E8%80%81%E5%A4%AA%E4%B8%80%E5%A4%A9%E5%8F%AA%E5%90%83%E4%B8%80%E9%A1%BF%E9%A5%AD&t=31&band_rank=18&Refer=top)
1. [宫百万已玩上新玩具活泼不少](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E5%B7%B2%E7%8E%A9%E4%B8%8A%E6%96%B0%E7%8E%A9%E5%85%B7%E6%B4%BB%E6%B3%BC%E4%B8%8D%E5%B0%91%23&t=31&band_rank=19&Refer=top)
1. [跨年红包阵容](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E7%BA%A2%E5%8C%85%E9%98%B5%E5%AE%B9&t=31&band_rank=20&Refer=top)
1. [发朋友圈忘记屏蔽房东](https://s.weibo.com//weibo?q=%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%BF%98%E8%AE%B0%E5%B1%8F%E8%94%BD%E6%88%BF%E4%B8%9C&t=31&band_rank=21&Refer=top)
1. [吴宜泽回应](https://s.weibo.com//weibo?q=%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%9B%9E%E5%BA%94&t=31&band_rank=22&Refer=top)
1. [年度心情 别到时候抓小三抓到我了](https://s.weibo.com//weibo?q=%E5%B9%B4%E5%BA%A6%E5%BF%83%E6%83%85%20%E5%88%AB%E5%88%B0%E6%97%B6%E5%80%99%E6%8A%93%E5%B0%8F%E4%B8%89%E6%8A%93%E5%88%B0%E6%88%91%E4%BA%86&t=31&band_rank=23&Refer=top)
1. [苏醒夸青稚白小纯](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E9%86%92%E5%A4%B8%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=24&Refer=top)
1. [跨年瓜](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E7%93%9C&t=31&band_rank=25&Refer=top)
1. [妈妈才50多岁就不愿学买票](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E6%89%8D50%E5%A4%9A%E5%B2%81%E5%B0%B1%E4%B8%8D%E6%84%BF%E5%AD%A6%E4%B9%B0%E7%A5%A8&t=31&band_rank=26&Refer=top)
1. [宁德时代广告商标缩到和大众一样大](https://s.weibo.com//weibo?q=%E5%AE%81%E5%BE%B7%E6%97%B6%E4%BB%A3%E5%B9%BF%E5%91%8A%E5%95%86%E6%A0%87%E7%BC%A9%E5%88%B0%E5%92%8C%E5%A4%A7%E4%BC%97%E4%B8%80%E6%A0%B7%E5%A4%A7&t=31&band_rank=27&Refer=top)
1. [现金或将重回主流支付手段宝座](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E9%87%91%E6%88%96%E5%B0%86%E9%87%8D%E5%9B%9E%E4%B8%BB%E6%B5%81%E6%94%AF%E4%BB%98%E6%89%8B%E6%AE%B5%E5%AE%9D%E5%BA%A7%23&t=31&band_rank=28&Refer=top)
1. [谭秦东13岁女儿获资助至18岁](https://s.weibo.com//weibo?q=%E8%B0%AD%E7%A7%A6%E4%B8%9C13%E5%B2%81%E5%A5%B3%E5%84%BF%E8%8E%B7%E8%B5%84%E5%8A%A9%E8%87%B318%E5%B2%81&t=31&band_rank=29&Refer=top)
1. [教育局回应班主任用戒尺打伤学生](https://s.weibo.com//weibo?q=%23%E6%95%99%E8%82%B2%E5%B1%80%E5%9B%9E%E5%BA%94%E7%8F%AD%E4%B8%BB%E4%BB%BB%E7%94%A8%E6%88%92%E5%B0%BA%E6%89%93%E4%BC%A4%E5%AD%A6%E7%94%9F%23&t=31&band_rank=30&Refer=top)
1. [wbg第五人格](https://s.weibo.com//weibo?q=wbg%E7%AC%AC%E4%BA%94%E4%BA%BA%E6%A0%BC&t=31&band_rank=31&Refer=top)
1. [拿外卖没穿衣服被机器人拍](https://s.weibo.com//weibo?q=%E6%8B%BF%E5%A4%96%E5%8D%96%E6%B2%A1%E7%A9%BF%E8%A1%A3%E6%9C%8D%E8%A2%AB%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%8B%8D&t=31&band_rank=32&Refer=top)
1. [一条plog告别2026](https://s.weibo.com//weibo?q=%23%E4%B8%80%E6%9D%A1plog%E5%91%8A%E5%88%AB2026%23&t=31&band_rank=33&Refer=top)
1. [爽全曝青稚机场走V被临时加价2万](https://s.weibo.com//weibo?q=%23%E7%88%BD%E5%85%A8%E6%9B%9D%E9%9D%92%E7%A8%9A%E6%9C%BA%E5%9C%BA%E8%B5%B0V%E8%A2%AB%E4%B8%B4%E6%97%B6%E5%8A%A0%E4%BB%B72%E4%B8%87%23&t=31&band_rank=34&Refer=top)
1. [妈妈每月给女儿3000不催婚](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E6%AF%8F%E6%9C%88%E7%BB%99%E5%A5%B3%E5%84%BF3000%E4%B8%8D%E5%82%AC%E5%A9%9A&t=31&band_rank=35&Refer=top)
1. [刘宇宁男人最好的医美](https://s.weibo.com//weibo?q=%E5%88%98%E5%AE%87%E5%AE%81%E7%94%B7%E4%BA%BA%E6%9C%80%E5%A5%BD%E7%9A%84%E5%8C%BB%E7%BE%8E&t=31&band_rank=36&Refer=top)
1. [2026年被严重低估的家电](https://s.weibo.com//weibo?q=%232026%E5%B9%B4%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E7%9A%84%E5%AE%B6%E7%94%B5%23&t=31&band_rank=37&Refer=top)
1. [白小纯跨年翻牌CP粉](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B7%A8%E5%B9%B4%E7%BF%BB%E7%89%8CCP%E7%B2%89&t=31&band_rank=38&Refer=top)
1. [甲类非处方药鸿茅药酒怎成送礼佳品](https://s.weibo.com//weibo?q=%23%E7%94%B2%E7%B1%BB%E9%9D%9E%E5%A4%84%E6%96%B9%E8%8D%AF%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E6%80%8E%E6%88%90%E9%80%81%E7%A4%BC%E4%BD%B3%E5%93%81%23&t=31&band_rank=39&Refer=top)
1. [小米将开源XiaomiRobotics2模型](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B3%E5%B0%86%E5%BC%80%E6%BA%90XiaomiRobotics2%E6%A8%A1%E5%9E%8B%23&t=31&band_rank=40&Refer=top)
1. [大雷说刘诗诗表里如一](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E9%9B%B7%E8%AF%B4%E5%88%98%E8%AF%97%E8%AF%97%E8%A1%A8%E9%87%8C%E5%A6%82%E4%B8%80%23&t=31&band_rank=41&Refer=top)
1. [婆婆不让长生抱儿子的原因](https://s.weibo.com//weibo?q=%23%E5%A9%86%E5%A9%86%E4%B8%8D%E8%AE%A9%E9%95%BF%E7%94%9F%E6%8A%B1%E5%84%BF%E5%AD%90%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=42&Refer=top)
1. [李嘉格与男友领证](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%98%89%E6%A0%BC%E4%B8%8E%E7%94%B7%E5%8F%8B%E9%A2%86%E8%AF%81%23&t=31&band_rank=43&Refer=top)
1. [发明这样种菜的简直天才](https://s.weibo.com//weibo?q=%23%E5%8F%91%E6%98%8E%E8%BF%99%E6%A0%B7%E7%A7%8D%E8%8F%9C%E7%9A%84%E7%AE%80%E7%9B%B4%E5%A4%A9%E6%89%8D%23&t=31&band_rank=44&Refer=top)
1. [金莎可以原谅我吗](https://s.weibo.com//weibo?q=%23%E9%87%91%E8%8E%8E%E5%8F%AF%E4%BB%A5%E5%8E%9F%E8%B0%85%E6%88%91%E5%90%97%23&t=31&band_rank=45&Refer=top)
1. [桑托斯25岁门将遇难](https://s.weibo.com//weibo?q=%23%E6%A1%91%E6%89%98%E6%96%AF25%E5%B2%81%E9%97%A8%E5%B0%86%E9%81%87%E9%9A%BE%23&t=31&band_rank=46&Refer=top)
1. [2024BLG获封最强S赛亚军](https://s.weibo.com//weibo?q=%232024BLG%E8%8E%B7%E5%B0%81%E6%9C%80%E5%BC%BAS%E8%B5%9B%E4%BA%9A%E5%86%9B%23&t=31&band_rank=47&Refer=top)
1. [野桃 会不会有一天](https://s.weibo.com//weibo?q=%E9%87%8E%E6%A1%83%20%E4%BC%9A%E4%B8%8D%E4%BC%9A%E6%9C%89%E4%B8%80%E5%A4%A9&t=31&band_rank=48&Refer=top)
1. [关晓彤素颜彩排直拍](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E7%B4%A0%E9%A2%9C%E5%BD%A9%E6%8E%92%E7%9B%B4%E6%8B%8D%23&t=31&band_rank=49&Refer=top)
1. [张凌赫年年都有妈妈牌毛衣](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%B9%B4%E5%B9%B4%E9%83%BD%E6%9C%89%E5%A6%88%E5%A6%88%E7%89%8C%E6%AF%9B%E8%A1%A3%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
