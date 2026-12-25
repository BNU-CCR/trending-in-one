# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-26 01:48:44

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
<!-- 最后更新时间 Fri Dec 25 2026 23:06:48 GMT+0800 (China Standard Time) -->

1. [中国人为何不买名牌羽绒服了](https://so.toutiao.com/search?keyword=中国人为何不买名牌羽绒服了)
1. [奥迪A3跌破10万](https://so.toutiao.com/search?keyword=奥迪A3跌破10万)
1. [中国乡村何以成为旅游范本](https://so.toutiao.com/search?keyword=中国乡村何以成为旅游范本)
1. [人民日报评上海打车新规](https://so.toutiao.com/search?keyword=人民日报评上海打车新规)
1. [特朗普为何表态将签芯片法案](https://so.toutiao.com/search?keyword=特朗普为何表态将签芯片法案)
1. [得糖尿病的人多半爱干6件事](https://so.toutiao.com/search?keyword=得糖尿病的人多半爱干6件事)
1. [一件羽绒服到底值多少钱](https://so.toutiao.com/search?keyword=一件羽绒服到底值多少钱)
1. [广东男子在漠河室外露营警方劝阻](https://so.toutiao.com/search?keyword=广东男子在漠河室外露营警方劝阻)
1. [美国会通过芯片出口管制法案有何影响](https://so.toutiao.com/search?keyword=美国会通过芯片出口管制法案有何影响)
1. [五胞胎妈妈称每月开销2万多元](https://so.toutiao.com/search?keyword=五胞胎妈妈称每月开销2万多元)
1. [下载养老APP可领高额养老金是谣言](https://so.toutiao.com/search?keyword=下载养老APP可领高额养老金是谣言)
1. [为何接二连三的利好也稳不住A股](https://so.toutiao.com/search?keyword=为何接二连三的利好也稳不住A股)
1. [黄轩刘浩存复刻剧中名场面](https://so.toutiao.com/search?keyword=黄轩刘浩存复刻剧中名场面)
1. [媒体人：中国对美反制远不止稀土牌](https://so.toutiao.com/search?keyword=媒体人：中国对美反制远不止稀土牌)
1. [市场跌多少国家队才出手](https://so.toutiao.com/search?keyword=市场跌多少国家队才出手)
1. [零下25℃停暖普京质问官员钱去哪了](https://so.toutiao.com/search?keyword=零下25℃停暖普京质问官员钱去哪了)
1. [美国为何怕中国稀土反制](https://so.toutiao.com/search?keyword=美国为何怕中国稀土反制)
1. [水果不是每日必需品](https://so.toutiao.com/search?keyword=水果不是每日必需品)
1. [血管干净的人有何特征](https://so.toutiao.com/search?keyword=血管干净的人有何特征)
1. [刘德华香港演唱会台下亮起襄阳灯牌](https://so.toutiao.com/search?keyword=刘德华香港演唱会台下亮起襄阳灯牌)
1. [马天宇张萌居然没和好](https://so.toutiao.com/search?keyword=马天宇张萌居然没和好)
1. [黑龙江漠河气温降至-40℃左右](https://so.toutiao.com/search?keyword=黑龙江漠河气温降至-40℃左右)
1. [冯巩不再担任民革中央副主席](https://so.toutiao.com/search?keyword=冯巩不再担任民革中央副主席)
1. [明年国家的钱将重点花在哪里](https://so.toutiao.com/search?keyword=明年国家的钱将重点花在哪里)
1. [牛肉何时会降价](https://so.toutiao.com/search?keyword=牛肉何时会降价)
1. [李乃文方回应言论争议](https://so.toutiao.com/search?keyword=李乃文方回应言论争议)
1. [中国为何还要向俄罗斯买加油机](https://so.toutiao.com/search?keyword=中国为何还要向俄罗斯买加油机)
1. [哈工大这堂思政课感动了全网](https://so.toutiao.com/search?keyword=哈工大这堂思政课感动了全网)
1. [鹤岗气象预报员被东北菜量震惊了](https://so.toutiao.com/search?keyword=鹤岗气象预报员被东北菜量震惊了)
1. [本周双创持续走低背后逻辑是什么](https://so.toutiao.com/search?keyword=本周双创持续走低背后逻辑是什么)
1. [许飞厉娜没和好](https://so.toutiao.com/search?keyword=许飞厉娜没和好)
1. [宝宝察觉妈妈烦躁偷偷亲了一口](https://so.toutiao.com/search?keyword=宝宝察觉妈妈烦躁偷偷亲了一口)
1. [*ST康乐五天跌64.16%](https://so.toutiao.com/search?keyword=*ST康乐五天跌64.16%)
1. [对美稀土磁体出口创新高意味着什么](https://so.toutiao.com/search?keyword=对美稀土磁体出口创新高意味着什么)
1. [剧版《哈利·波特》为何开播即吵翻](https://so.toutiao.com/search?keyword=剧版《哈利·波特》为何开播即吵翻)
1. [柯洁谈AI焦虑](https://so.toutiao.com/search?keyword=柯洁谈AI焦虑)
1. [高市是二战后最差首相接龙刷爆网络](https://so.toutiao.com/search?keyword=高市是二战后最差首相接龙刷爆网络)
1. [本轮寒潮还将持续多久](https://so.toutiao.com/search?keyword=本轮寒潮还将持续多久)
1. [超市凭啥抢走羽绒服生意](https://so.toutiao.com/search?keyword=超市凭啥抢走羽绒服生意)
1. [欧日为何反对美芯片法案](https://so.toutiao.com/search?keyword=欧日为何反对美芯片法案)
1. [宝马iX3从47万降到27万为何卖不动](https://so.toutiao.com/search?keyword=宝马iX3从47万降到27万为何卖不动)
1. [2027年买房卖房决策要重写吗](https://so.toutiao.com/search?keyword=2027年买房卖房决策要重写吗)
1. [记者：中日关系不存在政经分离](https://so.toutiao.com/search?keyword=记者：中日关系不存在政经分离)
1. [王岚嵚26+8+12 山东终结上海7连胜](https://so.toutiao.com/search?keyword=王岚嵚26+8+12%20山东终结上海7连胜)
1. [土耳其为何铁了心放弃S400](https://so.toutiao.com/search?keyword=土耳其为何铁了心放弃S400)
1. [专家：股市维稳离不开宽松货币政策](https://so.toutiao.com/search?keyword=专家：股市维稳离不开宽松货币政策)
1. [20组数据看懂2026年金融市场](https://so.toutiao.com/search?keyword=20组数据看懂2026年金融市场)
1. [中国真买俄罗斯加油机了吗](https://so.toutiao.com/search?keyword=中国真买俄罗斯加油机了吗)
1. [国家邮政局对中通快递开展行政约谈](https://so.toutiao.com/search?keyword=国家邮政局对中通快递开展行政约谈)
1. [A股一周牛股出炉 最牛股涨近50%](https://so.toutiao.com/search?keyword=A股一周牛股出炉%20最牛股涨近50%)
1. [京东2026年终奖公告](https://so.toutiao.com/search?keyword=京东2026年终奖公告)
1. [马斯克警告日本正在走向衰亡](https://so.toutiao.com/search?keyword=马斯克警告日本正在走向衰亡)
1. [通航百日平陆运河综合效应陆续显现](https://so.toutiao.com/search?keyword=通航百日平陆运河综合效应陆续显现)
1. [新疆五胞胎时隔77天重返武汉](https://so.toutiao.com/search?keyword=新疆五胞胎时隔77天重返武汉)
1. [美国的出口管制 中国的突破阶梯](https://so.toutiao.com/search?keyword=美国的出口管制%20中国的突破阶梯)
1. [多地统一医保最低缴费年限男30女25年](https://so.toutiao.com/search?keyword=多地统一医保最低缴费年限男30女25年)
1. [女生痛经连吃6年布洛芬肾坏了](https://so.toutiao.com/search?keyword=女生痛经连吃6年布洛芬肾坏了)
1. [俞敏洪卸任东方甄选法定代表人](https://so.toutiao.com/search?keyword=俞敏洪卸任东方甄选法定代表人)
1. [铜陵6人吃毒狗死亡？假的](https://so.toutiao.com/search?keyword=铜陵6人吃毒狗死亡？假的)
1. [刘德华唱嗨忘了走位被伴舞拽回](https://so.toutiao.com/search?keyword=刘德华唱嗨忘了走位被伴舞拽回)
1. [专家：A股稳市这次动真格了吗](https://so.toutiao.com/search?keyword=专家：A股稳市这次动真格了吗)
1. [辛芷蕾发现节目组用自己车急喊别刮](https://so.toutiao.com/search?keyword=辛芷蕾发现节目组用自己车急喊别刮)
1. [江苏通报中央环保督察移交问题问责情况](https://so.toutiao.com/search?keyword=江苏通报中央环保督察移交问题问责情况)
1. [专家：民进党夜里要睡不着觉了](https://so.toutiao.com/search?keyword=专家：民进党夜里要睡不着觉了)
1. [新疆五胞胎爸爸称带宝宝在武汉居住](https://so.toutiao.com/search?keyword=新疆五胞胎爸爸称带宝宝在武汉居住)
1. [男子拔完牙痛到失眠 检查揪出癌症](https://so.toutiao.com/search?keyword=男子拔完牙痛到失眠%20检查揪出癌症)
1. [男子公共场所裸露身体隐私部位被拘](https://so.toutiao.com/search?keyword=男子公共场所裸露身体隐私部位被拘)
1. [把31岁女儿送戒网瘾机构的父亲后悔了](https://so.toutiao.com/search?keyword=把31岁女儿送戒网瘾机构的父亲后悔了)
1. [92号汽油重回7元时代](https://so.toutiao.com/search?keyword=92号汽油重回7元时代)
1. [浙江宣传：搞好股市也是捂好群众钱袋子](https://so.toutiao.com/search?keyword=浙江宣传：搞好股市也是捂好群众钱袋子)
1. [追觅再获巨额贷款](https://so.toutiao.com/search?keyword=追觅再获巨额贷款)
1. [朱之文：钱多钱少够花就好](https://so.toutiao.com/search?keyword=朱之文：钱多钱少够花就好)
1. [海底捞回应午餐肉像假的争议](https://so.toutiao.com/search?keyword=海底捞回应午餐肉像假的争议)
1. [欧日为何反对美国收紧对华芯片管制](https://so.toutiao.com/search?keyword=欧日为何反对美国收紧对华芯片管制)
1. [冬季4种洗澡方式不可取](https://so.toutiao.com/search?keyword=冬季4种洗澡方式不可取)
1. [金晨午餐肉言论引争议](https://so.toutiao.com/search?keyword=金晨午餐肉言论引争议)
1. [财政部：2027年更加注重投资于人](https://so.toutiao.com/search?keyword=财政部：2027年更加注重投资于人)
1. [《后会友期》大结局公布](https://so.toutiao.com/search?keyword=《后会友期》大结局公布)
1. [金晨否认《现在就出发4》不请自来](https://so.toutiao.com/search?keyword=金晨否认《现在就出发4》不请自来)
1. [青岛降雪校园里满是童真雪趣](https://so.toutiao.com/search?keyword=青岛降雪校园里满是童真雪趣)
1. [比亚迪钛7欧盟禁售英国开卖](https://so.toutiao.com/search?keyword=比亚迪钛7欧盟禁售英国开卖)
1. [明年将强化重点领域民生投入保障](https://so.toutiao.com/search?keyword=明年将强化重点领域民生投入保障)
1. [为何35岁就要开始盯紧血糖](https://so.toutiao.com/search?keyword=为何35岁就要开始盯紧血糖)
1. [朱之文：黑粉必须公开道歉](https://so.toutiao.com/search?keyword=朱之文：黑粉必须公开道歉)
1. [A股距离长牛生态更近一步](https://so.toutiao.com/search?keyword=A股距离长牛生态更近一步)
1. [方程豹累计销量突破70万辆](https://so.toutiao.com/search?keyword=方程豹累计销量突破70万辆)
1. [中国“菜王”王乐义去世](https://so.toutiao.com/search?keyword=中国“菜王”王乐义去世)
1. [王楚钦孙颖莎自动获得亚洲杯参赛资格](https://so.toutiao.com/search?keyword=王楚钦孙颖莎自动获得亚洲杯参赛资格)
1. [谷爱凌染回黑发](https://so.toutiao.com/search?keyword=谷爱凌染回黑发)
1. [以色列若没美国军援有何影响](https://so.toutiao.com/search?keyword=以色列若没美国军援有何影响)
1. [古巴国家主席：必须继续加强战备](https://so.toutiao.com/search?keyword=古巴国家主席：必须继续加强战备)
1. [哈德森重回辽宁男篮主场](https://so.toutiao.com/search?keyword=哈德森重回辽宁男篮主场)
1. [89岁院士精气神十足坚持全天工作](https://so.toutiao.com/search?keyword=89岁院士精气神十足坚持全天工作)
1. [倪妮素颜刮脸](https://so.toutiao.com/search?keyword=倪妮素颜刮脸)
1. [雷军分享小米澎程车主月电费190元](https://so.toutiao.com/search?keyword=雷军分享小米澎程车主月电费190元)
1. [美国真正的敌人是美联储吗](https://so.toutiao.com/search?keyword=美国真正的敌人是美联储吗)
1. [1.5厘米肺结节2年后确诊肺癌](https://so.toutiao.com/search?keyword=1.5厘米肺结节2年后确诊肺癌)
1. [山东一新娘名为“主父洪静”](https://so.toutiao.com/search?keyword=山东一新娘名为“主父洪静”)
1. [2027年度载人航天飞行任务清单来了](https://so.toutiao.com/search?keyword=2027年度载人航天飞行任务清单来了)
1. [这届年轻人为什么偏爱只工作不上班](https://so.toutiao.com/search?keyword=这届年轻人为什么偏爱只工作不上班)
1. [湖南韶山毛泽东广场将免费提供鲜花](https://so.toutiao.com/search?keyword=湖南韶山毛泽东广场将免费提供鲜花)
1. [本周末最低气温0℃线将南压至云南](https://so.toutiao.com/search?keyword=本周末最低气温0℃线将南压至云南)
1. [普京：希望与乌克兰永久和平](https://so.toutiao.com/search?keyword=普京：希望与乌克兰永久和平)
1. [评论员：特朗普难阻中美贸易战升级](https://so.toutiao.com/search?keyword=评论员：特朗普难阻中美贸易战升级)
1. [胡文传作画缅怀长津湖战役冰雕连](https://so.toutiao.com/search?keyword=胡文传作画缅怀长津湖战役冰雕连)
1. [乌新型弹道导弹击中俄无人机基地](https://so.toutiao.com/search?keyword=乌新型弹道导弹击中俄无人机基地)
1. [网传“校外培训退费公告”图片系伪造](https://so.toutiao.com/search?keyword=网传“校外培训退费公告”图片系伪造)
1. [昨夜外围反弹 A股早盘如何应对](https://so.toutiao.com/search?keyword=昨夜外围反弹%20A股早盘如何应对)
1. [官方成立工作组进驻娃哈哈下沙基地](https://so.toutiao.com/search?keyword=官方成立工作组进驻娃哈哈下沙基地)
1. [华侨城集团原董事长原总经理同日被查](https://so.toutiao.com/search?keyword=华侨城集团原董事长原总经理同日被查)
1. [结婚照走红女子回应容貌变化](https://so.toutiao.com/search?keyword=结婚照走红女子回应容貌变化)
1. [杰伦·布朗和安踏达成多年合作](https://so.toutiao.com/search?keyword=杰伦·布朗和安踏达成多年合作)
1. [当地回应4架无人机抬棺上山](https://so.toutiao.com/search?keyword=当地回应4架无人机抬棺上山)
1. [漠河-41℃是什么感觉](https://so.toutiao.com/search?keyword=漠河-41℃是什么感觉)
1. [国防部发布纪念长津湖战役胜利海报](https://so.toutiao.com/search?keyword=国防部发布纪念长津湖战役胜利海报)
1. [一级演员赵丽颖：乌龙没影响到自己](https://so.toutiao.com/search?keyword=一级演员赵丽颖：乌龙没影响到自己)
1. [婆婆不听劝用洗衣机烘酸菜](https://so.toutiao.com/search?keyword=婆婆不听劝用洗衣机烘酸菜)
1. [联合国首次迎来女性掌舵人](https://so.toutiao.com/search?keyword=联合国首次迎来女性掌舵人)
1. [长期吸烟对身体有何危害](https://so.toutiao.com/search?keyword=长期吸烟对身体有何危害)
1. [媒体：“纸面”服刑包不住火](https://so.toutiao.com/search?keyword=媒体：“纸面”服刑包不住火)
1. [《此刻的生活》悬浮在生活之上](https://so.toutiao.com/search?keyword=《此刻的生活》悬浮在生活之上)
1. [今年国内油价以下跌收官](https://so.toutiao.com/search?keyword=今年国内油价以下跌收官)
1. [上海交通委回应打车变慢](https://so.toutiao.com/search?keyword=上海交通委回应打车变慢)
1. [邵永灵：中国对美反制牌远不止稀土](https://so.toutiao.com/search?keyword=邵永灵：中国对美反制牌远不止稀土)
1. [明年养老金会怎么涨](https://so.toutiao.com/search?keyword=明年养老金会怎么涨)
1. [125名志愿军战斗姿势冻死在阵地](https://so.toutiao.com/search?keyword=125名志愿军战斗姿势冻死在阵地)
1. [中国明星侧颜火到海外](https://so.toutiao.com/search?keyword=中国明星侧颜火到海外)
1. [当地通报村支书被举报出轨生三胞胎](https://so.toutiao.com/search?keyword=当地通报村支书被举报出轨生三胞胎)
1. [多部门部署低温雨雪冰冻灾害防范应对](https://so.toutiao.com/search?keyword=多部门部署低温雨雪冰冻灾害防范应对)
1. [人民子弟兵送祝福：2027愿你万事可期](https://so.toutiao.com/search?keyword=人民子弟兵送祝福：2027愿你万事可期)
1. [媒体：保障食品安全须让合格证真合格](https://so.toutiao.com/search?keyword=媒体：保障食品安全须让合格证真合格)
1. [中国为何重罚两家偷运镓的日企](https://so.toutiao.com/search?keyword=中国为何重罚两家偷运镓的日企)
1. [我国癌症患者5年生存率升至43.7%](https://so.toutiao.com/search?keyword=我国癌症患者5年生存率升至43.7%)
1. [赖岳谦：日本凭什么跟中国一战](https://so.toutiao.com/search?keyword=赖岳谦：日本凭什么跟中国一战)
1. [哈尔滨齐天大圣雪雕归来了](https://so.toutiao.com/search?keyword=哈尔滨齐天大圣雪雕归来了)
1. [中国太空菜园有多少惊喜](https://so.toutiao.com/search?keyword=中国太空菜园有多少惊喜)
1. [战事延宕 中东寻求更大战略自主](https://so.toutiao.com/search?keyword=战事延宕%20中东寻求更大战略自主)
1. [心梗发生时身体可能发出哪些信号](https://so.toutiao.com/search?keyword=心梗发生时身体可能发出哪些信号)
1. [女子遛大型犬未牵绳被处罚](https://so.toutiao.com/search?keyword=女子遛大型犬未牵绳被处罚)
1. [雷军为何瞄准东北市场](https://so.toutiao.com/search?keyword=雷军为何瞄准东北市场)
1. [俄方回应泽连斯基延长停火时间表态](https://so.toutiao.com/search?keyword=俄方回应泽连斯基延长停火时间表态)
1. [尼康光刻机为什么被阿斯麦尔超越了](https://so.toutiao.com/search?keyword=尼康光刻机为什么被阿斯麦尔超越了)
1. [特朗普对华芯片管控态度为何生变](https://so.toutiao.com/search?keyword=特朗普对华芯片管控态度为何生变)
1. [中1800万被朋友骗走227万](https://so.toutiao.com/search?keyword=中1800万被朋友骗走227万)
1. [长津湖战役远比电影更刺骨](https://so.toutiao.com/search?keyword=长津湖战役远比电影更刺骨)
1. [俄乌为何对奥列霍沃控制权说法不一](https://so.toutiao.com/search?keyword=俄乌为何对奥列霍沃控制权说法不一)
1. [绑架马杜罗的戏码会在古巴再度上演吗](https://so.toutiao.com/search?keyword=绑架马杜罗的戏码会在古巴再度上演吗)
1. [京东出手救追觅背后](https://so.toutiao.com/search?keyword=京东出手救追觅背后)
1. [雷军：中国手机市场竞争太离谱](https://so.toutiao.com/search?keyword=雷军：中国手机市场竞争太离谱)
1. [学者：美方对华芯片战开打前暴露分歧](https://so.toutiao.com/search?keyword=学者：美方对华芯片战开打前暴露分歧)
1. [俄80岁退役上将向普京请战](https://so.toutiao.com/search?keyword=俄80岁退役上将向普京请战)
1. [上海打车为何特惠订单变少了](https://so.toutiao.com/search?keyword=上海打车为何特惠订单变少了)
1. [美国房地产市场出了什么问题](https://so.toutiao.com/search?keyword=美国房地产市场出了什么问题)
1. [山西一化工厂爆炸致5失联1轻伤](https://so.toutiao.com/search?keyword=山西一化工厂爆炸致5失联1轻伤)
1. [蔡磊回应被称“伟大”](https://so.toutiao.com/search?keyword=蔡磊回应被称“伟大”)
1. [日本为何不愿配合美国芯片禁令](https://so.toutiao.com/search?keyword=日本为何不愿配合美国芯片禁令)
1. [俄国防部称乌方违反停火规定300余次](https://so.toutiao.com/search?keyword=俄国防部称乌方违反停火规定300余次)
1. [林依晨一见到袁咏仪就哭了](https://so.toutiao.com/search?keyword=林依晨一见到袁咏仪就哭了)
1. [两办印发做好元旦春节期间工作通知](https://so.toutiao.com/search?keyword=两办印发做好元旦春节期间工作通知)
1. [博主：A股地量之后先看半导体和算力](https://so.toutiao.com/search?keyword=博主：A股地量之后先看半导体和算力)
1. [追觅将回归CES 2027意味着什么](https://so.toutiao.com/search?keyword=追觅将回归CES%202027意味着什么)
1. [日本把雷达推向外海有何意图](https://so.toutiao.com/search?keyword=日本把雷达推向外海有何意图)
1. [ASML若断服对中国芯片产业有何影响](https://so.toutiao.com/search?keyword=ASML若断服对中国芯片产业有何影响)
1. [人形机器人板块更大行情要启动了吗](https://so.toutiao.com/search?keyword=人形机器人板块更大行情要启动了吗)
1. [化工厂爆炸先关窗还是先跑](https://so.toutiao.com/search?keyword=化工厂爆炸先关窗还是先跑)
1. [京冀首条跨省地铁周六通车](https://so.toutiao.com/search?keyword=京冀首条跨省地铁周六通车)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sat Dec 26 2026 01:41:43 GMT+0800 (China Standard Time) -->

1. [潘石屹妻子被点名申报离岸信托个税](https://www.zhihu.com/search?q=%E6%BD%98%E7%9F%B3%E5%B1%B9%E5%A6%BB%E5%AD%90%E8%A2%AB%E7%82%B9%E5%90%8D%E7%94%B3%E6%8A%A5%E7%A6%BB%E5%B2%B8%E4%BF%A1%E6%89%98%E4%B8%AA%E7%A8%8E)
1. [许飞厉娜没和好](https://www.zhihu.com/search?q=%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E6%B2%A1%E5%92%8C%E5%A5%BD)
1. [疑遭霸凌跳楼女员工同事发声](https://www.zhihu.com/search?q=%E7%96%91%E9%81%AD%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E5%A5%B3%E5%91%98%E5%B7%A5%E5%90%8C%E4%BA%8B%E5%8F%91%E5%A3%B0)
1. [男童4个月开始看手机4岁仍不会说话](https://www.zhihu.com/search?q=%E7%94%B7%E7%AB%A54%E4%B8%AA%E6%9C%88%E5%BC%80%E5%A7%8B%E7%9C%8B%E6%89%8B%E6%9C%BA4%E5%B2%81%E4%BB%8D%E4%B8%8D%E4%BC%9A%E8%AF%B4%E8%AF%9D)
1. [警方通报22岁女子许某某坠亡案](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A522%E5%B2%81%E5%A5%B3%E5%AD%90%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88)
1. [谷爱凌冬至回北京染黑发爬长城](https://www.zhihu.com/search?q=%E8%B0%B7%E7%88%B1%E5%87%8C%E5%86%AC%E8%87%B3%E5%9B%9E%E5%8C%97%E4%BA%AC%E6%9F%93%E9%BB%91%E5%8F%91%E7%88%AC%E9%95%BF%E5%9F%8E)
1. [OpenAI发布GPT-Ada模型](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-Ada%E6%A8%A1%E5%9E%8B)
1. [港中深经管学院《致同学和校友一封信》](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E7%BB%8F%E7%AE%A1%E5%AD%A6%E9%99%A2%E3%80%8A%E8%87%B4%E5%90%8C%E5%AD%A6%E5%92%8C%E6%A0%A1%E5%8F%8B%E4%B8%80%E5%B0%81%E4%BF%A1%E3%80%8B)
1. [孟加拉国官宣采购20架歼10](https://www.zhihu.com/search?q=%E5%AD%9F%E5%8A%A0%E6%8B%89%E5%9B%BD%E5%AE%98%E5%AE%A3%E9%87%87%E8%B4%AD20%E6%9E%B6%E6%AD%BC10)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [媒体发文驳经济寒冬论](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E5%8F%91%E6%96%87%E9%A9%B3%E7%BB%8F%E6%B5%8E%E5%AF%92%E5%86%AC%E8%AE%BA)
1. [腾讯QClaw停止运营](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AFQClaw%E5%81%9C%E6%AD%A2%E8%BF%90%E8%90%A5)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sat Dec 26 2026 01:48:44 GMT+0800 (China Standard Time) -->

1. [警方通报 22 岁女子许某某高坠死亡，排除刑案可能，哪些信息值得关注？](https://www.zhihu.com/question/2119907334008992300)
1. [如何看待京东 2026 年终奖计划曝光，采销全年平均 26 薪、约 90% 员工可拿到全薪及以上？](https://www.zhihu.com/question/2119751514507964700)
1. [如何评价剧版《哈利·波特与魔法石》第一集《大难不死的男孩》？](https://www.zhihu.com/question/2119825755693650200)
1. [Anthropic被曝「焚书」训练AI，在东亚收书超850吨，扫后即焚式训练会对人类文明造成什么伤害？](https://www.zhihu.com/question/2119802131851101400)
1. [《后会友期》大结局许飞、厉娜最终选择不和好，怎样看待她们的选择？](https://www.zhihu.com/question/2119772894649775000)
1. [女子体检发现肺结节未在意，两年后确诊肺癌且已失去手术机会，发现肺结节要注意什么？怎样避免转移扩散？](https://www.zhihu.com/question/2119719802243768600)
1. [《后会友期》大结局马天宇张萌没和好，如何看待他们的选择？](https://www.zhihu.com/question/2119774451172762600)
1. [新加坡一印度籍司机说想见外星人，驾驶大巴车横冲直撞，致 45 辆车受损，如何评价此事？](https://www.zhihu.com/question/2119522648602456800)
1. [薛记红薯因韩国游客追捧突然走红，但国内消费者仍吐槽其价格偏高，为啥同一款产品在中韩消费者眼中评价不同？](https://www.zhihu.com/question/2119554293661563000)
1. [我国有没有希望将塔克拉玛干沙漠也完全消灭？](https://www.zhihu.com/question/1905368242043754200)
1. [假如能带着无限额度的 GPT 6.3 Astra穿越回 2013 年，普通人能实现财富自由吗？](https://www.zhihu.com/question/2118108867225834500)
1. [如何评价新晋网红文王，她是如何做到一夜爆火，增粉数百万的？](https://www.zhihu.com/question/2118712764080321000)
1. [泡泡玛特旗下星星人成为羊年春晚吉祥物，如何评价这次跨界合作？](https://www.zhihu.com/question/2117032628033413400)
1. [为什么充电宝标称10000mAh，却连一台4500mAh的手机都充不满两次？](https://www.zhihu.com/question/2027084210247148000)
1. [如何看待河北承德网友匿名举报后个人信息被泄露至被举报单位？](https://www.zhihu.com/question/2119444355740128800)
1. [男子收1300万拆迁款后被抓，羁押 541 天终判无罪，法院瞒着他到村委会宣读道歉公告，该做法合理吗？](https://www.zhihu.com/question/2117651947624850400)
1. [马斯克再度警告日本人口危机，「日本可能成地球上首个自然消失国家」会应验吗？](https://www.zhihu.com/question/2119736836428002800)
1. [HBO 剧版《哈利·波特》前两集获媒体好评，你觉得它值得老粉期待吗？](https://www.zhihu.com/question/2118516242973837000)
1. [RTS四天王：红警、星际、帝国、魔兽，你会把黄金时代最佳RTS颁给谁？](https://www.zhihu.com/question/2119390845027739000)
1. [《西游记》白龙马说过溪撒泡尿，溪里的小鱼就能成龙，虎鹿羊三国师喝了悟空八戒沙僧一大罐尿，有没有受益？](https://www.zhihu.com/question/1926314620559295500)
1. [后会友期大结局播出，马天宇张萌没和好，许飞厉娜没和好，白小纯青稚和好了，符合你的预期吗？你怎么看？](https://www.zhihu.com/question/2119557821591315700)
1. [为什么方盒子SUV突然兴起了？](https://www.zhihu.com/question/653608383)
1. [从瑞幸到大宝，沈阳保洁大叔的时尚大片为什么如此出圈？为什么有些人不穿奢侈品也能自带贵气？](https://www.zhihu.com/question/2118789949931775000)
1. [为什么国内视频网站都极力推广pc客户端，而youtube却不那么做?](https://www.zhihu.com/question/23046068)
1. [比亚迪第三代秦 PLUS EV 上市 9.69 万元起，9 万级纯电家轿的价值标准是不是又被提高了？](https://www.zhihu.com/question/2119446991298107000)
1. [明明把生成式AI做进游戏里是一个非常棒的主意，为什么现在还鲜有相关的爆火游戏出现呢?](https://www.zhihu.com/question/2018047539383939600)
1. [雷军称手机市场竞争难度远超汽车，厂商市场份额相差无几，为什么手机行业这么卷，但消费者换机欲望越来越小？](https://www.zhihu.com/question/2119409275697227500)
1. [经历了 2026 年，你还相信靠自律就能健康吗？](https://www.zhihu.com/question/2115920411519197700)
1. [你有没有「本来想省钱自己做，结果花得更多」的血泪史？](https://www.zhihu.com/question/2029888609369703400)
1. [为什么生物进化成需要雌雄配对才能繁衍下一代的模式？](https://www.zhihu.com/question/2001021333417502700)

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
<!-- 最后更新时间 Sat Dec 26 2026 04:39:46 GMT+0800 (China Standard Time) -->

1. [以实际行动迎接党的二十一大胜利召开](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E5%AE%9E%E9%99%85%E8%A1%8C%E5%8A%A8%E8%BF%8E%E6%8E%A5%E5%85%9A%E7%9A%84%E4%BA%8C%E5%8D%81%E4%B8%80%E5%A4%A7%E8%83%9C%E5%88%A9%E5%8F%AC%E5%BC%80%23&Refer=new_time)
1. [后会友期节目组太傲慢了](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%8A%82%E7%9B%AE%E7%BB%84%E5%A4%AA%E5%82%B2%E6%85%A2%E4%BA%86%23&t=31&band_rank=1&Refer=top)
1. [麦当劳回应河南餐厅暂停营业](https://s.weibo.com//weibo?q=%23%E9%BA%A6%E5%BD%93%E5%8A%B3%E5%9B%9E%E5%BA%94%E6%B2%B3%E5%8D%97%E9%A4%90%E5%8E%85%E6%9A%82%E5%81%9C%E8%90%A5%E4%B8%9A%23&t=31&band_rank=2&Refer=top)
1. [探访武夷山国家公园](https://s.weibo.com//weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%AD%A6%E5%A4%B7%E5%B1%B1%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23&t=31&band_rank=3&Refer=top)
1. [厉娜 想和好](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E6%83%B3%E5%92%8C%E5%A5%BD&t=31&band_rank=4&Refer=top)
1. [金晨曾回应庆余年2叶灵儿换角事件](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%99%A8%E6%9B%BE%E5%9B%9E%E5%BA%94%E5%BA%86%E4%BD%99%E5%B9%B42%E5%8F%B6%E7%81%B5%E5%84%BF%E6%8D%A2%E8%A7%92%E4%BA%8B%E4%BB%B6%23&t=31&band_rank=5&Refer=top)
1. [黄多多 小孩装大人](https://s.weibo.com//weibo?q=%E9%BB%84%E5%A4%9A%E5%A4%9A%20%E5%B0%8F%E5%AD%A9%E8%A3%85%E5%A4%A7%E4%BA%BA&t=31&band_rank=6&Refer=top)
1. [人民日报评上海打车新规](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A6%E6%96%B0%E8%A7%84%23&t=31&band_rank=7&Refer=top)
1. [22岁离世女生是经管优秀毕业生](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E7%A6%BB%E4%B8%96%E5%A5%B3%E7%94%9F%E6%98%AF%E7%BB%8F%E7%AE%A1%E4%BC%98%E7%A7%80%E6%AF%95%E4%B8%9A%E7%94%9F%23&t=31&band_rank=8&Refer=top)
1. [后会友期 芒果赚翻了](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E8%8A%92%E6%9E%9C%E8%B5%9A%E7%BF%BB%E4%BA%86&t=31&band_rank=9&Refer=top)
1. [第一批严重依赖AI者已经出现了](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%89%B9%E4%B8%A5%E9%87%8D%E4%BE%9D%E8%B5%96AI%E8%80%85%E5%B7%B2%E7%BB%8F%E5%87%BA%E7%8E%B0%E4%BA%86&t=31&band_rank=10&Refer=top)
1. [王楚然直播氛围和金晨完全不一样](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%9B%B4%E6%92%AD%E6%B0%9B%E5%9B%B4%E5%92%8C%E9%87%91%E6%99%A8%E5%AE%8C%E5%85%A8%E4%B8%8D%E4%B8%80%E6%A0%B7%23&t=31&band_rank=11&Refer=top)
1. [月薪5000未来年收入100万](https://s.weibo.com//weibo?q=%E6%9C%88%E8%96%AA5000%E6%9C%AA%E6%9D%A5%E5%B9%B4%E6%94%B6%E5%85%A5100%E4%B8%87&t=31&band_rank=12&Refer=top)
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
