# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-26 11:04:03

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
<!-- 最后更新时间 Sat Dec 26 2026 09:38:38 GMT+0800 (China Standard Time) -->

1. [解放军重装运输大场面来了](https://so.toutiao.com/search?keyword=解放军重装运输大场面来了)
1. [各地游客齐聚韶山缅怀毛泽东](https://so.toutiao.com/search?keyword=各地游客齐聚韶山缅怀毛泽东)
1. [中国乡村何以成为旅游范本](https://so.toutiao.com/search?keyword=中国乡村何以成为旅游范本)
1. [零下25℃停暖普京质问官员钱去哪了](https://so.toutiao.com/search?keyword=零下25℃停暖普京质问官员钱去哪了)
1. [重温伟人诗词感悟人民情怀](https://so.toutiao.com/search?keyword=重温伟人诗词感悟人民情怀)
1. [詹姆斯罚球时遭湖人主场球迷狂嘘](https://so.toutiao.com/search?keyword=詹姆斯罚球时遭湖人主场球迷狂嘘)
1. [菲前副总统莎拉拒绝与小马科斯和解](https://so.toutiao.com/search?keyword=菲前副总统莎拉拒绝与小马科斯和解)
1. [NAND闪存价格暴跌](https://so.toutiao.com/search?keyword=NAND闪存价格暴跌)
1. [詹姆斯父子圣诞大战同场对决](https://so.toutiao.com/search?keyword=詹姆斯父子圣诞大战同场对决)
1. [18岁小伙打零工攒钱骑电摩到韶山](https://so.toutiao.com/search?keyword=18岁小伙打零工攒钱骑电摩到韶山)
1. [这些降雪天气相关信息都是假的](https://so.toutiao.com/search?keyword=这些降雪天气相关信息都是假的)
1. [李雪琴和刘浩存同框被网友形容一样瘦](https://so.toutiao.com/search?keyword=李雪琴和刘浩存同框被网友形容一样瘦)
1. [刘德华演唱会第七场嘉宾是钟镇涛](https://so.toutiao.com/search?keyword=刘德华演唱会第七场嘉宾是钟镇涛)
1. [台湾新任县市长上任](https://so.toutiao.com/search?keyword=台湾新任县市长上任)
1. [95后女生担心被哥嫂吃绝户立遗嘱](https://so.toutiao.com/search?keyword=95后女生担心被哥嫂吃绝户立遗嘱)
1. [人民日报评上海打车新规](https://so.toutiao.com/search?keyword=人民日报评上海打车新规)
1. [张杰发文回应观看刘德华演唱会](https://so.toutiao.com/search?keyword=张杰发文回应观看刘德华演唱会)
1. [美想把对华科技管制边界推到何种程度](https://so.toutiao.com/search?keyword=美想把对华科技管制边界推到何种程度)
1. [奥迪A3跌破10万](https://so.toutiao.com/search?keyword=奥迪A3跌破10万)
1. [里夫斯模仿詹姆斯动作夸张](https://so.toutiao.com/search?keyword=里夫斯模仿詹姆斯动作夸张)
1. [马天宇张萌居然没和好](https://so.toutiao.com/search?keyword=马天宇张萌居然没和好)
1. [上海网约车新政：存量时代的零和博弈](https://so.toutiao.com/search?keyword=上海网约车新政：存量时代的零和博弈)
1. [粤语里的毛主席诗词](https://so.toutiao.com/search?keyword=粤语里的毛主席诗词)
1. [普京称爱国主义是俄国家体制的基石](https://so.toutiao.com/search?keyword=普京称爱国主义是俄国家体制的基石)
1. [娃哈哈为何走到停产边缘](https://so.toutiao.com/search?keyword=娃哈哈为何走到停产边缘)
1. [许飞厉娜没和好](https://so.toutiao.com/search?keyword=许飞厉娜没和好)
1. [南方何时回暖？还会下雪吗](https://so.toutiao.com/search?keyword=南方何时回暖？还会下雪吗)
1. [四川泸县发生3.9级地震](https://so.toutiao.com/search?keyword=四川泸县发生3.9级地震)
1. [寒潮最强时段来袭 多地气温创新低](https://so.toutiao.com/search?keyword=寒潮最强时段来袭%20多地气温创新低)
1. [299元和2999元的羽绒服差在哪](https://so.toutiao.com/search?keyword=299元和2999元的羽绒服差在哪)
1. [柯洁谈AI焦虑](https://so.toutiao.com/search?keyword=柯洁谈AI焦虑)
1. [血管干净的人有何特征](https://so.toutiao.com/search?keyword=血管干净的人有何特征)
1. [雷军感冒直播 网友感慨太拼了](https://so.toutiao.com/search?keyword=雷军感冒直播%20网友感慨太拼了)
1. [VJ罚球线前一步起跳单臂劈扣](https://so.toutiao.com/search?keyword=VJ罚球线前一步起跳单臂劈扣)
1. [二次探底是机会 红利和科技怎么选](https://so.toutiao.com/search?keyword=二次探底是机会%20红利和科技怎么选)
1. [中央气象台继续发布寒潮蓝色预警](https://so.toutiao.com/search?keyword=中央气象台继续发布寒潮蓝色预警)
1. [综艺女嘉宾怎么躲开显微镜式审视](https://so.toutiao.com/search?keyword=综艺女嘉宾怎么躲开显微镜式审视)
1. [新党副主席：统一进程正在进行时](https://so.toutiao.com/search?keyword=新党副主席：统一进程正在进行时)
1. [宝宝察觉妈妈烦躁偷偷亲了一口](https://so.toutiao.com/search?keyword=宝宝察觉妈妈烦躁偷偷亲了一口)
1. [大兴安岭漠河特色体验深受游客喜爱](https://so.toutiao.com/search?keyword=大兴安岭漠河特色体验深受游客喜爱)
1. [陈凤馨喊话蓝营大咖不要闪躲问题](https://so.toutiao.com/search?keyword=陈凤馨喊话蓝营大咖不要闪躲问题)
1. [芬兰称俄巡航导弹或无意进入其领空](https://so.toutiao.com/search?keyword=芬兰称俄巡航导弹或无意进入其领空)
1. [文班圣诞夜爆砍41分 马刺力擒尼克斯](https://so.toutiao.com/search?keyword=文班圣诞夜爆砍41分%20马刺力擒尼克斯)
1. [媒体评方向盘加热要订阅收费](https://so.toutiao.com/search?keyword=媒体评方向盘加热要订阅收费)
1. [过去一周胡衡华等被双开 中纪委发声](https://so.toutiao.com/search?keyword=过去一周胡衡华等被双开%20中纪委发声)
1. [孙悦唱完歌全场爆笑竞猜](https://so.toutiao.com/search?keyword=孙悦唱完歌全场爆笑竞猜)
1. [上海男篮主帅：队员们都拼到了最后](https://so.toutiao.com/search?keyword=上海男篮主帅：队员们都拼到了最后)
1. [A股从政策底到市场底要多久](https://so.toutiao.com/search?keyword=A股从政策底到市场底要多久)
1. [戴琼海当选民革中央副主席](https://so.toutiao.com/search?keyword=戴琼海当选民革中央副主席)
1. [特朗普称美国正在伊朗取得巨大胜利](https://so.toutiao.com/search?keyword=特朗普称美国正在伊朗取得巨大胜利)
1. [女生担心被哥嫂吃绝户提前立遗嘱](https://so.toutiao.com/search?keyword=女生担心被哥嫂吃绝户提前立遗嘱)
1. [中国人为何不买名牌羽绒服了](https://so.toutiao.com/search?keyword=中国人为何不买名牌羽绒服了)
1. [得糖尿病的人多半爱干6件事](https://so.toutiao.com/search?keyword=得糖尿病的人多半爱干6件事)
1. [下载养老APP可领高额养老金是谣言](https://so.toutiao.com/search?keyword=下载养老APP可领高额养老金是谣言)
1. [金晨午餐肉言论引争议](https://so.toutiao.com/search?keyword=金晨午餐肉言论引争议)
1. [为何接二连三的利好也稳不住A股](https://so.toutiao.com/search?keyword=为何接二连三的利好也稳不住A股)
1. [明年国家的钱将重点花在哪里](https://so.toutiao.com/search?keyword=明年国家的钱将重点花在哪里)
1. [水果不是每日必需品](https://so.toutiao.com/search?keyword=水果不是每日必需品)
1. [五胞胎妈妈称每月开销2万多元](https://so.toutiao.com/search?keyword=五胞胎妈妈称每月开销2万多元)
1. [特朗普为何表态将签芯片法案](https://so.toutiao.com/search?keyword=特朗普为何表态将签芯片法案)
1. [中国为何还要向俄罗斯买加油机](https://so.toutiao.com/search?keyword=中国为何还要向俄罗斯买加油机)
1. [女生痛经连吃6年布洛芬肾坏了](https://so.toutiao.com/search?keyword=女生痛经连吃6年布洛芬肾坏了)
1. [冯巩不再担任民革中央副主席](https://so.toutiao.com/search?keyword=冯巩不再担任民革中央副主席)
1. [宝马iX3从47万降到27万为何卖不动](https://so.toutiao.com/search?keyword=宝马iX3从47万降到27万为何卖不动)
1. [刘德华唱嗨忘了走位被伴舞拽回](https://so.toutiao.com/search?keyword=刘德华唱嗨忘了走位被伴舞拽回)
1. [多地统一医保最低缴费年限男30女25年](https://so.toutiao.com/search?keyword=多地统一医保最低缴费年限男30女25年)
1. [李乃文方回应言论争议](https://so.toutiao.com/search?keyword=李乃文方回应言论争议)
1. [媒体人：中国对美反制远不止稀土牌](https://so.toutiao.com/search?keyword=媒体人：中国对美反制远不止稀土牌)
1. [土耳其为何铁了心放弃S400](https://so.toutiao.com/search?keyword=土耳其为何铁了心放弃S400)
1. [对美稀土磁体出口创新高意味着什么](https://so.toutiao.com/search?keyword=对美稀土磁体出口创新高意味着什么)
1. [美国会通过芯片出口管制法案有何影响](https://so.toutiao.com/search?keyword=美国会通过芯片出口管制法案有何影响)
1. [漠河工友-40℃野外架火堆当厨房](https://so.toutiao.com/search?keyword=漠河工友-40℃野外架火堆当厨房)
1. [台评论员：统一契机随时可能到来](https://so.toutiao.com/search?keyword=台评论员：统一契机随时可能到来)
1. [牛肉何时会降价](https://so.toutiao.com/search?keyword=牛肉何时会降价)
1. [14亿人钱袋子要重算了吗](https://so.toutiao.com/search?keyword=14亿人钱袋子要重算了吗)
1. [京东2026年终奖公告](https://so.toutiao.com/search?keyword=京东2026年终奖公告)
1. [辛芷蕾发现节目组用自己车急喊别刮](https://so.toutiao.com/search?keyword=辛芷蕾发现节目组用自己车急喊别刮)
1. [广东男子在漠河室外露营警方劝阻](https://so.toutiao.com/search?keyword=广东男子在漠河室外露营警方劝阻)
1. [马斯克警告日本正在走向衰亡](https://so.toutiao.com/search?keyword=马斯克警告日本正在走向衰亡)
1. [高市是二战后最差首相接龙刷爆网络](https://so.toutiao.com/search?keyword=高市是二战后最差首相接龙刷爆网络)
1. [河南新野通报小学教师吃空饷](https://so.toutiao.com/search?keyword=河南新野通报小学教师吃空饷)
1. [美国为何怕中国稀土反制](https://so.toutiao.com/search?keyword=美国为何怕中国稀土反制)
1. [若美方芯片法案生效 中方必将反制](https://so.toutiao.com/search?keyword=若美方芯片法案生效%20中方必将反制)
1. [一件羽绒服到底值多少钱](https://so.toutiao.com/search?keyword=一件羽绒服到底值多少钱)
1. [记者：中日关系不存在政经分离](https://so.toutiao.com/search?keyword=记者：中日关系不存在政经分离)
1. [欧日为何反对美芯片法案](https://so.toutiao.com/search?keyword=欧日为何反对美芯片法案)
1. [刘德华香港演唱会台下亮起襄阳灯牌](https://so.toutiao.com/search?keyword=刘德华香港演唱会台下亮起襄阳灯牌)
1. [日教授：军备扩张只会让日本更不安全](https://so.toutiao.com/search?keyword=日教授：军备扩张只会让日本更不安全)
1. [市场跌多少国家队才出手](https://so.toutiao.com/search?keyword=市场跌多少国家队才出手)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sat Dec 26 2026 10:56:57 GMT+0800 (China Standard Time) -->

1. [疑遭霸凌跳楼女员工同事发声](https://www.zhihu.com/search?q=%E7%96%91%E9%81%AD%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E5%A5%B3%E5%91%98%E5%B7%A5%E5%90%8C%E4%BA%8B%E5%8F%91%E5%A3%B0)
1. [潘石屹妻子被点名申报离岸信托个税](https://www.zhihu.com/search?q=%E6%BD%98%E7%9F%B3%E5%B1%B9%E5%A6%BB%E5%AD%90%E8%A2%AB%E7%82%B9%E5%90%8D%E7%94%B3%E6%8A%A5%E7%A6%BB%E5%B2%B8%E4%BF%A1%E6%89%98%E4%B8%AA%E7%A8%8E)
1. [许飞厉娜没和好](https://www.zhihu.com/search?q=%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E6%B2%A1%E5%92%8C%E5%A5%BD)
1. [男童4个月开始看手机4岁仍不会说话](https://www.zhihu.com/search?q=%E7%94%B7%E7%AB%A54%E4%B8%AA%E6%9C%88%E5%BC%80%E5%A7%8B%E7%9C%8B%E6%89%8B%E6%9C%BA4%E5%B2%81%E4%BB%8D%E4%B8%8D%E4%BC%9A%E8%AF%B4%E8%AF%9D)
1. [谷爱凌冬至回北京染黑发爬长城](https://www.zhihu.com/search?q=%E8%B0%B7%E7%88%B1%E5%87%8C%E5%86%AC%E8%87%B3%E5%9B%9E%E5%8C%97%E4%BA%AC%E6%9F%93%E9%BB%91%E5%8F%91%E7%88%AC%E9%95%BF%E5%9F%8E)
1. [港中深经管学院《致同学和校友一封信》](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E7%BB%8F%E7%AE%A1%E5%AD%A6%E9%99%A2%E3%80%8A%E8%87%B4%E5%90%8C%E5%AD%A6%E5%92%8C%E6%A0%A1%E5%8F%8B%E4%B8%80%E5%B0%81%E4%BF%A1%E3%80%8B)
1. [OpenAI发布GPT-Ada模型](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-Ada%E6%A8%A1%E5%9E%8B)
1. [警方通报22岁女子许某某坠亡案](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A522%E5%B2%81%E5%A5%B3%E5%AD%90%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88)
1. [孟加拉国官宣采购20架歼10](https://www.zhihu.com/search?q=%E5%AD%9F%E5%8A%A0%E6%8B%89%E5%9B%BD%E5%AE%98%E5%AE%A3%E9%87%87%E8%B4%AD20%E6%9E%B6%E6%AD%BC10)
1. [媒体发文驳经济寒冬论](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E5%8F%91%E6%96%87%E9%A9%B3%E7%BB%8F%E6%B5%8E%E5%AF%92%E5%86%AC%E8%AE%BA)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [Claude智能体失控瞒报数月](https://www.zhihu.com/search?q=Claude%E6%99%BA%E8%83%BD%E4%BD%93%E5%A4%B1%E6%8E%A7%E7%9E%92%E6%8A%A5%E6%95%B0%E6%9C%88)
1. [知乎年度视频上线啦](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E%E5%B9%B4%E5%BA%A6%E8%A7%86%E9%A2%91%E4%B8%8A%E7%BA%BF%E5%95%A6)
1. [我的好奇物种卡](https://www.zhihu.com/search?q=%E6%88%91%E7%9A%84%E5%A5%BD%E5%A5%87%E7%89%A9%E7%A7%8D%E5%8D%A1)
1. [看山年终大促](https://www.zhihu.com/search?q=%E7%9C%8B%E5%B1%B1%E5%B9%B4%E7%BB%88%E5%A4%A7%E4%BF%83)
1. [腾讯QClaw停止运营](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AFQClaw%E5%81%9C%E6%AD%A2%E8%BF%90%E8%90%A5)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sat Dec 26 2026 11:04:03 GMT+0800 (China Standard Time) -->

1. [SpaceX一员工病痛中轻生，其家属称其每周工作80小时无时间接受治疗，哪些信息值得关注？](https://www.zhihu.com/question/2119833953964253400)
1. [2627赛季NBA常规赛76人126:104湖人，詹姆斯布朗尼上演首次父子对决，如何评价这场比赛？](https://www.zhihu.com/question/2120039646151324400)
1. [River称经「GPT-6.3 Astra」数千万次模拟，要解决40万亿美债只有取消美联储，你怎么看？](https://www.zhihu.com/question/2119782644141528800)
1. [钱永刚教授提出家长要先搞清孩子是不是读书的料，读书并非越多越好，该观点值得普通家庭借鉴吗？](https://www.zhihu.com/question/2119724684799431400)
1. [《复仇者联盟 5 毁灭之日》猎鹰看似送人头实则抢极品 ID，这一设计有哪些巧思？](https://www.zhihu.com/question/2118281782281892000)
1. [特朗普称将在几周内决定是否「对古巴采取军事行动」，其动机是什么？如战争爆发会影响国际经济吗？](https://www.zhihu.com/question/2119730504316491000)
1. [换个后视镜花了近6000元，为什么新能源车买得起修不起？](https://www.zhihu.com/question/2033307761728075500)
1. [华谊要拍 AI电影《持械入唐》，此前已连续 8 年亏损，这样做是出于哪些考量？AI电影能救华谊吗？](https://www.zhihu.com/question/2119483626358301000)
1. [李隆基真的喜欢杨玉环嘛？](https://www.zhihu.com/question/335721751)
1. [詹姆斯被曝将退出未来篮球联赛投资，继续履行与耐克的合约，为何会做出与杜兰特不同的选择？后续走向如何？](https://www.zhihu.com/question/2118636017808942800)
1. [AI 领域有哪些曾经争论不休的技术路线，如今已有结论？](https://www.zhihu.com/question/2111048030552172500)
1. [泡泡玛特旗下星星人成为羊年春晚吉祥物，如何评价这次跨界合作？](https://www.zhihu.com/question/2117032628033413400)
1. [女子体检发现肺结节未在意，两年后确诊肺癌且已失去手术机会，发现肺结节要注意什么？怎样避免转移扩散？](https://www.zhihu.com/question/2119719802243768600)
1. [假如能带着无限额度的 GPT 6.3 Astra穿越回 2013 年，普通人能实现财富自由吗？](https://www.zhihu.com/question/2118108867225834500)
1. [你们对古罗马的第一印象是不是来自游戏《罗马：全面战争》？](https://www.zhihu.com/question/2118773133704426800)
1. [薛记红薯因韩国游客追捧突然走红，但国内消费者仍吐槽其价格偏高，为啥同一款产品在中韩消费者眼中评价不同？](https://www.zhihu.com/question/2119554293661563000)
1. [马斯克再度警告日本人口危机，「日本可能成地球上首个自然消失国家」会应验吗？](https://www.zhihu.com/question/2119736836428002800)
1. [如何看待京东 2026 年终奖计划曝光，采销全年平均 26 薪、约 90% 员工可拿到全薪及以上？](https://www.zhihu.com/question/2119751514507964700)
1. [RTS四天王：红警、星际、帝国、魔兽，你会把黄金时代最佳RTS颁给谁？](https://www.zhihu.com/question/2119390845027739000)
1. [为什么充电宝标称10000mAh，却连一台4500mAh的手机都充不满两次？](https://www.zhihu.com/question/2027084210247148000)
1. [为什么方盒子SUV突然兴起了？](https://www.zhihu.com/question/653608383)
1. [怎样看待宫百万主人曾称黑豹宫九九合法饲养，现在又称不一定养过黑豹宫九九？](https://www.zhihu.com/question/2119253685511381200)
1. [黄健翔12月多次暗讽董路，董路直播回复「跟我多大仇」，如何看待此事？](https://www.zhihu.com/question/2119789079772525000)
1. [2026年，你有没有因为一件小事，重新认识自己的孩子？](https://www.zhihu.com/question/2118687757627412700)
1. [游戏《盟军敢死队》里队员缺谁都不行，这种强分工游戏为什么越来越少了？](https://www.zhihu.com/question/2118773133826183400)
1. [我国有没有希望将塔克拉玛干沙漠也完全消灭？](https://www.zhihu.com/question/1905368242043754200)
1. [2026 年，AI 的发展让你重新考虑过自己的研究、工作或创业方向吗？](https://www.zhihu.com/question/2112184949600212200)
1. [如何看待SemiAnalysis实地调研发现，内蒙古数据中心规划规模已达34GW，内蒙古要价值重估吗？](https://www.zhihu.com/question/2118468562545399600)
1. [两个孩子每次喊他们吃饭，非要好几遍才听？有什么办法让他们一喊就动呀？](https://www.zhihu.com/question/1951522807415550200)
1. [如何评价2027广州零模语文作文题目：「马车制造专业」毕业那天，汽车已经发明出来了？](https://www.zhihu.com/question/2118336418917438500)
1. [警方通报 22 岁女子许某某高坠死亡，排除刑案可能，哪些信息值得关注？](https://www.zhihu.com/question/2119907334008992300)
1. [如何评价剧版《哈利·波特与魔法石》第一集《大难不死的男孩》？](https://www.zhihu.com/question/2119825755693650200)
1. [Anthropic被曝「焚书」训练AI，在东亚收书超850吨，扫后即焚式训练会对人类文明造成什么伤害？](https://www.zhihu.com/question/2119802131851101400)
1. [《后会友期》大结局马天宇张萌没和好，如何看待他们的选择？](https://www.zhihu.com/question/2119774451172762600)
1. [新加坡一印度籍司机说想见外星人，驾驶大巴车横冲直撞，致 45 辆车受损，如何评价此事？](https://www.zhihu.com/question/2119522648602456800)
1. [如何评价新晋网红文王，她是如何做到一夜爆火，增粉数百万的？](https://www.zhihu.com/question/2118712764080321000)
1. [如何看待河北承德网友匿名举报后个人信息被泄露至被举报单位？](https://www.zhihu.com/question/2119444355740128800)
1. [男子收1300万拆迁款后被抓，羁押 541 天终判无罪，法院瞒着他到村委会宣读道歉公告，该做法合理吗？](https://www.zhihu.com/question/2117651947624850400)
1. [GPT6.3Astra的参数量可能是多少T？](https://www.zhihu.com/question/2117901542691033600)
1. [《西游记》白龙马说过溪撒泡尿，溪里的小鱼就能成龙，虎鹿羊三国师喝了悟空八戒沙僧一大罐尿，有没有受益？](https://www.zhihu.com/question/1926314620559295500)
1. [从瑞幸到大宝，沈阳保洁大叔的时尚大片为什么如此出圈？为什么有些人不穿奢侈品也能自带贵气？](https://www.zhihu.com/question/2118789949931775000)
1. [明明把生成式AI做进游戏里是一个非常棒的主意，为什么现在还鲜有相关的爆火游戏出现呢?](https://www.zhihu.com/question/2018047539383939600)
1. [经历了 2026 年，你还相信靠自律就能健康吗？](https://www.zhihu.com/question/2115920411519197700)
1. [为什么生物进化成需要雌雄配对才能繁衍下一代的模式？](https://www.zhihu.com/question/2001021333417502700)
1. [比亚迪第三代秦 PLUS EV 上市 9.69 万元起，9 万级纯电家轿的价值标准是不是又被提高了？](https://www.zhihu.com/question/2119446991298107000)
1. [你有没有「本来想省钱自己做，结果花得更多」的血泪史？](https://www.zhihu.com/question/2029888609369703400)
1. [不吃蛋白质真的无法合成肌肉吗？吃了米饭馒头不是一样有力气吗？](https://www.zhihu.com/question/2073728081160835800)
1. [雷军称手机市场竞争难度远超汽车，厂商市场份额相差无几，为什么手机行业这么卷，但消费者换机欲望越来越小？](https://www.zhihu.com/question/2119409275697227500)
1. [车企说的「预埋L3」到底是指车辆已经具备了全套硬件冗余，还是根本无法通过OTA实现？](https://www.zhihu.com/question/2117186254643127600)
1. [《后会友期》大结局许飞、厉娜最终选择不和好，怎样看待她们的选择？](https://www.zhihu.com/question/2119772894649775000)
1. [HBO 剧版《哈利·波特》前两集获媒体好评，你觉得它值得老粉期待吗？](https://www.zhihu.com/question/2118516242973837000)
1. [后会友期大结局播出，马天宇张萌没和好，许飞厉娜没和好，白小纯青稚和好了，符合你的预期吗？你怎么看？](https://www.zhihu.com/question/2119557821591315700)
1. [为什么国内视频网站都极力推广pc客户端，而youtube却不那么做?](https://www.zhihu.com/question/23046068)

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
<!-- 最后更新时间 Sat Dec 26 2026 15:25:50 GMT+0800 (China Standard Time) -->

1. [以实际行动迎接党的二十一大胜利召开](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E5%AE%9E%E9%99%85%E8%A1%8C%E5%8A%A8%E8%BF%8E%E6%8E%A5%E5%85%9A%E7%9A%84%E4%BA%8C%E5%8D%81%E4%B8%80%E5%A4%A7%E8%83%9C%E5%88%A9%E5%8F%AC%E5%BC%80%23&Refer=new_time)
1. [美国一AI公司囤了850吨实体书](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E4%B8%80AI%E5%85%AC%E5%8F%B8%E5%9B%A4%E4%BA%86850%E5%90%A8%E5%AE%9E%E4%BD%93%E4%B9%A6%23&t=31&band_rank=1&Refer=top)
1. [PEL春季赛公示期](https://s.weibo.com//weibo?q=%23PEL%E6%98%A5%E5%AD%A3%E8%B5%9B%E5%85%AC%E7%A4%BA%E6%9C%9F%23&t=31&band_rank=2&Refer=top)
1. [财政加码投资于人厚植民生福祉](https://s.weibo.com//weibo?q=%23%E8%B4%A2%E6%94%BF%E5%8A%A0%E7%A0%81%E6%8A%95%E8%B5%84%E4%BA%8E%E4%BA%BA%E5%8E%9A%E6%A4%8D%E6%B0%91%E7%94%9F%E7%A6%8F%E7%A5%89%23&t=31&band_rank=3&Refer=top)
1. [厉娜还在跨晚许飞已经在春晚了](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E8%BF%98%E5%9C%A8%E8%B7%A8%E6%99%9A%E8%AE%B8%E9%A3%9E%E5%B7%B2%E7%BB%8F%E5%9C%A8%E6%98%A5%E6%99%9A%E4%BA%86&t=31&band_rank=4&Refer=top)
1. [豆包反复提醒男子就医查出颅内出血](https://s.weibo.com//weibo?q=%23%E8%B1%86%E5%8C%85%E5%8F%8D%E5%A4%8D%E6%8F%90%E9%86%92%E7%94%B7%E5%AD%90%E5%B0%B1%E5%8C%BB%E6%9F%A5%E5%87%BA%E9%A2%85%E5%86%85%E5%87%BA%E8%A1%80%23&t=31&band_rank=5&Refer=top)
1. [中国人均每年吃巧克力不到100克](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BA%BA%E5%9D%87%E6%AF%8F%E5%B9%B4%E5%90%83%E5%B7%A7%E5%85%8B%E5%8A%9B%E4%B8%8D%E5%88%B0100%E5%85%8B%23&t=31&band_rank=6&Refer=top)
1. [TES官宣369离队](https://s.weibo.com//weibo?q=TES%E5%AE%98%E5%AE%A3369%E7%A6%BB%E9%98%9F&t=31&band_rank=7&Refer=top)
1. [只有辛芷蕾没有李宇春的微信](https://s.weibo.com//weibo?q=%23%E5%8F%AA%E6%9C%89%E8%BE%9B%E8%8A%B7%E8%95%BE%E6%B2%A1%E6%9C%89%E6%9D%8E%E5%AE%87%E6%98%A5%E7%9A%84%E5%BE%AE%E4%BF%A1%23&t=31&band_rank=8&Refer=top)
1. [雷军说回京请俞敏洪喝酒](https://s.weibo.com//weibo?q=%23%E9%9B%B7%E5%86%9B%E8%AF%B4%E5%9B%9E%E4%BA%AC%E8%AF%B7%E4%BF%9E%E6%95%8F%E6%B4%AA%E5%96%9D%E9%85%92%23&t=31&band_rank=9&Refer=top)
1. [上海地产集团晋级乒超男团决赛](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%9C%B0%E4%BA%A7%E9%9B%86%E5%9B%A2%E6%99%8B%E7%BA%A7%E4%B9%92%E8%B6%85%E7%94%B7%E5%9B%A2%E5%86%B3%E8%B5%9B%23&t=31&band_rank=10&Refer=top)
1. [拆迁款487万不买房住酒店](https://s.weibo.com//weibo?q=%E6%8B%86%E8%BF%81%E6%AC%BE487%E4%B8%87%E4%B8%8D%E4%B9%B0%E6%88%BF%E4%BD%8F%E9%85%92%E5%BA%97&t=31&band_rank=11&Refer=top)
1. [黄晓明曾因闹太套差点轻生](https://s.weibo.com//weibo?q=%23%E9%BB%84%E6%99%93%E6%98%8E%E6%9B%BE%E5%9B%A0%E9%97%B9%E5%A4%AA%E5%A5%97%E5%B7%AE%E7%82%B9%E8%BD%BB%E7%94%9F%23&t=31&band_rank=12&Refer=top)
1. [海底捞 金晨](https://s.weibo.com//weibo?q=%E6%B5%B7%E5%BA%95%E6%8D%9E%20%E9%87%91%E6%99%A8&t=31&band_rank=13&Refer=top)
1. [海底捞称午餐肉经三方送检](https://s.weibo.com//weibo?q=%23%E6%B5%B7%E5%BA%95%E6%8D%9E%E7%A7%B0%E5%8D%88%E9%A4%90%E8%82%89%E7%BB%8F%E4%B8%89%E6%96%B9%E9%80%81%E6%A3%80%23&t=31&band_rank=14&Refer=top)
1. [金晨 王楚然](https://s.weibo.com//weibo?q=%E9%87%91%E6%99%A8%20%E7%8E%8B%E6%A5%9A%E7%84%B6&t=31&band_rank=15&Refer=top)
1. [海底捞午餐肉卖得更好了](https://s.weibo.com//weibo?q=%E6%B5%B7%E5%BA%95%E6%8D%9E%E5%8D%88%E9%A4%90%E8%82%89%E5%8D%96%E5%BE%97%E6%9B%B4%E5%A5%BD%E4%BA%86&t=31&band_rank=16&Refer=top)
1. [22岁乡镇女教师厕所烧炭身亡](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E4%B9%A1%E9%95%87%E5%A5%B3%E6%95%99%E5%B8%88%E5%8E%95%E6%89%80%E7%83%A7%E7%82%AD%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=17&Refer=top)
1. [斯内普 换人](https://s.weibo.com//weibo?q=%E6%96%AF%E5%86%85%E6%99%AE%20%E6%8D%A2%E4%BA%BA&t=31&band_rank=18&Refer=top)
1. [郑合惠子回复包上恩](https://s.weibo.com//weibo?q=%23%E9%83%91%E5%90%88%E6%83%A0%E5%AD%90%E5%9B%9E%E5%A4%8D%E5%8C%85%E4%B8%8A%E6%81%A9%23&t=31&band_rank=19&Refer=top)
1. [存储芯片价格或将反转](https://s.weibo.com//weibo?q=%23%E5%AD%98%E5%82%A8%E8%8A%AF%E7%89%87%E4%BB%B7%E6%A0%BC%E6%88%96%E5%B0%86%E5%8F%8D%E8%BD%AC%23&t=31&band_rank=20&Refer=top)
1. [芬兰电竞选手在泰国遭枪击身亡](https://s.weibo.com//weibo?q=%23%E8%8A%AC%E5%85%B0%E7%94%B5%E7%AB%9E%E9%80%89%E6%89%8B%E5%9C%A8%E6%B3%B0%E5%9B%BD%E9%81%AD%E6%9E%AA%E5%87%BB%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=21&Refer=top)
1. [李奕臻 午餐肉好最爱午餐肉](https://s.weibo.com//weibo?q=%E6%9D%8E%E5%A5%95%E8%87%BB%20%E5%8D%88%E9%A4%90%E8%82%89%E5%A5%BD%E6%9C%80%E7%88%B1%E5%8D%88%E9%A4%90%E8%82%89&t=31&band_rank=22&Refer=top)
1. [妈妈带的孩子袜子都是分季节的](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E5%B8%A6%E7%9A%84%E5%AD%A9%E5%AD%90%E8%A2%9C%E5%AD%90%E9%83%BD%E6%98%AF%E5%88%86%E5%AD%A3%E8%8A%82%E7%9A%84&t=31&band_rank=23&Refer=top)
1. [突然感觉大家都有省钱意识了](https://s.weibo.com//weibo?q=%23%E7%AA%81%E7%84%B6%E6%84%9F%E8%A7%89%E5%A4%A7%E5%AE%B6%E9%83%BD%E6%9C%89%E7%9C%81%E9%92%B1%E6%84%8F%E8%AF%86%E4%BA%86%23&t=31&band_rank=24&Refer=top)
1. [吃不吃锅包肉的都沉默了](https://s.weibo.com//weibo?q=%23%E5%90%83%E4%B8%8D%E5%90%83%E9%94%85%E5%8C%85%E8%82%89%E7%9A%84%E9%83%BD%E6%B2%89%E9%BB%98%E4%BA%86%23&t=31&band_rank=25&Refer=top)
1. [一个综艺咋闹成这样了](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%92%8B%E9%97%B9%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23&t=31&band_rank=26&Refer=top)
1. [后会友期节目组太傲慢了](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%8A%82%E7%9B%AE%E7%BB%84%E5%A4%AA%E5%82%B2%E6%85%A2%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [曾辉韩雨彤想结婚了](https://s.weibo.com//weibo?q=%23%E6%9B%BE%E8%BE%89%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%83%B3%E7%BB%93%E5%A9%9A%E4%BA%86%23&t=31&band_rank=28&Refer=top)
1. [金价暴跌核心原因](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7%E6%9A%B4%E8%B7%8C%E6%A0%B8%E5%BF%83%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=29&Refer=top)
1. [1米6妈妈生出壮汉儿子2岁半40斤](https://s.weibo.com//weibo?q=%231%E7%B1%B36%E5%A6%88%E5%A6%88%E7%94%9F%E5%87%BA%E5%A3%AE%E6%B1%89%E5%84%BF%E5%AD%902%E5%B2%81%E5%8D%8A40%E6%96%A4%23&t=31&band_rank=30&Refer=top)
1. [吒宝这是什么动静](https://s.weibo.com//weibo?q=%E5%90%92%E5%AE%9D%E8%BF%99%E6%98%AF%E4%BB%80%E4%B9%88%E5%8A%A8%E9%9D%99&t=31&band_rank=31&Refer=top)
1. [网传保姆霸占雇主房子现实版寄生虫](https://s.weibo.com//weibo?q=%E7%BD%91%E4%BC%A0%E4%BF%9D%E5%A7%86%E9%9C%B8%E5%8D%A0%E9%9B%87%E4%B8%BB%E6%88%BF%E5%AD%90%E7%8E%B0%E5%AE%9E%E7%89%88%E5%AF%84%E7%94%9F%E8%99%AB&t=31&band_rank=32&Refer=top)
1. [22岁女教师烧炭轻生民警提供遗书](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E5%A5%B3%E6%95%99%E5%B8%88%E7%83%A7%E7%82%AD%E8%BD%BB%E7%94%9F%E6%B0%91%E8%AD%A6%E6%8F%90%E4%BE%9B%E9%81%97%E4%B9%A6%23&t=31&band_rank=33&Refer=top)
1. [369回应离队](https://s.weibo.com//weibo?q=%23369%E5%9B%9E%E5%BA%94%E7%A6%BB%E9%98%9F%23&t=31&band_rank=34&Refer=top)
1. [曾辉韩雨彤拿枕头挡着亲亲](https://s.weibo.com//weibo?q=%23%E6%9B%BE%E8%BE%89%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%8B%BF%E6%9E%95%E5%A4%B4%E6%8C%A1%E7%9D%80%E4%BA%B2%E4%BA%B2%23&t=31&band_rank=35&Refer=top)
1. [在编教师吃空饷直播卖玉](https://s.weibo.com//weibo?q=%23%E5%9C%A8%E7%BC%96%E6%95%99%E5%B8%88%E5%90%83%E7%A9%BA%E9%A5%B7%E7%9B%B4%E6%92%AD%E5%8D%96%E7%8E%89%23&t=31&band_rank=36&Refer=top)
1. [今天好好吃](https://s.weibo.com//weibo?q=%E4%BB%8A%E5%A4%A9%E5%A5%BD%E5%A5%BD%E5%90%83&t=31&band_rank=37&Refer=top)
1. [PEL](https://s.weibo.com//weibo?q=PEL&t=31&band_rank=38&Refer=top)
1. [王昭君无双皮肤太美了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%98%AD%E5%90%9B%E6%97%A0%E5%8F%8C%E7%9A%AE%E8%82%A4%E5%A4%AA%E7%BE%8E%E4%BA%86%23&t=31&band_rank=39&Refer=top)
1. [毛主席孙媳回应我失杨花君失柳](https://s.weibo.com//weibo?q=%23%E6%AF%9B%E4%B8%BB%E5%B8%AD%E5%AD%99%E5%AA%B3%E5%9B%9E%E5%BA%94%E6%88%91%E5%A4%B1%E6%9D%A8%E8%8A%B1%E5%90%9B%E5%A4%B1%E6%9F%B3%23&t=31&band_rank=40&Refer=top)
1. [黄多多在妈妈的镜头下更漂亮了](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E5%9C%A8%E5%A6%88%E5%A6%88%E7%9A%84%E9%95%9C%E5%A4%B4%E4%B8%8B%E6%9B%B4%E6%BC%82%E4%BA%AE%E4%BA%86%23&t=31&band_rank=41&Refer=top)
1. [为啥有那么多人相信有假鸡蛋的原因](https://s.weibo.com//weibo?q=%23%E4%B8%BA%E5%95%A5%E6%9C%89%E9%82%A3%E4%B9%88%E5%A4%9A%E4%BA%BA%E7%9B%B8%E4%BF%A1%E6%9C%89%E5%81%87%E9%B8%A1%E8%9B%8B%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=42&Refer=top)
1. [曝ally和韩奎真谈过](https://s.weibo.com//weibo?q=%23%E6%9B%9Dally%E5%92%8C%E9%9F%A9%E5%A5%8E%E7%9C%9F%E8%B0%88%E8%BF%87%23&t=31&band_rank=43&Refer=top)
1. [刘耀文一边生气一边提裤子](https://s.weibo.com//weibo?q=%23%E5%88%98%E8%80%80%E6%96%87%E4%B8%80%E8%BE%B9%E7%94%9F%E6%B0%94%E4%B8%80%E8%BE%B9%E6%8F%90%E8%A3%A4%E5%AD%90%23&t=31&band_rank=44&Refer=top)
1. [斑马MU](https://s.weibo.com//weibo?q=%E6%96%91%E9%A9%ACMU&t=31&band_rank=45&Refer=top)
1. [虞书欣把陈靖可搂在怀里抹泥](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%8A%8A%E9%99%88%E9%9D%96%E5%8F%AF%E6%90%82%E5%9C%A8%E6%80%80%E9%87%8C%E6%8A%B9%E6%B3%A5%23&t=31&band_rank=46&Refer=top)
1. [凡人修仙传](https://s.weibo.com//weibo?q=%E5%87%A1%E4%BA%BA%E4%BF%AE%E4%BB%99%E4%BC%A0&t=31&band_rank=47&Refer=top)
1. [杨紫2027新年礼盒](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%B4%AB2027%E6%96%B0%E5%B9%B4%E7%A4%BC%E7%9B%92%23&t=31&band_rank=48&Refer=top)
1. [掘金vs勇士](https://s.weibo.com//weibo?q=%E6%8E%98%E9%87%91vs%E5%8B%87%E5%A3%AB&t=31&band_rank=49&Refer=top)
1. [布朗尼圣诞大战每分钟1.12分](https://s.weibo.com//weibo?q=%E5%B8%83%E6%9C%97%E5%B0%BC%E5%9C%A3%E8%AF%9E%E5%A4%A7%E6%88%98%E6%AF%8F%E5%88%86%E9%92%9F1.12%E5%88%86&t=31&band_rank=50&Refer=top)
1. [后会友期节目组太傲慢了](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%8A%82%E7%9B%AE%E7%BB%84%E5%A4%AA%E5%82%B2%E6%85%A2%E4%BA%86%23&t=31&band_rank=1&Refer=top)
1. [人类简史作者预言AI两种结局](https://s.weibo.com//weibo?q=%E4%BA%BA%E7%B1%BB%E7%AE%80%E5%8F%B2%E4%BD%9C%E8%80%85%E9%A2%84%E8%A8%80AI%E4%B8%A4%E7%A7%8D%E7%BB%93%E5%B1%80&t=31&band_rank=2&Refer=top)
1. [我是家乡代言人](https://s.weibo.com//weibo?q=%23%E6%88%91%E6%98%AF%E5%AE%B6%E4%B9%A1%E4%BB%A3%E8%A8%80%E4%BA%BA%23&t=31&band_rank=3&Refer=top)
1. [詹姆斯布朗尼首次父子对决](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E5%B8%83%E6%9C%97%E5%B0%BC%E9%A6%96%E6%AC%A1%E7%88%B6%E5%AD%90%E5%AF%B9%E5%86%B3%23&t=31&band_rank=4&Refer=top)
1. [紫色大丽花](https://s.weibo.com//weibo?q=%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1&t=31&band_rank=5&Refer=top)
1. [厉娜 想和好](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E6%83%B3%E5%92%8C%E5%A5%BD&t=31&band_rank=6&Refer=top)
1. [詹姆斯罚球时遭湖人主场球迷狂嘘](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E7%BD%9A%E7%90%83%E6%97%B6%E9%81%AD%E6%B9%96%E4%BA%BA%E4%B8%BB%E5%9C%BA%E7%90%83%E8%BF%B7%E7%8B%82%E5%98%98%23&t=31&band_rank=7&Refer=top)
1. [罗文姬女士85岁仍是韩剧一线](https://s.weibo.com//weibo?q=%23%E7%BD%97%E6%96%87%E5%A7%AC%E5%A5%B3%E5%A3%AB85%E5%B2%81%E4%BB%8D%E6%98%AF%E9%9F%A9%E5%89%A7%E4%B8%80%E7%BA%BF%23&t=31&band_rank=8&Refer=top)
1. [唐斯垫脚文班亚马](https://s.weibo.com//weibo?q=%E5%94%90%E6%96%AF%E5%9E%AB%E8%84%9A%E6%96%87%E7%8F%AD%E4%BA%9A%E9%A9%AC&t=31&band_rank=9&Refer=top)
1. [中国AI公司拒绝向Anthropic授权](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BDAI%E5%85%AC%E5%8F%B8%E6%8B%92%E7%BB%9D%E5%90%91Anthropic%E6%8E%88%E6%9D%83%23&t=31&band_rank=10&Refer=top)
1. [王楚然直播氛围和金晨完全不一样](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%9B%B4%E6%92%AD%E6%B0%9B%E5%9B%B4%E5%92%8C%E9%87%91%E6%99%A8%E5%AE%8C%E5%85%A8%E4%B8%8D%E4%B8%80%E6%A0%B7%23&t=31&band_rank=11&Refer=top)
1. [月薪5000未来年收入100万](https://s.weibo.com//weibo?q=%E6%9C%88%E8%96%AA5000%E6%9C%AA%E6%9D%A5%E5%B9%B4%E6%94%B6%E5%85%A5100%E4%B8%87&t=31&band_rank=12&Refer=top)
1. [医生一百多斤踩孩子做康复](https://s.weibo.com//weibo?q=%E5%8C%BB%E7%94%9F%E4%B8%80%E7%99%BE%E5%A4%9A%E6%96%A4%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D&t=31&band_rank=13&Refer=top)
1. [认不出张佳宁了](https://s.weibo.com//weibo?q=%E8%AE%A4%E4%B8%8D%E5%87%BA%E5%BC%A0%E4%BD%B3%E5%AE%81%E4%BA%86&t=31&band_rank=14&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=15&Refer=top)
1. [误扔女友陪了20年的兔子](https://s.weibo.com//weibo?q=%E8%AF%AF%E6%89%94%E5%A5%B3%E5%8F%8B%E9%99%AA%E4%BA%8620%E5%B9%B4%E7%9A%84%E5%85%94%E5%AD%90&t=31&band_rank=16&Refer=top)
1. [李勒优的拼豆店比晋妈的面馆生意好](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%8B%92%E4%BC%98%E7%9A%84%E6%8B%BC%E8%B1%86%E5%BA%97%E6%AF%94%E6%99%8B%E5%A6%88%E7%9A%84%E9%9D%A2%E9%A6%86%E7%94%9F%E6%84%8F%E5%A5%BD%23&t=31&band_rank=17&Refer=top)
1. [许飞给厉娜写信 赛级文青的文采](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E7%BB%99%E5%8E%89%E5%A8%9C%E5%86%99%E4%BF%A1%20%E8%B5%9B%E7%BA%A7%E6%96%87%E9%9D%92%E7%9A%84%E6%96%87%E9%87%87&t=31&band_rank=18&Refer=top)
1. [人民日报评上海打车新规](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%23&t=31&band_rank=19&Refer=top)
1. [中际旭创A股股价创年内新低](https://s.weibo.com//weibo?q=%E4%B8%AD%E9%99%85%E6%97%AD%E5%88%9BA%E8%82%A1%E8%82%A1%E4%BB%B7%E5%88%9B%E5%B9%B4%E5%86%85%E6%96%B0%E4%BD%8E&t=31&band_rank=20&Refer=top)
1. [年入24万表妹攒50万借500](https://s.weibo.com//weibo?q=%E5%B9%B4%E5%85%A524%E4%B8%87%E8%A1%A8%E5%A6%B9%E6%94%9250%E4%B8%87%E5%80%9F500&t=31&band_rank=21&Refer=top)
1. [上班后理解微信名用真名了](https://s.weibo.com//weibo?q=%E4%B8%8A%E7%8F%AD%E5%90%8E%E7%90%86%E8%A7%A3%E5%BE%AE%E4%BF%A1%E5%90%8D%E7%94%A8%E7%9C%9F%E5%90%8D%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [黄多多在妈妈的镜头下更漂亮了](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E5%9C%A8%E5%A6%88%E5%A6%88%E7%9A%84%E9%95%9C%E5%A4%B4%E4%B8%8B%E6%9B%B4%E6%BC%82%E4%BA%AE%E4%BA%86%23&t=31&band_rank=23&Refer=top)
1. [妈妈被孩子当众说丑崩溃流泪](https://s.weibo.com//weibo?q=%23%E5%A6%88%E5%A6%88%E8%A2%AB%E5%AD%A9%E5%AD%90%E5%BD%93%E4%BC%97%E8%AF%B4%E4%B8%91%E5%B4%A9%E6%BA%83%E6%B5%81%E6%B3%AA%23&t=31&band_rank=24&Refer=top)
1. [金晨曾回应庆余年2叶灵儿换角事件](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%99%A8%E6%9B%BE%E5%9B%9E%E5%BA%94%E5%BA%86%E4%BD%99%E5%B9%B42%E5%8F%B6%E7%81%B5%E5%84%BF%E6%8D%A2%E8%A7%92%E4%BA%8B%E4%BB%B6%23&t=31&band_rank=25&Refer=top)
1. [夫妻减肥背刺起来有多狠](https://s.weibo.com//weibo?q=%E5%A4%AB%E5%A6%BB%E5%87%8F%E8%82%A5%E8%83%8C%E5%88%BA%E8%B5%B7%E6%9D%A5%E6%9C%89%E5%A4%9A%E7%8B%A0&t=31&band_rank=26&Refer=top)
1. [麦当劳回应河南餐厅暂停营业](https://s.weibo.com//weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B3%E5%9B%9E%E5%BA%94%E6%B2%B3%E5%8D%97%E9%A4%90%E5%8E%85%E6%9A%82%E5%81%9C%E8%90%A5%E4%B8%9A%23&t=31&band_rank=27&Refer=top)
1. [89岁院士直言不喜欢中国最帅院士称号](https://s.weibo.com//weibo?q=%2389%E5%B2%81%E9%99%A2%E5%A3%AB%E7%9B%B4%E8%A8%80%E4%B8%8D%E5%96%9C%E6%AC%A2%E4%B8%AD%E5%9B%BD%E6%9C%80%E5%B8%85%E9%99%A2%E5%A3%AB%E7%A7%B0%E5%8F%B7%23&t=31&band_rank=28&Refer=top)
1. [马尔福从书里掉下来了](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%B0%94%E7%A6%8F%E4%BB%8E%E4%B9%A6%E9%87%8C%E6%8E%89%E4%B8%8B%E6%9D%A5%E4%BA%86&t=31&band_rank=29&Refer=top)
1. [马斯克大骂民主党众议员是美国叛徒](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E5%A4%A7%E9%AA%82%E6%B0%91%E4%B8%BB%E5%85%9A%E4%BC%97%E8%AE%AE%E5%91%98%E6%98%AF%E7%BE%8E%E5%9B%BD%E5%8F%9B%E5%BE%92%23&t=31&band_rank=30&Refer=top)
1. [北京河北要通地铁了](https://s.weibo.com//weibo?q=%23%E5%8C%97%E4%BA%AC%E6%B2%B3%E5%8C%97%E8%A6%81%E9%80%9A%E5%9C%B0%E9%93%81%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [詹姆斯vs詹姆斯](https://s.weibo.com//weibo?q=%E8%A9%B9%E5%A7%86%E6%96%AFvs%E8%A9%B9%E5%A7%86%E6%96%AF&t=31&band_rank=32&Refer=top)
1. [关晓彤穿着平底鞋都美得那么有冲击力](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E7%A9%BF%E7%9D%80%E5%B9%B3%E5%BA%95%E9%9E%8B%E9%83%BD%E7%BE%8E%E5%BE%97%E9%82%A3%E4%B9%88%E6%9C%89%E5%86%B2%E5%87%BB%E5%8A%9B%23&t=31&band_rank=33&Refer=top)
1. [马思纯李沁吃瓜王天辰郭晓婷](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%80%9D%E7%BA%AF%E6%9D%8E%E6%B2%81%E5%90%83%E7%93%9C%E7%8E%8B%E5%A4%A9%E8%BE%B0%E9%83%AD%E6%99%93%E5%A9%B7%23&t=31&band_rank=34&Refer=top)
1. [千万不要相信任何一双很久没穿的鞋](https://s.weibo.com//weibo?q=%23%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E7%9B%B8%E4%BF%A1%E4%BB%BB%E4%BD%95%E4%B8%80%E5%8F%8C%E5%BE%88%E4%B9%85%E6%B2%A1%E7%A9%BF%E7%9A%84%E9%9E%8B%23&t=31&band_rank=35&Refer=top)
1. [小狗被寄养多日主人来接时满眼委屈](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%8B%97%E8%A2%AB%E5%AF%84%E5%85%BB%E5%A4%9A%E6%97%A5%E4%B8%BB%E4%BA%BA%E6%9D%A5%E6%8E%A5%E6%97%B6%E6%BB%A1%E7%9C%BC%E5%A7%94%E5%B1%88%23&t=31&band_rank=36&Refer=top)
1. [都吃不起一份饺子了还在那嘚瑟](https://s.weibo.com//weibo?q=%E9%83%BD%E5%90%83%E4%B8%8D%E8%B5%B7%E4%B8%80%E4%BB%BD%E9%A5%BA%E5%AD%90%E4%BA%86%E8%BF%98%E5%9C%A8%E9%82%A3%E5%98%9A%E7%91%9F&t=31&band_rank=37&Refer=top)
1. [200斤女子备孕吃白粥泡饭血糖失控](https://s.weibo.com//weibo?q=%23200%E6%96%A4%E5%A5%B3%E5%AD%90%E5%A4%87%E5%AD%95%E5%90%83%E7%99%BD%E7%B2%A5%E6%B3%A1%E9%A5%AD%E8%A1%80%E7%B3%96%E5%A4%B1%E6%8E%A7%23&t=31&band_rank=38&Refer=top)
1. [后会友期许飞收官独白](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%AE%B8%E9%A3%9E%E6%94%B6%E5%AE%98%E7%8B%AC%E7%99%BD%23&t=31&band_rank=39&Refer=top)
1. [湖人发视频致敬詹姆斯](https://s.weibo.com//weibo?q=%23%E6%B9%96%E4%BA%BA%E5%8F%91%E8%A7%86%E9%A2%91%E8%87%B4%E6%95%AC%E8%A9%B9%E5%A7%86%E6%96%AF%23&t=31&band_rank=40&Refer=top)
1. [黄多多 小孩装大人](https://s.weibo.com//weibo?q=%E9%BB%84%E5%A4%9A%E5%A4%9A%20%E5%B0%8F%E5%AD%A9%E8%A3%85%E5%A4%A7%E4%BA%BA&t=31&band_rank=41&Refer=top)
1. [就算是烂泥为娘也要用胶粘墙上](https://s.weibo.com//weibo?q=%E5%B0%B1%E7%AE%97%E6%98%AF%E7%83%82%E6%B3%A5%E4%B8%BA%E5%A8%98%E4%B9%9F%E8%A6%81%E7%94%A8%E8%83%B6%E7%B2%98%E5%A2%99%E4%B8%8A&t=31&band_rank=42&Refer=top)
1. [保洁大叔直播包饺子赞助超一年工资](https://s.weibo.com//weibo?q=%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%9B%B4%E6%92%AD%E5%8C%85%E9%A5%BA%E5%AD%90%E8%B5%9E%E5%8A%A9%E8%B6%85%E4%B8%80%E5%B9%B4%E5%B7%A5%E8%B5%84&t=31&band_rank=43&Refer=top)
1. [松岛辉空说从没怕过同辈国乒选手](https://s.weibo.com//weibo?q=%23%E6%9D%BE%E5%B2%9B%E8%BE%89%E7%A9%BA%E8%AF%B4%E4%BB%8E%E6%B2%A1%E6%80%95%E8%BF%87%E5%90%8C%E8%BE%88%E5%9B%BD%E4%B9%92%E9%80%89%E6%89%8B%23&t=31&band_rank=44&Refer=top)
1. [李宇春辛芷蕾到底发生了啥](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E8%BE%9B%E8%8A%B7%E8%95%BE%E5%88%B0%E5%BA%95%E5%8F%91%E7%94%9F%E4%BA%86%E5%95%A5%23&t=31&band_rank=45&Refer=top)
1. [郭晓婷快来救救王天辰吧](https://s.weibo.com//weibo?q=%23%E9%83%AD%E6%99%93%E5%A9%B7%E5%BF%AB%E6%9D%A5%E6%95%91%E6%95%91%E7%8E%8B%E5%A4%A9%E8%BE%B0%E5%90%A7%23&t=31&band_rank=46&Refer=top)
1. [许某某坠亡案正在调查中](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88%E6%AD%A3%E5%9C%A8%E8%B0%83%E6%9F%A5%E4%B8%AD%23&t=31&band_rank=47&Refer=top)
1. [广东人在零下36度漠河扎帐篷露营](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C%E4%BA%BA%E5%9C%A8%E9%9B%B6%E4%B8%8B36%E5%BA%A6%E6%BC%A0%E6%B2%B3%E6%89%8E%E5%B8%90%E7%AF%B7%E9%9C%B2%E8%90%A5%23&t=31&band_rank=48&Refer=top)
1. [文吉儿到底咋了](https://s.weibo.com//weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E5%88%B0%E5%BA%95%E5%92%8B%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [德国女子巴黎独行1小时遭多次搭讪](https://s.weibo.com//weibo?q=%23%E5%BE%B7%E5%9B%BD%E5%A5%B3%E5%AD%90%E5%B7%B4%E9%BB%8E%E7%8B%AC%E8%A1%8C1%E5%B0%8F%E6%97%B6%E9%81%AD%E5%A4%9A%E6%AC%A1%E6%90%AD%E8%AE%AA%23&t=31&band_rank=50&Refer=top)
1. [麦当劳回应河南餐厅暂停营业](https://s.weibo.com//weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B3%E5%9B%9E%E5%BA%94%E6%B2%B3%E5%8D%97%E9%A4%90%E5%8E%85%E6%9A%82%E5%81%9C%E8%90%A5%E4%B8%9A%23&t=31&band_rank=2&Refer=top)
1. [探访武夷山国家公园](https://s.weibo.com//weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%AD%A6%E5%A4%B7%E5%B1%B1%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23&t=31&band_rank=3&Refer=top)
1. [厉娜 想和好](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E6%83%B3%E5%92%8C%E5%A5%BD&t=31&band_rank=4&Refer=top)
1. [金晨曾回应庆余年2叶灵儿换角事件](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%99%A8%E6%9B%BE%E5%9B%9E%E5%BA%94%E5%BA%86%E4%BD%99%E5%B9%B42%E5%8F%B6%E7%81%B5%E5%84%BF%E6%8D%A2%E8%A7%92%E4%BA%8B%E4%BB%B6%23&t=31&band_rank=5&Refer=top)
1. [黄多多 小孩装大人](https://s.weibo.com//weibo?q=%E9%BB%84%E5%A4%9A%E5%A4%9A%20%E5%B0%8F%E5%AD%A9%E8%A3%85%E5%A4%A7%E4%BA%BA&t=31&band_rank=6&Refer=top)
1. [人民日报评上海打车新规](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%23&t=31&band_rank=7&Refer=top)
1. [22岁离世女生是经管优秀毕业生](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E7%A6%BB%E4%B8%96%E5%A5%B3%E7%94%9F%E6%98%AF%E7%BB%8F%E7%AE%A1%E4%BC%98%E7%A7%80%E6%AF%95%E4%B8%9A%E7%94%9F%23&t=31&band_rank=8&Refer=top)
1. [后会友期 芒果赚翻了](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E8%8A%92%E6%9E%9C%E8%B5%9A%E7%BF%BB%E4%BA%86&t=31&band_rank=9&Refer=top)
1. [第一批严重依赖AI者已经出现了](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%89%B9%E4%B8%A5%E9%87%8D%E4%BE%9D%E8%B5%96AI%E8%80%85%E5%B7%B2%E7%BB%8F%E5%87%BA%E7%8E%B0%E4%BA%86&t=31&band_rank=10&Refer=top)
1. [认不出张佳宁了](https://s.weibo.com//weibo?q=%E8%AE%A4%E4%B8%8D%E5%87%BA%E5%BC%A0%E4%BD%B3%E5%AE%81%E4%BA%86&t=31&band_rank=13&Refer=top)
1. [许飞给厉娜写信 赛级文青的文采](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E7%BB%99%E5%8E%89%E5%A8%9C%E5%86%99%E4%BF%A1%20%E8%B5%9B%E7%BA%A7%E6%96%87%E9%9D%92%E7%9A%84%E6%96%87%E9%87%87&t=31&band_rank=14&Refer=top)
1. [医生一百多斤踩孩子做康复](https://s.weibo.com//weibo?q=%E5%8C%BB%E7%94%9F%E4%B8%80%E7%99%BE%E5%A4%9A%E6%96%A4%E8%B8%A9%E5%AD%A9%E5%AD%90%E5%81%9A%E5%BA%B7%E5%A4%8D&t=31&band_rank=15&Refer=top)
1. [马尔福从书里掉下来了](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%B0%94%E7%A6%8F%E4%BB%8E%E4%B9%A6%E9%87%8C%E6%8E%89%E4%B8%8B%E6%9D%A5%E4%BA%86&t=31&band_rank=16&Refer=top)
1. [赵晓卉又辞职了](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E6%99%93%E5%8D%89%E5%8F%88%E8%BE%9E%E8%81%8C%E4%BA%86%23&t=31&band_rank=17&Refer=top)
1. [子恒爸爸为治儿子自闭症负债百万](https://s.weibo.com//weibo?q=%23%E5%AD%90%E6%81%92%E7%88%B8%E7%88%B8%E4%B8%BA%E6%B2%BB%E5%84%BF%E5%AD%90%E8%87%AA%E9%97%AD%E7%97%87%E8%B4%9F%E5%80%BA%E7%99%BE%E4%B8%87%23&t=31&band_rank=18&Refer=top)
1. [都吃不起一份饺子了还在那嘚瑟](https://s.weibo.com//weibo?q=%E9%83%BD%E5%90%83%E4%B8%8D%E8%B5%B7%E4%B8%80%E4%BB%BD%E9%A5%BA%E5%AD%90%E4%BA%86%E8%BF%98%E5%9C%A8%E9%82%A3%E5%98%9A%E7%91%9F&t=31&band_rank=19&Refer=top)
1. [保洁大叔直播包饺子赞助超一年工资](https://s.weibo.com//weibo?q=%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%9B%B4%E6%92%AD%E5%8C%85%E9%A5%BA%E5%AD%90%E8%B5%9E%E5%8A%A9%E8%B6%85%E4%B8%80%E5%B9%B4%E5%B7%A5%E8%B5%84&t=31&band_rank=20&Refer=top)
1. [文吉儿到底咋了](https://s.weibo.com//weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E5%88%B0%E5%BA%95%E5%92%8B%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [千万不要相信任何一双很久没穿的鞋](https://s.weibo.com//weibo?q=%23%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E7%9B%B8%E4%BF%A1%E4%BB%BB%E4%BD%95%E4%B8%80%E5%8F%8C%E5%BE%88%E4%B9%85%E6%B2%A1%E7%A9%BF%E7%9A%84%E9%9E%8B%23&t=31&band_rank=22&Refer=top)
1. [黄多多机场路透引穿搭争议](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%9C%BA%E5%9C%BA%E8%B7%AF%E9%80%8F%E5%BC%95%E7%A9%BF%E6%90%AD%E4%BA%89%E8%AE%AE%23&t=31&band_rank=23&Refer=top)
1. [许某某坠亡案正在调查中](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88%E6%AD%A3%E5%9C%A8%E8%B0%83%E6%9F%A5%E4%B8%AD%23&t=31&band_rank=24&Refer=top)
1. [白小纯发文](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%91%E6%96%87%23&t=31&band_rank=25&Refer=top)
1. [马思纯李沁吃瓜王天辰郭晓婷](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%80%9D%E7%BA%AF%E6%9D%8E%E6%B2%81%E5%90%83%E7%93%9C%E7%8E%8B%E5%A4%A9%E8%BE%B0%E9%83%AD%E6%99%93%E5%A9%B7%23&t=31&band_rank=26&Refer=top)
1. [200斤女子备孕吃白粥泡饭血糖失控](https://s.weibo.com//weibo?q=%23200%E6%96%A4%E5%A5%B3%E5%AD%90%E5%A4%87%E5%AD%95%E5%90%83%E7%99%BD%E7%B2%A5%E6%B3%A1%E9%A5%AD%E8%A1%80%E7%B3%96%E5%A4%B1%E6%8E%A7%23&t=31&band_rank=27&Refer=top)
1. [马天宇回应张萌喊话](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%9B%9E%E5%BA%94%E5%BC%A0%E8%90%8C%E5%96%8A%E8%AF%9D%23&t=31&band_rank=28&Refer=top)
1. [北京移动将关闭境外来电短信](https://s.weibo.com//weibo?q=%E5%8C%97%E4%BA%AC%E7%A7%BB%E5%8A%A8%E5%B0%86%E5%85%B3%E9%97%AD%E5%A2%83%E5%A4%96%E6%9D%A5%E7%94%B5%E7%9F%AD%E4%BF%A1&t=31&band_rank=29&Refer=top)
1. [用电饭锅做苹果卤鸡腿](https://s.weibo.com//weibo?q=%23%E7%94%A8%E7%94%B5%E9%A5%AD%E9%94%85%E5%81%9A%E8%8B%B9%E6%9E%9C%E5%8D%A4%E9%B8%A1%E8%85%BF%23&t=31&band_rank=30&Refer=top)
1. [上班后理解微信名用真名了](https://s.weibo.com//weibo?q=%E4%B8%8A%E7%8F%AD%E5%90%8E%E7%90%86%E8%A7%A3%E5%BE%AE%E4%BF%A1%E5%90%8D%E7%94%A8%E7%9C%9F%E5%90%8D%E4%BA%86&t=31&band_rank=31&Refer=top)
1. [白小纯发长文告别后会友期](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%91%E9%95%BF%E6%96%87%E5%91%8A%E5%88%AB%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23&t=31&band_rank=32&Refer=top)
1. [妈妈被孩子当众说丑崩溃流泪](https://s.weibo.com//weibo?q=%23%E5%A6%88%E5%A6%88%E8%A2%AB%E5%AD%A9%E5%AD%90%E5%BD%93%E4%BC%97%E8%AF%B4%E4%B8%91%E5%B4%A9%E6%BA%83%E6%B5%81%E6%B3%AA%23&t=31&band_rank=33&Refer=top)
1. [剧版哈利波特 好看](https://s.weibo.com//weibo?q=%E5%89%A7%E7%89%88%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%20%E5%A5%BD%E7%9C%8B&t=31&band_rank=34&Refer=top)
1. [失业后拒降薪面六轮拿高薪](https://s.weibo.com//weibo?q=%E5%A4%B1%E4%B8%9A%E5%90%8E%E6%8B%92%E9%99%8D%E8%96%AA%E9%9D%A2%E5%85%AD%E8%BD%AE%E6%8B%BF%E9%AB%98%E8%96%AA&t=31&band_rank=35&Refer=top)
1. [李雪琴跟刘浩存一样瘦](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%B7%9F%E5%88%98%E6%B5%A9%E5%AD%98%E4%B8%80%E6%A0%B7%E7%98%A6%23&t=31&band_rank=36&Refer=top)
1. [朱志鑫藏字藏到杯子里了](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E8%97%8F%E5%AD%97%E8%97%8F%E5%88%B0%E6%9D%AF%E5%AD%90%E9%87%8C%E4%BA%86%23&t=31&band_rank=37&Refer=top)
1. [剧版哈利波特保留了海德薇变奏曲](https://s.weibo.com//weibo?q=%E5%89%A7%E7%89%88%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%E4%BF%9D%E7%95%99%E4%BA%86%E6%B5%B7%E5%BE%B7%E8%96%87%E5%8F%98%E5%A5%8F%E6%9B%B2&t=31&band_rank=38&Refer=top)
1. [张真源新歌下沉口碑](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E7%9C%9F%E6%BA%90%E6%96%B0%E6%AD%8C%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=39&Refer=top)
1. [广东人在零下36度漠河扎帐篷露营](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C%E4%BA%BA%E5%9C%A8%E9%9B%B6%E4%B8%8B36%E5%BA%A6%E6%BC%A0%E6%B2%B3%E6%89%8E%E5%B8%90%E7%AF%B7%E9%9C%B2%E8%90%A5%23&t=31&band_rank=40&Refer=top)
1. [斯内普选角](https://s.weibo.com//weibo?q=%E6%96%AF%E5%86%85%E6%99%AE%E9%80%89%E8%A7%92&t=31&band_rank=41&Refer=top)
1. [马天宇六人合照谁被p没了](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%85%AD%E4%BA%BA%E5%90%88%E7%85%A7%E8%B0%81%E8%A2%ABp%E6%B2%A1%E4%BA%86&t=31&band_rank=42&Refer=top)
1. [明日乐园](https://s.weibo.com//weibo?q=%E6%98%8E%E6%97%A5%E4%B9%90%E5%9B%AD&t=31&band_rank=43&Refer=top)
1. [马斯克称2027年AI超越人类](https://s.weibo.com//weibo?q=%E9%A9%AC%E6%96%AF%E5%85%8B%E7%A7%B02027%E5%B9%B4AI%E8%B6%85%E8%B6%8A%E4%BA%BA%E7%B1%BB&t=31&band_rank=44&Refer=top)
1. [陈可辛说酱园弄怪不了别人](https://s.weibo.com//weibo?q=%23%E9%99%88%E5%8F%AF%E8%BE%9B%E8%AF%B4%E9%85%B1%E5%9B%AD%E5%BC%84%E6%80%AA%E4%B8%8D%E4%BA%86%E5%88%AB%E4%BA%BA%23&t=31&band_rank=45&Refer=top)
1. [差一千买平板要找闺蜜借吗](https://s.weibo.com//weibo?q=%E5%B7%AE%E4%B8%80%E5%8D%83%E4%B9%B0%E5%B9%B3%E6%9D%BF%E8%A6%81%E6%89%BE%E9%97%BA%E8%9C%9C%E5%80%9F%E5%90%97&t=31&band_rank=46&Refer=top)
1. [一直以为自己165体检发现158](https://s.weibo.com//weibo?q=%E4%B8%80%E7%9B%B4%E4%BB%A5%E4%B8%BA%E8%87%AA%E5%B7%B1165%E4%BD%93%E6%A3%80%E5%8F%91%E7%8E%B0158&t=31&band_rank=47&Refer=top)
1. [继续发挥国家队稳市作用](https://s.weibo.com//weibo?q=%23%E7%BB%A7%E7%BB%AD%E5%8F%91%E6%8C%A5%E5%9B%BD%E5%AE%B6%E9%98%9F%E7%A8%B3%E5%B8%82%E4%BD%9C%E7%94%A8%23&t=31&band_rank=48&Refer=top)
1. [中际旭创A股股价创年内新低](https://s.weibo.com//weibo?q=%E4%B8%AD%E9%99%85%E6%97%AD%E5%88%9BA%E8%82%A1%E8%82%A1%E4%BB%B7%E5%88%9B%E5%B9%B4%E5%86%85%E6%96%B0%E4%BD%8E&t=31&band_rank=49&Refer=top)
1. [多部门谋划出台更多增量政策](https://s.weibo.com//weibo?q=%E5%A4%9A%E9%83%A8%E9%97%A8%E8%B0%8B%E5%88%92%E5%87%BA%E5%8F%B0%E6%9B%B4%E5%A4%9A%E5%A2%9E%E9%87%8F%E6%94%BF%E7%AD%96&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
