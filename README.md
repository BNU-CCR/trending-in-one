# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-27 00:27:32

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
<!-- 最后更新时间 Sat Dec 26 2026 23:12:26 GMT+0800 (China Standard Time) -->

1. [大批美军机飞抵古巴附近的佛州](https://so.toutiao.com/search?keyword=大批美军机飞抵古巴附近的佛州)
1. [超市39.9元一斤卤牛腱子竟是纯猪肉](https://so.toutiao.com/search?keyword=超市39.9元一斤卤牛腱子竟是纯猪肉)
1. [2026年这些纪录被刷新](https://so.toutiao.com/search?keyword=2026年这些纪录被刷新)
1. [楼上楼下因噪音纠纷3年报警250多次](https://so.toutiao.com/search?keyword=楼上楼下因噪音纠纷3年报警250多次)
1. [河南一服装厂卖平价羽绒服爆火](https://so.toutiao.com/search?keyword=河南一服装厂卖平价羽绒服爆火)
1. [“焚书”训AI美国公司遭抵制](https://so.toutiao.com/search?keyword=“焚书”训AI美国公司遭抵制)
1. [日本同意多承担超50%驻日美军经费](https://so.toutiao.com/search?keyword=日本同意多承担超50%驻日美军经费)
1. [台评论员：大陆可用稀土反制美国](https://so.toutiao.com/search?keyword=台评论员：大陆可用稀土反制美国)
1. [阿斯麦CEO：出口管制挡不住中国研发](https://so.toutiao.com/search?keyword=阿斯麦CEO：出口管制挡不住中国研发)
1. [瘫痪女子借助外骨骼站了起来](https://so.toutiao.com/search?keyword=瘫痪女子借助外骨骼站了起来)
1. [专家辟谣2027是无春年不宜婚嫁](https://so.toutiao.com/search?keyword=专家辟谣2027是无春年不宜婚嫁)
1. [22岁乡镇女教师厕所烧炭身亡](https://so.toutiao.com/search?keyword=22岁乡镇女教师厕所烧炭身亡)
1. [新一波升温要来了](https://so.toutiao.com/search?keyword=新一波升温要来了)
1. [李敏毛新宇等赴毛主席纪念堂缅怀](https://so.toutiao.com/search?keyword=李敏毛新宇等赴毛主席纪念堂缅怀)
1. [罗富强：芯片战背后是美国国会抢权](https://so.toutiao.com/search?keyword=罗富强：芯片战背后是美国国会抢权)
1. [中纪委：打虎力度不减震慑常在](https://so.toutiao.com/search?keyword=中纪委：打虎力度不减震慑常在)
1. [台评论员：高市触碰大陆底线](https://so.toutiao.com/search?keyword=台评论员：高市触碰大陆底线)
1. [美芯片封锁再升级 欧日为何先翻脸](https://so.toutiao.com/search?keyword=美芯片封锁再升级%20欧日为何先翻脸)
1. [父母为让孩子早点入睡在黑暗中装睡](https://so.toutiao.com/search?keyword=父母为让孩子早点入睡在黑暗中装睡)
1. [辛芷蕾说小时候不想活过40](https://so.toutiao.com/search?keyword=辛芷蕾说小时候不想活过40)
1. [中国AI公司拒绝向Anthropic授权](https://so.toutiao.com/search?keyword=中国AI公司拒绝向Anthropic授权)
1. [伊朗再现定点暗杀 冲突退回灰色地带](https://so.toutiao.com/search?keyword=伊朗再现定点暗杀%20冲突退回灰色地带)
1. [金饰价逼近1100元](https://so.toutiao.com/search?keyword=金饰价逼近1100元)
1. [中国公司为何接连出手反制Anthropic](https://so.toutiao.com/search?keyword=中国公司为何接连出手反制Anthropic)
1. [北京地铁22号线开通跨省通勤有何变化](https://so.toutiao.com/search?keyword=北京地铁22号线开通跨省通勤有何变化)
1. [豆包反复提醒男子就医查出颅内出血](https://so.toutiao.com/search?keyword=豆包反复提醒男子就医查出颅内出血)
1. [2027年日历和2021年一模一样](https://so.toutiao.com/search?keyword=2027年日历和2021年一模一样)
1. [电动车闯红灯被撞骑车人全责](https://so.toutiao.com/search?keyword=电动车闯红灯被撞骑车人全责)
1. [OpenAI与Anthropic撕掉普惠面具](https://so.toutiao.com/search?keyword=OpenAI与Anthropic撕掉普惠面具)
1. [1964年巴西九人案道歉为何迟到62年](https://so.toutiao.com/search?keyword=1964年巴西九人案道歉为何迟到62年)
1. [常吃这些食物或可实现减脂降糖护肝](https://so.toutiao.com/search?keyword=常吃这些食物或可实现减脂降糖护肝)
1. [妈妈被女儿当众说丑崩溃](https://so.toutiao.com/search?keyword=妈妈被女儿当众说丑崩溃)
1. [哈尔滨冰雪大世界迪士尼区域正式启动](https://so.toutiao.com/search?keyword=哈尔滨冰雪大世界迪士尼区域正式启动)
1. [伊拉克真主旅预警远离美国使馆](https://so.toutiao.com/search?keyword=伊拉克真主旅预警远离美国使馆)
1. [中纪委：严防年底突击花钱](https://so.toutiao.com/search?keyword=中纪委：严防年底突击花钱)
1. [以色列为何要调查内塔尼亚胡](https://so.toutiao.com/search?keyword=以色列为何要调查内塔尼亚胡)
1. [何刚回顾余承东当年临时宣布只做鸿蒙](https://so.toutiao.com/search?keyword=何刚回顾余承东当年临时宣布只做鸿蒙)
1. [赖岳谦点评歼-20：名副其实的五代机](https://so.toutiao.com/search?keyword=赖岳谦点评歼-20：名副其实的五代机)
1. [印度光辉Mk2战机研发进展如何](https://so.toutiao.com/search?keyword=印度光辉Mk2战机研发进展如何)
1. [今年是内娱“鬼塑美学”元年吗](https://so.toutiao.com/search?keyword=今年是内娱“鬼塑美学”元年吗)
1. [物业以交房为条件要预缴物业费合法吗](https://so.toutiao.com/search?keyword=物业以交房为条件要预缴物业费合法吗)
1. [我军为何用T-34演练重装备运输](https://so.toutiao.com/search?keyword=我军为何用T-34演练重装备运输)
1. [向鹏接球时不慎踩上队友的脚摔倒](https://so.toutiao.com/search?keyword=向鹏接球时不慎踩上队友的脚摔倒)
1. [Anthropic限制大模型使用惹众怒](https://so.toutiao.com/search?keyword=Anthropic限制大模型使用惹众怒)
1. [三大球运动会山东U18女篮实现三连冠](https://so.toutiao.com/search?keyword=三大球运动会山东U18女篮实现三连冠)
1. [中央气象台继续发布大风蓝色预警](https://so.toutiao.com/search?keyword=中央气象台继续发布大风蓝色预警)
1. [孙俪带儿子杭州坐地铁](https://so.toutiao.com/search?keyword=孙俪带儿子杭州坐地铁)
1. [流失文物坎坷而宏阔的回家路](https://so.toutiao.com/search?keyword=流失文物坎坷而宏阔的回家路)
1. [中国反制美国芯片法案有哪些手段](https://so.toutiao.com/search?keyword=中国反制美国芯片法案有哪些手段)
1. [黄晓明自曝当年差点轻生](https://so.toutiao.com/search?keyword=黄晓明自曝当年差点轻生)
1. [荷兰光刻机巨头为何急着自救](https://so.toutiao.com/search?keyword=荷兰光刻机巨头为何急着自救)
1. [2026这些突破振奋人心](https://so.toutiao.com/search?keyword=2026这些突破振奋人心)
1. [毛主席孙媳诵读“我失杨花君失柳”](https://so.toutiao.com/search?keyword=毛主席孙媳诵读“我失杨花君失柳”)
1. [中纪委指导县级查办一批小官大贪](https://so.toutiao.com/search?keyword=中纪委指导县级查办一批小官大贪)
1. [嫂子清理小姑家门口杂草等她回家过年](https://so.toutiao.com/search?keyword=嫂子清理小姑家门口杂草等她回家过年)
1. [重温毛主席留下的传世名句](https://so.toutiao.com/search?keyword=重温毛主席留下的传世名句)
1. [人民日报评上海打车新规](https://so.toutiao.com/search?keyword=人民日报评上海打车新规)
1. [七旬夫妇4年投保889万元无力续缴](https://so.toutiao.com/search?keyword=七旬夫妇4年投保889万元无力续缴)
1. [重庆熊猫列车火爆首发](https://so.toutiao.com/search?keyword=重庆熊猫列车火爆首发)
1. [这些降雪天气相关信息都是假的](https://so.toutiao.com/search?keyword=这些降雪天气相关信息都是假的)
1. [黄轩是如何逆袭的](https://so.toutiao.com/search?keyword=黄轩是如何逆袭的)
1. [中国对美反制还有哪些王牌](https://so.toutiao.com/search?keyword=中国对美反制还有哪些王牌)
1. [血管干净的人有何特征](https://so.toutiao.com/search?keyword=血管干净的人有何特征)
1. [探访武汉东湖宾馆毛主席故居](https://so.toutiao.com/search?keyword=探访武汉东湖宾馆毛主席故居)
1. [EUV光刻绕不开日本吗](https://so.toutiao.com/search?keyword=EUV光刻绕不开日本吗)
1. [美芯片法案对中国有何影响](https://so.toutiao.com/search?keyword=美芯片法案对中国有何影响)
1. [中国最大补给舰开始海试有何意义](https://so.toutiao.com/search?keyword=中国最大补给舰开始海试有何意义)
1. [俄乌圣诞节停火 前线乌军吐心声](https://so.toutiao.com/search?keyword=俄乌圣诞节停火%20前线乌军吐心声)
1. [轿车撞翻电动车 司机拒不承认](https://so.toutiao.com/search?keyword=轿车撞翻电动车%20司机拒不承认)
1. [乌军战机保障为何陷入困境](https://so.toutiao.com/search?keyword=乌军战机保障为何陷入困境)
1. [比亚迪第3000座闪充高速站落成](https://so.toutiao.com/search?keyword=比亚迪第3000座闪充高速站落成)
1. [贝森特嘲讽伊朗 伊回怼其为债务部长](https://so.toutiao.com/search?keyword=贝森特嘲讽伊朗%20伊回怼其为债务部长)
1. [95后女生担心被哥嫂吃绝户立遗嘱](https://so.toutiao.com/search?keyword=95后女生担心被哥嫂吃绝户立遗嘱)
1. [伊朗议长：美国已无力实现军事目标](https://so.toutiao.com/search?keyword=伊朗议长：美国已无力实现军事目标)
1. [李雪琴和刘浩存同框被网友形容一样瘦](https://so.toutiao.com/search?keyword=李雪琴和刘浩存同框被网友形容一样瘦)
1. [济滨高铁首发列车成鲁北文旅流动展台](https://so.toutiao.com/search?keyword=济滨高铁首发列车成鲁北文旅流动展台)
1. [羽绒服的水有多深](https://so.toutiao.com/search?keyword=羽绒服的水有多深)
1. [A股最后一周跨年行情还有戏吗](https://so.toutiao.com/search?keyword=A股最后一周跨年行情还有戏吗)
1. [体检查出颈动脉斑块能逆转吗](https://so.toutiao.com/search?keyword=体检查出颈动脉斑块能逆转吗)
1. [山东重回全国高铁第一省](https://so.toutiao.com/search?keyword=山东重回全国高铁第一省)
1. [专家建议下调房贷利率让居民少还房贷](https://so.toutiao.com/search?keyword=专家建议下调房贷利率让居民少还房贷)
1. [舞者张华去世 曾亮相《舞蹈新风暴》](https://so.toutiao.com/search?keyword=舞者张华去世%20曾亮相《舞蹈新风暴》)
1. [安雯账号发讣告：丧事从简 谢绝吊唁](https://so.toutiao.com/search?keyword=安雯账号发讣告：丧事从简%20谢绝吊唁)
1. [女子一周内累计变现4公斤黄金](https://so.toutiao.com/search?keyword=女子一周内累计变现4公斤黄金)
1. [李嘉欣晒一家三口合照](https://so.toutiao.com/search?keyword=李嘉欣晒一家三口合照)
1. [Anthropic解禁最强Model 8](https://so.toutiao.com/search?keyword=Anthropic解禁最强Model%208)
1. [古巴小学生练习快速躲到课桌下](https://so.toutiao.com/search?keyword=古巴小学生练习快速躲到课桌下)
1. [俞敏洪在冰雪大世界喊话雷军请吃饭](https://so.toutiao.com/search?keyword=俞敏洪在冰雪大世界喊话雷军请吃饭)
1. [年轻人不换手机有何影响](https://so.toutiao.com/search?keyword=年轻人不换手机有何影响)
1. [美伊谈判陷僵局 中东火药桶分歧何解](https://so.toutiao.com/search?keyword=美伊谈判陷僵局%20中东火药桶分歧何解)
1. [马斯克：星链不能用于进攻性军事行动](https://so.toutiao.com/search?keyword=马斯克：星链不能用于进攻性军事行动)
1. [北京地铁22号线开通有哪些注意事项](https://so.toutiao.com/search?keyword=北京地铁22号线开通有哪些注意事项)
1. [雷军称2027年小米汽车将造更好的车](https://so.toutiao.com/search?keyword=雷军称2027年小米汽车将造更好的车)
1. [主持人夫妻的真实育儿手记](https://so.toutiao.com/search?keyword=主持人夫妻的真实育儿手记)
1. [东方甄选冰雪大世界快闪店揭幕](https://so.toutiao.com/search?keyword=东方甄选冰雪大世界快闪店揭幕)
1. [马斯克：明年AI将全方面超越人类](https://so.toutiao.com/search?keyword=马斯克：明年AI将全方面超越人类)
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
1. [刘德华演唱会第七场嘉宾是钟镇涛](https://so.toutiao.com/search?keyword=刘德华演唱会第七场嘉宾是钟镇涛)
1. [台湾新任县市长上任](https://so.toutiao.com/search?keyword=台湾新任县市长上任)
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
<!-- 最后更新时间 Sun Dec 27 2026 00:18:54 GMT+0800 (China Standard Time) -->

1. [疑遭霸凌跳楼女员工同事发声](https://www.zhihu.com/search?q=%E7%96%91%E9%81%AD%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E5%A5%B3%E5%91%98%E5%B7%A5%E5%90%8C%E4%BA%8B%E5%8F%91%E5%A3%B0)
1. [警方通报22岁女子许某某坠亡案](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A522%E5%B2%81%E5%A5%B3%E5%AD%90%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88)
1. [黄霄雲拿工作人员脑袋当蛋糕底座](https://www.zhihu.com/search?q=%E9%BB%84%E9%9C%84%E9%9B%B2%E6%8B%BF%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E8%84%91%E8%A2%8B%E5%BD%93%E8%9B%8B%E7%B3%95%E5%BA%95%E5%BA%A7)
1. [潘石屹妻子被点名申报离岸信托个税](https://www.zhihu.com/search?q=%E6%BD%98%E7%9F%B3%E5%B1%B9%E5%A6%BB%E5%AD%90%E8%A2%AB%E7%82%B9%E5%90%8D%E7%94%B3%E6%8A%A5%E7%A6%BB%E5%B2%B8%E4%BF%A1%E6%89%98%E4%B8%AA%E7%A8%8E)
1. [男童4个月开始看手机4岁仍不会说话](https://www.zhihu.com/search?q=%E7%94%B7%E7%AB%A54%E4%B8%AA%E6%9C%88%E5%BC%80%E5%A7%8B%E7%9C%8B%E6%89%8B%E6%9C%BA4%E5%B2%81%E4%BB%8D%E4%B8%8D%E4%BC%9A%E8%AF%B4%E8%AF%9D)
1. [港中深经管学院《致同学和校友一封信》](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E7%BB%8F%E7%AE%A1%E5%AD%A6%E9%99%A2%E3%80%8A%E8%87%B4%E5%90%8C%E5%AD%A6%E5%92%8C%E6%A0%A1%E5%8F%8B%E4%B8%80%E5%B0%81%E4%BF%A1%E3%80%8B)
1. [媒体发文驳经济寒冬论](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E5%8F%91%E6%96%87%E9%A9%B3%E7%BB%8F%E6%B5%8E%E5%AF%92%E5%86%AC%E8%AE%BA)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [孟加拉国官宣采购20架歼10](https://www.zhihu.com/search?q=%E5%AD%9F%E5%8A%A0%E6%8B%89%E5%9B%BD%E5%AE%98%E5%AE%A3%E9%87%87%E8%B4%AD20%E6%9E%B6%E6%AD%BC10)
1. [Claude智能体失控瞒报数月](https://www.zhihu.com/search?q=Claude%E6%99%BA%E8%83%BD%E4%BD%93%E5%A4%B1%E6%8E%A7%E7%9E%92%E6%8A%A5%E6%95%B0%E6%9C%88)
1. [金晨直播称午餐肉像假的](https://www.zhihu.com/search?q=%E9%87%91%E6%99%A8%E7%9B%B4%E6%92%AD%E7%A7%B0%E5%8D%88%E9%A4%90%E8%82%89%E5%83%8F%E5%81%87%E7%9A%84)
1. [女生怕被哥嫂吃绝户立遗嘱](https://www.zhihu.com/search?q=%E5%A5%B3%E7%94%9F%E6%80%95%E8%A2%AB%E5%93%A5%E5%AB%82%E5%90%83%E7%BB%9D%E6%88%B7%E7%AB%8B%E9%81%97%E5%98%B1)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Dec 27 2026 00:27:32 GMT+0800 (China Standard Time) -->

1. [麦当劳中国回应河南餐厅暂停营业，将终止迈乐加公司特许经营权，发生了什么？河南麦当劳何时才能恢复正常？](https://www.zhihu.com/question/2120075837743686000)
1. [怎样看待《人类简史》作者预言AI两种结局，数万亿美元泡沫彻底破裂或超级智能降临人类彻底‌失去控制权？](https://www.zhihu.com/question/2119983621339666000)
1. [如何评价DeepSeek在DeepSWE所得80分中有50分为假阳性，修正后得分不足GPT一半？](https://www.zhihu.com/question/2119826990555518000)
1. [目前你看过最夯的红果短剧是哪一部？](https://www.zhihu.com/question/2102129179626050000)
1. [古代的钢材为什么珍贵？](https://www.zhihu.com/question/570594897)
1. [在四年多的俄乌战争中，俄罗斯🇷🇺为什么始终打不下乌克兰🇺🇦？](https://www.zhihu.com/question/2095485091183063600)
1. [每次都想对DeepSeek说谢谢是什么毛病？](https://www.zhihu.com/question/1954971259898159600)
1. [追光新片《林冲：风雪山神庙》带给你的感受如何？值得期待吗？](https://www.zhihu.com/question/2120196455315005700)
1. [《柳叶刀》研究称奥司他韦对危重流感患者或增加死亡风险，普通患者还能吃吗？日常该如何安全使用奥司他韦？](https://www.zhihu.com/question/2118334010631909600)
1. [早餐吃什么，是最省事但是又好吃的?](https://www.zhihu.com/question/12643158597)
1. [米哈游要求 20 余家平台停止旗下游戏账号交易，该举措能遏制初始号黑灰产吗？](https://www.zhihu.com/question/2119874670103222000)
1. [媒体称食用油开封近俩月就报废，是这样吗？如何判断家里的食用油还能不能吃？](https://www.zhihu.com/question/2041938890223608800)
1. [江波龙推出全新 LPDIMM 可插拔内存，性能更强功耗更低，普通用户值得等这类新品吗？](https://www.zhihu.com/question/2119070385857681200)
1. [特朗普称将在几周内决定是否「对古巴采取军事行动」，其动机是什么？如战争爆发会影响国际经济吗？](https://www.zhihu.com/question/2119730504316491000)
1. [GPT6.3Astra的参数量可能是多少T？](https://www.zhihu.com/question/2117901542691033600)
1. [关于《复仇者联盟 5》你最想吐槽的是什么？](https://www.zhihu.com/question/2118805920406827800)
1. [父母跟子女聊天中觉得最困难的是什么？](https://www.zhihu.com/question/2118616987186349800)
1. [为什么减肥对大多数人而言无效？](https://www.zhihu.com/question/2098792078750884000)
1. [国内 AI 普及率首次过半，当「会用 AI」成了职场基本盘，2027 年真正拉开差距的本事是什么？](https://www.zhihu.com/question/2119456476855133000)
1. [刘禅出生后，刘封的结局一定不会好吗？他有自保的办法吗？](https://www.zhihu.com/question/1982865319140821000)
1. [湖南22岁乡镇女教师烧炭中毒身亡，家属质疑遭职场排挤，校方称不存在排挤和加重工作压力，具体是怎么回事？](https://www.zhihu.com/question/2120116604478551300)
1. [如何评价网络视频《绿皮车火了？错，它快完蛋了!》？你是否支持视频中博主的观点？](https://www.zhihu.com/question/2116126529935634400)
1. [汽车强制性新国标发布，明确转向灯、喇叭、挡位、刮水器等必须保留实体操纵件，该标准会带来哪些产业链变化？](https://www.zhihu.com/question/2119119006464582000)
1. [黄健翔批评少儿足球直播乱象，董路回应「欲加之罪何患无辞」，双方核心争议是什么？](https://www.zhihu.com/question/2118764293353166800)
1. [两个孩子每次喊他们吃饭，非要好几遍才听？有什么办法让他们一喊就动呀？](https://www.zhihu.com/question/1951522807415550200)
1. [经历了 2026 年，你还相信靠自律就能健康吗？](https://www.zhihu.com/question/2115920411519197700)
1. [HBO 剧版《哈利·波特》前两集获媒体好评，你觉得它值得老粉期待吗？](https://www.zhihu.com/question/2118516242973837000)
1. [《后会友期》大结局马天宇张萌没和好，如何看待他们的选择？](https://www.zhihu.com/question/2119774451172762600)
1. [你是从什么时候放下“必须变得优秀”的执念，允许自己平凡普通？](https://www.zhihu.com/question/2117561818784720400)
1. [上海出租车新规引争议，公共政策的落地实施需要注意什么？](https://www.zhihu.com/question/2119377177250640600)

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
<!-- 最后更新时间 Sun Dec 27 2026 03:29:30 GMT+0800 (China Standard Time) -->

1. [百年变局下的三道必答题](https://s.weibo.com//weibo?q=%23%E7%99%BE%E5%B9%B4%E5%8F%98%E5%B1%80%E4%B8%8B%E7%9A%84%E4%B8%89%E9%81%93%E5%BF%85%E7%AD%94%E9%A2%98%23&Refer=new_time)
1. [青稚调侃以后不缺果盘吃了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%B0%83%E4%BE%83%E4%BB%A5%E5%90%8E%E4%B8%8D%E7%BC%BA%E6%9E%9C%E7%9B%98%E5%90%83%E4%BA%86%23&t=31&band_rank=1&Refer=top)
1. [多家银企直联账户遭AI攻击](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB%23&t=31&band_rank=2&Refer=top)
1. [元旦临近各地消费市场暖意浓](https://s.weibo.com//weibo?q=%23%E5%85%83%E6%97%A6%E4%B8%B4%E8%BF%91%E5%90%84%E5%9C%B0%E6%B6%88%E8%B4%B9%E5%B8%82%E5%9C%BA%E6%9A%96%E6%84%8F%E6%B5%93%23&t=31&band_rank=3&Refer=top)
1. [华晨宇肋骨摔断了](https://s.weibo.com//weibo?q=%E5%8D%8E%E6%99%A8%E5%AE%87%E8%82%8B%E9%AA%A8%E6%91%94%E6%96%AD%E4%BA%86&t=31&band_rank=4&Refer=top)
1. [幽门螺杆菌致癌量排名第一](https://s.weibo.com//weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E8%87%B4%E7%99%8C%E9%87%8F%E6%8E%92%E5%90%8D%E7%AC%AC%E4%B8%80%23&t=31&band_rank=5&Refer=top)
1. [迪士尼在逃公主道歉](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E5%A3%AB%E5%B0%BC%E5%9C%A8%E9%80%83%E5%85%AC%E4%B8%BB%E9%81%93%E6%AD%89%23&t=31&band_rank=6&Refer=top)
1. [厉娜 唱功](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E5%94%B1%E5%8A%9F&t=31&band_rank=7&Refer=top)
1. [我国近一半人感染幽门螺杆菌](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E8%BF%91%E4%B8%80%E5%8D%8A%E4%BA%BA%E6%84%9F%E6%9F%93%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%23&t=31&band_rank=8&Refer=top)
1. [一年一度笑声大会选手发文质疑节目组](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%B9%B4%E4%B8%80%E5%BA%A6%E7%AC%91%E5%A3%B0%E5%A4%A7%E4%BC%9A%E9%80%89%E6%89%8B%E5%8F%91%E6%96%87%E8%B4%A8%E7%96%91%E8%8A%82%E7%9B%AE%E7%BB%84%23&t=31&band_rank=9&Refer=top)
1. [suk绷不住了](https://s.weibo.com//weibo?q=suk%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86&t=31&band_rank=10&Refer=top)
1. [一个综艺咋闹成这样了](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%92%8B%E9%97%B9%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23&t=31&band_rank=11&Refer=top)
1. [虹桥机场千余叫车仅35名司机](https://s.weibo.com//weibo?q=%23%E8%99%B9%E6%A1%A5%E6%9C%BA%E5%9C%BA%E5%8D%83%E4%BD%99%E5%8F%AB%E8%BD%A6%E4%BB%8535%E5%90%8D%E5%8F%B8%E6%9C%BA%23&t=31&band_rank=12&Refer=top)
1. [黄晓明 闹太套去你的](https://s.weibo.com//weibo?q=%E9%BB%84%E6%99%93%E6%98%8E%20%E9%97%B9%E5%A4%AA%E5%A5%97%E5%8E%BB%E4%BD%A0%E7%9A%84&t=31&band_rank=13&Refer=top)
1. [白小纯转会挂牌](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BD%AC%E4%BC%9A%E6%8C%82%E7%89%8C%23&t=31&band_rank=14&Refer=top)
1. [曝iPhone20Pro四曲面屏](https://s.weibo.com//weibo?q=%E6%9B%9DiPhone20Pro%E5%9B%9B%E6%9B%B2%E9%9D%A2%E5%B1%8F&t=31&band_rank=15&Refer=top)
1. [感觉林一快被冻哭了](https://s.weibo.com//weibo?q=%E6%84%9F%E8%A7%89%E6%9E%97%E4%B8%80%E5%BF%AB%E8%A2%AB%E5%86%BB%E5%93%AD%E4%BA%86&t=31&band_rank=16&Refer=top)
1. [科学家发现幽门螺杆菌天然抗体](https://s.weibo.com//weibo?q=%23%E7%A7%91%E5%AD%A6%E5%AE%B6%E5%8F%91%E7%8E%B0%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E5%A4%A9%E7%84%B6%E6%8A%97%E4%BD%93%23&t=31&band_rank=17&Refer=top)
1. [王楚钦vs向鹏](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6vs%E5%90%91%E9%B9%8F&t=31&band_rank=18&Refer=top)
1. [39.9元一斤卤牛肉竟是纯猪肉](https://s.weibo.com//weibo?q=%2339.9%E5%85%83%E4%B8%80%E6%96%A4%E5%8D%A4%E7%89%9B%E8%82%89%E7%AB%9F%E6%98%AF%E7%BA%AF%E7%8C%AA%E8%82%89%23&t=31&band_rank=19&Refer=top)
1. [央视曝光网红零食配料表造假](https://s.weibo.com//weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E7%BD%91%E7%BA%A2%E9%9B%B6%E9%A3%9F%E9%85%8D%E6%96%99%E8%A1%A8%E9%80%A0%E5%81%87%23&t=31&band_rank=20&Refer=top)
1. [古巴](https://s.weibo.com//weibo?q=%E5%8F%A4%E5%B7%B4&t=31&band_rank=21&Refer=top)
1. [王楚然热巴后第二个综艺大爆流量花](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%83%AD%E5%B7%B4%E5%90%8E%E7%AC%AC%E4%BA%8C%E4%B8%AA%E7%BB%BC%E8%89%BA%E5%A4%A7%E7%88%86%E6%B5%81%E9%87%8F%E8%8A%B1&t=31&band_rank=22&Refer=top)
1. [总在凌晨2到4点醒可能是身体在求救](https://s.weibo.com//weibo?q=%23%E6%80%BB%E5%9C%A8%E5%87%8C%E6%99%A82%E5%88%B04%E7%82%B9%E9%86%92%E5%8F%AF%E8%83%BD%E6%98%AF%E8%BA%AB%E4%BD%93%E5%9C%A8%E6%B1%82%E6%95%91%23&t=31&band_rank=23&Refer=top)
1. [刘德华演唱会嘉宾林俊杰](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%E5%98%89%E5%AE%BE%E6%9E%97%E4%BF%8A%E6%9D%B0%23&t=31&band_rank=24&Refer=top)
1. [伞稚了我庆功宴了](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E7%A8%9A%E4%BA%86%E6%88%91%E5%BA%86%E5%8A%9F%E5%AE%B4%E4%BA%86%23&t=31&band_rank=25&Refer=top)
1. [孙凡清演技](https://s.weibo.com//weibo?q=%E5%AD%99%E5%87%A1%E6%B8%85%E6%BC%94%E6%8A%80&t=31&band_rank=26&Refer=top)
1. [那英唱了王菲的主角](https://s.weibo.com//weibo?q=%23%E9%82%A3%E8%8B%B1%E5%94%B1%E4%BA%86%E7%8E%8B%E8%8F%B2%E7%9A%84%E4%B8%BB%E8%A7%92%23&t=31&band_rank=27&Refer=top)
1. [曾辉韩雨彤恋综恋爱3年](https://s.weibo.com//weibo?q=%23%E6%9B%BE%E8%BE%89%E9%9F%A9%E9%9B%A8%E5%BD%A4%E6%81%8B%E7%BB%BC%E6%81%8B%E7%88%B13%E5%B9%B4%23&t=31&band_rank=28&Refer=top)
1. [韩国前总统千金离婚分走47亿](https://s.weibo.com//weibo?q=%E9%9F%A9%E5%9B%BD%E5%89%8D%E6%80%BB%E7%BB%9F%E5%8D%83%E9%87%91%E7%A6%BB%E5%A9%9A%E5%88%86%E8%B5%B047%E4%BA%BF&t=31&band_rank=29&Refer=top)
1. [山姆取暖神器在合肥卖爆了](https://s.weibo.com//weibo?q=%23%E5%B1%B1%E5%A7%86%E5%8F%96%E6%9A%96%E7%A5%9E%E5%99%A8%E5%9C%A8%E5%90%88%E8%82%A5%E5%8D%96%E7%88%86%E4%BA%86%23&t=31&band_rank=30&Refer=top)
1. [龚俊虞书欣 秉灯游](https://s.weibo.com//weibo?q=%E9%BE%9A%E4%BF%8A%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E7%A7%89%E7%81%AF%E6%B8%B8&t=31&band_rank=31&Refer=top)
1. [曝王楚然工作人员朋友圈没有发绿茶](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%B2%A1%E6%9C%89%E5%8F%91%E7%BB%BF%E8%8C%B6%23&t=31&band_rank=32&Refer=top)
1. [李雪琴给王一通写的序](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E7%BB%99%E7%8E%8B%E4%B8%80%E9%80%9A%E5%86%99%E7%9A%84%E5%BA%8F%23&t=31&band_rank=33&Refer=top)
1. [顾居居用春之天霸礼仪感谢粉丝](https://s.weibo.com//weibo?q=%23%E9%A1%BE%E5%B1%85%E5%B1%85%E7%94%A8%E6%98%A5%E4%B9%8B%E5%A4%A9%E9%9C%B8%E7%A4%BC%E4%BB%AA%E6%84%9F%E8%B0%A2%E7%B2%89%E4%B8%9D%23&t=31&band_rank=34&Refer=top)
1. [青稚休息室吃西瓜](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BC%91%E6%81%AF%E5%AE%A4%E5%90%83%E8%A5%BF%E7%93%9C%23&t=31&band_rank=35&Refer=top)
1. [王楚钦说行了行了成座谈了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E8%A1%8C%E4%BA%86%E8%A1%8C%E4%BA%86%E6%88%90%E5%BA%A7%E8%B0%88%E4%BA%86%23&t=31&band_rank=36&Refer=top)
1. [张萌真把马天宇的话放心上了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%9F%E6%8A%8A%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%9A%84%E8%AF%9D%E6%94%BE%E5%BF%83%E4%B8%8A%E4%BA%86%23&t=31&band_rank=37&Refer=top)
1. [一诺语音](https://s.weibo.com//weibo?q=%E4%B8%80%E8%AF%BA%E8%AF%AD%E9%9F%B3&t=31&band_rank=38&Refer=top)
1. [曝虞书欣秉游灯1月底开机](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%A7%89%E6%B8%B8%E7%81%AF1%E6%9C%88%E5%BA%95%E5%BC%80%E6%9C%BA%23&t=31&band_rank=39&Refer=top)
1. [甲亢哥惊讶Minnie六岁学中文](https://s.weibo.com//weibo?q=%E7%94%B2%E4%BA%A2%E5%93%A5%E6%83%8A%E8%AE%B6Minnie%E5%85%AD%E5%B2%81%E5%AD%A6%E4%B8%AD%E6%96%87&t=31&band_rank=40&Refer=top)
1. [丁程鑫刘浩存互怼](https://s.weibo.com//weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E5%88%98%E6%B5%A9%E5%AD%98%E4%BA%92%E6%80%BC%23&t=31&band_rank=41&Refer=top)
1. [马天宇音乐节口碑](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E9%9F%B3%E4%B9%90%E8%8A%82%E5%8F%A3%E7%A2%91%23&t=31&band_rank=42&Refer=top)
1. [幽门螺杆菌为啥会导致胃癌](https://s.weibo.com//weibo?q=%23%E5%B9%BD%E9%97%A8%E8%9E%BA%E6%9D%86%E8%8F%8C%E4%B8%BA%E5%95%A5%E4%BC%9A%E5%AF%BC%E8%87%B4%E8%83%83%E7%99%8C%23&t=31&band_rank=43&Refer=top)
1. [喝下一瓶可乐身体会发生什么变化](https://s.weibo.com//weibo?q=%23%E5%96%9D%E4%B8%8B%E4%B8%80%E7%93%B6%E5%8F%AF%E4%B9%90%E8%BA%AB%E4%BD%93%E4%BC%9A%E5%8F%91%E7%94%9F%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%23&t=31&band_rank=44&Refer=top)
1. [偷偷称体重瘦了六斤半](https://s.weibo.com//weibo?q=%E5%81%B7%E5%81%B7%E7%A7%B0%E4%BD%93%E9%87%8D%E7%98%A6%E4%BA%86%E5%85%AD%E6%96%A4%E5%8D%8A&t=31&band_rank=45&Refer=top)
1. [一诺说戈娅FMVP皮肤手感很好](https://s.weibo.com//weibo?q=%23%E4%B8%80%E8%AF%BA%E8%AF%B4%E6%88%88%E5%A8%85FMVP%E7%9A%AE%E8%82%A4%E6%89%8B%E6%84%9F%E5%BE%88%E5%A5%BD%23&t=31&band_rank=46&Refer=top)
1. [刺激杯决赛第一天排名](https://s.weibo.com//weibo?q=%23%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%E7%AC%AC%E4%B8%80%E5%A4%A9%E6%8E%92%E5%90%8D%23&t=31&band_rank=47&Refer=top)
1. [22岁乡镇女教师厕所烧炭身亡](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E4%B9%A1%E9%95%87%E5%A5%B3%E6%95%99%E5%B8%88%E5%8E%95%E6%89%80%E7%83%A7%E7%82%AD%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=48&Refer=top)
1. [王楚钦接住了向鹏挑来的高球](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%8E%A5%E4%BD%8F%E4%BA%86%E5%90%91%E9%B9%8F%E6%8C%91%E6%9D%A5%E7%9A%84%E9%AB%98%E7%90%83%23&t=31&band_rank=49&Refer=top)
1. [为什么戴智能手表的人越来越多了](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E6%88%B4%E6%99%BA%E8%83%BD%E6%89%8B%E8%A1%A8%E7%9A%84%E4%BA%BA%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E4%BA%86&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
