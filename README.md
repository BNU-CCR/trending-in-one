# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2027-01-02 14:21:17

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
<!-- 最后更新时间 Sat Jan 02 2027 09:32:16 GMT+0800 (China Standard Time) -->

1. [伊朗称美以袭击招致毁灭性回应](https://so.toutiao.com/search?keyword=伊朗称美以袭击招致毁灭性回应)
1. [129万抗癌针纳入医保后降价超100万](https://so.toutiao.com/search?keyword=129万抗癌针纳入医保后降价超100万)
1. [满怀热爱期许 追逐荣光梦想](https://so.toutiao.com/search?keyword=满怀热爱期许%20追逐荣光梦想)
1. [伊朗最高领袖地堡遭袭](https://so.toutiao.com/search?keyword=伊朗最高领袖地堡遭袭)
1. [国足终于不是养老院了](https://so.toutiao.com/search?keyword=国足终于不是养老院了)
1. [跨年晚会纯AI零真人](https://so.toutiao.com/search?keyword=跨年晚会纯AI零真人)
1. [伊朗首都德黑兰发生爆炸](https://so.toutiao.com/search?keyword=伊朗首都德黑兰发生爆炸)
1. [中国大使点明美企图重演洗衣粉事件](https://so.toutiao.com/search?keyword=中国大使点明美企图重演洗衣粉事件)
1. [李在明承诺尽快拿回战时指挥权](https://so.toutiao.com/search?keyword=李在明承诺尽快拿回战时指挥权)
1. [直击美以重启伊朗战争最新进展](https://so.toutiao.com/search?keyword=直击美以重启伊朗战争最新进展)
1. [新年启新程 开篇先清朗](https://so.toutiao.com/search?keyword=新年启新程%20开篇先清朗)
1. [沈腾贾玲把岳云鹏的发际线泼出黑汤](https://so.toutiao.com/search?keyword=沈腾贾玲把岳云鹏的发际线泼出黑汤)
1. [特朗普下令对伊朗发动大规模空袭](https://so.toutiao.com/search?keyword=特朗普下令对伊朗发动大规模空袭)
1. [不倒翁小姐姐50万年薪入职新景区](https://so.toutiao.com/search?keyword=不倒翁小姐姐50万年薪入职新景区)
1. [邓超拄拐现身上海](https://so.toutiao.com/search?keyword=邓超拄拐现身上海)
1. [以色列试图刺杀伊朗最高领袖](https://so.toutiao.com/search?keyword=以色列试图刺杀伊朗最高领袖)
1. [被警方悬赏10万的伤人致死男子已投案](https://so.toutiao.com/search?keyword=被警方悬赏10万的伤人致死男子已投案)
1. [邓超回应“舞台疯了”](https://so.toutiao.com/search?keyword=邓超回应“舞台疯了”)
1. [美官员：对伊新一轮打击将持续数天](https://so.toutiao.com/search?keyword=美官员：对伊新一轮打击将持续数天)
1. [贾玲自曝忘回刘德华微信](https://so.toutiao.com/search?keyword=贾玲自曝忘回刘德华微信)
1. [胡彦斌常州一夜嗨唱四小时](https://so.toutiao.com/search?keyword=胡彦斌常州一夜嗨唱四小时)
1. [以色列特拉维夫多处传出爆炸声](https://so.toutiao.com/search?keyword=以色列特拉维夫多处传出爆炸声)
1. [专家：台湾地区绝无“单独海域主权”](https://so.toutiao.com/search?keyword=专家：台湾地区绝无“单独海域主权”)
1. [周其仁谈沪网约车新规：避免只顾一头](https://so.toutiao.com/search?keyword=周其仁谈沪网约车新规：避免只顾一头)
1. [伊朗称侵略者必将承担严重后果](https://so.toutiao.com/search?keyword=伊朗称侵略者必将承担严重后果)
1. [陈都灵拍戏遭线下抵制 工作室回应](https://so.toutiao.com/search?keyword=陈都灵拍戏遭线下抵制%20工作室回应)
1. [美军向伊朗投放了“炸弹之母”](https://so.toutiao.com/search?keyword=美军向伊朗投放了“炸弹之母”)
1. [民主党会采用哪些手段逼特朗普停战](https://so.toutiao.com/search?keyword=民主党会采用哪些手段逼特朗普停战)
1. [约旦首都安曼响起爆炸声](https://so.toutiao.com/search?keyword=约旦首都安曼响起爆炸声)
1. [2027年这些民生福利沉甸甸](https://so.toutiao.com/search?keyword=2027年这些民生福利沉甸甸)
1. [数十架美军军机参与对伊朗军事行动](https://so.toutiao.com/search?keyword=数十架美军军机参与对伊朗军事行动)
1. [四川泸县发生4.2级地震](https://so.toutiao.com/search?keyword=四川泸县发生4.2级地震)
1. [2027年股市黄金债市哪里还有机会](https://so.toutiao.com/search?keyword=2027年股市黄金债市哪里还有机会)
1. [伊朗宣布关闭领空](https://so.toutiao.com/search?keyword=伊朗宣布关闭领空)
1. [红其拉甫国门新年第一天升国旗](https://so.toutiao.com/search?keyword=红其拉甫国门新年第一天升国旗)
1. [车厘子自由了但不好吃了](https://so.toutiao.com/search?keyword=车厘子自由了但不好吃了)
1. [美称伊朗企图暗杀美国官员](https://so.toutiao.com/search?keyword=美称伊朗企图暗杀美国官员)
1. [美众议员：将提交针对特朗普弹劾条款](https://so.toutiao.com/search?keyword=美众议员：将提交针对特朗普弹劾条款)
1. [元旦假期加班费怎么算](https://so.toutiao.com/search?keyword=元旦假期加班费怎么算)
1. [伊朗将对美以侵略作出有力回击](https://so.toutiao.com/search?keyword=伊朗将对美以侵略作出有力回击)
1. [青岛保时捷女销售连夺4年全国销冠](https://so.toutiao.com/search?keyword=青岛保时捷女销售连夺4年全国销冠)
1. [2026年行业主题类ETF净流入超2700亿](https://so.toutiao.com/search?keyword=2026年行业主题类ETF净流入超2700亿)
1. [伊朗多地传出爆炸声](https://so.toutiao.com/search?keyword=伊朗多地传出爆炸声)
1. [高铁G改T对限高人员有何影响](https://so.toutiao.com/search?keyword=高铁G改T对限高人员有何影响)
1. [跨年寒潮影响趋于结束](https://so.toutiao.com/search?keyword=跨年寒潮影响趋于结束)
1. [伊朗称2岁儿童死于美以空袭](https://so.toutiao.com/search?keyword=伊朗称2岁儿童死于美以空袭)
1. [社牛小哥喊话武警称长大也要当兵](https://so.toutiao.com/search?keyword=社牛小哥喊话武警称长大也要当兵)
1. [刘国中在北京调研农业普查工作](https://so.toutiao.com/search?keyword=刘国中在北京调研农业普查工作)
1. [美以袭击目标包括多名伊朗高官住宅](https://so.toutiao.com/search?keyword=美以袭击目标包括多名伊朗高官住宅)
1. [纽约市曼哈顿一货车爆炸致8人受伤](https://so.toutiao.com/search?keyword=纽约市曼哈顿一货车爆炸致8人受伤)
1. [哈梅内伊遇害更多内幕披露 亲信被查](https://so.toutiao.com/search?keyword=哈梅内伊遇害更多内幕披露%20亲信被查)
1. [微信官宣新功能](https://so.toutiao.com/search?keyword=微信官宣新功能)
1. [为什么我国要大力发展商业发射任务](https://so.toutiao.com/search?keyword=为什么我国要大力发展商业发射任务)
1. [2027年看病报销有这些新变化](https://so.toutiao.com/search?keyword=2027年看病报销有这些新变化)
1. [126岁长寿奶奶作息表](https://so.toutiao.com/search?keyword=126岁长寿奶奶作息表)
1. [专家：美方“弃台”路线越来越清晰](https://so.toutiao.com/search?keyword=专家：美方“弃台”路线越来越清晰)
1. [沈腾贾玲时隔四年再合体](https://so.toutiao.com/search?keyword=沈腾贾玲时隔四年再合体)
1. [赵丽颖带儿子去香港迪士尼游玩](https://so.toutiao.com/search?keyword=赵丽颖带儿子去香港迪士尼游玩)
1. [陆毅女儿贝儿晒首场跨年晚会造型](https://so.toutiao.com/search?keyword=陆毅女儿贝儿晒首场跨年晚会造型)
1. [漠河-44.2℃云海奇观](https://so.toutiao.com/search?keyword=漠河-44.2℃云海奇观)
1. [《芳名三九》女主靠双手挣出30年人生](https://so.toutiao.com/search?keyword=《芳名三九》女主靠双手挣出30年人生)
1. [中国最高薪本科专业已易主](https://so.toutiao.com/search?keyword=中国最高薪本科专业已易主)
1. [中国股市的春天要来了吗](https://so.toutiao.com/search?keyword=中国股市的春天要来了吗)
1. [美国把欧洲车企也逼入绝境了吗](https://so.toutiao.com/search?keyword=美国把欧洲车企也逼入绝境了吗)
1. [《芳名三九》口碑井喷](https://so.toutiao.com/search?keyword=《芳名三九》口碑井喷)
1. [医生：边看病吃药边抽烟等于白花钱](https://so.toutiao.com/search?keyword=医生：边看病吃药边抽烟等于白花钱)
1. [骨科医生送上3招护骨妙招](https://so.toutiao.com/search?keyword=骨科医生送上3招护骨妙招)
1. [罗振宇跨年演讲为何能长期牵手深圳](https://so.toutiao.com/search?keyword=罗振宇跨年演讲为何能长期牵手深圳)
1. [车厘子价格走低口感却被吐槽](https://so.toutiao.com/search?keyword=车厘子价格走低口感却被吐槽)
1. [上海男篮主帅：硬实力差距一目了然](https://so.toutiao.com/search?keyword=上海男篮主帅：硬实力差距一目了然)
1. [深圳一彩民喜中750万奖金](https://so.toutiao.com/search?keyword=深圳一彩民喜中750万奖金)
1. [法院裁定恒大地产集团破产](https://so.toutiao.com/search?keyword=法院裁定恒大地产集团破产)
1. [2026年两岸关系：新突破新进展新成效](https://so.toutiao.com/search?keyword=2026年两岸关系：新突破新进展新成效)
1. [福建舰“全家福”亮相意味着什么](https://so.toutiao.com/search?keyword=福建舰“全家福”亮相意味着什么)
1. [央视跨年晚会贵州节目双夺收视第一](https://so.toutiao.com/search?keyword=央视跨年晚会贵州节目双夺收视第一)
1. [美官员警告墨西哥海陆空突袭马上到](https://so.toutiao.com/search?keyword=美官员警告墨西哥海陆空突袭马上到)
1. [夫妻俩捎代驾大叔20公里回城区](https://so.toutiao.com/search?keyword=夫妻俩捎代驾大叔20公里回城区)
1. [泽连斯基新年致辞：乌发生巨大转变](https://so.toutiao.com/search?keyword=泽连斯基新年致辞：乌发生巨大转变)
1. [哪些城市楼市有望率先走出底部](https://so.toutiao.com/search?keyword=哪些城市楼市有望率先走出底部)
1. [紫金矿业能接住美提高铜关税机会吗](https://so.toutiao.com/search?keyword=紫金矿业能接住美提高铜关税机会吗)
1. [AI来了普通人会不会被关在门外](https://so.toutiao.com/search?keyword=AI来了普通人会不会被关在门外)
1. [四川126岁老人庆生六代同堂](https://so.toutiao.com/search?keyword=四川126岁老人庆生六代同堂)
1. [武警官兵守护江汉关跨年活动](https://so.toutiao.com/search?keyword=武警官兵守护江汉关跨年活动)
1. [罗振宇跨年演讲又带货了](https://so.toutiao.com/search?keyword=罗振宇跨年演讲又带货了)
1. [8个养生小动作从头到脚都受益](https://so.toutiao.com/search?keyword=8个养生小动作从头到脚都受益)
1. [特朗普跨年夜称和中国关系非常好](https://so.toutiao.com/search?keyword=特朗普跨年夜称和中国关系非常好)
1. [蔡磊已近两年没尝过饭菜的味道](https://so.toutiao.com/search?keyword=蔡磊已近两年没尝过饭菜的味道)
1. [2027年投资逻辑正在生变吗](https://so.toutiao.com/search?keyword=2027年投资逻辑正在生变吗)
1. [英国世代禁烟法生效](https://so.toutiao.com/search?keyword=英国世代禁烟法生效)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sat Jan 02 2027 13:57:15 GMT+0800 (China Standard Time) -->

1. [以媒称伊朗最高领袖遇袭身亡](https://www.zhihu.com/search?q=%E4%BB%A5%E5%AA%92%E7%A7%B0%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E9%81%87%E8%A2%AD%E8%BA%AB%E4%BA%A1)
1. [多国提醒民众备现金](https://www.zhihu.com/search?q=%E5%A4%9A%E5%9B%BD%E6%8F%90%E9%86%92%E6%B0%91%E4%BC%97%E5%A4%87%E7%8E%B0%E9%87%91)
1. [美国对伊朗发动新一轮大规模空袭](https://www.zhihu.com/search?q=%E7%BE%8E%E5%9B%BD%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%8F%91%E5%8A%A8%E6%96%B0%E4%B8%80%E8%BD%AE%E5%A4%A7%E8%A7%84%E6%A8%A1%E7%A9%BA%E8%A2%AD)
1. [华为公开DUV六重曝光光刻专利](https://www.zhihu.com/search?q=%E5%8D%8E%E4%B8%BA%E5%85%AC%E5%BC%80DUV%E5%85%AD%E9%87%8D%E6%9B%9D%E5%85%89%E5%85%89%E5%88%BB%E4%B8%93%E5%88%A9)
1. [美议员将提交特朗普弹劾条款](https://www.zhihu.com/search?q=%E7%BE%8E%E8%AE%AE%E5%91%98%E5%B0%86%E6%8F%90%E4%BA%A4%E7%89%B9%E6%9C%97%E6%99%AE%E5%BC%B9%E5%8A%BE%E6%9D%A1%E6%AC%BE)
1. [法院裁定恒大地产破产](https://www.zhihu.com/search?q=%E6%B3%95%E9%99%A2%E8%A3%81%E5%AE%9A%E6%81%92%E5%A4%A7%E5%9C%B0%E4%BA%A7%E7%A0%B4%E4%BA%A7)
1. [长江存储科创板IPO中止审核](https://www.zhihu.com/search?q=%E9%95%BF%E6%B1%9F%E5%AD%98%E5%82%A8%E7%A7%91%E5%88%9B%E6%9D%BFIPO%E4%B8%AD%E6%AD%A2%E5%AE%A1%E6%A0%B8)
1. [OpenAI宣称推翻强弱宇宙监督猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%8E%A8%E7%BF%BB%E5%BC%BA%E5%BC%B1%E5%AE%87%E5%AE%99%E7%9B%91%E7%9D%A3%E7%8C%9C%E6%83%B3)
1. [反诈老陈自曝辞职后亏损百万](https://www.zhihu.com/search?q=%E5%8F%8D%E8%AF%88%E8%80%81%E9%99%88%E8%87%AA%E6%9B%9D%E8%BE%9E%E8%81%8C%E5%90%8E%E4%BA%8F%E6%8D%9F%E7%99%BE%E4%B8%87)
1. [姚顺雨被质疑论文造假](https://www.zhihu.com/search?q=%E5%A7%9A%E9%A1%BA%E9%9B%A8%E8%A2%AB%E8%B4%A8%E7%96%91%E8%AE%BA%E6%96%87%E9%80%A0%E5%81%87)
1. [SpaceX发布Grok5](https://www.zhihu.com/search?q=SpaceX%E5%8F%91%E5%B8%83Grok5)
1. [手机国补退出后部分机型降千元](https://www.zhihu.com/search?q=%E6%89%8B%E6%9C%BA%E5%9B%BD%E8%A1%A5%E9%80%80%E5%87%BA%E5%90%8E%E9%83%A8%E5%88%86%E6%9C%BA%E5%9E%8B%E9%99%8D%E5%8D%83%E5%85%83)
1. [2027新年贺词](https://www.zhihu.com/search?q=2027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D)
1. [北大教授宣称攻克朗兰兹函子性](https://www.zhihu.com/search?q=%E5%8C%97%E5%A4%A7%E6%95%99%E6%8E%88%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8B%E6%9C%97%E5%85%B0%E5%85%B9%E5%87%BD%E5%AD%90%E6%80%A7)
1. [曝谷歌Gemini权重实为随机数](https://www.zhihu.com/search?q=%E6%9B%9D%E8%B0%B7%E6%AD%8CGemini%E6%9D%83%E9%87%8D%E5%AE%9E%E4%B8%BA%E9%9A%8F%E6%9C%BA%E6%95%B0)
1. [九江舰官宣舷号111](https://www.zhihu.com/search?q=%E4%B9%9D%E6%B1%9F%E8%88%B0%E5%AE%98%E5%AE%A3%E8%88%B7%E5%8F%B7111)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sat Jan 02 2027 14:21:17 GMT+0800 (China Standard Time) -->

1. [美国对伊朗发动新一轮大规模空袭，德黑兰传出若干爆炸声，美国为何此时再次发动袭击？后续局势会怎样演变？](https://www.zhihu.com/question/2122273599398614800)
1. [曝以色列认为伊朗最高领袖穆杰塔巴·哈梅内伊已身亡，具体情况如何？若属实对伊朗及战事走势会有怎样的影响？](https://www.zhihu.com/question/2122639702310384000)
1. [手机国补退出后，部分机型降价千元，如何看待这一现象?](https://www.zhihu.com/question/2122291834911208700)
1. [古驰母公司开云集团 2025 年销毁 15.7 万件奢侈品，为何宁愿销毁也不打折售卖？](https://www.zhihu.com/question/2122286488406717400)
1. [如何看待高中班主任叫班里跑得快的学生帮忙抢食堂干拌面，和学生像朋友一样相处？](https://www.zhihu.com/question/2122093830027612200)
1. [美军在对伊朗新一轮打击中投下 GBU-43「炸弹之母」，为何时隔十年再次启用这种炸弹？威力有多大？](https://www.zhihu.com/question/2122629801613735200)
1. [安徽卫视推出主持人、观众、演员全员AI阵容跨年晚会，网友吐槽到底是因其制作水平不佳还是对AI脸厌烦了？](https://www.zhihu.com/question/2122029336039518200)
1. [很多年轻人抢着降薪入职「大厂幼年体」，这是为啥？怎么在 2027 年找到「2012 的字节跳动」？](https://www.zhihu.com/question/2116194532253623600)
1. [羽绒成本持续走高，为什么市面上一直没有出现「鸡绒服」？](https://www.zhihu.com/question/2118745710321522400)
1. [为什么我看鲁提辖拳打镇关西会觉得后者罪不至死？](https://www.zhihu.com/question/1987636559168701000)
1. [怎么看待Anthropic 跨年道歉，Claude 把用户聊天发给第三方长达两年半，企业版也未能幸免？](https://www.zhihu.com/question/2122456834690832100)
1. [消息称以色列试图刺杀伊朗最高领袖，伊朗方面表示已向敌方目标发射导弹，本轮冲突可能会持续多久？](https://www.zhihu.com/question/2122599232750348000)
1. [南大碎尸案靠谱线索有哪些?](https://www.zhihu.com/question/1908940257073804000)
1. [比亚迪2026年销量突破460万辆，海外销量首次超过180万辆，同比增长76.5%，如何评价这一成绩？](https://www.zhihu.com/question/2122410158831825200)
1. [如何评价追光最新水浒题材动画电影《林冲：风雪山神庙》？](https://www.zhihu.com/question/2121692519381717200)
1. [鉴于ChatGPT频繁重置，这是否意味着算力成本已大幅降低？](https://www.zhihu.com/question/2120575641338880800)
1. [如何看待王钰栋将以先租后买形式加盟中日德兰？](https://www.zhihu.com/question/2122453669111252200)
1. [为什么草原只长草不长树呢？为什么会出现这种情况？](https://www.zhihu.com/question/2053180030927254800)
1. [电视剧亮剑中如果谢宝庆一伙弄死的不是魏和尚而是老师长会怎么样？](https://www.zhihu.com/question/1993160620783190300)
1. [AI让所有人都拥有了「牛顿」般的知识量，为什么有了同样的工具，人们能取得的成就依然千差万别？](https://www.zhihu.com/question/2118843883635470300)
1. [为什么很多真品瓷器上印有“大明康熙年制“？](https://www.zhihu.com/question/2111840311697790700)
1. [凡人修仙传动漫第207集观众满意吗？](https://www.zhihu.com/question/2108548607049834800)
1. [英伟达26全年跌超27%，市值较峰值蒸发2.6万亿美元，今年它还能重回全美市值第一科技巨头的巅峰吗？](https://www.zhihu.com/question/2122315293313853200)
1. [本科高薪专业从传统IT向芯片、集成电路和智能制造转移，反映了怎样的变化？硬科技专业为何越来越香？](https://www.zhihu.com/question/2122382423480723000)
1. [在《飘》的大结局中白瑞德走了，大家觉得斯嘉丽最后能把他追回来吗？](https://www.zhihu.com/question/46611292)
1. [ai在数学界大杀四方，在物理界表现如何？](https://www.zhihu.com/question/2068503408722567400)
1. [如何评价张子枫、马嘉祺主演的科幻剧《我们生活在南京》？](https://www.zhihu.com/question/2121998380222248200)
1. [为什么有些领导明明很忙，却仍事无巨细地过度管理？](https://www.zhihu.com/question/2059605247555851800)
1. [无忧传媒完成数亿元Pre-IPO轮融资，为什么选择在这个阶段冲刺IPO？资本市场会如何评估其长期价值？](https://www.zhihu.com/question/2121182822790719200)
1. [摄影师拍到罕见场景「一只蜜獾独自挑战两只老虎」，蜜獾为何敢于挑战老虎？它的战斗力究竟怎么样？](https://www.zhihu.com/question/1968687192256767500)
1. [听完国家主席习近平发表的二〇二七年新年贺词，你有怎样的感触？对于自己的二〇二七年有什么期待？](https://www.zhihu.com/question/2122045653853409300)
1. [给 2027 年的自己，定一个「踮踮脚就够得着」的小目标，你会选什么？](https://www.zhihu.com/question/2121290747702015000)
1. [古代糖那么贵，冰糖葫芦真的是街头美食吗？](https://www.zhihu.com/question/449213329)
1. [你无意间做过哪些好事？](https://www.zhihu.com/question/291727586)
1. [比亚迪2026年销量460.57万压线超过去年，如何看待这一成绩？](https://www.zhihu.com/question/2122391027189400000)
1. [进价 381 元的羽绒服胖东来仅售 399 元，这种薄利定价模式值得其他零售品牌参考吗？](https://www.zhihu.com/question/2120554339207074000)
1. [智元发布超拟人机器人，定位「全球首个具身偶像」，全身自由度突破 100，如何评价这一新品？](https://www.zhihu.com/question/2121268018382628400)
1. [如何评价库洛新游《不完全燃烧》长文表示自己不是MMO是AMO？](https://www.zhihu.com/question/2122072007445575200)
1. [原主人否认虐待「宫百万」，称「保护组织负责人经常撒谎」，双方各执一词，真相究竟如何？你相信哪一方说辞？](https://www.zhihu.com/question/2122033074171024100)
1. [我们看到的星星是几百万年前发出的光吗？](https://www.zhihu.com/question/2084697058473259500)
1. [华为智选车产品总监回应尚界将退出鸿蒙智行，称是造谣，这类传言为何会出现？](https://www.zhihu.com/question/2117973823526008300)
1. [二游里，为什么「嫌弃脸」这种充满鄙夷嘲讽的表情反而会有人喜欢?](https://www.zhihu.com/question/2122065753067222000)
1. [如果地球直径增大到原来的10倍，人类体型应该变为多大才合适？](https://www.zhihu.com/question/2086155357366251800)
1. [DeepSeek 比Kimi 好在哪里？](https://www.zhihu.com/question/1885121338173290000)
1. [如何评价SpaceX刚发布的 Grok 5？](https://www.zhihu.com/question/2122227146932463400)
1. [老师是如何一眼看出学生的作业是在抄答案？](https://www.zhihu.com/question/446221874)
1. [庞统不死，刘备能否恢复汉室?](https://www.zhihu.com/question/9375849060)
1. [如何评价综艺《喜人奇妙夜 3》第4期（上）？](https://www.zhihu.com/question/2122297265201079800)
1. [如何评价2026年小米汽车全年交付量超过43万台？](https://www.zhihu.com/question/2122254853355354000)
1. [怎么看中国首条 8 英寸 90nm 硅光量产线正式通线，外媒称中国找到无需EUV的 AI 算力道路？](https://www.zhihu.com/question/2121011224519374300)
1. [OpenAI 确认 Codex 存在漏洞，关闭分析功能仍会上传本地代码，会带来哪些实际安全隐患？](https://www.zhihu.com/question/2122214576288699600)
1. [华为Mate90系列降价，最高减一千元，你怎么看手机国补取消后厂家自行降价？其他厂商会跟进降价吗？](https://www.zhihu.com/question/2121914420951638800)
1. [「最快女教师」韦洁婷福州马拉松再次击败张水华，如何评价本场比赛二人的表现？](https://www.zhihu.com/question/2120525179017246700)
1. [2026 年，你有哪些开智时刻，获得了怎样的「大结果」？](https://www.zhihu.com/question/2119180341357442000)
1. [为什么「一看就是 AI 写的」就能让人失去阅读兴趣？大家究竟在嫌弃什么？](https://www.zhihu.com/question/2118652093133354500)
1. [为什么穿越剧几乎没看到造无线电这么重要的物件的？](https://www.zhihu.com/question/2120181886567956700)
1. [2026年的心愿清单，完成了几个？是否有遗憾，是否有惊喜？](https://www.zhihu.com/question/2116565089423734500)
1. [福建一男子为讨吉利在新房点燃烟花，如果出事后果将多严重？为啥明知室内燃放烟花存在危险，仍抱着侥幸心理？](https://www.zhihu.com/question/2120831706395698200)
1. [古代中国走向大一统是必然事件还是偶然事件？](https://www.zhihu.com/question/1927615010739327000)
1. [怎么看待OpenAI宣称证伪了宇宙监督猜想？](https://www.zhihu.com/question/2122245020744996600)
1. [如何评价罗振宇「2027 时间的朋友」跨年演讲？](https://www.zhihu.com/question/2122242049357488600)
1. [2026 年在数学史上将会被如何定性？](https://www.zhihu.com/question/2122238539706414300)
1. [「愿望实现」一定要付出代价吗？还是可以通过系统设计，把「代价」变成「正向收获」？](https://www.zhihu.com/question/2057730902059438300)
1. [赵瑞龙为什么选择经商而不是从政？](https://www.zhihu.com/question/528158196)
1. [中子星捕获了一个质子，可以看作巨大的氢原子核吗？](https://www.zhihu.com/question/1976965412756428800)
1. [2027年元旦假期你怎么过？](https://www.zhihu.com/question/2116712760029595000)
1. [《龙珠》系列里有哪些有趣的小彩蛋或细节？](https://www.zhihu.com/question/30719021)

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
<!-- 最后更新时间 Sat Jan 02 2027 15:52:20 GMT+0800 (China Standard Time) -->

1. [感悟总书记的惦念牵挂](https://s.weibo.com//weibo?q=%23%E6%84%9F%E6%82%9F%E6%80%BB%E4%B9%A6%E8%AE%B0%E7%9A%84%E6%83%A6%E5%BF%B5%E7%89%B5%E6%8C%82%23&Refer=new_time)
1. [韩国人在海底捞0元吃番茄锅](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E5%9B%BD%E4%BA%BA%E5%9C%A8%E6%B5%B7%E5%BA%95%E6%8D%9E0%E5%85%83%E5%90%83%E7%95%AA%E8%8C%84%E9%94%85%23&t=31&band_rank=1&Refer=top)
1. [女子未婚生女被村里停发集体分红](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%9C%AA%E5%A9%9A%E7%94%9F%E5%A5%B3%E8%A2%AB%E6%9D%91%E9%87%8C%E5%81%9C%E5%8F%91%E9%9B%86%E4%BD%93%E5%88%86%E7%BA%A2%23&t=31&band_rank=2&Refer=top)
1. [元旦消费市场热力全开](https://s.weibo.com//weibo?q=%23%E5%85%83%E6%97%A6%E6%B6%88%E8%B4%B9%E5%B8%82%E5%9C%BA%E7%83%AD%E5%8A%9B%E5%85%A8%E5%BC%80%23&t=31&band_rank=3&Refer=top)
1. [伊朗最高国家安全委员会秘书发声](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E5%9B%BD%E5%AE%B6%E5%AE%89%E5%85%A8%E5%A7%94%E5%91%98%E4%BC%9A%E7%A7%98%E4%B9%A6%E5%8F%91%E5%A3%B0%23&t=31&band_rank=4&Refer=top)
1. [郭富城小女儿说不要再拍我了](https://s.weibo.com//weibo?q=%23%E9%83%AD%E5%AF%8C%E5%9F%8E%E5%B0%8F%E5%A5%B3%E5%84%BF%E8%AF%B4%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8B%8D%E6%88%91%E4%BA%86%23&t=31&band_rank=5&Refer=top)
1. [喜人奇妙夜3四大喜团集结](https://s.weibo.com//weibo?q=%23%E5%96%9C%E4%BA%BA%E5%A5%87%E5%A6%99%E5%A4%9C3%E5%9B%9B%E5%A4%A7%E5%96%9C%E5%9B%A2%E9%9B%86%E7%BB%93%23&t=31&band_rank=6&Refer=top)
1. [青稚给白小纯撕鞋底的胶](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%BB%99%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%92%95%E9%9E%8B%E5%BA%95%E7%9A%84%E8%83%B6%23&t=31&band_rank=7&Refer=top)
1. [美顺与长生冯永坐牢](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E5%86%AF%E6%B0%B8%E5%9D%90%E7%89%A2%23&t=31&band_rank=8&Refer=top)
1. [冬天给电车充电是个体力活](https://s.weibo.com//weibo?q=%23%E5%86%AC%E5%A4%A9%E7%BB%99%E7%94%B5%E8%BD%A6%E5%85%85%E7%94%B5%E6%98%AF%E4%B8%AA%E4%BD%93%E5%8A%9B%E6%B4%BB%23&t=31&band_rank=9&Refer=top)
1. [以色列声称伊朗最高领袖已身亡](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E5%A3%B0%E7%A7%B0%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%E5%B7%B2%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=10&Refer=top)
1. [杨阳洋脖子上好多草莓印](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E9%98%B3%E6%B4%8B%E8%84%96%E5%AD%90%E4%B8%8A%E5%A5%BD%E5%A4%9A%E8%8D%89%E8%8E%93%E5%8D%B0%23&t=31&band_rank=11&Refer=top)
1. [车主出国后去世机场停车费用上万](https://s.weibo.com//weibo?q=%23%E8%BD%A6%E4%B8%BB%E5%87%BA%E5%9B%BD%E5%90%8E%E5%8E%BB%E4%B8%96%E6%9C%BA%E5%9C%BA%E5%81%9C%E8%BD%A6%E8%B4%B9%E7%94%A8%E4%B8%8A%E4%B8%87%23&t=31&band_rank=12&Refer=top)
1. [吴宜泽 孙怡](https://s.weibo.com//weibo?q=%E5%90%B4%E5%AE%9C%E6%B3%BD%20%E5%AD%99%E6%80%A1&t=31&band_rank=13&Refer=top)
1. [哈梅内伊](https://s.weibo.com//weibo?q=%E5%93%88%E6%A2%85%E5%86%85%E4%BC%8A&t=31&band_rank=14&Refer=top)
1. [沈腾贾玲疯了](https://s.weibo.com//weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E7%8E%B2%E7%96%AF%E4%BA%86%23&t=31&band_rank=15&Refer=top)
1. [电影无名之辈票房破亿](https://s.weibo.com//weibo?q=%23%E7%94%B5%E5%BD%B1%E6%97%A0%E5%90%8D%E4%B9%8B%E8%BE%88%E7%A5%A8%E6%88%BF%E7%A0%B4%E4%BA%BF%23&t=31&band_rank=16&Refer=top)
1. [雨果说国乒现在只有一人特别厉害](https://s.weibo.com//weibo?q=%23%E9%9B%A8%E6%9E%9C%E8%AF%B4%E5%9B%BD%E4%B9%92%E7%8E%B0%E5%9C%A8%E5%8F%AA%E6%9C%89%E4%B8%80%E4%BA%BA%E7%89%B9%E5%88%AB%E5%8E%89%E5%AE%B3%23&t=31&band_rank=17&Refer=top)
1. [30岁内地女子香港跨年遇车祸身亡](https://s.weibo.com//weibo?q=%2330%E5%B2%81%E5%86%85%E5%9C%B0%E5%A5%B3%E5%AD%90%E9%A6%99%E6%B8%AF%E8%B7%A8%E5%B9%B4%E9%81%87%E8%BD%A6%E7%A5%B8%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=18&Refer=top)
1. [D社曝朴宝英孔明恋爱](https://s.weibo.com//weibo?q=%23D%E7%A4%BE%E6%9B%9D%E6%9C%B4%E5%AE%9D%E8%8B%B1%E5%AD%94%E6%98%8E%E6%81%8B%E7%88%B1%23&t=31&band_rank=19&Refer=top)
1. [11行代码复刻宇树转笔](https://s.weibo.com//weibo?q=11%E8%A1%8C%E4%BB%A3%E7%A0%81%E5%A4%8D%E5%88%BB%E5%AE%87%E6%A0%91%E8%BD%AC%E7%AC%94&t=31&band_rank=20&Refer=top)
1. [一夜之间伊朗发生了什么](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%A4%9C%E4%B9%8B%E9%97%B4%E4%BC%8A%E6%9C%97%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23&t=31&band_rank=21&Refer=top)
1. [爸爸去哪儿杨阳洋官宣恋情](https://s.weibo.com//weibo?q=%23%E7%88%B8%E7%88%B8%E5%8E%BB%E5%93%AA%E5%84%BF%E6%9D%A8%E9%98%B3%E6%B4%8B%E5%AE%98%E5%AE%A3%E6%81%8B%E6%83%85%23&t=31&band_rank=22&Refer=top)
1. [伊朗最高国家安全委员会副秘书身亡](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E5%9B%BD%E5%AE%B6%E5%AE%89%E5%85%A8%E5%A7%94%E5%91%98%E4%BC%9A%E5%89%AF%E7%A7%98%E4%B9%A6%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=23&Refer=top)
1. [贝儿 张家齐](https://s.weibo.com//weibo?q=%E8%B4%9D%E5%84%BF%20%E5%BC%A0%E5%AE%B6%E9%BD%90&t=31&band_rank=24&Refer=top)
1. [伊朗自杀无人机冲向美军基地](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E8%87%AA%E6%9D%80%E6%97%A0%E4%BA%BA%E6%9C%BA%E5%86%B2%E5%90%91%E7%BE%8E%E5%86%9B%E5%9F%BA%E5%9C%B0%23&t=31&band_rank=25&Refer=top)
1. [伊朗](https://s.weibo.com//weibo?q=%E4%BC%8A%E6%9C%97&t=31&band_rank=26&Refer=top)
1. [绫濑遥杰西结婚](https://s.weibo.com//weibo?q=%23%E7%BB%AB%E6%BF%91%E9%81%A5%E6%9D%B0%E8%A5%BF%E7%BB%93%E5%A9%9A%23&t=31&band_rank=27&Refer=top)
1. [穆杰塔巴](https://s.weibo.com//weibo?q=%E7%A9%86%E6%9D%B0%E5%A1%94%E5%B7%B4&t=31&band_rank=28&Refer=top)
1. [女子花10元中765万大奖](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%8A%B110%E5%85%83%E4%B8%AD765%E4%B8%87%E5%A4%A7%E5%A5%96%23&t=31&band_rank=29&Refer=top)
1. [美军两艘航母对伊朗开展军事行动](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%86%9B%E4%B8%A4%E8%89%98%E8%88%AA%E6%AF%8D%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%BC%80%E5%B1%95%E5%86%9B%E4%BA%8B%E8%A1%8C%E5%8A%A8%23&t=31&band_rank=30&Refer=top)
1. [PEL 蚂蚁窝](https://s.weibo.com//weibo?q=PEL%20%E8%9A%82%E8%9A%81%E7%AA%9D&t=31&band_rank=31&Refer=top)
1. [专家解读南大碎尸案突破核心](https://s.weibo.com//weibo?q=%23%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BB%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%E7%AA%81%E7%A0%B4%E6%A0%B8%E5%BF%83%23&t=31&band_rank=32&Refer=top)
1. [伊朗民众走上首都街头](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E6%B0%91%E4%BC%97%E8%B5%B0%E4%B8%8A%E9%A6%96%E9%83%BD%E8%A1%97%E5%A4%B4%23&t=31&band_rank=33&Refer=top)
1. [过度坦诚其实是一种创伤](https://s.weibo.com//weibo?q=%E8%BF%87%E5%BA%A6%E5%9D%A6%E8%AF%9A%E5%85%B6%E5%AE%9E%E6%98%AF%E4%B8%80%E7%A7%8D%E5%88%9B%E4%BC%A4&t=31&band_rank=34&Refer=top)
1. [金南俊说我是韩国人用韩语才自然](https://s.weibo.com//weibo?q=%E9%87%91%E5%8D%97%E4%BF%8A%E8%AF%B4%E6%88%91%E6%98%AF%E9%9F%A9%E5%9B%BD%E4%BA%BA%E7%94%A8%E9%9F%A9%E8%AF%AD%E6%89%8D%E8%87%AA%E7%84%B6&t=31&band_rank=35&Refer=top)
1. [南大碎尸案侦查警官曾发声](https://s.weibo.com//weibo?q=%23%E5%8D%97%E5%A4%A7%E7%A2%8E%E5%B0%B8%E6%A1%88%E4%BE%A6%E6%9F%A5%E8%AD%A6%E5%AE%98%E6%9B%BE%E5%8F%91%E5%A3%B0%23&t=31&band_rank=36&Refer=top)
1. [箱根驿传](https://s.weibo.com//weibo?q=%E7%AE%B1%E6%A0%B9%E9%A9%BF%E4%BC%A0&t=31&band_rank=37&Refer=top)
1. [马嘉祺我们生活在南京超话翻牌](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E6%88%91%E4%BB%AC%E7%94%9F%E6%B4%BB%E5%9C%A8%E5%8D%97%E4%BA%AC%E8%B6%85%E8%AF%9D%E7%BF%BB%E7%89%8C%23&t=31&band_rank=38&Refer=top)
1. [30岁的李宇春和26岁的倪妮](https://s.weibo.com//weibo?q=%2330%E5%B2%81%E7%9A%84%E6%9D%8E%E5%AE%87%E6%98%A5%E5%92%8C26%E5%B2%81%E7%9A%84%E5%80%AA%E5%A6%AE%23&t=31&band_rank=39&Refer=top)
1. [青稚端四杯奶茶找马天宇白小纯](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E7%AB%AF%E5%9B%9B%E6%9D%AF%E5%A5%B6%E8%8C%B6%E6%89%BE%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%99%BD%E5%B0%8F%E7%BA%AF&t=31&band_rank=40&Refer=top)
1. [老同学在吗的三种标准答案](https://s.weibo.com//weibo?q=%E8%80%81%E5%90%8C%E5%AD%A6%E5%9C%A8%E5%90%97%E7%9A%84%E4%B8%89%E7%A7%8D%E6%A0%87%E5%87%86%E7%AD%94%E6%A1%88&t=31&band_rank=41&Refer=top)
1. [看把程潇冷成啥了](https://s.weibo.com//weibo?q=%23%E7%9C%8B%E6%8A%8A%E7%A8%8B%E6%BD%87%E5%86%B7%E6%88%90%E5%95%A5%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [中国芯片已有7到3纳米性能](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E8%8A%AF%E7%89%87%E5%B7%B2%E6%9C%897%E5%88%B03%E7%BA%B3%E7%B1%B3%E6%80%A7%E8%83%BD%23&t=31&band_rank=43&Refer=top)
1. [高叶因为李宇春剪短发](https://s.weibo.com//weibo?q=%23%E9%AB%98%E5%8F%B6%E5%9B%A0%E4%B8%BA%E6%9D%8E%E5%AE%87%E6%98%A5%E5%89%AA%E7%9F%AD%E5%8F%91%23&t=31&band_rank=44&Refer=top)
1. [节目组给刘耀文打码](https://s.weibo.com//weibo?q=%23%E8%8A%82%E7%9B%AE%E7%BB%84%E7%BB%99%E5%88%98%E8%80%80%E6%96%87%E6%89%93%E7%A0%81%23&t=31&band_rank=45&Refer=top)
1. [白鹿四大女刊封面首亮相](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E5%9B%9B%E5%A4%A7%E5%A5%B3%E5%88%8A%E5%B0%81%E9%9D%A2%E9%A6%96%E4%BA%AE%E7%9B%B8%23&t=31&band_rank=46&Refer=top)
1. [张艺凡不知情唱了5分钟的歌](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%89%BA%E5%87%A1%E4%B8%8D%E7%9F%A5%E6%83%85%E5%94%B1%E4%BA%865%E5%88%86%E9%92%9F%E7%9A%84%E6%AD%8C%23&t=31&band_rank=47&Refer=top)
1. [泰国男子海滩点跨年烟花被炸飞身亡](https://s.weibo.com//weibo?q=%23%E6%B3%B0%E5%9B%BD%E7%94%B7%E5%AD%90%E6%B5%B7%E6%BB%A9%E7%82%B9%E8%B7%A8%E5%B9%B4%E7%83%9F%E8%8A%B1%E8%A2%AB%E7%82%B8%E9%A3%9E%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=48&Refer=top)
1. [詹姆斯背传恩比德暴扣](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E8%83%8C%E4%BC%A0%E6%81%A9%E6%AF%94%E5%BE%B7%E6%9A%B4%E6%89%A3%23&t=31&band_rank=49&Refer=top)
1. [AI游戏5万人玩净亏2200](https://s.weibo.com//weibo?q=AI%E6%B8%B8%E6%88%8F5%E4%B8%87%E4%BA%BA%E7%8E%A9%E5%87%80%E4%BA%8F2200&t=31&band_rank=50&Refer=top)
1. [跟着习近平总书记奔赴2027](https://s.weibo.com//weibo?q=%23%E8%B7%9F%E7%9D%80%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%A5%94%E8%B5%B42027%23&Refer=new_time)
1. [美国对伊朗发动大规模空袭](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%AF%B9%E4%BC%8A%E6%9C%97%E5%8F%91%E5%8A%A8%E5%A4%A7%E8%A7%84%E6%A8%A1%E7%A9%BA%E8%A2%AD%23&t=31&band_rank=1&Refer=top)
1. [特朗普发表声明](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%8F%91%E8%A1%A8%E5%A3%B0%E6%98%8E%23&t=31&band_rank=2&Refer=top)
1. [足迹2026](https://s.weibo.com//weibo?q=%23%E8%B6%B3%E8%BF%B92026%23&t=31&band_rank=3&Refer=top)
1. [一夜之间伊朗发生了什么](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%A4%9C%E4%B9%8B%E9%97%B4%E4%BC%8A%E6%9C%97%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23&t=31&band_rank=4&Refer=top)
1. [杨紫跨年夜台上变装原来是这样](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%B4%AB%E8%B7%A8%E5%B9%B4%E5%A4%9C%E5%8F%B0%E4%B8%8A%E5%8F%98%E8%A3%85%E5%8E%9F%E6%9D%A5%E6%98%AF%E8%BF%99%E6%A0%B7%23&t=31&band_rank=5&Refer=top)
1. [以色列试图刺杀伊朗最高领袖](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E8%AF%95%E5%9B%BE%E5%88%BA%E6%9D%80%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96%23&t=31&band_rank=6&Refer=top)
1. [贾玲 如果把我换成马丽呢](https://s.weibo.com//weibo?q=%E8%B4%BE%E7%8E%B2%20%E5%A6%82%E6%9E%9C%E6%8A%8A%E6%88%91%E6%8D%A2%E6%88%90%E9%A9%AC%E4%B8%BD%E5%91%A2&t=31&band_rank=7&Refer=top)
1. [睡觉并非越早越好](https://s.weibo.com//weibo?q=%23%E7%9D%A1%E8%A7%89%E5%B9%B6%E9%9D%9E%E8%B6%8A%E6%97%A9%E8%B6%8A%E5%A5%BD%23&t=31&band_rank=8&Refer=top)
1. [迪拜传出巨大爆炸声](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E6%8B%9C%E4%BC%A0%E5%87%BA%E5%B7%A8%E5%A4%A7%E7%88%86%E7%82%B8%E5%A3%B0%23&t=31&band_rank=9&Refer=top)
1. [伊朗称已向敌方发射导弹](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E7%A7%B0%E5%B7%B2%E5%90%91%E6%95%8C%E6%96%B9%E5%8F%91%E5%B0%84%E5%AF%BC%E5%BC%B9%23&t=31&band_rank=10&Refer=top)
1. [爸爸去哪儿杨阳洋官宣恋情](https://s.weibo.com//weibo?q=%23%E7%88%B8%E7%88%B8%E5%8E%BB%E5%93%AA%E5%84%BF%E6%9D%A8%E9%98%B3%E6%B4%8B%E5%AE%98%E5%AE%A3%E6%81%8B%E6%83%85%23&t=31&band_rank=11&Refer=top)
1. [苗苗把空地种成了可食花园](https://s.weibo.com//weibo?q=%23%E8%8B%97%E8%8B%97%E6%8A%8A%E7%A9%BA%E5%9C%B0%E7%A7%8D%E6%88%90%E4%BA%86%E5%8F%AF%E9%A3%9F%E8%8A%B1%E5%9B%AD%23&t=31&band_rank=12&Refer=top)
1. [贝儿 张家齐](https://s.weibo.com//weibo?q=%E8%B4%9D%E5%84%BF%20%E5%BC%A0%E5%AE%B6%E9%BD%90&t=31&band_rank=13&Refer=top)
1. [导师称论文AI感太重取消预答辩](https://s.weibo.com//weibo?q=%E5%AF%BC%E5%B8%88%E7%A7%B0%E8%AE%BA%E6%96%87AI%E6%84%9F%E5%A4%AA%E9%87%8D%E5%8F%96%E6%B6%88%E9%A2%84%E7%AD%94%E8%BE%A9&t=31&band_rank=14&Refer=top)
1. [邓超昨天发疯今天拄拐](https://s.weibo.com//weibo?q=%23%E9%82%93%E8%B6%85%E6%98%A8%E5%A4%A9%E5%8F%91%E7%96%AF%E4%BB%8A%E5%A4%A9%E6%8B%84%E6%8B%90%23&t=31&band_rank=15&Refer=top)
1. [美顺与长生 Lisa](https://s.weibo.com//weibo?q=%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%20Lisa&t=31&band_rank=16&Refer=top)
1. [伊朗](https://s.weibo.com//weibo?q=%E4%BC%8A%E6%9C%97&t=31&band_rank=17&Refer=top)
1. [皮卡晨50万年薪入职新景区](https://s.weibo.com//weibo?q=%23%E7%9A%AE%E5%8D%A1%E6%99%A850%E4%B8%87%E5%B9%B4%E8%96%AA%E5%85%A5%E8%81%8C%E6%96%B0%E6%99%AF%E5%8C%BA%23&t=31&band_rank=18&Refer=top)
1. [女子一眼通过模特图看出鞋子的问题](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E4%B8%80%E7%9C%BC%E9%80%9A%E8%BF%87%E6%A8%A1%E7%89%B9%E5%9B%BE%E7%9C%8B%E5%87%BA%E9%9E%8B%E5%AD%90%E7%9A%84%E9%97%AE%E9%A2%98%23&t=31&band_rank=19&Refer=top)
1. [特朗普称再袭伊朗规模史上罕见](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E5%86%8D%E8%A2%AD%E4%BC%8A%E6%9C%97%E8%A7%84%E6%A8%A1%E5%8F%B2%E4%B8%8A%E7%BD%95%E8%A7%81%23&t=31&band_rank=20&Refer=top)
1. [美顺与长生被指丑化泰国人](https://s.weibo.com//weibo?q=%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F%E8%A2%AB%E6%8C%87%E4%B8%91%E5%8C%96%E6%B3%B0%E5%9B%BD%E4%BA%BA&t=31&band_rank=21&Refer=top)
1. [贾玲隔两三天才回刘德华微信](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E9%9A%94%E4%B8%A4%E4%B8%89%E5%A4%A9%E6%89%8D%E5%9B%9E%E5%88%98%E5%BE%B7%E5%8D%8E%E5%BE%AE%E4%BF%A1%23&t=31&band_rank=22&Refer=top)
1. [跨年化妆几小时男友蹭车全泡汤](https://s.weibo.com//weibo?q=%E8%B7%A8%E5%B9%B4%E5%8C%96%E5%A6%86%E5%87%A0%E5%B0%8F%E6%97%B6%E7%94%B7%E5%8F%8B%E8%B9%AD%E8%BD%A6%E5%85%A8%E6%B3%A1%E6%B1%A4&t=31&band_rank=23&Refer=top)
1. [女子怀孕36周做一大桌菜老公夸厉害](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%80%80%E5%AD%9536%E5%91%A8%E5%81%9A%E4%B8%80%E5%A4%A7%E6%A1%8C%E8%8F%9C%E8%80%81%E5%85%AC%E5%A4%B8%E5%8E%89%E5%AE%B3%23&t=31&band_rank=24&Refer=top)
1. [短剧演员夸肖战](https://s.weibo.com//weibo?q=%23%E7%9F%AD%E5%89%A7%E6%BC%94%E5%91%98%E5%A4%B8%E8%82%96%E6%88%98%23&t=31&band_rank=25&Refer=top)
1. [王广的丑照像线面一样繁殖](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%B9%BF%E7%9A%84%E4%B8%91%E7%85%A7%E5%83%8F%E7%BA%BF%E9%9D%A2%E4%B8%80%E6%A0%B7%E7%B9%81%E6%AE%96&t=31&band_rank=26&Refer=top)
1. [青稚主页竟然出现白小纯了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%BB%E9%A1%B5%E7%AB%9F%E7%84%B6%E5%87%BA%E7%8E%B0%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [心疼陈都灵](https://s.weibo.com//weibo?q=%E5%BF%83%E7%96%BC%E9%99%88%E9%83%BD%E7%81%B5&t=31&band_rank=28&Refer=top)
1. [2027年是双平年](https://s.weibo.com//weibo?q=%232027%E5%B9%B4%E6%98%AF%E5%8F%8C%E5%B9%B3%E5%B9%B4%23&t=31&band_rank=29&Refer=top)
1. [宝马 奔驰](https://s.weibo.com//weibo?q=%E5%AE%9D%E9%A9%AC%20%E5%A5%94%E9%A9%B0&t=31&band_rank=30&Refer=top)
1. [猴淳良](https://s.weibo.com//weibo?q=%E7%8C%B4%E6%B7%B3%E8%89%AF&t=31&band_rank=31&Refer=top)
1. [伊朗领空已关闭](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E9%A2%86%E7%A9%BA%E5%B7%B2%E5%85%B3%E9%97%AD%23&t=31&band_rank=32&Refer=top)
1. [伊朗已导弹回击敌方目标](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%97%E5%B7%B2%E5%AF%BC%E5%BC%B9%E5%9B%9E%E5%87%BB%E6%95%8C%E6%96%B9%E7%9B%AE%E6%A0%87%23&t=31&band_rank=33&Refer=top)
1. [浓眉新闻发布会](https://s.weibo.com//weibo?q=%23%E6%B5%93%E7%9C%89%E6%96%B0%E9%97%BB%E5%8F%91%E5%B8%83%E4%BC%9A%23&t=31&band_rank=34&Refer=top)
1. [以色列称试图刺杀伊朗最高领袖](https://s.weibo.com//weibo?q=%E4%BB%A5%E8%89%B2%E5%88%97%E7%A7%B0%E8%AF%95%E5%9B%BE%E5%88%BA%E6%9D%80%E4%BC%8A%E6%9C%97%E6%9C%80%E9%AB%98%E9%A2%86%E8%A2%96&t=31&band_rank=35&Refer=top)
1. [江苏卫视跨年夯爆了](https://s.weibo.com//weibo?q=%23%E6%B1%9F%E8%8B%8F%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E5%A4%AF%E7%88%86%E4%BA%86%23&t=31&band_rank=36&Refer=top)
1. [低精力朋友不是不想回应你](https://s.weibo.com//weibo?q=%E4%BD%8E%E7%B2%BE%E5%8A%9B%E6%9C%8B%E5%8F%8B%E4%B8%8D%E6%98%AF%E4%B8%8D%E6%83%B3%E5%9B%9E%E5%BA%94%E4%BD%A0&t=31&band_rank=37&Refer=top)
1. [国际油价暴涨](https://s.weibo.com//weibo?q=%E5%9B%BD%E9%99%85%E6%B2%B9%E4%BB%B7%E6%9A%B4%E6%B6%A8&t=31&band_rank=38&Refer=top)
1. [车厘子变难吃背后真相曝光](https://s.weibo.com//weibo?q=%23%E8%BD%A6%E5%8E%98%E5%AD%90%E5%8F%98%E9%9A%BE%E5%90%83%E8%83%8C%E5%90%8E%E7%9C%9F%E7%9B%B8%E6%9B%9D%E5%85%89%23&t=31&band_rank=39&Refer=top)
1. [孩子黑痣1天大3圈约好手术发现是画的](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E9%BB%91%E7%97%A31%E5%A4%A9%E5%A4%A73%E5%9C%88%E7%BA%A6%E5%A5%BD%E6%89%8B%E6%9C%AF%E5%8F%91%E7%8E%B0%E6%98%AF%E7%94%BB%E7%9A%84%23&t=31&band_rank=40&Refer=top)
1. [周深演唱会获得吉尼斯世界纪录](https://s.weibo.com//weibo?q=%23%E5%91%A8%E6%B7%B1%E6%BC%94%E5%94%B1%E4%BC%9A%E8%8E%B7%E5%BE%97%E5%90%89%E5%B0%BC%E6%96%AF%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95%23&t=31&band_rank=41&Refer=top)
1. [研二女生困了就做俯卧撑瘦20斤](https://s.weibo.com//weibo?q=%23%E7%A0%94%E4%BA%8C%E5%A5%B3%E7%94%9F%E5%9B%B0%E4%BA%86%E5%B0%B1%E5%81%9A%E4%BF%AF%E5%8D%A7%E6%92%91%E7%98%A620%E6%96%A4%23&t=31&band_rank=42&Refer=top)
1. [邓超瘸了](https://s.weibo.com//weibo?q=%E9%82%93%E8%B6%85%E7%98%B8%E4%BA%86&t=31&band_rank=43&Refer=top)
1. [美军空袭伊朗前的一幕再现](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%86%9B%E7%A9%BA%E8%A2%AD%E4%BC%8A%E6%9C%97%E5%89%8D%E7%9A%84%E4%B8%80%E5%B9%95%E5%86%8D%E7%8E%B0%23&t=31&band_rank=44&Refer=top)
1. [曝张元英晒荞麦面照在金泰亨家里](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%BC%A0%E5%85%83%E8%8B%B1%E6%99%92%E8%8D%9E%E9%BA%A6%E9%9D%A2%E7%85%A7%E5%9C%A8%E9%87%91%E6%B3%B0%E4%BA%A8%E5%AE%B6%E9%87%8C%23&t=31&band_rank=45&Refer=top)
1. [张新成说20块不如捏他一下](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%96%B0%E6%88%90%E8%AF%B420%E5%9D%97%E4%B8%8D%E5%A6%82%E6%8D%8F%E4%BB%96%E4%B8%80%E4%B8%8B&t=31&band_rank=46&Refer=top)
1. [春联纸卖爆了](https://s.weibo.com//weibo?q=%23%E6%98%A5%E8%81%94%E7%BA%B8%E5%8D%96%E7%88%86%E4%BA%86%23&t=31&band_rank=47&Refer=top)
1. [国补没了油车还卖得动吗](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E8%A1%A5%E6%B2%A1%E4%BA%86%E6%B2%B9%E8%BD%A6%E8%BF%98%E5%8D%96%E5%BE%97%E5%8A%A8%E5%90%97%23&t=31&band_rank=48&Refer=top)
1. [3.5亿台iPhone或面临威胁](https://s.weibo.com//weibo?q=%233.5%E4%BA%BF%E5%8F%B0iPhone%E6%88%96%E9%9D%A2%E4%B8%B4%E5%A8%81%E8%83%81%23&t=31&band_rank=49&Refer=top)
1. [天神之眼城市领航终身免费](https://s.weibo.com//weibo?q=%E5%A4%A9%E7%A5%9E%E4%B9%8B%E7%9C%BC%E5%9F%8E%E5%B8%82%E9%A2%86%E8%88%AA%E7%BB%88%E8%BA%AB%E5%85%8D%E8%B4%B9&t=31&band_rank=50&Refer=top)
1. [3.5亿台iPhone或面临威胁](https://s.weibo.com//weibo?q=%233.5%E4%BA%BF%E5%8F%B0iPhone%E6%88%96%E9%9D%A2%E4%B8%B4%E5%A8%81%E8%83%81%23&t=31&band_rank=1&Refer=top)
1. [皮卡晨50万年薪入职新景区](https://s.weibo.com//weibo?q=%23%E7%9A%AE%E5%8D%A1%E6%99%A850%E4%B8%87%E5%B9%B4%E8%96%AA%E5%85%A5%E8%81%8C%E6%96%B0%E6%99%AF%E5%8C%BA%23&t=31&band_rank=2&Refer=top)
1. [贾玲隔两三天才回刘德华微信](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E9%9A%94%E4%B8%A4%E4%B8%89%E5%A4%A9%E6%89%8D%E5%9B%9E%E5%88%98%E5%BE%B7%E5%8D%8E%E5%BE%AE%E4%BF%A1%23&t=31&band_rank=4&Refer=top)
1. [睡觉并非越早越好](https://s.weibo.com//weibo?q=%23%E7%9D%A1%E8%A7%89%E5%B9%B6%E9%9D%9E%E8%B6%8A%E6%97%A9%E8%B6%8A%E5%A5%BD%23&t=31&band_rank=5&Refer=top)
1. [张一山方声明](https://s.weibo.com//weibo?q=%E5%BC%A0%E4%B8%80%E5%B1%B1%E6%96%B9%E5%A3%B0%E6%98%8E&t=31&band_rank=6&Refer=top)
1. [129万抗癌针纳入医保后患者自付10万](https://s.weibo.com//weibo?q=%23129%E4%B8%87%E6%8A%97%E7%99%8C%E9%92%88%E7%BA%B3%E5%85%A5%E5%8C%BB%E4%BF%9D%E5%90%8E%E6%82%A3%E8%80%85%E8%87%AA%E4%BB%9810%E4%B8%87%23&t=31&band_rank=7&Refer=top)
1. [复仇者联盟5泄露](https://s.weibo.com//weibo?q=%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%E6%B3%84%E9%9C%B2&t=31&band_rank=8&Refer=top)
1. [哈利波特剧版](https://s.weibo.com//weibo?q=%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9%E5%89%A7%E7%89%88&t=31&band_rank=9&Refer=top)
1. [活明白的人开始松弛过年了](https://s.weibo.com//weibo?q=%E6%B4%BB%E6%98%8E%E7%99%BD%E7%9A%84%E4%BA%BA%E5%BC%80%E5%A7%8B%E6%9D%BE%E5%BC%9B%E8%BF%87%E5%B9%B4%E4%BA%86&t=31&band_rank=10&Refer=top)
1. [女子怀孕36周做一大桌菜老公夸厉害](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%80%80%E5%AD%9536%E5%91%A8%E5%81%9A%E4%B8%80%E5%A4%A7%E6%A1%8C%E8%8F%9C%E8%80%81%E5%85%AC%E5%A4%B8%E5%8E%89%E5%AE%B3%23&t=31&band_rank=11&Refer=top)
1. [3c](https://s.weibo.com//weibo?q=3c&t=31&band_rank=12&Refer=top)
1. [宝马 奔驰](https://s.weibo.com//weibo?q=%E5%AE%9D%E9%A9%AC%20%E5%A5%94%E9%A9%B0&t=31&band_rank=13&Refer=top)
1. [邓超瘸了](https://s.weibo.com//weibo?q=%E9%82%93%E8%B6%85%E7%98%B8%E4%BA%86&t=31&band_rank=14&Refer=top)
1. [周深演唱会获得吉尼斯世界纪录](https://s.weibo.com//weibo?q=%23%E5%91%A8%E6%B7%B1%E6%BC%94%E5%94%B1%E4%BC%9A%E8%8E%B7%E5%BE%97%E5%90%89%E5%B0%BC%E6%96%AF%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95%23&t=31&band_rank=15&Refer=top)
1. [关晓彤晒王牌家族合照](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E6%99%92%E7%8E%8B%E7%89%8C%E5%AE%B6%E6%97%8F%E5%90%88%E7%85%A7%23&t=31&band_rank=16&Refer=top)
1. [曝林更新与85花女演员曾同游](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9E%97%E6%9B%B4%E6%96%B0%E4%B8%8E85%E8%8A%B1%E5%A5%B3%E6%BC%94%E5%91%98%E6%9B%BE%E5%90%8C%E6%B8%B8%23&t=31&band_rank=17&Refer=top)
1. [宋亚轩说沈腾还是提了现在就出发](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E8%AF%B4%E6%B2%88%E8%85%BE%E8%BF%98%E6%98%AF%E6%8F%90%E4%BA%86%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%23&t=31&band_rank=18&Refer=top)
1. [白小纯句句不离后会友期](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%A5%E5%8F%A5%E4%B8%8D%E7%A6%BB%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23&t=31&band_rank=19&Refer=top)
1. [酒店跨年为什么突然这么火](https://s.weibo.com//weibo?q=%23%E9%85%92%E5%BA%97%E8%B7%A8%E5%B9%B4%E4%B8%BA%E4%BB%80%E4%B9%88%E7%AA%81%E7%84%B6%E8%BF%99%E4%B9%88%E7%81%AB%23&t=31&band_rank=20&Refer=top)
1. [曝张元英晒荞麦面照在金泰亨家里](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%BC%A0%E5%85%83%E8%8B%B1%E6%99%92%E8%8D%9E%E9%BA%A6%E9%9D%A2%E7%85%A7%E5%9C%A8%E9%87%91%E6%B3%B0%E4%BA%A8%E5%AE%B6%E9%87%8C%23&t=31&band_rank=21&Refer=top)
1. [车厘子变难吃背后真相曝光](https://s.weibo.com//weibo?q=%23%E8%BD%A6%E5%8E%98%E5%AD%90%E5%8F%98%E9%9A%BE%E5%90%83%E8%83%8C%E5%90%8E%E7%9C%9F%E7%9B%B8%E6%9B%9D%E5%85%89%23&t=31&band_rank=22&Refer=top)
1. [2027年是双平年](https://s.weibo.com//weibo?q=%232027%E5%B9%B4%E6%98%AF%E5%8F%8C%E5%B9%B3%E5%B9%B4%23&t=31&band_rank=23&Refer=top)
1. [低精力朋友不是不想回应你](https://s.weibo.com//weibo?q=%E4%BD%8E%E7%B2%BE%E5%8A%9B%E6%9C%8B%E5%8F%8B%E4%B8%8D%E6%98%AF%E4%B8%8D%E6%83%B3%E5%9B%9E%E5%BA%94%E4%BD%A0&t=31&band_rank=24&Refer=top)
1. [苹果手机尽快升级](https://s.weibo.com//weibo?q=%23%E8%8B%B9%E6%9E%9C%E6%89%8B%E6%9C%BA%E5%B0%BD%E5%BF%AB%E5%8D%87%E7%BA%A7%23&t=31&band_rank=25&Refer=top)
1. [肖战听labubu唱歌笑了](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E5%90%AClabubu%E5%94%B1%E6%AD%8C%E7%AC%91%E4%BA%86%23&t=31&band_rank=26&Refer=top)
1. [天蚕土豆回应卖掉斗破苍穹版权](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E8%9A%95%E5%9C%9F%E8%B1%86%E5%9B%9E%E5%BA%94%E5%8D%96%E6%8E%89%E6%96%97%E7%A0%B4%E8%8B%8D%E7%A9%B9%E7%89%88%E6%9D%83%23&t=31&band_rank=27&Refer=top)
1. [小S晒与妈妈合照思念大S](https://s.weibo.com//weibo?q=%23%E5%B0%8FS%E6%99%92%E4%B8%8E%E5%A6%88%E5%A6%88%E5%90%88%E7%85%A7%E6%80%9D%E5%BF%B5%E5%A4%A7S%23&t=31&band_rank=28&Refer=top)
1. [孙颖莎新年发文](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%96%B0%E5%B9%B4%E5%8F%91%E6%96%87%23&t=31&band_rank=29&Refer=top)
1. [新华社评五月天大电影](https://s.weibo.com//weibo?q=%E6%96%B0%E5%8D%8E%E7%A4%BE%E8%AF%84%E4%BA%94%E6%9C%88%E5%A4%A9%E5%A4%A7%E7%94%B5%E5%BD%B1&t=31&band_rank=30&Refer=top)
1. [女子一眼通过模特图看出鞋子的问题](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E4%B8%80%E7%9C%BC%E9%80%9A%E8%BF%87%E6%A8%A1%E7%89%B9%E5%9B%BE%E7%9C%8B%E5%87%BA%E9%9E%8B%E5%AD%90%E7%9A%84%E9%97%AE%E9%A2%98%23&t=31&band_rank=31&Refer=top)
1. [邓超昨天发疯今天拄拐](https://s.weibo.com//weibo?q=%23%E9%82%93%E8%B6%85%E6%98%A8%E5%A4%A9%E5%8F%91%E7%96%AF%E4%BB%8A%E5%A4%A9%E6%8B%84%E6%8B%90%23&t=31&band_rank=32&Refer=top)
1. [没想到痘痘贴真的有用](https://s.weibo.com//weibo?q=%23%E6%B2%A1%E6%83%B3%E5%88%B0%E7%97%98%E7%97%98%E8%B4%B4%E7%9C%9F%E7%9A%84%E6%9C%89%E7%94%A8%23&t=31&band_rank=33&Refer=top)
1. [权志龙林世玲李政宰吉娜聚餐合照](https://s.weibo.com//weibo?q=%23%E6%9D%83%E5%BF%97%E9%BE%99%E6%9E%97%E4%B8%96%E7%8E%B2%E6%9D%8E%E6%94%BF%E5%AE%B0%E5%90%89%E5%A8%9C%E8%81%9A%E9%A4%90%E5%90%88%E7%85%A7%23&t=31&band_rank=34&Refer=top)
1. [赵丽颖去港迪又被偶遇了](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%8E%BB%E6%B8%AF%E8%BF%AA%E5%8F%88%E8%A2%AB%E5%81%B6%E9%81%87%E4%BA%86%23&t=31&band_rank=35&Refer=top)
1. [Angelababy不舍得捏海绵宝宝](https://s.weibo.com//weibo?q=%23Angelababy%E4%B8%8D%E8%88%8D%E5%BE%97%E6%8D%8F%E6%B5%B7%E7%BB%B5%E5%AE%9D%E5%AE%9D%23&t=31&band_rank=36&Refer=top)
1. [陶喆晒与王楚然张凌赫合照](https://s.weibo.com//weibo?q=%23%E9%99%B6%E5%96%86%E6%99%92%E4%B8%8E%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%90%88%E7%85%A7%23&t=31&band_rank=37&Refer=top)
1. [独居搬家先搜社区居委会](https://s.weibo.com//weibo?q=%E7%8B%AC%E5%B1%85%E6%90%AC%E5%AE%B6%E5%85%88%E6%90%9C%E7%A4%BE%E5%8C%BA%E5%B1%85%E5%A7%94%E4%BC%9A&t=31&band_rank=38&Refer=top)
1. [2027万事可期](https://s.weibo.com//weibo?q=%232027%E4%B8%87%E4%BA%8B%E5%8F%AF%E6%9C%9F%23&t=31&band_rank=39&Refer=top)
1. [周诗雨解约](https://s.weibo.com//weibo?q=%E5%91%A8%E8%AF%97%E9%9B%A8%E8%A7%A3%E7%BA%A6&t=31&band_rank=40&Refer=top)
1. [贾玲不行林一落姐姐户口本上吧](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E4%B8%8D%E8%A1%8C%E6%9E%97%E4%B8%80%E8%90%BD%E5%A7%90%E5%A7%90%E6%88%B7%E5%8F%A3%E6%9C%AC%E4%B8%8A%E5%90%A7%23&t=31&band_rank=41&Refer=top)
1. [大爷爆米花机崩咖啡豆崩上瘾](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E7%88%B7%E7%88%86%E7%B1%B3%E8%8A%B1%E6%9C%BA%E5%B4%A9%E5%92%96%E5%95%A1%E8%B1%86%E5%B4%A9%E4%B8%8A%E7%98%BE%23&t=31&band_rank=42&Refer=top)
1. [尚界合作模式调整](https://s.weibo.com//weibo?q=%E5%B0%9A%E7%95%8C%E5%90%88%E4%BD%9C%E6%A8%A1%E5%BC%8F%E8%B0%83%E6%95%B4&t=31&band_rank=43&Refer=top)
1. [无言KPL100胜局](https://s.weibo.com//weibo?q=%E6%97%A0%E8%A8%80KPL100%E8%83%9C%E5%B1%80&t=31&band_rank=44&Refer=top)
1. [张萌马天宇和好之后昭告天下](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%92%8C%E5%A5%BD%E4%B9%8B%E5%90%8E%E6%98%AD%E5%91%8A%E5%A4%A9%E4%B8%8B%23&t=31&band_rank=45&Refer=top)
1. [2岁娃扯下爸爸眼镜扔进滇池](https://s.weibo.com//weibo?q=%232%E5%B2%81%E5%A8%83%E6%89%AF%E4%B8%8B%E7%88%B8%E7%88%B8%E7%9C%BC%E9%95%9C%E6%89%94%E8%BF%9B%E6%BB%87%E6%B1%A0%23&t=31&band_rank=46&Refer=top)
1. [TTG对战RNGM](https://s.weibo.com//weibo?q=TTG%E5%AF%B9%E6%88%98RNGM&t=31&band_rank=47&Refer=top)
1. [深圳一彩民喜中750万奖金](https://s.weibo.com//weibo?q=%23%E6%B7%B1%E5%9C%B3%E4%B8%80%E5%BD%A9%E6%B0%91%E5%96%9C%E4%B8%AD750%E4%B8%87%E5%A5%96%E9%87%91%23&t=31&band_rank=48&Refer=top)
1. [秉灯游虞书欣闫桉大概率敲定](https://s.weibo.com//weibo?q=%E7%A7%89%E7%81%AF%E6%B8%B8%E8%99%9E%E4%B9%A6%E6%AC%A3%E9%97%AB%E6%A1%89%E5%A4%A7%E6%A6%82%E7%8E%87%E6%95%B2%E5%AE%9A&t=31&band_rank=49&Refer=top)
1. [高迪大美发朋友圈](https://s.weibo.com//weibo?q=%23%E9%AB%98%E8%BF%AA%E5%A4%A7%E7%BE%8E%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
