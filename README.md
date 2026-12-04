# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-04 17:11:39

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
<!-- 最后更新时间 Fri Dec 04 2026 19:14:20 GMT+0800 (China Standard Time) -->

1. [近百人抬1.5吨变压器上泰山](https://so.toutiao.com/search?keyword=近百人抬1.5吨变压器上泰山)
1. [黄仁勋听证会特朗普都看不下去了](https://so.toutiao.com/search?keyword=黄仁勋听证会特朗普都看不下去了)
1. [一张用电表读出产业升级新空间](https://so.toutiao.com/search?keyword=一张用电表读出产业升级新空间)
1. [义务教育免试就近入学全面落地](https://so.toutiao.com/search?keyword=义务教育免试就近入学全面落地)
1. [《新闻联播》正在直播](https://so.toutiao.com/search?keyword=《新闻联播》正在直播)
1. [赖岳谦：解放军战备巡航随时可战斗](https://so.toutiao.com/search?keyword=赖岳谦：解放军战备巡航随时可战斗)
1. [闲鱼回应卖个人闲置品要交税](https://so.toutiao.com/search?keyword=闲鱼回应卖个人闲置品要交税)
1. [张雪新工厂开工老大哥来助阵](https://so.toutiao.com/search?keyword=张雪新工厂开工老大哥来助阵)
1. [此次东部战区东海战备巡航有何目的](https://so.toutiao.com/search?keyword=此次东部战区东海战备巡航有何目的)
1. [于东来称并不喜欢做胖东来](https://so.toutiao.com/search?keyword=于东来称并不喜欢做胖东来)
1. [金融监管部门要求“提前退保”不实](https://so.toutiao.com/search?keyword=金融监管部门要求“提前退保”不实)
1. [A股遭遇黑色星期五](https://so.toutiao.com/search?keyword=A股遭遇黑色星期五)
1. [曝张佳宁产后出院](https://so.toutiao.com/search?keyword=曝张佳宁产后出院)
1. [专家：必须对A股及时止血](https://so.toutiao.com/search?keyword=专家：必须对A股及时止血)
1. [韩国股市散户发财梦：有人躲过暴跌](https://so.toutiao.com/search?keyword=韩国股市散户发财梦：有人躲过暴跌)
1. [亚太股市为何高台跳水](https://so.toutiao.com/search?keyword=亚太股市为何高台跳水)
1. [俄一核中心发生严重意外致5死](https://so.toutiao.com/search?keyword=俄一核中心发生严重意外致5死)
1. [中戏演员回应没法接600一天的戏](https://so.toutiao.com/search?keyword=中戏演员回应没法接600一天的戏)
1. [俄乌冲突迎来又一个寒冬](https://so.toutiao.com/search?keyword=俄乌冲突迎来又一个寒冬)
1. [日民众上街喊话煽动仇华的议员辞职](https://so.toutiao.com/search?keyword=日民众上街喊话煽动仇华的议员辞职)
1. [胡军儿子否认出道](https://so.toutiao.com/search?keyword=胡军儿子否认出道)
1. [条子哥辟谣去世](https://so.toutiao.com/search?keyword=条子哥辟谣去世)
1. [大V：全球市场如今风声鹤唳](https://so.toutiao.com/search?keyword=大V：全球市场如今风声鹤唳)
1. [轰-6带弹开应答器巡航南海有何意义](https://so.toutiao.com/search?keyword=轰-6带弹开应答器巡航南海有何意义)
1. [诗人江一苇去世 终年45岁](https://so.toutiao.com/search?keyword=诗人江一苇去世%20终年45岁)
1. [DeepSeek联手华为硬气](https://so.toutiao.com/search?keyword=DeepSeek联手华为硬气)
1. [为何说大盘放量下跌是好事情](https://so.toutiao.com/search?keyword=为何说大盘放量下跌是好事情)
1. [别克全新至境世家上市](https://so.toutiao.com/search?keyword=别克全新至境世家上市)
1. [哈尔滨一树面包专门开口喂麻雀](https://so.toutiao.com/search?keyword=哈尔滨一树面包专门开口喂麻雀)
1. [91只A股筹码大换手](https://so.toutiao.com/search?keyword=91只A股筹码大换手)
1. [多家银行官宣开售大额存单](https://so.toutiao.com/search?keyword=多家银行官宣开售大额存单)
1. [珠海金凤台已被摄影爱好者“占领”](https://so.toutiao.com/search?keyword=珠海金凤台已被摄影爱好者“占领”)
1. [沪指高开低走失守30日线](https://so.toutiao.com/search?keyword=沪指高开低走失守30日线)
1. [祖孙三人看混团世界杯](https://so.toutiao.com/search?keyword=祖孙三人看混团世界杯)
1. [比亚迪在韩国掀起热潮了吗](https://so.toutiao.com/search?keyword=比亚迪在韩国掀起热潮了吗)
1. [40秒回顾那威生平](https://so.toutiao.com/search?keyword=40秒回顾那威生平)
1. [龙麻子回应赛场拉爆张雪言论](https://so.toutiao.com/search?keyword=龙麻子回应赛场拉爆张雪言论)
1. [创业板指跌超4%](https://so.toutiao.com/search?keyword=创业板指跌超4%)
1. [智力1岁女孩妈妈回应不生二胎](https://so.toutiao.com/search?keyword=智力1岁女孩妈妈回应不生二胎)
1. [日韩股跳水咋应对](https://so.toutiao.com/search?keyword=日韩股跳水咋应对)
1. [中国广联演员委员会悼念那威](https://so.toutiao.com/search?keyword=中国广联演员委员会悼念那威)
1. [潘展乐盛赞张展硕真天才](https://so.toutiao.com/search?keyword=潘展乐盛赞张展硕真天才)
1. [金正恩结束访华挥手作别](https://so.toutiao.com/search?keyword=金正恩结束访华挥手作别)
1. [中国军队陆海空多型装备将亮相航展](https://so.toutiao.com/search?keyword=中国军队陆海空多型装备将亮相航展)
1. [怎么判断自己缺不缺蛋白质](https://so.toutiao.com/search?keyword=怎么判断自己缺不缺蛋白质)
1. [阿萨德政府欠俄债务将如何解决](https://so.toutiao.com/search?keyword=阿萨德政府欠俄债务将如何解决)
1. [哈尔滨清雪现场堪比大片](https://so.toutiao.com/search?keyword=哈尔滨清雪现场堪比大片)
1. [AI继续发展对人类有何影响](https://so.toutiao.com/search?keyword=AI继续发展对人类有何影响)
1. [我国高中阶段毛入学率达92%](https://so.toutiao.com/search?keyword=我国高中阶段毛入学率达92%)
1. [杭州四季青冬装卖不动了](https://so.toutiao.com/search?keyword=杭州四季青冬装卖不动了)
1. [日本右翼在中使馆外闹事高喊辱华口号](https://so.toutiao.com/search?keyword=日本右翼在中使馆外闹事高喊辱华口号)
1. [“冰雪+”乘数效应持续释放](https://so.toutiao.com/search?keyword=“冰雪+”乘数效应持续释放)
1. [悉尼华人一家四口24小时内相继离世](https://so.toutiao.com/search?keyword=悉尼华人一家四口24小时内相继离世)
1. [男子中千万大奖瞒妻12年](https://so.toutiao.com/search?keyword=男子中千万大奖瞒妻12年)
1. [睡眠出现这些表现可能是血稠](https://so.toutiao.com/search?keyword=睡眠出现这些表现可能是血稠)
1. [全面推行中小学教师交流轮岗](https://so.toutiao.com/search?keyword=全面推行中小学教师交流轮岗)
1. [男子酒后挪车等代驾开门杀致人死亡](https://so.toutiao.com/search?keyword=男子酒后挪车等代驾开门杀致人死亡)
1. [村民救助天鹅其中一只与家鹅生下蛋](https://so.toutiao.com/search?keyword=村民救助天鹅其中一只与家鹅生下蛋)
1. [金正恩逛天津提走一袋特产麻花](https://so.toutiao.com/search?keyword=金正恩逛天津提走一袋特产麻花)
1. [河南桐柏猪瘟致大量生猪死亡？假](https://so.toutiao.com/search?keyword=河南桐柏猪瘟致大量生猪死亡？假)
1. [知名主持人那威去世](https://so.toutiao.com/search?keyword=知名主持人那威去世)
1. [金正恩为何去了天津](https://so.toutiao.com/search?keyword=金正恩为何去了天津)
1. [日媒：中国军方罕见点名日本](https://so.toutiao.com/search?keyword=日媒：中国军方罕见点名日本)
1. [女子称妇科手术后体内发现一只手套](https://so.toutiao.com/search?keyword=女子称妇科手术后体内发现一只手套)
1. [媒体评巩俐张艺谋被指忘了初心](https://so.toutiao.com/search?keyword=媒体评巩俐张艺谋被指忘了初心)
1. [五笔打字为何无人问津了](https://so.toutiao.com/search?keyword=五笔打字为何无人问津了)
1. [全球最轻大口径机枪亮相中国航展](https://so.toutiao.com/search?keyword=全球最轻大口径机枪亮相中国航展)
1. [王兴兴：人已经打不过机器人了](https://so.toutiao.com/search?keyword=王兴兴：人已经打不过机器人了)
1. [郭晶晶晚宴名牌写霍郭晶晶](https://so.toutiao.com/search?keyword=郭晶晶晚宴名牌写霍郭晶晶)
1. [这种洗碗布不要使用](https://so.toutiao.com/search?keyword=这种洗碗布不要使用)
1. [女性心梗的典型症状不是胸痛](https://so.toutiao.com/search?keyword=女性心梗的典型症状不是胸痛)
1. [普京下令3年建成审判日军战犯博物馆](https://so.toutiao.com/search?keyword=普京下令3年建成审判日军战犯博物馆)
1. [普通家庭买车选油车还是电车](https://so.toutiao.com/search?keyword=普通家庭买车选油车还是电车)
1. [湖南首例艾滋病病毒感染者现状](https://so.toutiao.com/search?keyword=湖南首例艾滋病病毒感染者现状)
1. [华清宫登台保洁阿姨回应走红](https://so.toutiao.com/search?keyword=华清宫登台保洁阿姨回应走红)
1. [比亚迪高管：中国车市是最好的练兵场](https://so.toutiao.com/search?keyword=比亚迪高管：中国车市是最好的练兵场)
1. [智力1岁女孩妈妈因孩子变得敏感](https://so.toutiao.com/search?keyword=智力1岁女孩妈妈因孩子变得敏感)
1. [金正恩在天津夜游海河](https://so.toutiao.com/search?keyword=金正恩在天津夜游海河)
1. [俄方回应网传英法领导人聊天记录](https://so.toutiao.com/search?keyword=俄方回应网传英法领导人聊天记录)
1. [人形机器兵首次亮相中国航展](https://so.toutiao.com/search?keyword=人形机器兵首次亮相中国航展)
1. [沈晓明或涉机器管招投标腐败](https://so.toutiao.com/search?keyword=沈晓明或涉机器管招投标腐败)
1. [潮汕04年男生在河南许昌开三家金店](https://so.toutiao.com/search?keyword=潮汕04年男生在河南许昌开三家金店)
1. [20年老兵退伍时第一次穿军装回家](https://so.toutiao.com/search?keyword=20年老兵退伍时第一次穿军装回家)
1. [秦陵陪葬墓有新发现](https://so.toutiao.com/search?keyword=秦陵陪葬墓有新发现)
1. [中方喊话胡塞释放被扣押联合国员工](https://so.toutiao.com/search?keyword=中方喊话胡塞释放被扣押联合国员工)
1. [老师带学生做AI短剧8个月做出40部](https://so.toutiao.com/search?keyword=老师带学生做AI短剧8个月做出40部)
1. [将技校纳入高中阶段教育影响几何](https://so.toutiao.com/search?keyword=将技校纳入高中阶段教育影响几何)
1. [俄敦促各国撤离驻乌外交人员](https://so.toutiao.com/search?keyword=俄敦促各国撤离驻乌外交人员)
1. [中国第十家军工巨头成立有何重任](https://so.toutiao.com/search?keyword=中国第十家军工巨头成立有何重任)
1. [许飞比厉娜的身体状况更严重](https://so.toutiao.com/search?keyword=许飞比厉娜的身体状况更严重)
1. [人类最复杂的密码体系或被AI攻破](https://so.toutiao.com/search?keyword=人类最复杂的密码体系或被AI攻破)
1. [车企排队找宁德时代一起做换电](https://so.toutiao.com/search?keyword=车企排队找宁德时代一起做换电)
1. [美国务卿在北约外长会表态有何深意](https://so.toutiao.com/search?keyword=美国务卿在北约外长会表态有何深意)
1. [歼-10CE挂上了神秘导弹](https://so.toutiao.com/search?keyword=歼-10CE挂上了神秘导弹)
1. [国乒对阵新加坡意外遇“苦战”](https://so.toutiao.com/search?keyword=国乒对阵新加坡意外遇“苦战”)
1. [个人刑案如何沦为日本右翼舆论靶子](https://so.toutiao.com/search?keyword=个人刑案如何沦为日本右翼舆论靶子)
1. [俄批评英法领导人有意延长俄乌冲突](https://so.toutiao.com/search?keyword=俄批评英法领导人有意延长俄乌冲突)
1. [德国召见俄大使抗议驻乌使馆受损](https://so.toutiao.com/search?keyword=德国召见俄大使抗议驻乌使馆受损)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Fri Dec 04 2026 17:39:25 GMT+0800 (China Standard Time) -->

1. [贵州四川多地不雅地名改名](https://www.zhihu.com/search?q=%E8%B4%B5%E5%B7%9E%E5%9B%9B%E5%B7%9D%E5%A4%9A%E5%9C%B0%E4%B8%8D%E9%9B%85%E5%9C%B0%E5%90%8D%E6%94%B9%E5%90%8D)
1. [国务院批准成立中国特种化工集团](https://www.zhihu.com/search?q=%E5%9B%BD%E5%8A%A1%E9%99%A2%E6%89%B9%E5%87%86%E6%88%90%E7%AB%8B%E4%B8%AD%E5%9B%BD%E7%89%B9%E7%A7%8D%E5%8C%96%E5%B7%A5%E9%9B%86%E5%9B%A2)
1. [金正恩逛天津提走一袋特产麻花](https://www.zhihu.com/search?q=%E9%87%91%E6%AD%A3%E6%81%A9%E9%80%9B%E5%A4%A9%E6%B4%A5%E6%8F%90%E8%B5%B0%E4%B8%80%E8%A2%8B%E7%89%B9%E4%BA%A7%E9%BA%BB%E8%8A%B1)
1. [巴菲特每天喝5罐可乐](https://www.zhihu.com/search?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%E6%AF%8F%E5%A4%A9%E5%96%9D5%E7%BD%90%E5%8F%AF%E4%B9%90)
1. [MiniMax发布新模型M4](https://www.zhihu.com/search?q=MiniMax%E5%8F%91%E5%B8%83%E6%96%B0%E6%A8%A1%E5%9E%8BM4)
1. [比特币跌破5.3万美元](https://www.zhihu.com/search?q=%E6%AF%94%E7%89%B9%E5%B8%81%E8%B7%8C%E7%A0%B45.3%E4%B8%87%E7%BE%8E%E5%85%83)
1. [美众议院将就永禁中国汽车投票](https://www.zhihu.com/search?q=%E7%BE%8E%E4%BC%97%E8%AE%AE%E9%99%A2%E5%B0%86%E5%B0%B1%E6%B0%B8%E7%A6%81%E4%B8%AD%E5%9B%BD%E6%B1%BD%E8%BD%A6%E6%8A%95%E7%A5%A8)
1. [股神巴菲特去世](https://www.zhihu.com/search?q=%E8%82%A1%E7%A5%9E%E5%B7%B4%E8%8F%B2%E7%89%B9%E5%8E%BB%E4%B8%96)
1. [媒体曝杨兰兰突然认罪](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E6%9B%9D%E6%9D%A8%E5%85%B0%E5%85%B0%E7%AA%81%E7%84%B6%E8%AE%A4%E7%BD%AA)
1. [颜宁团队《Nature》论文遭质疑](https://www.zhihu.com/search?q=%E9%A2%9C%E5%AE%81%E5%9B%A2%E9%98%9F%E3%80%8ANature%E3%80%8B%E8%AE%BA%E6%96%87%E9%81%AD%E8%B4%A8%E7%96%91)
1. [两办发文将探索延长义务教育年限](https://www.zhihu.com/search?q=%E4%B8%A4%E5%8A%9E%E5%8F%91%E6%96%87%E5%B0%86%E6%8E%A2%E7%B4%A2%E5%BB%B6%E9%95%BF%E4%B9%89%E5%8A%A1%E6%95%99%E8%82%B2%E5%B9%B4%E9%99%90)
1. [Anthropic发布格密码学相关论文](https://www.zhihu.com/search?q=Anthropic%E5%8F%91%E5%B8%83%E6%A0%BC%E5%AF%86%E7%A0%81%E5%AD%A6%E7%9B%B8%E5%85%B3%E8%AE%BA%E6%96%87)
1. [奈雪创始人夫妇被传资不抵税](https://www.zhihu.com/search?q=%E5%A5%88%E9%9B%AA%E5%88%9B%E5%A7%8B%E4%BA%BA%E5%A4%AB%E5%A6%87%E8%A2%AB%E4%BC%A0%E8%B5%84%E4%B8%8D%E6%8A%B5%E7%A8%8E)
1. [张展硕400米自由泳破世界纪录](https://www.zhihu.com/search?q=%E5%BC%A0%E5%B1%95%E7%A1%95400%E7%B1%B3%E8%87%AA%E7%94%B1%E6%B3%B3%E7%A0%B4%E4%B8%96%E7%95%8C%E7%BA%AA%E5%BD%95)
1. [曝红果短剧被约谈整改](https://www.zhihu.com/search?q=%E6%9B%9D%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7%E8%A2%AB%E7%BA%A6%E8%B0%88%E6%95%B4%E6%94%B9)
1. [华人团队协作尝试证哥德巴赫猜想](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%9B%A2%E9%98%9F%E5%8D%8F%E4%BD%9C%E5%B0%9D%E8%AF%95%E8%AF%81%E5%93%A5%E5%BE%B7%E5%B7%B4%E8%B5%AB%E7%8C%9C%E6%83%B3)
1. [曝多家槟榔企业暂停原果收购](https://www.zhihu.com/search?q=%E6%9B%9D%E5%A4%9A%E5%AE%B6%E6%A7%9F%E6%A6%94%E4%BC%81%E4%B8%9A%E6%9A%82%E5%81%9C%E5%8E%9F%E6%9E%9C%E6%94%B6%E8%B4%AD)
1. [黄仁勋公开五页声明](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%85%AC%E5%BC%80%E4%BA%94%E9%A1%B5%E5%A3%B0%E6%98%8E)
1. [华为给鸿蒙6万员工加薪](https://www.zhihu.com/search?q=%E5%8D%8E%E4%B8%BA%E7%BB%99%E9%B8%BF%E8%92%996%E4%B8%87%E5%91%98%E5%B7%A5%E5%8A%A0%E8%96%AA)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Fri Dec 04 2026 17:11:39 GMT+0800 (China Standard Time) -->

1. [金正恩逛天津拎走特产麻花、参观乳品公司现场喝牛奶，他首次对华国事访问为何去了天津？](https://www.zhihu.com/question/2111901218402591500)
1. [如何看待美国众议院下周预计将就永久禁止中国汽车进入美国进行投票？这对中国汽车行业会有什么影响？](https://www.zhihu.com/question/2111844258558890800)
1. [如何评价minimax M4登顶国模sota，前端能力比肩opus5.5，算是有力反驳了蒸馏论吗？](https://www.zhihu.com/question/2112081389369806800)
1. [人形机器兵首次亮相中国航展，这是什么？与机器狼协同执行任务，展现了哪些作战能力？背后涉及哪些突破？](https://www.zhihu.com/question/2111748960641738500)
1. [博主称遭谢娜盗图融AI发营业图，谢娜摄影师承认并道歉，你怎么看明星用AI发营业照的行为？](https://www.zhihu.com/question/2111546754600657400)
1. [曾经被称为「纸黄金」的邮票如今转手流通困难，年轻人没兴趣是它失宠的原因吗？](https://www.zhihu.com/question/2111845443449643500)
1. [早教账号让婴儿在零下 5 度雪天做冷空气浴，视频中新生儿衣着单薄，嘴唇冻得发紫，婴儿真能扛住这样冻吗？](https://www.zhihu.com/question/2111523632942007800)
1. [颜宁否认 Nature 论文造假，称是「电生理记录饱和阶段数据处理的常规操作」，如何看待这一回应？](https://www.zhihu.com/question/2112131736037618700)
1. [婆婆在明知泡面过期的情况下给了我一箱泡面，我表面开心收下但是心里不太舒服，可以被理解吗？](https://www.zhihu.com/question/2109658588734026500)
1. [为什么倚天中，张三丰一生心血创出的武功太极拳剑不如九阴中最下乘的武学？](https://www.zhihu.com/question/2000248993305892400)
1. [尼泊尔宣布泥石流灾害中失踪的 3915 人全部遇难，哪些信息值得关注？](https://www.zhihu.com/question/2111769933046608400)
1. [为什么老外的house是独栋，中国的别墅也建成小区的形式?](https://www.zhihu.com/question/1040826990)
1. [怎么看 Qwen4-35B-A3B 正式开源，有什么优势？](https://www.zhihu.com/question/2112150301759256600)
1. [怎么看待媒体曝沙特一海军营地发生意外事故，包括海军总司令在内的多名叙利亚高级军官身亡？](https://www.zhihu.com/question/2111932896898455600)
1. [那威因心血管疾病去世，天冷的时候更容易心梗是真的吗？日常哪些不起眼的信号其实需要重视？](https://www.zhihu.com/question/2111932605226678000)
1. [多个沉寂长达 17 年的比特币地址被激活，这意味着什么？会对加密货币市场产生什么影响？](https://www.zhihu.com/question/2111895248091869400)
1. [演员叶璇称影视行业缺高学历创作者，「没有学数学怎么写《流浪地球》」，有道理吗？这行需要怎样的创作者？](https://www.zhihu.com/question/2108926191084233500)
1. [如何评价《星布谷地》公测？](https://www.zhihu.com/question/2112098795446081500)
1. [《欢迎来龙餐馆》中最打动你的是什么？](https://www.zhihu.com/question/2072806787129009000)
1. [科技部发布智能机器人研发伦理指引，要求机器人标明身份、不得伪装成人，人类可随时关停，如何看待这一规定？](https://www.zhihu.com/question/2111066044882278100)
1. [比特币一度跌破 5.1 万美元，美国国家安全局预警 AI 或威胁加密技术，AI 真的能够攻破比特币吗？](https://www.zhihu.com/question/2111883422478099200)
1. [耿同学回应颜宁论文数据问题，称「身份越特殊，越要说清楚」，事件后续会如何发展？](https://www.zhihu.com/question/2111948118111545000)
1. [如何评价万项在采访中说“我可能要一生都在治愈童年，希望未来更坚强不再害怕”？他从前经历了什么？](https://www.zhihu.com/question/2112093683172501500)
1. [家庭富裕情况下还需要对孩子勤俭吗？](https://www.zhihu.com/question/2108802201825170400)
1. [当孩子想成为电竞选手时，家长应该如何支持和引导？](https://www.zhihu.com/question/2041121264903968300)
1. [董路批评浮嶋敏执念高位逼抢致 U17 国足战术准备不足，这一观点是否合理？](https://www.zhihu.com/question/2111529190994593300)
1. [傅园慧父亲说，爱如果越过边界，就会变成另一种欲望，父母应该如何把握关心与干涉之间的分寸？](https://www.zhihu.com/question/2111402615066063400)
1. [男子称因拒二房东年租从两千暴涨至两万，遭其泼粪围车，这种涨租幅度合理吗？二房东会面临哪些法律处罚？](https://www.zhihu.com/question/2111509353458917400)
1. [孩子把所有钱都充游戏了，中午在学校吃9.9的拼好饭，家长该多给孩子钱吃好点还是不闻不问？](https://www.zhihu.com/question/2100598387557123300)
1. [理性讨论Peyz，Smash，Diable三位年轻的ad选手未来谁的上限更高？](https://www.zhihu.com/question/2111138009106207000)
1. [张水华破个人纪录夺冠后辞职专心跑步，一个多月奖金超 26 万，普通人效仿可行吗？](https://www.zhihu.com/question/2107849582583601000)
1. [怎么看亚马逊、Anthropic、苹果、谷歌、微软、OpenAI 呼吁迁移到NIST后量子密码标准？](https://www.zhihu.com/question/2111808670300364800)
1. [如何评价Minimax 发布的模型 M4？](https://www.zhihu.com/question/2111840738552047400)
1. [巴菲特身家千亿却几十年住在奥马哈的老房子里，他为什么对消费毫无兴趣？](https://www.zhihu.com/question/2111377648815548400)
1. [存在「唱功好，但难听」的人吗？](https://www.zhihu.com/question/2101721417427563500)
1. [如何看待两支华人社区队伍通过AI和公众协作尝试证明哥德巴赫猜想，几乎同时攻克了全体偶数「1+2」?](https://www.zhihu.com/question/2111218798225254000)
1. [AI打破了教授的知识垄断，让大学教授丧失了大部分价值，大学教授这个职业会不会没落？](https://www.zhihu.com/question/2072279665423673000)
1. [RTX5070Ti 跌破万元大关，这个价位是否值得入手？](https://www.zhihu.com/question/2111252385414882300)
1. [学生吐槽知网AI检测将含破折号句子全判为AI，网文作者称不敢用破折号，你觉得AI算是毁了破折号吗？](https://www.zhihu.com/question/2111538088149087700)
1. [魏建军呼吁汽车保持「4 年一换代」节奏避免车型过快贬值，落地有哪些现实难点？](https://www.zhihu.com/question/2111031354259460000)
1. [怎么看 iPhone Duo 内屏持续开裂，维修零件出现短缺，甚至需要同时更换铰链和两块电池？](https://www.zhihu.com/question/2111761501463892200)
1. [莎士比亚为什么能凭一己之力创造众多英文词汇？](https://www.zhihu.com/question/26289502)
1. [12306 新增「请不要为我分配静音车厢」选项，此举能减少乘客因乘车环境不同产生的矛盾吗？](https://www.zhihu.com/question/2111750607044474600)
1. [宇宙里有没有可能存在既不自转也不公转的星球？](https://www.zhihu.com/question/2111149249610175200)
1. [Anthropic IPO最大输家被指为OpenAI，为何OpenAI营收过千亿却融不到200亿美元？](https://www.zhihu.com/question/2111121250416326400)
1. [2627赛季NBA常规赛湖人 129:123 鹈鹕，如何评价这场比赛？](https://www.zhihu.com/question/2111750139534693000)
1. [太空中只能用铅笔，是真的吗？对此你有何了解？](https://www.zhihu.com/question/536253091)
1. [高铁上43元哈根达斯、10元矿泉水成常见选择，2元水却要主动询问才能买到，这合理吗？平价商品为何难买？](https://www.zhihu.com/question/2111781748023620900)
1. [如何看待DeepSeek划分开源AI门槛，设三道防线？此举有哪些考量？](https://www.zhihu.com/question/2111927121010620200)
1. [广电部署微短剧专项治理，2026年内近50万部微短剧下架，为何着重强调降低重生、甜宠、穿越短剧比例？](https://www.zhihu.com/question/2111237642453112000)
1. [张学良退兵关内是“怕死”还是什么原因？](https://www.zhihu.com/question/2108522709856547300)
1. [《功夫女足》在周星驰的作品中可以排到什么梯队？](https://www.zhihu.com/question/2059228082540697300)
1. [如何看待或评价某些家长说的“孩子学不学无所谓，只要健康快乐就行”这句话？](https://www.zhihu.com/question/2111256423682397000)
1. [特种兵每天训练那么严重，会给身体留下后遗症吗？](https://www.zhihu.com/question/2010024709601894400)
1. [除了辅导孩子作业外，你觉得亲子关係中最困难的是什么？](https://www.zhihu.com/question/2109920633719101000)
1. [在外吃饭遇到现任领导你会帮忙结账吗？](https://www.zhihu.com/question/1906369930967900700)
1. [GTA6 为什么要翻译成侠盗猎车手6，不觉得奇怪吗？](https://www.zhihu.com/question/2106459781527618000)
1. [中国古代有哪些著名隐士？](https://www.zhihu.com/question/6188580284)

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
<!-- 最后更新时间 Fri Dec 04 2026 18:20:26 GMT+0800 (China Standard Time) -->

1. [总书记讲述包拯著诗明志故事的深意](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E8%AE%B2%E8%BF%B0%E5%8C%85%E6%8B%AF%E8%91%97%E8%AF%97%E6%98%8E%E5%BF%97%E6%95%85%E4%BA%8B%E7%9A%84%E6%B7%B1%E6%84%8F%23&Refer=new_time)
1. [老板想7000块挖李佳琦](https://s.weibo.com//weibo?q=%E8%80%81%E6%9D%BF%E6%83%B37000%E5%9D%97%E6%8C%96%E6%9D%8E%E4%BD%B3%E7%90%A6&t=31&band_rank=1&Refer=top)
1. [加油时不要让一次加满](https://s.weibo.com//weibo?q=%23%E5%8A%A0%E6%B2%B9%E6%97%B6%E4%B8%8D%E8%A6%81%E8%AE%A9%E4%B8%80%E6%AC%A1%E5%8A%A0%E6%BB%A1%23&t=31&band_rank=2&Refer=top)
1. [良法善治](https://s.weibo.com//weibo?q=%E8%89%AF%E6%B3%95%E5%96%84%E6%B2%BB&t=31&band_rank=3&Refer=top)
1. [A股调整原因只有5个字](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E8%B0%83%E6%95%B4%E5%8E%9F%E5%9B%A0%E5%8F%AA%E6%9C%895%E4%B8%AA%E5%AD%97%23&t=31&band_rank=4&Refer=top)
1. [FSD 推送](https://s.weibo.com//weibo?q=FSD%20%E6%8E%A8%E9%80%81&t=31&band_rank=5&Refer=top)
1. [九尾自愿签署不代表法院全额支持](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E5%B0%BE%E8%87%AA%E6%84%BF%E7%AD%BE%E7%BD%B2%E4%B8%8D%E4%BB%A3%E8%A1%A8%E6%B3%95%E9%99%A2%E5%85%A8%E9%A2%9D%E6%94%AF%E6%8C%81%23&t=31&band_rank=6&Refer=top)
1. [蔡天凤案警员听到裁决后落泪](https://s.weibo.com//weibo?q=%23%E8%94%A1%E5%A4%A9%E5%87%A4%E6%A1%88%E8%AD%A6%E5%91%98%E5%90%AC%E5%88%B0%E8%A3%81%E5%86%B3%E5%90%8E%E8%90%BD%E6%B3%AA%23&t=31&band_rank=7&Refer=top)
1. [张萌爸爸听到马天宇的语音很开心](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%88%B8%E7%88%B8%E5%90%AC%E5%88%B0%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%9A%84%E8%AF%AD%E9%9F%B3%E5%BE%88%E5%BC%80%E5%BF%83%23&t=31&band_rank=8&Refer=top)
1. [第一次见面他问生理期](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%AC%A1%E8%A7%81%E9%9D%A2%E4%BB%96%E9%97%AE%E7%94%9F%E7%90%86%E6%9C%9F&t=31&band_rank=9&Refer=top)
1. [两京十五日豆瓣分型](https://s.weibo.com//weibo?q=%23%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E8%B1%86%E7%93%A3%E5%88%86%E5%9E%8B%23&t=31&band_rank=10&Refer=top)
1. [曝艺人杂志分成比例这么高](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%89%BA%E4%BA%BA%E6%9D%82%E5%BF%97%E5%88%86%E6%88%90%E6%AF%94%E4%BE%8B%E8%BF%99%E4%B9%88%E9%AB%98%23&t=31&band_rank=11&Refer=top)
1. [美发夫妻月入一万供儿读二本](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%8F%91%E5%A4%AB%E5%A6%BB%E6%9C%88%E5%85%A5%E4%B8%80%E4%B8%87%E4%BE%9B%E5%84%BF%E8%AF%BB%E4%BA%8C%E6%9C%AC&t=31&band_rank=12&Refer=top)
1. [曝青稚与前女友新合照](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9D%92%E7%A8%9A%E4%B8%8E%E5%89%8D%E5%A5%B3%E5%8F%8B%E6%96%B0%E5%90%88%E7%85%A7%23&t=31&band_rank=13&Refer=top)
1. [黎姿改名](https://s.weibo.com//weibo?q=%23%E9%BB%8E%E5%A7%BF%E6%94%B9%E5%90%8D%23&t=31&band_rank=14&Refer=top)
1. [张凌赫丞磊合作女主全重复了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E4%B8%9E%E7%A3%8A%E5%90%88%E4%BD%9C%E5%A5%B3%E4%B8%BB%E5%85%A8%E9%87%8D%E5%A4%8D%E4%BA%86%23&t=31&band_rank=15&Refer=top)
1. [曝艺人杂志分成款960万](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%89%BA%E4%BA%BA%E6%9D%82%E5%BF%97%E5%88%86%E6%88%90%E6%AC%BE960%E4%B8%87%23&t=31&band_rank=16&Refer=top)
1. [无畏直播](https://s.weibo.com//weibo?q=%E6%97%A0%E7%95%8F%E7%9B%B4%E6%92%AD&t=31&band_rank=17&Refer=top)
1. [黄金这是咋了](https://s.weibo.com//weibo?q=%23%E9%BB%84%E9%87%91%E8%BF%99%E6%98%AF%E5%92%8B%E4%BA%86%23&t=31&band_rank=18&Refer=top)
1. [娜扎这一段比AI还美](https://s.weibo.com//weibo?q=%23%E5%A8%9C%E6%89%8E%E8%BF%99%E4%B8%80%E6%AE%B5%E6%AF%94AI%E8%BF%98%E7%BE%8E%23&t=31&band_rank=19&Refer=top)
1. [孙颖莎称德国队混双有很大挑战](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E7%A7%B0%E5%BE%B7%E5%9B%BD%E9%98%9F%E6%B7%B7%E5%8F%8C%E6%9C%89%E5%BE%88%E5%A4%A7%E6%8C%91%E6%88%98%23&t=31&band_rank=20&Refer=top)
1. [王一博换兰博基尼赛车](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%8D%A2%E5%85%B0%E5%8D%9A%E5%9F%BA%E5%B0%BC%E8%B5%9B%E8%BD%A6%23&t=31&band_rank=21&Refer=top)
1. [曝张萌文吉儿去波密前吵过架](https://s.weibo.com//weibo?q=%E6%9B%9D%E5%BC%A0%E8%90%8C%E6%96%87%E5%90%89%E5%84%BF%E5%8E%BB%E6%B3%A2%E5%AF%86%E5%89%8D%E5%90%B5%E8%BF%87%E6%9E%B6&t=31&band_rank=22&Refer=top)
1. [刘雅瑟疑似暗讽后会友期](https://s.weibo.com//weibo?q=%23%E5%88%98%E9%9B%85%E7%91%9F%E7%96%91%E4%BC%BC%E6%9A%97%E8%AE%BD%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%23&t=31&band_rank=23&Refer=top)
1. [黎姿 冠夫姓](https://s.weibo.com//weibo?q=%E9%BB%8E%E5%A7%BF%20%E5%86%A0%E5%A4%AB%E5%A7%93&t=31&band_rank=24&Refer=top)
1. [曝无畏九尾一诺春季赛休息](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%97%A0%E7%95%8F%E4%B9%9D%E5%B0%BE%E4%B8%80%E8%AF%BA%E6%98%A5%E5%AD%A3%E8%B5%9B%E4%BC%91%E6%81%AF%23&t=31&band_rank=25&Refer=top)
1. [24岁独居女主播遇害时间成谜](https://s.weibo.com//weibo?q=%2324%E5%B2%81%E7%8B%AC%E5%B1%85%E5%A5%B3%E4%B8%BB%E6%92%AD%E9%81%87%E5%AE%B3%E6%97%B6%E9%97%B4%E6%88%90%E8%B0%9C%23&t=31&band_rank=26&Refer=top)
1. [24岁独居女生被入室杀害遗体已安葬](https://s.weibo.com//weibo?q=%2324%E5%B2%81%E7%8B%AC%E5%B1%85%E5%A5%B3%E7%94%9F%E8%A2%AB%E5%85%A5%E5%AE%A4%E6%9D%80%E5%AE%B3%E9%81%97%E4%BD%93%E5%B7%B2%E5%AE%89%E8%91%AC%23&t=31&band_rank=27&Refer=top)
1. [压力大的时候看看听证会的黄仁勋](https://s.weibo.com//weibo?q=%23%E5%8E%8B%E5%8A%9B%E5%A4%A7%E7%9A%84%E6%97%B6%E5%80%99%E7%9C%8B%E7%9C%8B%E5%90%AC%E8%AF%81%E4%BC%9A%E7%9A%84%E9%BB%84%E4%BB%81%E5%8B%8B%23&t=31&band_rank=28&Refer=top)
1. [八一飞行表演队完成适应性飞行训练](https://s.weibo.com//weibo?q=%23%E5%85%AB%E4%B8%80%E9%A3%9E%E8%A1%8C%E8%A1%A8%E6%BC%94%E9%98%9F%E5%AE%8C%E6%88%90%E9%80%82%E5%BA%94%E6%80%A7%E9%A3%9E%E8%A1%8C%E8%AE%AD%E7%BB%83%23&t=31&band_rank=29&Refer=top)
1. [深圳程序员被骂扫兴返程离婚](https://s.weibo.com//weibo?q=%E6%B7%B1%E5%9C%B3%E7%A8%8B%E5%BA%8F%E5%91%98%E8%A2%AB%E9%AA%82%E6%89%AB%E5%85%B4%E8%BF%94%E7%A8%8B%E7%A6%BB%E5%A9%9A&t=31&band_rank=30&Refer=top)
1. [花少8好照片都是被夸出来的](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E5%B0%918%E5%A5%BD%E7%85%A7%E7%89%87%E9%83%BD%E6%98%AF%E8%A2%AB%E5%A4%B8%E5%87%BA%E6%9D%A5%E7%9A%84%23&t=31&band_rank=31&Refer=top)
1. [俄罗斯一核中心发生严重意外](https://s.weibo.com//weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E4%B8%80%E6%A0%B8%E4%B8%AD%E5%BF%83%E5%8F%91%E7%94%9F%E4%B8%A5%E9%87%8D%E6%84%8F%E5%A4%96%23&t=31&band_rank=32&Refer=top)
1. [文吉儿背景](https://s.weibo.com//weibo?q=%E6%96%87%E5%90%89%E5%84%BF%E8%83%8C%E6%99%AF&t=31&band_rank=33&Refer=top)
1. [到底谁这么恨Angelababy](https://s.weibo.com//weibo?q=%23%E5%88%B0%E5%BA%95%E8%B0%81%E8%BF%99%E4%B9%88%E6%81%A8Angelababy%23&t=31&band_rank=34&Refer=top)
1. [无畏回应休息](https://s.weibo.com//weibo?q=%23%E6%97%A0%E7%95%8F%E5%9B%9E%E5%BA%94%E4%BC%91%E6%81%AF%23&t=31&band_rank=35&Refer=top)
1. [都以为他第一天入职](https://s.weibo.com//weibo?q=%23%E9%83%BD%E4%BB%A5%E4%B8%BA%E4%BB%96%E7%AC%AC%E4%B8%80%E5%A4%A9%E5%85%A5%E8%81%8C%23&t=31&band_rank=36&Refer=top)
1. [罗小黑战记](https://s.weibo.com//weibo?q=%E7%BD%97%E5%B0%8F%E9%BB%91%E6%88%98%E8%AE%B0&t=31&band_rank=37&Refer=top)
1. [黄仁勋也是能绷](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E4%B9%9F%E6%98%AF%E8%83%BD%E7%BB%B7%23&t=31&band_rank=38&Refer=top)
1. [退货 商家赚高额运费](https://s.weibo.com//weibo?q=%E9%80%80%E8%B4%A7%20%E5%95%86%E5%AE%B6%E8%B5%9A%E9%AB%98%E9%A2%9D%E8%BF%90%E8%B4%B9&t=31&band_rank=39&Refer=top)
1. [黄仁勋频现无语表情包](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E9%A2%91%E7%8E%B0%E6%97%A0%E8%AF%AD%E8%A1%A8%E6%83%85%E5%8C%85%23&t=31&band_rank=40&Refer=top)
1. [无畏会和九尾整一下节目](https://s.weibo.com//weibo?q=%23%E6%97%A0%E7%95%8F%E4%BC%9A%E5%92%8C%E4%B9%9D%E5%B0%BE%E6%95%B4%E4%B8%80%E4%B8%8B%E8%8A%82%E7%9B%AE%23&t=31&band_rank=41&Refer=top)
1. [顺丰回应被暂停军采资格](https://s.weibo.com//weibo?q=%E9%A1%BA%E4%B8%B0%E5%9B%9E%E5%BA%94%E8%A2%AB%E6%9A%82%E5%81%9C%E5%86%9B%E9%87%87%E8%B5%84%E6%A0%BC&t=31&band_rank=42&Refer=top)
1. [初代跑男只有杨颖没有综艺和拍戏了](https://s.weibo.com//weibo?q=%23%E5%88%9D%E4%BB%A3%E8%B7%91%E7%94%B7%E5%8F%AA%E6%9C%89%E6%9D%A8%E9%A2%96%E6%B2%A1%E6%9C%89%E7%BB%BC%E8%89%BA%E5%92%8C%E6%8B%8D%E6%88%8F%E4%BA%86%23&t=31&band_rank=43&Refer=top)
1. [九阳股份否认收购腾讯阿里](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E9%98%B3%E8%82%A1%E4%BB%BD%E5%90%A6%E8%AE%A4%E6%94%B6%E8%B4%AD%E8%85%BE%E8%AE%AF%E9%98%BF%E9%87%8C%23&t=31&band_rank=44&Refer=top)
1. [张云龙提醒虞书欣讲话注意](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E4%BA%91%E9%BE%99%E6%8F%90%E9%86%92%E8%99%9E%E4%B9%A6%E6%AC%A3%E8%AE%B2%E8%AF%9D%E6%B3%A8%E6%84%8F%23&t=31&band_rank=45&Refer=top)
1. [Angelababy白鹿宋雨琦跑男出勤率](https://s.weibo.com//weibo?q=%23Angelababy%E7%99%BD%E9%B9%BF%E5%AE%8B%E9%9B%A8%E7%90%A6%E8%B7%91%E7%94%B7%E5%87%BA%E5%8B%A4%E7%8E%87%23&t=31&band_rank=46&Refer=top)
1. [没人再说电车充电慢了](https://s.weibo.com//weibo?q=%23%E6%B2%A1%E4%BA%BA%E5%86%8D%E8%AF%B4%E7%94%B5%E8%BD%A6%E5%85%85%E7%94%B5%E6%85%A2%E4%BA%86%23&t=31&band_rank=47&Refer=top)
1. [今年爱奇艺的五部破万剧豆瓣分数](https://s.weibo.com//weibo?q=%23%E4%BB%8A%E5%B9%B4%E7%88%B1%E5%A5%87%E8%89%BA%E7%9A%84%E4%BA%94%E9%83%A8%E7%A0%B4%E4%B8%87%E5%89%A7%E8%B1%86%E7%93%A3%E5%88%86%E6%95%B0%23&t=31&band_rank=48&Refer=top)
1. [黄仁勋称脱钩将失去中国市场](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A7%B0%E8%84%B1%E9%92%A9%E5%B0%86%E5%A4%B1%E5%8E%BB%E4%B8%AD%E5%9B%BD%E5%B8%82%E5%9C%BA%23&t=31&band_rank=49&Refer=top)
1. [你的城市飞雪了吗](https://s.weibo.com//weibo?q=%23%E4%BD%A0%E7%9A%84%E5%9F%8E%E5%B8%82%E9%A3%9E%E9%9B%AA%E4%BA%86%E5%90%97%23&t=31&band_rank=50&Refer=top)
1. [总书记常念的县委书记](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%B8%B8%E5%BF%B5%E7%9A%84%E5%8E%BF%E5%A7%94%E4%B9%A6%E8%AE%B0%23&Refer=new_time)
1. [后会友期 变质](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E5%8F%98%E8%B4%A8&t=31&band_rank=1&Refer=top)
1. [顾居居晒青稚白小纯夏决数据](https://s.weibo.com//weibo?q=%E9%A1%BE%E5%B1%85%E5%B1%85%E6%99%92%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A4%8F%E5%86%B3%E6%95%B0%E6%8D%AE&t=31&band_rank=2&Refer=top)
1. [法润青春宪在启程](https://s.weibo.com//weibo?q=%E6%B3%95%E6%B6%A6%E9%9D%92%E6%98%A5%E5%AE%AA%E5%9C%A8%E5%90%AF%E7%A8%8B&t=31&band_rank=3&Refer=top)
1. [红楼梦的小戏骨们就这样暴力长开](https://s.weibo.com//weibo?q=%23%E7%BA%A2%E6%A5%BC%E6%A2%A6%E7%9A%84%E5%B0%8F%E6%88%8F%E9%AA%A8%E4%BB%AC%E5%B0%B1%E8%BF%99%E6%A0%B7%E6%9A%B4%E5%8A%9B%E9%95%BF%E5%BC%80%23&t=31&band_rank=4&Refer=top)
1. [Viper与BLG的约定](https://s.weibo.com//weibo?q=%23Viper%E4%B8%8EBLG%E7%9A%84%E7%BA%A6%E5%AE%9A%23&t=31&band_rank=5&Refer=top)
1. [中戏演员说600一天没法接](https://s.weibo.com//weibo?q=%E4%B8%AD%E6%88%8F%E6%BC%94%E5%91%98%E8%AF%B4600%E4%B8%80%E5%A4%A9%E6%B2%A1%E6%B3%95%E6%8E%A5&t=31&band_rank=6&Refer=top)
1. [爱情公寓AI短片作者向娄艺潇道歉](https://s.weibo.com//weibo?q=%23%E7%88%B1%E6%83%85%E5%85%AC%E5%AF%93AI%E7%9F%AD%E7%89%87%E4%BD%9C%E8%80%85%E5%90%91%E5%A8%84%E8%89%BA%E6%BD%87%E9%81%93%E6%AD%89%23&t=31&band_rank=7&Refer=top)
1. [奶茶大战又要来了吗](https://s.weibo.com//weibo?q=%23%E5%A5%B6%E8%8C%B6%E5%A4%A7%E6%88%98%E5%8F%88%E8%A6%81%E6%9D%A5%E4%BA%86%E5%90%97%23&t=31&band_rank=8&Refer=top)
1. [GTA6被曝涉台错误标识后仍未修改](https://s.weibo.com//weibo?q=%23GTA6%E8%A2%AB%E6%9B%9D%E6%B6%89%E5%8F%B0%E9%94%99%E8%AF%AF%E6%A0%87%E8%AF%86%E5%90%8E%E4%BB%8D%E6%9C%AA%E4%BF%AE%E6%94%B9%23&t=31&band_rank=9&Refer=top)
1. [睡前9分钟修复皮质醇快速入睡](https://s.weibo.com//weibo?q=%23%E7%9D%A1%E5%89%8D9%E5%88%86%E9%92%9F%E4%BF%AE%E5%A4%8D%E7%9A%AE%E8%B4%A8%E9%86%87%E5%BF%AB%E9%80%9F%E5%85%A5%E7%9D%A1%23&t=31&band_rank=10&Refer=top)
1. [那威去世](https://s.weibo.com//weibo?q=%23%E9%82%A3%E5%A8%81%E5%8E%BB%E4%B8%96%23&t=31&band_rank=11&Refer=top)
1. [金价翻盘了](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7%E7%BF%BB%E7%9B%98%E4%BA%86%23&t=31&band_rank=12&Refer=top)
1. [杨洋拍完吻戏为啥擦嘴](https://s.weibo.com//weibo?q=%E6%9D%A8%E6%B4%8B%E6%8B%8D%E5%AE%8C%E5%90%BB%E6%88%8F%E4%B8%BA%E5%95%A5%E6%93%A6%E5%98%B4&t=31&band_rank=13&Refer=top)
1. [世界泳联回应张展硕夺冠](https://s.weibo.com//weibo?q=%23%E4%B8%96%E7%95%8C%E6%B3%B3%E8%81%94%E5%9B%9E%E5%BA%94%E5%BC%A0%E5%B1%95%E7%A1%95%E5%A4%BA%E5%86%A0%23&t=31&band_rank=14&Refer=top)
1. [日右翼去中国使馆闹事东京难辞其咎](https://s.weibo.com//weibo?q=%23%E6%97%A5%E5%8F%B3%E7%BF%BC%E5%8E%BB%E4%B8%AD%E5%9B%BD%E4%BD%BF%E9%A6%86%E9%97%B9%E4%BA%8B%E4%B8%9C%E4%BA%AC%E9%9A%BE%E8%BE%9E%E5%85%B6%E5%92%8E%23&t=31&band_rank=15&Refer=top)
1. [我国癌症从感染型向生活型转变](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E7%99%8C%E7%97%87%E4%BB%8E%E6%84%9F%E6%9F%93%E5%9E%8B%E5%90%91%E7%94%9F%E6%B4%BB%E5%9E%8B%E8%BD%AC%E5%8F%98%23&t=31&band_rank=16&Refer=top)
1. [GTA6把台湾地区旗帜混进主权国家](https://s.weibo.com//weibo?q=%23GTA6%E6%8A%8A%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E6%97%97%E5%B8%9C%E6%B7%B7%E8%BF%9B%E4%B8%BB%E6%9D%83%E5%9B%BD%E5%AE%B6%23&t=31&band_rank=17&Refer=top)
1. [任正非感谢特朗普](https://s.weibo.com//weibo?q=%E4%BB%BB%E6%AD%A3%E9%9D%9E%E6%84%9F%E8%B0%A2%E7%89%B9%E6%9C%97%E6%99%AE&t=31&band_rank=18&Refer=top)
1. [斯诺克英锦赛丁俊晖vs吴宜泽](https://s.weibo.com//weibo?q=%E6%96%AF%E8%AF%BA%E5%85%8B%E8%8B%B1%E9%94%A6%E8%B5%9B%E4%B8%81%E4%BF%8A%E6%99%96vs%E5%90%B4%E5%AE%9C%E6%B3%BD&t=31&band_rank=19&Refer=top)
1. [没想到是我们冤枉了许飞](https://s.weibo.com//weibo?q=%23%E6%B2%A1%E6%83%B3%E5%88%B0%E6%98%AF%E6%88%91%E4%BB%AC%E5%86%A4%E6%9E%89%E4%BA%86%E8%AE%B8%E9%A3%9E%23&t=31&band_rank=20&Refer=top)
1. [文吉儿王子璇有两个三万](https://s.weibo.com//weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E7%8E%8B%E5%AD%90%E7%92%87%E6%9C%89%E4%B8%A4%E4%B8%AA%E4%B8%89%E4%B8%87%23&t=31&band_rank=21&Refer=top)
1. [女子躲衣柜听到婆婆挑拨离间女儿](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%BA%B2%E8%A1%A3%E6%9F%9C%E5%90%AC%E5%88%B0%E5%A9%86%E5%A9%86%E6%8C%91%E6%8B%A8%E7%A6%BB%E9%97%B4%E5%A5%B3%E5%84%BF%23&t=31&band_rank=22&Refer=top)
1. [早期白小纯](https://s.weibo.com//weibo?q=%23%E6%97%A9%E6%9C%9F%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=23&Refer=top)
1. [微信都适配了 抖音呢](https://s.weibo.com//weibo?q=%E5%BE%AE%E4%BF%A1%E9%83%BD%E9%80%82%E9%85%8D%E4%BA%86%20%E6%8A%96%E9%9F%B3%E5%91%A2&t=31&band_rank=24&Refer=top)
1. [厉娜舆论反转](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E8%88%86%E8%AE%BA%E5%8F%8D%E8%BD%AC&t=31&band_rank=25&Refer=top)
1. [微信iPhoneDuo适配](https://s.weibo.com//weibo?q=%23%E5%BE%AE%E4%BF%A1iPhoneDuo%E9%80%82%E9%85%8D%23&t=31&band_rank=26&Refer=top)
1. [巴菲特语录](https://s.weibo.com//weibo?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%E8%AF%AD%E5%BD%95&t=31&band_rank=27&Refer=top)
1. [文吉儿唯一的镜头](https://s.weibo.com//weibo?q=%E6%96%87%E5%90%89%E5%84%BF%E5%94%AF%E4%B8%80%E7%9A%84%E9%95%9C%E5%A4%B4&t=31&band_rank=28&Refer=top)
1. [花海发怒了](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E6%B5%B7%E5%8F%91%E6%80%92%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [马斯克称比特币暂时安全](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E7%A7%B0%E6%AF%94%E7%89%B9%E5%B8%81%E6%9A%82%E6%97%B6%E5%AE%89%E5%85%A8%23&t=31&band_rank=30&Refer=top)
1. [18周肝脏宫外孕母子双亡](https://s.weibo.com//weibo?q=18%E5%91%A8%E8%82%9D%E8%84%8F%E5%AE%AB%E5%A4%96%E5%AD%95%E6%AF%8D%E5%AD%90%E5%8F%8C%E4%BA%A1&t=31&band_rank=31&Refer=top)
1. [suk说不用担心不用管我](https://s.weibo.com//weibo?q=%23suk%E8%AF%B4%E4%B8%8D%E7%94%A8%E6%8B%85%E5%BF%83%E4%B8%8D%E7%94%A8%E7%AE%A1%E6%88%91%23&t=31&band_rank=32&Refer=top)
1. [站姐因jayjay恋情曝光出车祸](https://s.weibo.com//weibo?q=%E7%AB%99%E5%A7%90%E5%9B%A0jayjay%E6%81%8B%E6%83%85%E6%9B%9D%E5%85%89%E5%87%BA%E8%BD%A6%E7%A5%B8&t=31&band_rank=33&Refer=top)
1. [杨洋个体户还是吃亏啊](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E6%B4%8B%E4%B8%AA%E4%BD%93%E6%88%B7%E8%BF%98%E6%98%AF%E5%90%83%E4%BA%8F%E5%95%8A%23&t=31&band_rank=34&Refer=top)
1. [张凌赫张婧仪 小船三年又三年](https://s.weibo.com//weibo?q=%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%BC%A0%E5%A9%A7%E4%BB%AA%20%E5%B0%8F%E8%88%B9%E4%B8%89%E5%B9%B4%E5%8F%88%E4%B8%89%E5%B9%B4&t=31&band_rank=35&Refer=top)
1. [马克龙称要把俄罗斯赶回草原](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%85%8B%E9%BE%99%E7%A7%B0%E8%A6%81%E6%8A%8A%E4%BF%84%E7%BD%97%E6%96%AF%E8%B5%B6%E5%9B%9E%E8%8D%89%E5%8E%9F%23&t=31&band_rank=36&Refer=top)
1. [金正恩参观天津随行人员一路记笔记](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%8F%82%E8%A7%82%E5%A4%A9%E6%B4%A5%E9%9A%8F%E8%A1%8C%E4%BA%BA%E5%91%98%E4%B8%80%E8%B7%AF%E8%AE%B0%E7%AC%94%E8%AE%B0%23&t=31&band_rank=37&Refer=top)
1. [Viper称家人比钱和成绩重要](https://s.weibo.com//weibo?q=Viper%E7%A7%B0%E5%AE%B6%E4%BA%BA%E6%AF%94%E9%92%B1%E5%92%8C%E6%88%90%E7%BB%A9%E9%87%8D%E8%A6%81&t=31&band_rank=38&Refer=top)
1. [班主任22点后的电话一定得接](https://s.weibo.com//weibo?q=%E7%8F%AD%E4%B8%BB%E4%BB%BB22%E7%82%B9%E5%90%8E%E7%9A%84%E7%94%B5%E8%AF%9D%E4%B8%80%E5%AE%9A%E5%BE%97%E6%8E%A5&t=31&band_rank=39&Refer=top)
1. [曝权志龙录祝福视频开价500万](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9D%83%E5%BF%97%E9%BE%99%E5%BD%95%E7%A5%9D%E7%A6%8F%E8%A7%86%E9%A2%91%E5%BC%80%E4%BB%B7500%E4%B8%87%23&t=31&band_rank=40&Refer=top)
1. [这盆像泡沫一样的东西是活的](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%9B%86%E5%83%8F%E6%B3%A1%E6%B2%AB%E4%B8%80%E6%A0%B7%E7%9A%84%E4%B8%9C%E8%A5%BF%E6%98%AF%E6%B4%BB%E7%9A%84%23&t=31&band_rank=41&Refer=top)
1. [母亲看短剧2年花22万](https://s.weibo.com//weibo?q=%E6%AF%8D%E4%BA%B2%E7%9C%8B%E7%9F%AD%E5%89%A72%E5%B9%B4%E8%8A%B122%E4%B8%87&t=31&band_rank=42&Refer=top)
1. [智元机器人最新估值超600亿](https://s.weibo.com//weibo?q=%23%E6%99%BA%E5%85%83%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%9C%80%E6%96%B0%E4%BC%B0%E5%80%BC%E8%B6%85600%E4%BA%BF%23&t=31&band_rank=43&Refer=top)
1. [那威1996年开讲五子棋](https://s.weibo.com//weibo?q=%E9%82%A3%E5%A8%811996%E5%B9%B4%E5%BC%80%E8%AE%B2%E4%BA%94%E5%AD%90%E6%A3%8B&t=31&band_rank=44&Refer=top)
1. [杨幂唯一尖叫年度演员](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E5%B9%82%E5%94%AF%E4%B8%80%E5%B0%96%E5%8F%AB%E5%B9%B4%E5%BA%A6%E6%BC%94%E5%91%98%23&t=31&band_rank=45&Refer=top)
1. [狗狗从狗肉车死里逃生后创伤应激](https://s.weibo.com//weibo?q=%23%E7%8B%97%E7%8B%97%E4%BB%8E%E7%8B%97%E8%82%89%E8%BD%A6%E6%AD%BB%E9%87%8C%E9%80%83%E7%94%9F%E5%90%8E%E5%88%9B%E4%BC%A4%E5%BA%94%E6%BF%80%23&t=31&band_rank=46&Refer=top)
1. [张真源被曝录全女综艺](https://s.weibo.com//weibo?q=%E5%BC%A0%E7%9C%9F%E6%BA%90%E8%A2%AB%E6%9B%9D%E5%BD%95%E5%85%A8%E5%A5%B3%E7%BB%BC%E8%89%BA&t=31&band_rank=47&Refer=top)
1. [南方冬天夏天随机播放](https://s.weibo.com//weibo?q=%23%E5%8D%97%E6%96%B9%E5%86%AC%E5%A4%A9%E5%A4%8F%E5%A4%A9%E9%9A%8F%E6%9C%BA%E6%92%AD%E6%94%BE%23&t=31&band_rank=48&Refer=top)
1. [曝尖叫之夜剧王](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%B0%96%E5%8F%AB%E4%B9%8B%E5%A4%9C%E5%89%A7%E7%8E%8B%23&t=31&band_rank=49&Refer=top)
1. [教师轮岗学区房还买吗](https://s.weibo.com//weibo?q=%E6%95%99%E5%B8%88%E8%BD%AE%E5%B2%97%E5%AD%A6%E5%8C%BA%E6%88%BF%E8%BF%98%E4%B9%B0%E5%90%97&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
