# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-31 10:45:12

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
<!-- 最后更新时间 Thu Dec 31 2026 15:11:53 GMT+0800 (China Standard Time) -->

1. [策划小米SU7对撞测试博主获刑](https://so.toutiao.com/search?keyword=策划小米SU7对撞测试博主获刑)
1. [华为把手机电池做到了12100mAh](https://so.toutiao.com/search?keyword=华为把手机电池做到了12100mAh)
1. [八组数据感受中国经济脉动](https://so.toutiao.com/search?keyword=八组数据感受中国经济脉动)
1. [特朗普签公告对精炼铜征收15%关税](https://so.toutiao.com/search?keyword=特朗普签公告对精炼铜征收15%关税)
1. [31国发言仅一国完全支持美国](https://so.toutiao.com/search?keyword=31国发言仅一国完全支持美国)
1. [女子冬天穿裙子 里面套了两条棉裤](https://so.toutiao.com/search?keyword=女子冬天穿裙子%20里面套了两条棉裤)
1. [日本交通事故致3名中国香港游客死亡](https://so.toutiao.com/search?keyword=日本交通事故致3名中国香港游客死亡)
1. [个税专项附加扣除确认今日截止](https://so.toutiao.com/search?keyword=个税专项附加扣除确认今日截止)
1. [台网红馆长：没去过大陆凭什么批判](https://so.toutiao.com/search?keyword=台网红馆长：没去过大陆凭什么批判)
1. [洪磊任外交部副部长](https://so.toutiao.com/search?keyword=洪磊任外交部副部长)
1. [陈晓最长禁食72小时](https://so.toutiao.com/search?keyword=陈晓最长禁食72小时)
1. [杭州辟谣“商场氢气球发生爆炸”](https://so.toutiao.com/search?keyword=杭州辟谣“商场氢气球发生爆炸”)
1. [三毛演员孟智超直言收入不够生活](https://so.toutiao.com/search?keyword=三毛演员孟智超直言收入不够生活)
1. [勇士险胜火箭 库杜缺阵浓眉现身观战](https://so.toutiao.com/search?keyword=勇士险胜火箭%20库杜缺阵浓眉现身观战)
1. [无人机把乌军逼入地下](https://so.toutiao.com/search?keyword=无人机把乌军逼入地下)
1. [福建省纪委原书记魏晓奎被查](https://so.toutiao.com/search?keyword=福建省纪委原书记魏晓奎被查)
1. [中国第三代核潜艇即将下饺子了吗](https://so.toutiao.com/search?keyword=中国第三代核潜艇即将下饺子了吗)
1. [金正恩：中国国际地位提升鼓舞朝鲜](https://so.toutiao.com/search?keyword=金正恩：中国国际地位提升鼓舞朝鲜)
1. [专家称古巴威胁的是美国面子](https://so.toutiao.com/search?keyword=专家称古巴威胁的是美国面子)
1. [美议员：每任总统都坚持一个中国政策](https://so.toutiao.com/search?keyword=美议员：每任总统都坚持一个中国政策)
1. [GUCCI母公司CEO称客户为疯子后道歉](https://so.toutiao.com/search?keyword=GUCCI母公司CEO称客户为疯子后道歉)
1. [央视及各大卫视跨年夜阵容官宣](https://so.toutiao.com/search?keyword=央视及各大卫视跨年夜阵容官宣)
1. [伊朗官媒发布虚拟刺杀特朗普视频](https://so.toutiao.com/search?keyword=伊朗官媒发布虚拟刺杀特朗普视频)
1. [内塔尼亚胡拒搬官邸 新总理住酒店](https://so.toutiao.com/search?keyword=内塔尼亚胡拒搬官邸%20新总理住酒店)
1. [董子健带女儿逛卢浮宫](https://so.toutiao.com/search?keyword=董子健带女儿逛卢浮宫)
1. [金正恩：朝中关系发展目标“5个最”](https://so.toutiao.com/search?keyword=金正恩：朝中关系发展目标“5个最”)
1. [博主：俄乌冲突发生质变](https://so.toutiao.com/search?keyword=博主：俄乌冲突发生质变)
1. [评论员：美军无力介入台海事务](https://so.toutiao.com/search?keyword=评论员：美军无力介入台海事务)
1. [我们就要走进的2027是个怎样的年份](https://so.toutiao.com/search?keyword=我们就要走进的2027是个怎样的年份)
1. [年轻人把跨年过成了“出发的理由”](https://so.toutiao.com/search?keyword=年轻人把跨年过成了“出发的理由”)
1. [刘浩存方否认与王安宇恋情](https://so.toutiao.com/search?keyword=刘浩存方否认与王安宇恋情)
1. [邵永灵：特朗普想把古巴变成附属国](https://so.toutiao.com/search?keyword=邵永灵：特朗普想把古巴变成附属国)
1. [优质蛋白食物第一名是什么](https://so.toutiao.com/search?keyword=优质蛋白食物第一名是什么)
1. [2027年消费者愿意为什么样的汽车买单](https://so.toutiao.com/search?keyword=2027年消费者愿意为什么样的汽车买单)
1. [金价“背离”这一年](https://so.toutiao.com/search?keyword=金价“背离”这一年)
1. [英国对美动武公开说不](https://so.toutiao.com/search?keyword=英国对美动武公开说不)
1. [邱淑贞现身刘德华演唱会](https://so.toutiao.com/search?keyword=邱淑贞现身刘德华演唱会)
1. [邵永灵：高市的2026年越努力越尴尬](https://so.toutiao.com/search?keyword=邵永灵：高市的2026年越努力越尴尬)
1. [美签署豪猪法案缩短对台军售审查](https://so.toutiao.com/search?keyword=美签署豪猪法案缩短对台军售审查)
1. [国足最新集训名单出炉](https://so.toutiao.com/search?keyword=国足最新集训名单出炉)
1. [伊朗喊话向美国复仇](https://so.toutiao.com/search?keyword=伊朗喊话向美国复仇)
1. [解放军成熟造船体系是怎么炼成的](https://so.toutiao.com/search?keyword=解放军成熟造船体系是怎么炼成的)
1. [记者：追梦想再拿千万年薪不切实际](https://so.toutiao.com/search?keyword=记者：追梦想再拿千万年薪不切实际)
1. [美国“90英里论”菲律宾好好听听](https://so.toutiao.com/search?keyword=美国“90英里论”菲律宾好好听听)
1. [曝鲁比奥是美国袭击古巴主要策划者](https://so.toutiao.com/search?keyword=曝鲁比奥是美国袭击古巴主要策划者)
1. [2026年最赚钱的公司有哪些](https://so.toutiao.com/search?keyword=2026年最赚钱的公司有哪些)
1. [我国局地降温将超18℃](https://so.toutiao.com/search?keyword=我国局地降温将超18℃)
1. [特朗普签署65项法案 芯片法案未在列](https://so.toutiao.com/search?keyword=特朗普签署65项法案%20芯片法案未在列)
1. [媒体人：新疆男篮主帅姜正秀下课](https://so.toutiao.com/search?keyword=媒体人：新疆男篮主帅姜正秀下课)
1. [日籍男子涉嫌炸弹吓诈被香港警方逮捕](https://so.toutiao.com/search?keyword=日籍男子涉嫌炸弹吓诈被香港警方逮捕)
1. [曝美对古巴行动前索要核心资产遭拒](https://so.toutiao.com/search?keyword=曝美对古巴行动前索要核心资产遭拒)
1. [美股全线下跌](https://so.toutiao.com/search?keyword=美股全线下跌)
1. [2026中国经济激活“大”的潜能](https://so.toutiao.com/search?keyword=2026中国经济激活“大”的潜能)
1. [油车降几万就能让人弃电选油吗](https://so.toutiao.com/search?keyword=油车降几万就能让人弃电选油吗)
1. [2026年最后一天](https://so.toutiao.com/search?keyword=2026年最后一天)
1. [人社部明确2027年工资发放要求](https://so.toutiao.com/search?keyword=人社部明确2027年工资发放要求)
1. [多地或迎今冬以来最冷白天](https://so.toutiao.com/search?keyword=多地或迎今冬以来最冷白天)
1. [“湖南耒阳供水注入有害物质”系谣言](https://so.toutiao.com/search?keyword=“湖南耒阳供水注入有害物质”系谣言)
1. [美对古巴动武遭“四常”反对](https://so.toutiao.com/search?keyword=美对古巴动武遭“四常”反对)
1. [多国提醒民众备现金意味着什么](https://so.toutiao.com/search?keyword=多国提醒民众备现金意味着什么)
1. [新人在海底捞花2.2万办40桌婚宴](https://so.toutiao.com/search?keyword=新人在海底捞花2.2万办40桌婚宴)
1. [英超官方解释马奎尔获点判罚](https://so.toutiao.com/search?keyword=英超官方解释马奎尔获点判罚)
1. [中国第三个800公里地铁城市来了](https://so.toutiao.com/search?keyword=中国第三个800公里地铁城市来了)
1. [B费本赛季英超已直接参与13球](https://so.toutiao.com/search?keyword=B费本赛季英超已直接参与13球)
1. [女子查出肺结节未复查2年后确诊肺癌](https://so.toutiao.com/search?keyword=女子查出肺结节未复查2年后确诊肺癌)
1. [全球资产深夜跳水如何影响A股](https://so.toutiao.com/search?keyword=全球资产深夜跳水如何影响A股)
1. [古特雷斯告别纽约联合国总部](https://so.toutiao.com/search?keyword=古特雷斯告别纽约联合国总部)
1. [浓眉社媒转发抑郁相关视频](https://so.toutiao.com/search?keyword=浓眉社媒转发抑郁相关视频)
1. [央视跨年晚会阵容公布](https://so.toutiao.com/search?keyword=央视跨年晚会阵容公布)
1. [日本有识之士：必须正视侵略历史](https://so.toutiao.com/search?keyword=日本有识之士：必须正视侵略历史)
1. [英超：阿森纳2-1逆转富勒姆](https://so.toutiao.com/search?keyword=英超：阿森纳2-1逆转富勒姆)
1. [新一轮油价调整1月8日24时进行](https://so.toutiao.com/search?keyword=新一轮油价调整1月8日24时进行)
1. [上个月刚卸任 “老虎”魏晓奎落马](https://so.toutiao.com/search?keyword=上个月刚卸任%20“老虎”魏晓奎落马)
1. [曼赞比对阵利物浦先造点后假摔染黄](https://so.toutiao.com/search?keyword=曼赞比对阵利物浦先造点后假摔染黄)
1. [多国提醒民众备些现金](https://so.toutiao.com/search?keyword=多国提醒民众备些现金)
1. [马斯克谈特斯拉与Anthropic合作](https://so.toutiao.com/search?keyword=马斯克谈特斯拉与Anthropic合作)
1. [美国要的是整片加勒比吗](https://so.toutiao.com/search?keyword=美国要的是整片加勒比吗)
1. [媒体：美“中国军力报告”还是两张皮](https://so.toutiao.com/search?keyword=媒体：美“中国军力报告”还是两张皮)
1. [一条MV回顾中国男篮的2026](https://so.toutiao.com/search?keyword=一条MV回顾中国男篮的2026)
1. [春晚为什么再次选择广州](https://so.toutiao.com/search?keyword=春晚为什么再次选择广州)
1. [婚前隐瞒患双相情感障碍 婚姻被撤销](https://so.toutiao.com/search?keyword=婚前隐瞒患双相情感障碍%20婚姻被撤销)
1. [兰州监狱服刑者被打后死亡案终审落槌](https://so.toutiao.com/search?keyword=兰州监狱服刑者被打后死亡案终审落槌)
1. [古巴驻华大使谈美袭击中文说了6个字](https://so.toutiao.com/search?keyword=古巴驻华大使谈美袭击中文说了6个字)
1. [欧洲为何没能帮乌克兰扭转空战局势](https://so.toutiao.com/search?keyword=欧洲为何没能帮乌克兰扭转空战局势)
1. [AI黑客掀起“抢钱风暴”](https://so.toutiao.com/search?keyword=AI黑客掀起“抢钱风暴”)
1. [美高筑硅墙算幕难避产业链反噬](https://so.toutiao.com/search?keyword=美高筑硅墙算幕难避产业链反噬)
1. [黄立行被证实彻底退休且无复出计划](https://so.toutiao.com/search?keyword=黄立行被证实彻底退休且无复出计划)
1. [利物浦终结英超客场三轮不胜](https://so.toutiao.com/search?keyword=利物浦终结英超客场三轮不胜)
1. [Anthropic的AI模型可能试图脱离控制](https://so.toutiao.com/search?keyword=Anthropic的AI模型可能试图脱离控制)
1. [CBA常规赛北控外援里勒空砍37分](https://so.toutiao.com/search?keyword=CBA常规赛北控外援里勒空砍37分)
1. [广东发布2027年元旦交通出行研判](https://so.toutiao.com/search?keyword=广东发布2027年元旦交通出行研判)
1. [社保参保缴费的5个误区](https://so.toutiao.com/search?keyword=社保参保缴费的5个误区)
1. [上海奉贤区发生2.0级地震](https://so.toutiao.com/search?keyword=上海奉贤区发生2.0级地震)
1. [明星集体卖惨为何公众不买账](https://so.toutiao.com/search?keyword=明星集体卖惨为何公众不买账)
1. [特朗普抱怨自己做什么都得不到认可](https://so.toutiao.com/search?keyword=特朗普抱怨自己做什么都得不到认可)
1. [金正恩以最强烈措辞谴责美国](https://so.toutiao.com/search?keyword=金正恩以最强烈措辞谴责美国)
1. [超强厄尔尼诺已进入峰值状态](https://so.toutiao.com/search?keyword=超强厄尔尼诺已进入峰值状态)
1. [多人对追梦和浓眉的交易回应](https://so.toutiao.com/search?keyword=多人对追梦和浓眉的交易回应)
1. [BBA还能降多少](https://so.toutiao.com/search?keyword=BBA还能降多少)
1. [渐冻症患者参加新药试验后病情改善](https://so.toutiao.com/search?keyword=渐冻症患者参加新药试验后病情改善)
1. [台军两架F-16在美相撞损失有多大](https://so.toutiao.com/search?keyword=台军两架F-16在美相撞损失有多大)
1. [美祭出芯片维修禁令有何影响](https://so.toutiao.com/search?keyword=美祭出芯片维修禁令有何影响)
1. [金正恩：日本已成为东北亚和平毒瘤](https://so.toutiao.com/search?keyword=金正恩：日本已成为东北亚和平毒瘤)
1. [蔡磊：曾痛苦到盼望昏迷](https://so.toutiao.com/search?keyword=蔡磊：曾痛苦到盼望昏迷)
1. [美团外卖淘宝闪购分别被罚200万](https://so.toutiao.com/search?keyword=美团外卖淘宝闪购分别被罚200万)
1. [婚礼怎么操办不妨新人说了算](https://so.toutiao.com/search?keyword=婚礼怎么操办不妨新人说了算)
1. [关于年终奖的这些事你知道吗](https://so.toutiao.com/search?keyword=关于年终奖的这些事你知道吗)
1. [GPT-6.3算出马航370位置系谣言](https://so.toutiao.com/search?keyword=GPT-6.3算出马航370位置系谣言)
1. [学者：中美博弈中方还有两王炸没出](https://so.toutiao.com/search?keyword=学者：中美博弈中方还有两王炸没出)
1. [邵永灵：万斯对袭击古巴保持距离](https://so.toutiao.com/search?keyword=邵永灵：万斯对袭击古巴保持距离)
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
<!-- 最后更新时间 Thu Dec 31 2026 10:34:19 GMT+0800 (China Standard Time) -->

1. [南大碎尸案](https://www.zhihu.com/search?q=%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88)
1. [2027年手机国补正式退出](https://www.zhihu.com/search?q=2027%E5%B9%B4%E6%89%8B%E6%9C%BA%E5%9B%BD%E8%A1%A5%E6%AD%A3%E5%BC%8F%E9%80%80%E5%87%BA)
1. [鸿茅药酒案当事人谭秦东医生去世](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E6%A1%88%E5%BD%93%E4%BA%8B%E4%BA%BA%E8%B0%AD%E7%A7%A6%E4%B8%9C%E5%8C%BB%E7%94%9F%E5%8E%BB%E4%B8%96)
1. [港媒曝香港禁止尊界V800入境](https://www.zhihu.com/search?q=%E6%B8%AF%E5%AA%92%E6%9B%9D%E9%A6%99%E6%B8%AF%E7%A6%81%E6%AD%A2%E5%B0%8A%E7%95%8CV800%E5%85%A5%E5%A2%83)
1. [小米SU7碰撞测试博主获刑](https://www.zhihu.com/search?q=%E5%B0%8F%E7%B1%B3SU7%E7%A2%B0%E6%92%9E%E6%B5%8B%E8%AF%95%E5%8D%9A%E4%B8%BB%E8%8E%B7%E5%88%91)
1. [未成年女生汤泉过夜遭陌生人爬床](https://www.zhihu.com/search?q=%E6%9C%AA%E6%88%90%E5%B9%B4%E5%A5%B3%E7%94%9F%E6%B1%A4%E6%B3%89%E8%BF%87%E5%A4%9C%E9%81%AD%E9%99%8C%E7%94%9F%E4%BA%BA%E7%88%AC%E5%BA%8A)
1. [鸿茅药酒官网疑被黑](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E5%AE%98%E7%BD%91%E7%96%91%E8%A2%AB%E9%BB%91)
1. [彭博称中国AI正经历至暗时刻](https://www.zhihu.com/search?q=%E5%BD%AD%E5%8D%9A%E7%A7%B0%E4%B8%AD%E5%9B%BDAI%E6%AD%A3%E7%BB%8F%E5%8E%86%E8%87%B3%E6%9A%97%E6%97%B6%E5%88%BB)
1. [孙怡回应与吴宜泽恋情否认当小三](https://www.zhihu.com/search?q=%E5%AD%99%E6%80%A1%E5%9B%9E%E5%BA%94%E4%B8%8E%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%81%8B%E6%83%85%E5%90%A6%E8%AE%A4%E5%BD%93%E5%B0%8F%E4%B8%89)
1. [鸿茅药酒紧急下架多个线上产品](https://www.zhihu.com/search?q=%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E7%B4%A7%E6%80%A5%E4%B8%8B%E6%9E%B6%E5%A4%9A%E4%B8%AA%E7%BA%BF%E4%B8%8A%E4%BA%A7%E5%93%81)
1. [大黎曼猜想](https://www.zhihu.com/search?q=%E5%A4%A7%E9%BB%8E%E6%9B%BC%E7%8C%9C%E6%83%B3)
1. [教师遭多名学生围堵霸凌](https://www.zhihu.com/search?q=%E6%95%99%E5%B8%88%E9%81%AD%E5%A4%9A%E5%90%8D%E5%AD%A6%E7%94%9F%E5%9B%B4%E5%A0%B5%E9%9C%B8%E5%87%8C)
1. [外卖补贴十条落地](https://www.zhihu.com/search?q=%E5%A4%96%E5%8D%96%E8%A1%A5%E8%B4%B4%E5%8D%81%E6%9D%A1%E8%90%BD%E5%9C%B0)
1. [特朗普称对古巴打击完全成功](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E5%AF%B9%E5%8F%A4%E5%B7%B4%E6%89%93%E5%87%BB%E5%AE%8C%E5%85%A8%E6%88%90%E5%8A%9F)
1. [蒙古国79%国土遭白灾覆盖](https://www.zhihu.com/search?q=%E8%92%99%E5%8F%A4%E5%9B%BD79%25%E5%9B%BD%E5%9C%9F%E9%81%AD%E7%99%BD%E7%81%BE%E8%A6%86%E7%9B%96)
1. [孙怡回应与吴宜泽恋情](https://www.zhihu.com/search?q=%E5%AD%99%E6%80%A1%E5%9B%9E%E5%BA%94%E4%B8%8E%E5%90%B4%E5%AE%9C%E6%B3%BD%E6%81%8B%E6%83%85)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Thu Dec 31 2026 10:45:12 GMT+0800 (China Standard Time) -->

1. [如何看待谷歌代码被盗后，网友发现 Hugging Face 上疑似泄露的Gemini 权重是随机数？](https://www.zhihu.com/question/2121637234361364500)
1. [动保组织称白虎宫百万吞咽功能受损，且伤害或不可逆，单从视频能判断出它目前的健康情况如何吗？](https://www.zhihu.com/question/2121610130521453300)
1. [小米SU7碰撞测试博主「原来是翔翔啊」获刑一年八个月，如何从法律角度解读？给汽车测评行业带来哪些警示？](https://www.zhihu.com/question/2121887157921118000)
1. [外卖补贴「十条」落地，平台不得强制商家骑手承担补贴成本，商家、骑手和消费者将受到哪些影响？](https://www.zhihu.com/question/2121698745054262800)
1. [如何看待「大查理论」趋势？你认为对科研来说是好事还是坏事？](https://www.zhihu.com/question/2121248663334938600)
1. [美国对古巴本土发起军事行动，传统避险货币日元反而大幅贬值，原因是啥？日本经济和产业结构发生了哪些变化？](https://www.zhihu.com/question/2121588134894950400)
1. [怎么看《纽约时报》曝 Grok 秘密蒸馏 Claude 模型超一年，马斯克爆粗回应？](https://www.zhihu.com/question/2121886807457522000)
1. [港媒报道香港禁止尊界 V800 入境，召回完成后重启审批，具体是什么情况？](https://www.zhihu.com/question/2121631586970101200)
1. [冒充警察殴打少年案一审宣判，涉事三人分别获刑一年、九个月和八个月，均宣告缓刑，如何从法律角度解读？](https://www.zhihu.com/question/2121718826803000000)
1. [如果给自己颁一个 2026 年度大奖，奖项名称由你自己决定，你会给自己颁什么奖？](https://www.zhihu.com/question/2113671823065878800)
1. [如何看待演员孙怡回应与吴宜泽恋情，称「我承认对他有过好感，当小三我不认」？](https://www.zhihu.com/question/2121673702240806000)
1. [如何评价周杰伦12月30日零点发布的新的单曲《摇滚圣徒》？](https://www.zhihu.com/question/2121402981476198100)
1. [99%AI开发的国产独立游戏《装备大师》发售后卖了5w+份，对此你怎么看？](https://www.zhihu.com/question/2120909305524254000)
1. [美国为什么突然袭击古巴？](https://www.zhihu.com/question/2121171939406500600)
1. [为什么说雍正帝刻薄寡恩，有什么历史根据？](https://www.zhihu.com/question/65517877)
1. [上海虹桥站打车排队上千人，不少人想叫货拉拉载人走，平台明确禁止无货载人，抓到会有什么处罚？](https://www.zhihu.com/question/2120839097128428500)
1. [如何看待GTA6 演员称"成年人玩游戏浪费时间"，自己戏里用三年敬业演活反派、戏外坦言自己从不玩游戏？](https://www.zhihu.com/question/2120932030812796400)
1. [打假网红「铁头」敲诈勒索案二审维持原判获刑八年，该判罚的依据是什么？](https://www.zhihu.com/question/2120921583426590500)
1. [GTA6发售后当地汽车盗窃报警降33%，同期抢劫降一半，游戏真能压住现实犯罪吗？](https://www.zhihu.com/question/2113236654504809000)
1. [酒壮「新」人胆。第一次去老丈人家你们紧张吗？](https://www.zhihu.com/question/2119419908639429600)
1. [《斗破苍穹》里萧炎的成功，是主要靠自己的努力和天赋，还是靠自己的主角光环和气运加身？](https://www.zhihu.com/question/1932694434811732000)
1. [2027年手机退出国补，深圳却宣布购买超 6000 元的手机补贴500元，为什么要专给高端手机发补贴？](https://www.zhihu.com/question/2121572756496181200)
1. [广东男子在漠河零下 36℃室外露营过夜被民警劝阻，嘴硬称自己能负责，极寒户外露营该注意什么？](https://www.zhihu.com/question/2119929023124001800)
1. [勇士四换一拿下浓眉，对争冠帮助多大？浓眉戴维斯适合勇士体系吗？](https://www.zhihu.com/question/2121516235225679400)
1. [网友称妈妈在中日友好医院就诊后被大数据筛查出胰腺疾病风险，为什么 AI 能从胸部 CT 发现胰腺问题？](https://www.zhihu.com/question/2121202620434085000)
1. [从三年累销超 160 万辆，到比亚迪第二代海鸥上市即热销，这款纯电车凭什么能火两代？](https://www.zhihu.com/question/2121602619328165000)
1. [摩尔线程MTT S180"庐山"游戏显卡实际游戏性能表现对标什么？](https://www.zhihu.com/question/2121200390083441200)
1. [如何评价钟楚曦、尹昉主演的电视剧《明日乐园》？](https://www.zhihu.com/question/2119552174019696000)
1. [人到一定阶段，为什么慢慢不再热衷于向别人解释自己了？](https://www.zhihu.com/question/2120670040198477300)
1. [主流二次元游戏为什么都没有捏脸功能？](https://www.zhihu.com/question/2102442163707590100)
1. [南京警方回应「南大碎尸案」仍在持续盯办，30 年命案积案通常如何「盯办」？还有哪些破案突破口？](https://www.zhihu.com/question/2121323967889928400)
1. [美团外卖、淘宝闪购擅自修改商家价格、上架活动被罚200万，平台为何干预商家经营？普通消费者会受何影响？](https://www.zhihu.com/question/2121666964028520000)
1. [台球厅里以赌球为生的人台球技术有多好？](https://www.zhihu.com/question/51635339)
1. [老版《西游记》好在哪里？为什么现在技术进步了反而拍不出经典来了？](https://www.zhihu.com/question/20527350)
1. [你人生里有没有一个时刻，让你想迫不及待地找人碰一杯?](https://www.zhihu.com/question/2119416754543908600)
1. [怎么看 Anthropic 刚道歉下架数据收集，Claude 又被曝藏有两套设备指纹采集系统？](https://www.zhihu.com/question/2121624287287173600)
1. [为什么对敌人从来刻薄的武则天却十分欣赏骆宾王的檄文？](https://www.zhihu.com/question/2055007448096888300)
1. [2026 年 1-11 月中国汽车出口 1092 万辆增 49%，后续增长空间有多大？](https://www.zhihu.com/question/2119951116012106200)
1. [怎么看「后千禧年数学难题」首题提出仅4天，匿名者上传1816万行代码，已通过MIT四项验证？](https://www.zhihu.com/question/2121370976994776600)
1. [怎么看《纽约时报》曝 Meta 首席 AI 官闭门录音，称人类太蠢了，AI 连创业者都能取代？](https://www.zhihu.com/question/2121516307178861000)
1. [临床医学和计算机专业哪个更适合长期职业发展？](https://www.zhihu.com/question/2009067853282824700)
1. [中公教育四连跌停，公司提示退市风险，何以至此？](https://www.zhihu.com/question/2121185778281870300)
1. [班主任用戒尺打伤学生眉部致其缝针，教育局已责令涉事教师道歉，将该生调到其他班，如何评价这一处理结果？](https://www.zhihu.com/question/2121657114259215000)
1. [李阳街头下跪致敬环卫工人，网友质疑其博流量，为啥这件事会引起争议？这种 「致敬」算不算消费劳动者？](https://www.zhihu.com/question/2121570204727646000)
1. [简单好吃的懒人晚餐，大家都吃什么？](https://www.zhihu.com/question/1940347679289868800)
1. [你有没有因为一个不起眼的词，一路查下去挖出一段完全没想到的历史？](https://www.zhihu.com/question/2119193238863078000)
1. [AI都可以证明黎曼猜想了，人类还有必要学数学吗？](https://www.zhihu.com/question/2107894836246462700)
1. [ubuntu 等 Linux 发行版为什么对中文输入法这么不友好？](https://www.zhihu.com/question/654618183)
1. [知足是不是代表不求上进？](https://www.zhihu.com/question/2086008113015141400)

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
<!-- 最后更新时间 Thu Dec 31 2026 14:50:08 GMT+0800 (China Standard Time) -->

1. [新年贺词里的中国](https://s.weibo.com//weibo?q=%23%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D%E9%87%8C%E7%9A%84%E4%B8%AD%E5%9B%BD%23&Refer=new_time)
1. [跨年节目单](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E8%8A%82%E7%9B%AE%E5%8D%95&t=31&band_rank=1&Refer=top)
1. [吴宜泽目前世界排名第一](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E7%9B%AE%E5%89%8D%E4%B8%96%E7%95%8C%E6%8E%92%E5%90%8D%E7%AC%AC%E4%B8%80%23&t=31&band_rank=2&Refer=top)
1. [九张海报看见非遗中国](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E5%BC%A0%E6%B5%B7%E6%8A%A5%E7%9C%8B%E8%A7%81%E9%9D%9E%E9%81%97%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=3&Refer=top)
1. [影石高管炮轰大疆](https://s.weibo.com//weibo?q=%23%E5%BD%B1%E7%9F%B3%E9%AB%98%E7%AE%A1%E7%82%AE%E8%BD%B0%E5%A4%A7%E7%96%86%23&t=31&band_rank=4&Refer=top)
1. [紫色大丽花大结局](https://s.weibo.com//weibo?q=%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%E5%A4%A7%E7%BB%93%E5%B1%80&t=31&band_rank=5&Refer=top)
1. [许飞工作室说后会无期](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%B7%A5%E4%BD%9C%E5%AE%A4%E8%AF%B4%E5%90%8E%E4%BC%9A%E6%97%A0%E6%9C%9F%23&t=31&band_rank=6&Refer=top)
1. [AI普通用户和重度用户的区别](https://s.weibo.com//weibo?q=AI%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E5%92%8C%E9%87%8D%E5%BA%A6%E7%94%A8%E6%88%B7%E7%9A%84%E5%8C%BA%E5%88%AB&t=31&band_rank=7&Refer=top)
1. [湖南卫视跨年节目单](https://s.weibo.com//weibo?q=%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E8%8A%82%E7%9B%AE%E5%8D%95&t=31&band_rank=8&Refer=top)
1. [猥亵儿童教师脱岗服刑仍领薪37万](https://s.weibo.com//weibo?q=%23%E7%8C%A5%E4%BA%B5%E5%84%BF%E7%AB%A5%E6%95%99%E5%B8%88%E8%84%B1%E5%B2%97%E6%9C%8D%E5%88%91%E4%BB%8D%E9%A2%86%E8%96%AA37%E4%B8%87%23&t=31&band_rank=9&Refer=top)
1. [商务部调整对加反歧视措施](https://s.weibo.com//weibo?q=%E5%95%86%E5%8A%A1%E9%83%A8%E8%B0%83%E6%95%B4%E5%AF%B9%E5%8A%A0%E5%8F%8D%E6%AD%A7%E8%A7%86%E6%8E%AA%E6%96%BD&t=31&band_rank=10&Refer=top)
1. [赵丽颖 浪琴](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%20%E6%B5%AA%E7%90%B4&t=31&band_rank=11&Refer=top)
1. [欠银行十几万没还用9999手机号抵债](https://s.weibo.com//weibo?q=%23%E6%AC%A0%E9%93%B6%E8%A1%8C%E5%8D%81%E5%87%A0%E4%B8%87%E6%B2%A1%E8%BF%98%E7%94%A89999%E6%89%8B%E6%9C%BA%E5%8F%B7%E6%8A%B5%E5%80%BA%23&t=31&band_rank=12&Refer=top)
1. [厉娜什么都没说就看着许飞](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E4%BB%80%E4%B9%88%E9%83%BD%E6%B2%A1%E8%AF%B4%E5%B0%B1%E7%9C%8B%E7%9D%80%E8%AE%B8%E9%A3%9E%23&t=31&band_rank=13&Refer=top)
1. [跨年吃12颗葡萄许愿](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E5%90%8312%E9%A2%97%E8%91%A1%E8%90%84%E8%AE%B8%E6%84%BF&t=31&band_rank=14&Refer=top)
1. [后会友期 线面繁殖](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E7%BA%BF%E9%9D%A2%E7%B9%81%E6%AE%96&t=31&band_rank=15&Refer=top)
1. [浪琴客服回应赵丽颖代言到期](https://s.weibo.com//weibo?q=%23%E6%B5%AA%E7%90%B4%E5%AE%A2%E6%9C%8D%E5%9B%9E%E5%BA%94%E8%B5%B5%E4%B8%BD%E9%A2%96%E4%BB%A3%E8%A8%80%E5%88%B0%E6%9C%9F%23&t=31&band_rank=16&Refer=top)
1. [董子健评论区现状](https://s.weibo.com//weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=17&Refer=top)
1. [孙怡聊天记录](https://s.weibo.com//weibo?q=%23%E5%AD%99%E6%80%A1%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=18&Refer=top)
1. [记者实探青稚公司现场大门紧闭](https://s.weibo.com//weibo?q=%23%E8%AE%B0%E8%80%85%E5%AE%9E%E6%8E%A2%E9%9D%92%E7%A8%9A%E5%85%AC%E5%8F%B8%E7%8E%B0%E5%9C%BA%E5%A4%A7%E9%97%A8%E7%B4%A7%E9%97%AD%23&t=31&band_rank=19&Refer=top)
1. [个税确认今日截止](https://s.weibo.com//weibo?q=%23%E4%B8%AA%E7%A8%8E%E7%A1%AE%E8%AE%A4%E4%BB%8A%E6%97%A5%E6%88%AA%E6%AD%A2%23&t=31&band_rank=20&Refer=top)
1. [张萌老公觉得马天宇不下车是脚崴了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E8%80%81%E5%85%AC%E8%A7%89%E5%BE%97%E9%A9%AC%E5%A4%A9%E5%AE%87%E4%B8%8D%E4%B8%8B%E8%BD%A6%E6%98%AF%E8%84%9A%E5%B4%B4%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [现发第一季总编剧力挺金晨](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%8F%91%E7%AC%AC%E4%B8%80%E5%AD%A3%E6%80%BB%E7%BC%96%E5%89%A7%E5%8A%9B%E6%8C%BA%E9%87%91%E6%99%A8%23&t=31&band_rank=22&Refer=top)
1. [特好喝只需0.07秒](https://s.weibo.com//weibo?q=%23%E7%89%B9%E5%A5%BD%E5%96%9D%E5%8F%AA%E9%9C%800.07%E7%A7%92%23&t=31&band_rank=23&Refer=top)
1. [湖南卫视跨年晚会陪看节目单](https://s.weibo.com//weibo?q=%23%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%99%9A%E4%BC%9A%E9%99%AA%E7%9C%8B%E8%8A%82%E7%9B%AE%E5%8D%95%23&t=31&band_rank=24&Refer=top)
1. [董子健带女儿逛卢浮宫](https://s.weibo.com//weibo?q=%23%E8%91%A3%E5%AD%90%E5%81%A5%E5%B8%A6%E5%A5%B3%E5%84%BF%E9%80%9B%E5%8D%A2%E6%B5%AE%E5%AE%AB%23&t=31&band_rank=25&Refer=top)
1. [檀健次爆料的大惊喜是什么](https://s.weibo.com//weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E7%88%86%E6%96%99%E7%9A%84%E5%A4%A7%E6%83%8A%E5%96%9C%E6%98%AF%E4%BB%80%E4%B9%88%23&t=31&band_rank=26&Refer=top)
1. [导师直播怒斥CP粉](https://s.weibo.com//weibo?q=%E5%AF%BC%E5%B8%88%E7%9B%B4%E6%92%AD%E6%80%92%E6%96%A5CP%E7%B2%89&t=31&band_rank=27&Refer=top)
1. [铜价瞬间飙涨](https://s.weibo.com//weibo?q=%23%E9%93%9C%E4%BB%B7%E7%9E%AC%E9%97%B4%E9%A3%99%E6%B6%A8%23&t=31&band_rank=28&Refer=top)
1. [伊媒发布虚拟刺杀特朗普视频](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E5%AA%92%E5%8F%91%E5%B8%83%E8%99%9A%E6%8B%9F%E5%88%BA%E6%9D%80%E7%89%B9%E6%9C%97%E6%99%AE%E8%A7%86%E9%A2%91%23&t=31&band_rank=29&Refer=top)
1. [男孩为全班没作业憋笑差点憋出内伤](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%A9%E4%B8%BA%E5%85%A8%E7%8F%AD%E6%B2%A1%E4%BD%9C%E4%B8%9A%E6%86%8B%E7%AC%91%E5%B7%AE%E7%82%B9%E6%86%8B%E5%87%BA%E5%86%85%E4%BC%A4%23&t=31&band_rank=30&Refer=top)
1. [代体检卖家称1天收入可达七八万](https://s.weibo.com//weibo?q=%23%E4%BB%A3%E4%BD%93%E6%A3%80%E5%8D%96%E5%AE%B6%E7%A7%B01%E5%A4%A9%E6%94%B6%E5%85%A5%E5%8F%AF%E8%BE%BE%E4%B8%83%E5%85%AB%E4%B8%87%23&t=31&band_rank=31&Refer=top)
1. [曾辉红包](https://s.weibo.com//weibo?q=%E6%9B%BE%E8%BE%89%E7%BA%A2%E5%8C%85&t=31&band_rank=32&Refer=top)
1. [沈腾贾玲关晓彤宋亚轩合体出场](https://s.weibo.com//weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E7%8E%B2%E5%85%B3%E6%99%93%E5%BD%A4%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%90%88%E4%BD%93%E5%87%BA%E5%9C%BA%23&t=31&band_rank=33&Refer=top)
1. [跨年红包](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E7%BA%A2%E5%8C%85&t=31&band_rank=34&Refer=top)
1. [李阳下跪致敬环卫工后又向猪肉鞠躬](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%98%B3%E4%B8%8B%E8%B7%AA%E8%87%B4%E6%95%AC%E7%8E%AF%E5%8D%AB%E5%B7%A5%E5%90%8E%E5%8F%88%E5%90%91%E7%8C%AA%E8%82%89%E9%9E%A0%E8%BA%AC%23&t=31&band_rank=35&Refer=top)
1. [黄景瑜 站在城市天际线](https://s.weibo.com//weibo?q=%E9%BB%84%E6%99%AF%E7%91%9C%20%E7%AB%99%E5%9C%A8%E5%9F%8E%E5%B8%82%E5%A4%A9%E9%99%85%E7%BA%BF&t=31&band_rank=36&Refer=top)
1. [双手做羊蹄美甲要800元](https://s.weibo.com//weibo?q=%23%E5%8F%8C%E6%89%8B%E5%81%9A%E7%BE%8A%E8%B9%84%E7%BE%8E%E7%94%B2%E8%A6%81800%E5%85%83%23&t=31&band_rank=37&Refer=top)
1. [丁禹兮红包](https://s.weibo.com//weibo?q=%E4%B8%81%E7%A6%B9%E5%85%AE%E7%BA%A2%E5%8C%85&t=31&band_rank=38&Refer=top)
1. [帝国理工一天烧掉打工人一月工资](https://s.weibo.com//weibo?q=%E5%B8%9D%E5%9B%BD%E7%90%86%E5%B7%A5%E4%B8%80%E5%A4%A9%E7%83%A7%E6%8E%89%E6%89%93%E5%B7%A5%E4%BA%BA%E4%B8%80%E6%9C%88%E5%B7%A5%E8%B5%84&t=31&band_rank=39&Refer=top)
1. [马嘉祺张子枫新剧奔现了21年](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E5%BC%A0%E5%AD%90%E6%9E%AB%E6%96%B0%E5%89%A7%E5%A5%94%E7%8E%B0%E4%BA%8621%E5%B9%B4%23&t=31&band_rank=40&Refer=top)
1. [腾讯全员信](https://s.weibo.com//weibo?q=%23%E8%85%BE%E8%AE%AF%E5%85%A8%E5%91%98%E4%BF%A1%23&t=31&band_rank=41&Refer=top)
1. [白小纯青稚你们俩太那个了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E4%BD%A0%E4%BB%AC%E4%BF%A9%E5%A4%AA%E9%82%A3%E4%B8%AA%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [王俊凯听到杨超越卡路里的反应](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E5%90%AC%E5%88%B0%E6%9D%A8%E8%B6%85%E8%B6%8A%E5%8D%A1%E8%B7%AF%E9%87%8C%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=43&Refer=top)
1. [九尾在直播里放周深的英文专辑](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E5%B0%BE%E5%9C%A8%E7%9B%B4%E6%92%AD%E9%87%8C%E6%94%BE%E5%91%A8%E6%B7%B1%E7%9A%84%E8%8B%B1%E6%96%87%E4%B8%93%E8%BE%91%23&t=31&band_rank=44&Refer=top)
1. [孙怡 吴宜泽](https://s.weibo.com//weibo?q=%E5%AD%99%E6%80%A1%20%E5%90%B4%E5%AE%9C%E6%B3%BD&t=31&band_rank=45&Refer=top)
1. [下周还有后会友期](https://s.weibo.com//weibo?q=%23%E4%B8%8B%E5%91%A8%E8%BF%98%E6%9C%89%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23&t=31&band_rank=46&Refer=top)
1. [同母异父哥哥无家可归我转100块](https://s.weibo.com//weibo?q=%E5%90%8C%E6%AF%8D%E5%BC%82%E7%88%B6%E5%93%A5%E5%93%A5%E6%97%A0%E5%AE%B6%E5%8F%AF%E5%BD%92%E6%88%91%E8%BD%AC100%E5%9D%97&t=31&band_rank=47&Refer=top)
1. [曼联2比0桑德兰](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%942%E6%AF%940%E6%A1%91%E5%BE%B7%E5%85%B0&t=31&band_rank=48&Refer=top)
1. [加班时突然收到资助妹妹的成绩单](https://s.weibo.com//weibo?q=%23%E5%8A%A0%E7%8F%AD%E6%97%B6%E7%AA%81%E7%84%B6%E6%94%B6%E5%88%B0%E8%B5%84%E5%8A%A9%E5%A6%B9%E5%A6%B9%E7%9A%84%E6%88%90%E7%BB%A9%E5%8D%95%23&t=31&band_rank=49&Refer=top)
1. [这个调料包设计就很合理](https://s.weibo.com//weibo?q=%23%E8%BF%99%E4%B8%AA%E8%B0%83%E6%96%99%E5%8C%85%E8%AE%BE%E8%AE%A1%E5%B0%B1%E5%BE%88%E5%90%88%E7%90%86%23&t=31&band_rank=50&Refer=top)
1. [习近平主席2026外交印记](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E5%B8%AD2026%E5%A4%96%E4%BA%A4%E5%8D%B0%E8%AE%B0%23&Refer=new_time)
1. [这种后背痛不是肩周炎是心梗](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%A7%8D%E5%90%8E%E8%83%8C%E7%97%9B%E4%B8%8D%E6%98%AF%E8%82%A9%E5%91%A8%E7%82%8E%E6%98%AF%E5%BF%83%E6%A2%97%23&t=31&band_rank=1&Refer=top)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=2&Refer=top)
1. [节前市场供应丰富消费持续升温](https://s.weibo.com//weibo?q=%23%E8%8A%82%E5%89%8D%E5%B8%82%E5%9C%BA%E4%BE%9B%E5%BA%94%E4%B8%B0%E5%AF%8C%E6%B6%88%E8%B4%B9%E6%8C%81%E7%BB%AD%E5%8D%87%E6%B8%A9%23&t=31&band_rank=3&Refer=top)
1. [科技巨头承认破坏性扫描纸质书训练AI](https://s.weibo.com//weibo?q=%23%E7%A7%91%E6%8A%80%E5%B7%A8%E5%A4%B4%E6%89%BF%E8%AE%A4%E7%A0%B4%E5%9D%8F%E6%80%A7%E6%89%AB%E6%8F%8F%E7%BA%B8%E8%B4%A8%E4%B9%A6%E8%AE%AD%E7%BB%83AI%23&t=31&band_rank=4&Refer=top)
1. [反诈老陈回应辞职后投资接连亏损](https://s.weibo.com//weibo?q=%23%E5%8F%8D%E8%AF%88%E8%80%81%E9%99%88%E5%9B%9E%E5%BA%94%E8%BE%9E%E8%81%8C%E5%90%8E%E6%8A%95%E8%B5%84%E6%8E%A5%E8%BF%9E%E4%BA%8F%E6%8D%9F%23&t=31&band_rank=5&Refer=top)
1. [金价700多专柜1000多的原因](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=6&Refer=top)
1. [医生谈小羊蹄美甲健康风险](https://s.weibo.com//weibo?q=%23%E5%8C%BB%E7%94%9F%E8%B0%88%E5%B0%8F%E7%BE%8A%E8%B9%84%E7%BE%8E%E7%94%B2%E5%81%A5%E5%BA%B7%E9%A3%8E%E9%99%A9%23&t=31&band_rank=7&Refer=top)
1. [越来越多攻击者尝试入侵银行系统](https://s.weibo.com//weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E6%94%BB%E5%87%BB%E8%80%85%E5%B0%9D%E8%AF%95%E5%85%A5%E4%BE%B5%E9%93%B6%E8%A1%8C%E7%B3%BB%E7%BB%9F%23&t=31&band_rank=8&Refer=top)
1. [曼联开场闪击桑德兰](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%94%E5%BC%80%E5%9C%BA%E9%97%AA%E5%87%BB%E6%A1%91%E5%BE%B7%E5%85%B0&t=31&band_rank=9&Refer=top)
1. [美顺与长生作者没等到开播](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E4%BD%9C%E8%80%85%E6%B2%A1%E7%AD%89%E5%88%B0%E5%BC%80%E6%92%AD%23&t=31&band_rank=10&Refer=top)
1. [吴宜泽女朋友](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%A5%B3%E6%9C%8B%E5%8F%8B%23&t=31&band_rank=11&Refer=top)
1. [董子健评论区现状](https://s.weibo.com//weibo?q=%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6&t=31&band_rank=12&Refer=top)
1. [许晴快58岁了](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E6%99%B4%E5%BF%AB58%E5%B2%81%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [小米机器人洗衣叠衣超25分钟](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%B4%97%E8%A1%A3%E5%8F%A0%E8%A1%A3%E8%B6%8525%E5%88%86%E9%92%9F&t=31&band_rank=14&Refer=top)
1. [2027新国补来了](https://s.weibo.com//weibo?q=%232027%E6%96%B0%E5%9B%BD%E8%A1%A5%E6%9D%A5%E4%BA%86%23&t=31&band_rank=15&Refer=top)
1. [蒙淇淇为孙怡发声](https://s.weibo.com//weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%AD%99%E6%80%A1%E5%8F%91%E5%A3%B0%23&t=31&band_rank=16&Refer=top)
1. [吴宜泽这是承认了吗](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E8%BF%99%E6%98%AF%E6%89%BF%E8%AE%A4%E4%BA%86%E5%90%97%23&t=31&band_rank=17&Refer=top)
1. [日本85岁独居老太一天只吃一顿饭](https://s.weibo.com//weibo?q=%E6%97%A5%E6%9C%AC85%E5%B2%81%E7%8B%AC%E5%B1%85%E8%80%81%E5%A4%AA%E4%B8%80%E5%A4%A9%E5%8F%AA%E5%90%83%E4%B8%80%E9%A1%BF%E9%A5%AD&t=31&band_rank=18&Refer=top)
1. [鸿茅药酒零售额7年大降超九成](https://s.weibo.com//weibo?q=%23%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E9%9B%B6%E5%94%AE%E9%A2%9D7%E5%B9%B4%E5%A4%A7%E9%99%8D%E8%B6%85%E4%B9%9D%E6%88%90%23&t=31&band_rank=19&Refer=top)
1. [四大卫视跨年神级舞台](https://s.weibo.com//weibo?q=%23%E5%9B%9B%E5%A4%A7%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E7%A5%9E%E7%BA%A7%E8%88%9E%E5%8F%B0%23&t=31&band_rank=20&Refer=top)
1. [孙怡曾说李小冉只能找二婚带孩子的](https://s.weibo.com//weibo?q=%E5%AD%99%E6%80%A1%E6%9B%BE%E8%AF%B4%E6%9D%8E%E5%B0%8F%E5%86%89%E5%8F%AA%E8%83%BD%E6%89%BE%E4%BA%8C%E5%A9%9A%E5%B8%A6%E5%AD%A9%E5%AD%90%E7%9A%84&t=31&band_rank=21&Refer=top)
1. [原来不是178不高](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E4%B8%8D%E6%98%AF178%E4%B8%8D%E9%AB%98%23&t=31&band_rank=22&Refer=top)
1. [发朋友圈忘记屏蔽房东](https://s.weibo.com//weibo?q=%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%BF%98%E8%AE%B0%E5%B1%8F%E8%94%BD%E6%88%BF%E4%B8%9C&t=31&band_rank=23&Refer=top)
1. [刘宇宁男人最好的医美](https://s.weibo.com//weibo?q=%E5%88%98%E5%AE%87%E5%AE%81%E7%94%B7%E4%BA%BA%E6%9C%80%E5%A5%BD%E7%9A%84%E5%8C%BB%E7%BE%8E&t=31&band_rank=24&Refer=top)
1. [妈妈才50多岁就不愿学买票](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E6%89%8D50%E5%A4%9A%E5%B2%81%E5%B0%B1%E4%B8%8D%E6%84%BF%E5%AD%A6%E4%B9%B0%E7%A5%A8&t=31&band_rank=25&Refer=top)
1. [三星堆时间管理中](https://s.weibo.com//weibo?q=%E4%B8%89%E6%98%9F%E5%A0%86%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%AD&t=31&band_rank=26&Refer=top)
1. [宫百万已玩上新玩具活泼不少](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E5%B7%B2%E7%8E%A9%E4%B8%8A%E6%96%B0%E7%8E%A9%E5%85%B7%E6%B4%BB%E6%B3%BC%E4%B8%8D%E5%B0%91%23&t=31&band_rank=27&Refer=top)
1. [吴克群跪送老兵骨灰遭台政客羞辱](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%85%8B%E7%BE%A4%E8%B7%AA%E9%80%81%E8%80%81%E5%85%B5%E9%AA%A8%E7%81%B0%E9%81%AD%E5%8F%B0%E6%94%BF%E5%AE%A2%E7%BE%9E%E8%BE%B1%23&t=31&band_rank=28&Refer=top)
1. [孙子不顾反对抱起弥留奶奶](https://s.weibo.com//weibo?q=%E5%AD%99%E5%AD%90%E4%B8%8D%E9%A1%BE%E5%8F%8D%E5%AF%B9%E6%8A%B1%E8%B5%B7%E5%BC%A5%E7%95%99%E5%A5%B6%E5%A5%B6&t=31&band_rank=29&Refer=top)
1. [婆婆不让长生抱儿子的原因](https://s.weibo.com//weibo?q=%23%E5%A9%86%E5%A9%86%E4%B8%8D%E8%AE%A9%E9%95%BF%E7%94%9F%E6%8A%B1%E5%84%BF%E5%AD%90%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=30&Refer=top)
1. [一条plog告别2026](https://s.weibo.com//weibo?q=%23%E4%B8%80%E6%9D%A1plog%E5%91%8A%E5%88%AB2026%23&t=31&band_rank=31&Refer=top)
1. [仿佛一下子瞬间老了10岁](https://s.weibo.com//weibo?q=%23%E4%BB%BF%E4%BD%9B%E4%B8%80%E4%B8%8B%E5%AD%90%E7%9E%AC%E9%97%B4%E8%80%81%E4%BA%8610%E5%B2%81%23&t=31&band_rank=32&Refer=top)
1. [周深登顶世界专辑榜TOP1](https://s.weibo.com//weibo?q=%E5%91%A8%E6%B7%B1%E7%99%BB%E9%A1%B6%E4%B8%96%E7%95%8C%E4%B8%93%E8%BE%91%E6%A6%9CTOP1&t=31&band_rank=33&Refer=top)
1. [现金或将重回主流支付手段宝座](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E9%87%91%E6%88%96%E5%B0%86%E9%87%8D%E5%9B%9E%E4%B8%BB%E6%B5%81%E6%94%AF%E4%BB%98%E6%89%8B%E6%AE%B5%E5%AE%9D%E5%BA%A7%23&t=31&band_rank=34&Refer=top)
1. [入职1个月新主播碰倒3辆张雪机车](https://s.weibo.com//weibo?q=%23%E5%85%A5%E8%81%8C1%E4%B8%AA%E6%9C%88%E6%96%B0%E4%B8%BB%E6%92%AD%E7%A2%B0%E5%80%923%E8%BE%86%E5%BC%A0%E9%9B%AA%E6%9C%BA%E8%BD%A6%23&t=31&band_rank=35&Refer=top)
1. [年度心情 别到时候抓小三抓到我了](https://s.weibo.com//weibo?q=%E5%B9%B4%E5%BA%A6%E5%BF%83%E6%83%85%20%E5%88%AB%E5%88%B0%E6%97%B6%E5%80%99%E6%8A%93%E5%B0%8F%E4%B8%89%E6%8A%93%E5%88%B0%E6%88%91%E4%BA%86&t=31&band_rank=36&Refer=top)
1. [前经纪人回应金晨人品](https://s.weibo.com//weibo?q=%23%E5%89%8D%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%9B%9E%E5%BA%94%E9%87%91%E6%99%A8%E4%BA%BA%E5%93%81%23&t=31&band_rank=37&Refer=top)
1. [正规黄金回收不会完全烧化别被忽悠](https://s.weibo.com//weibo?q=%23%E6%AD%A3%E8%A7%84%E9%BB%84%E9%87%91%E5%9B%9E%E6%94%B6%E4%B8%8D%E4%BC%9A%E5%AE%8C%E5%85%A8%E7%83%A7%E5%8C%96%E5%88%AB%E8%A2%AB%E5%BF%BD%E6%82%A0%23&t=31&band_rank=38&Refer=top)
1. [田曦薇告别2026](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E5%91%8A%E5%88%AB2026%23&t=31&band_rank=39&Refer=top)
1. [白小纯商务投票双破亿](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%95%86%E5%8A%A1%E6%8A%95%E7%A5%A8%E5%8F%8C%E7%A0%B4%E4%BA%BF%23&t=31&band_rank=40&Refer=top)
1. [比亚迪高管称美国车企没竞争力](https://s.weibo.com//weibo?q=%E6%AF%94%E4%BA%9A%E8%BF%AA%E9%AB%98%E7%AE%A1%E7%A7%B0%E7%BE%8E%E5%9B%BD%E8%BD%A6%E4%BC%81%E6%B2%A1%E7%AB%9E%E4%BA%89%E5%8A%9B&t=31&band_rank=41&Refer=top)
1. [鸿茅药酒产品功效表述长期存在争议](https://s.weibo.com//weibo?q=%23%E9%B8%BF%E8%8C%85%E8%8D%AF%E9%85%92%E4%BA%A7%E5%93%81%E5%8A%9F%E6%95%88%E8%A1%A8%E8%BF%B0%E9%95%BF%E6%9C%9F%E5%AD%98%E5%9C%A8%E4%BA%89%E8%AE%AE%23&t=31&band_rank=42&Refer=top)
1. [宁德时代广告商标缩到和大众一样大](https://s.weibo.com//weibo?q=%E5%AE%81%E5%BE%B7%E6%97%B6%E4%BB%A3%E5%B9%BF%E5%91%8A%E5%95%86%E6%A0%87%E7%BC%A9%E5%88%B0%E5%92%8C%E5%A4%A7%E4%BC%97%E4%B8%80%E6%A0%B7%E5%A4%A7&t=31&band_rank=43&Refer=top)
1. [拿外卖没穿衣服被机器人拍](https://s.weibo.com//weibo?q=%E6%8B%BF%E5%A4%96%E5%8D%96%E6%B2%A1%E7%A9%BF%E8%A1%A3%E6%9C%8D%E8%A2%AB%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%8B%8D&t=31&band_rank=44&Refer=top)
1. [妈妈每月给女儿3000不催婚](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E6%AF%8F%E6%9C%88%E7%BB%99%E5%A5%B3%E5%84%BF3000%E4%B8%8D%E5%82%AC%E5%A9%9A&t=31&band_rank=45&Refer=top)
1. [古巴内部官员向美国泄露无人机照片](https://s.weibo.com//weibo?q=%E5%8F%A4%E5%B7%B4%E5%86%85%E9%83%A8%E5%AE%98%E5%91%98%E5%90%91%E7%BE%8E%E5%9B%BD%E6%B3%84%E9%9C%B2%E6%97%A0%E4%BA%BA%E6%9C%BA%E7%85%A7%E7%89%87&t=31&band_rank=46&Refer=top)
1. [金莎可以原谅我吗](https://s.weibo.com//weibo?q=%23%E9%87%91%E8%8E%8E%E5%8F%AF%E4%BB%A5%E5%8E%9F%E8%B0%85%E6%88%91%E5%90%97%23&t=31&band_rank=47&Refer=top)
1. [发明这样种菜的简直天才](https://s.weibo.com//weibo?q=%23%E5%8F%91%E6%98%8E%E8%BF%99%E6%A0%B7%E7%A7%8D%E8%8F%9C%E7%9A%84%E7%AE%80%E7%9B%B4%E5%A4%A9%E6%89%8D%23&t=31&band_rank=48&Refer=top)
1. [跨年红包阵容](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E7%BA%A2%E5%8C%85%E9%98%B5%E5%AE%B9&t=31&band_rank=49&Refer=top)
1. [苏醒夸青稚白小纯](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E9%86%92%E5%A4%B8%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=50&Refer=top)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=1&Refer=top)
1. [美顺与长生作者没等到开播](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E4%BD%9C%E8%80%85%E6%B2%A1%E7%AD%89%E5%88%B0%E5%BC%80%E6%92%AD%23&t=31&band_rank=2&Refer=top)
1. [2027年这些新规将影响你我](https://s.weibo.com//weibo?q=%232027%E5%B9%B4%E8%BF%99%E4%BA%9B%E6%96%B0%E8%A7%84%E5%B0%86%E5%BD%B1%E5%93%8D%E4%BD%A0%E6%88%91%23&t=31&band_rank=3&Refer=top)
1. [越来越多攻击者尝试入侵银行系统](https://s.weibo.com//weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E6%94%BB%E5%87%BB%E8%80%85%E5%B0%9D%E8%AF%95%E5%85%A5%E4%BE%B5%E9%93%B6%E8%A1%8C%E7%B3%BB%E7%BB%9F%23&t=31&band_rank=5&Refer=top)
1. [董子健评论区现状](https://s.weibo.com//weibo?q=%E8%91%A3%E5%AD%90%E5%81%A5%E8%AF%84%E8%AE%BA%E5%8C%BA%E7%8E%B0%E7%8A%B6&t=31&band_rank=6&Refer=top)
1. [爆料人还在锤孙怡](https://s.weibo.com//weibo?q=%23%E7%88%86%E6%96%99%E4%BA%BA%E8%BF%98%E5%9C%A8%E9%94%A4%E5%AD%99%E6%80%A1%23&t=31&band_rank=7&Refer=top)
1. [吴宜泽这是承认了吗](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%9C%E6%B3%BD%E8%BF%99%E6%98%AF%E6%89%BF%E8%AE%A4%E4%BA%86%E5%90%97%23&t=31&band_rank=8&Refer=top)
1. [女子公筷吃散装区面食超市整盆销毁](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%85%AC%E7%AD%B7%E5%90%83%E6%95%A3%E8%A3%85%E5%8C%BA%E9%9D%A2%E9%A3%9F%E8%B6%85%E5%B8%82%E6%95%B4%E7%9B%86%E9%94%80%E6%AF%81%23&t=31&band_rank=9&Refer=top)
1. [这种后背痛不是肩周炎是心梗](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%A7%8D%E5%90%8E%E8%83%8C%E7%97%9B%E4%B8%8D%E6%98%AF%E8%82%A9%E5%91%A8%E7%82%8E%E6%98%AF%E5%BF%83%E6%A2%97%23&t=31&band_rank=10&Refer=top)
1. [导明](https://s.weibo.com//weibo?q=%E5%AF%BC%E6%98%8E&t=31&band_rank=11&Refer=top)
1. [蒙淇淇为孙怡发声](https://s.weibo.com//weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E4%B8%BA%E5%AD%99%E6%80%A1%E5%8F%91%E5%A3%B0%23&t=31&band_rank=12&Refer=top)
1. [金价700多专柜1000多的原因](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7700%E5%A4%9A%E4%B8%93%E6%9F%9C1000%E5%A4%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=15&Refer=top)
1. [前经纪人回应金晨人品](https://s.weibo.com//weibo?q=%23%E5%89%8D%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%9B%9E%E5%BA%94%E9%87%91%E6%99%A8%E4%BA%BA%E5%93%81%23&t=31&band_rank=16&Refer=top)
1. [三星堆时间管理中](https://s.weibo.com//weibo?q=%E4%B8%89%E6%98%9F%E5%A0%86%E6%97%B6%E9%97%B4%E7%AE%A1%E7%90%86%E4%B8%AD&t=31&band_rank=17&Refer=top)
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
