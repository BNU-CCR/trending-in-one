# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-10 17:41:17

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
<!-- 最后更新时间 Thu Dec 10 2026 13:56:24 GMT+0800 (China Standard Time) -->

1. [梁杰财家属获募款超1000万美元](https://so.toutiao.com/search?keyword=梁杰财家属获募款超1000万美元)
1. [人民日报：很多落马干部栽在“德”上](https://so.toutiao.com/search?keyword=人民日报：很多落马干部栽在“德”上)
1. [前11月外贸数据韧性足亮点多潜力大](https://so.toutiao.com/search?keyword=前11月外贸数据韧性足亮点多潜力大)
1. [梁杰财死因鉴定公布](https://so.toutiao.com/search?keyword=梁杰财死因鉴定公布)
1. [美前国务卿承认中国自主研发能力强](https://so.toutiao.com/search?keyword=美前国务卿承认中国自主研发能力强)
1. [高市早苗登顶福布斯榜单遭日媒讽刺](https://so.toutiao.com/search?keyword=高市早苗登顶福布斯榜单遭日媒讽刺)
1. [联合国回应中国厨师遇袭身亡](https://so.toutiao.com/search?keyword=联合国回应中国厨师遇袭身亡)
1. [曝山东艺考多名考生睫毛被剪掉](https://so.toutiao.com/search?keyword=曝山东艺考多名考生睫毛被剪掉)
1. [78岁特级飞行员：祖国的蓝天永远神圣](https://so.toutiao.com/search?keyword=78岁特级飞行员：祖国的蓝天永远神圣)
1. [梁杰财生前朋友圈：唯有尽孝不可待](https://so.toutiao.com/search?keyword=梁杰财生前朋友圈：唯有尽孝不可待)
1. [茶楼伤人案致9死警情通报系伪造](https://so.toutiao.com/search?keyword=茶楼伤人案致9死警情通报系伪造)
1. [森林北辅导孩子作业崩溃躲进卫生间](https://so.toutiao.com/search?keyword=森林北辅导孩子作业崩溃躲进卫生间)
1. [顺丰回应货到付款事件](https://so.toutiao.com/search?keyword=顺丰回应货到付款事件)
1. [女子长期吃生牛肉排出4米长绦虫](https://so.toutiao.com/search?keyword=女子长期吃生牛肉排出4米长绦虫)
1. [东北卖鱼不用冰柜直接倒挂一排](https://so.toutiao.com/search?keyword=东北卖鱼不用冰柜直接倒挂一排)
1. [《无名之辈：意义非凡》定档12月31日](https://so.toutiao.com/search?keyword=《无名之辈：意义非凡》定档12月31日)
1. [俄称今年已控制超8100平方公里土地](https://so.toutiao.com/search?keyword=俄称今年已控制超8100平方公里土地)
1. [曝高市主动约见普京反被问有何目的](https://so.toutiao.com/search?keyword=曝高市主动约见普京反被问有何目的)
1. [装菜的塑料袋别放进冰箱](https://so.toutiao.com/search?keyword=装菜的塑料袋别放进冰箱)
1. [特朗普换美联储主席为何换不来低利率](https://so.toutiao.com/search?keyword=特朗普换美联储主席为何换不来低利率)
1. [国内金饰克价涨至1141元](https://so.toutiao.com/search?keyword=国内金饰克价涨至1141元)
1. [评论员：中国已拿回钓鱼岛实际控制权](https://so.toutiao.com/search?keyword=评论员：中国已拿回钓鱼岛实际控制权)
1. [美联储再次加息25个基点](https://so.toutiao.com/search?keyword=美联储再次加息25个基点)
1. [“卖导弹的小姐姐”又来中国航展了](https://so.toutiao.com/search?keyword=“卖导弹的小姐姐”又来中国航展了)
1. [医生提醒糖尿病患者警惕并发症](https://so.toutiao.com/search?keyword=医生提醒糖尿病患者警惕并发症)
1. [中金公司：美联储偏鹰未必是坏事](https://so.toutiao.com/search?keyword=中金公司：美联储偏鹰未必是坏事)
1. [崇太长江隧道管片为何要“泡澡”](https://so.toutiao.com/search?keyword=崇太长江隧道管片为何要“泡澡”)
1. [智驾进入大收费时代了吗](https://so.toutiao.com/search?keyword=智驾进入大收费时代了吗)
1. [如何查询养老保险累计缴费年限](https://so.toutiao.com/search?keyword=如何查询养老保险累计缴费年限)
1. [航展现场人从众根本看不够](https://so.toutiao.com/search?keyword=航展现场人从众根本看不够)
1. [大众汽车高层为中国软件吵翻](https://so.toutiao.com/search?keyword=大众汽车高层为中国软件吵翻)
1. [纽约被捅77刀女工儿子不相信妈妈去世](https://so.toutiao.com/search?keyword=纽约被捅77刀女工儿子不相信妈妈去世)
1. [女孩高烧后眼神呆滞出现高热谵妄](https://so.toutiao.com/search?keyword=女孩高烧后眼神呆滞出现高热谵妄)
1. [谁在给货到付款骗局发货](https://so.toutiao.com/search?keyword=谁在给货到付款骗局发货)
1. [曝浪琴员工私联杨紫粉丝驱动购买商品](https://so.toutiao.com/search?keyword=曝浪琴员工私联杨紫粉丝驱动购买商品)
1. [中国无人机产能与俄乌相比如何](https://so.toutiao.com/search?keyword=中国无人机产能与俄乌相比如何)
1. [校长劝诫小学家长补课基本没用](https://so.toutiao.com/search?keyword=校长劝诫小学家长补课基本没用)
1. [2027年有哪些重要事件](https://so.toutiao.com/search?keyword=2027年有哪些重要事件)
1. [军乐团航展演奏《当那一天来临》](https://so.toutiao.com/search?keyword=军乐团航展演奏《当那一天来临》)
1. [梁咏琪回应拒绝浪姐邀约](https://so.toutiao.com/search?keyword=梁咏琪回应拒绝浪姐邀约)
1. [安洗莹将连胜场次扩大到57场](https://so.toutiao.com/search?keyword=安洗莹将连胜场次扩大到57场)
1. [中国猛砍7000万吨石油进口的背后](https://so.toutiao.com/search?keyword=中国猛砍7000万吨石油进口的背后)
1. [波兰副总理谈中波经贸合作](https://so.toutiao.com/search?keyword=波兰副总理谈中波经贸合作)
1. [金融监管干部受贿2050万获刑16年](https://so.toutiao.com/search?keyword=金融监管干部受贿2050万获刑16年)
1. [A股能否迎来稳市牛](https://so.toutiao.com/search?keyword=A股能否迎来稳市牛)
1. [藏族首位战斗机女飞亮相航展](https://so.toutiao.com/search?keyword=藏族首位战斗机女飞亮相航展)
1. [男子取保候审期间持箭杀人案开庭](https://so.toutiao.com/search?keyword=男子取保候审期间持箭杀人案开庭)
1. [保姆盗走老人30万养老钱获刑](https://so.toutiao.com/search?keyword=保姆盗走老人30万养老钱获刑)
1. [本轮成品油调价大概率搁浅](https://so.toutiao.com/search?keyword=本轮成品油调价大概率搁浅)
1. [美联储再次加息对普通人有何影响](https://so.toutiao.com/search?keyword=美联储再次加息对普通人有何影响)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Thu Dec 10 2026 10:56:13 GMT+0800 (China Standard Time) -->

1. [特朗普回应华人厨师被殴身亡](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E8%BA%AB%E4%BA%A1)
1. [官方回应学生盛2碗米饭被批违纪](https://www.zhihu.com/search?q=%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%AD%A6%E7%94%9F%E7%9B%9B2%E7%A2%97%E7%B1%B3%E9%A5%AD%E8%A2%AB%E6%89%B9%E8%BF%9D%E7%BA%AA)
1. [纽约又有2名亚裔遇袭](https://www.zhihu.com/search?q=%E7%BA%BD%E7%BA%A6%E5%8F%88%E6%9C%892%E5%90%8D%E4%BA%9A%E8%A3%94%E9%81%87%E8%A2%AD)
1. [黄仁勋年薪被降至1美元](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%B9%B4%E8%96%AA%E8%A2%AB%E9%99%8D%E8%87%B31%E7%BE%8E%E5%85%83)
1. [多部门介入顺丰货到付款乱象](https://www.zhihu.com/search?q=%E5%A4%9A%E9%83%A8%E9%97%A8%E4%BB%8B%E5%85%A5%E9%A1%BA%E4%B8%B0%E8%B4%A7%E5%88%B0%E4%BB%98%E6%AC%BE%E4%B9%B1%E8%B1%A1)
1. [美联储宣布加息25个基点](https://www.zhihu.com/search?q=%E7%BE%8E%E8%81%94%E5%82%A8%E5%AE%A3%E5%B8%83%E5%8A%A0%E6%81%AF25%E4%B8%AA%E5%9F%BA%E7%82%B9)
1. [腾讯音乐被曝流失6400万月活](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E8%A2%AB%E6%9B%9D%E6%B5%81%E5%A4%B16400%E4%B8%87%E6%9C%88%E6%B4%BB)
1. [黄仁勋安全许可已被撤销](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80)
1. [小罗伯特唐尼无视华裔演员刘思慕](https://www.zhihu.com/search?q=%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E6%97%A0%E8%A7%86%E5%8D%8E%E8%A3%94%E6%BC%94%E5%91%98%E5%88%98%E6%80%9D%E6%85%95)
1. [华人厨师在美遇袭两名嫌犯被控谋杀罪](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E5%9C%A8%E7%BE%8E%E9%81%87%E8%A2%AD%E4%B8%A4%E5%90%8D%E5%AB%8C%E7%8A%AF%E8%A2%AB%E6%8E%A7%E8%B0%8B%E6%9D%80%E7%BD%AA)
1. [福建隧道火灾致26死](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB)
1. [《流浪地球3》首支片段发布](https://www.zhihu.com/search?q=%E3%80%8A%E6%B5%81%E6%B5%AA%E5%9C%B0%E7%90%833%E3%80%8B%E9%A6%96%E6%94%AF%E7%89%87%E6%AE%B5%E5%8F%91%E5%B8%83)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Thu Dec 10 2026 17:41:17 GMT+0800 (China Standard Time) -->

1. [为什么普通的中国厨师在美国纽约遭殴打致死，会引发纽约市长、美国总统和首富伊隆•马斯克的关注？](https://www.zhihu.com/question/2113327399152764700)
1. [怎样看待泰山挑山工抬3000斤变压器上南天门这件事？](https://www.zhihu.com/question/2113635062289847300)
1. [中国选手张云翼在Excel世界锦标赛决赛中夺冠，Excel竞赛究竟比什么？为啥也能成为一项竞技运动？](https://www.zhihu.com/question/2113966645064623900)
1. [梁杰财案中嫌犯在受害者失去意识后踩踏颈部，律师以「还是孩子」 求情，该说辞有何影响？站得住脚吗？](https://www.zhihu.com/question/2113709247225664000)
1. [音乐软件进入付费时代，腾讯音乐两年月活流失达 6400 万，为何会出现这种情况？QQ 音乐究竟怎么了？](https://www.zhihu.com/question/2113935603964420400)
1. [美国众议院全体起立，为梁杰财默哀，多名亚裔手持梁杰财黑白照片，为什么说「梁杰财全国行动日」很有必要？](https://www.zhihu.com/question/2114030240708220200)
1. [为什么很多年纪大的人夹菜喜欢在盘子里翻来覆去，夹起来又放下去，反复几次才夹起来吃？](https://www.zhihu.com/question/6386058711)
1. [「夹紧屁股」网红助眠法引热议，这种方法真的有用吗？背后原理是什么？](https://www.zhihu.com/question/2113285132669010400)
1. [这几年的国内电影动不动就是5个亿10个亿的高额拍摄成本，到底是怎么来的？是片酬贵，还是特效贵，还是？](https://www.zhihu.com/question/2102086169651692800)
1. [都说辣是痛觉，为什么还有那么多人喜欢吃辣？](https://www.zhihu.com/question/2106039367726784800)
1. [二战后德国首次选出一位极右翼州长，这在德国政坛意味着什么？将如何影响德国及欧盟政治格局？](https://www.zhihu.com/question/2113933582469174500)
1. [美国现任空军准将塔德·克拉克现身珠海航展观摩中国战机，他有何来头？此次现身释放了哪些信号？](https://www.zhihu.com/question/2113657037091628800)
1. [顺丰回应被指「明知骗局仍配合发货」，涉事人员全停职，代收货款已冻结，如何看待该回应？还有哪些疑问待解？](https://www.zhihu.com/question/2114097684562966000)
1. [美国顶流主播「甲亢哥」吃西湖醋鱼吃到后空翻，称这是完美的菜，这道菜符合多数外国食客的口味吗？](https://www.zhihu.com/question/2113713744870166800)
1. [11月乘用车销量前十中仅一款燃油车入榜，燃油车市场为何持续收缩？燃油车还有啥竞争优势？未来将走向何方？](https://www.zhihu.com/question/2113898444960167200)
1. [东北几乎不产小麦，当地的饺子和面条价格会不会比较高？](https://www.zhihu.com/question/2089097781768147700)
1. [公司承诺工作满十年发黄金胸章，拖了半年没发，女子称金价降了已亏几千块，希望把差价补上，公司应该补吗？](https://www.zhihu.com/question/2113958733361438700)
1. [温州博物馆靖康钱展位无实物放欢迎捐赠纸条，这种做法合适吗？](https://www.zhihu.com/question/2111887335872845300)
1. [梁杰财死因鉴定公布，死因为头部钝力创伤引发并发症，这一鉴定结果将为案件判决带来哪些关键转变？](https://www.zhihu.com/question/2114340241104565800)
1. [MiniMax Code 发布技术报告，有哪些亮点值得关注？](https://www.zhihu.com/question/2113999999180862500)
1. [国产手机出货大幅下滑，iPhone18Pro 系列涨价千元仍热销，原因是什么？](https://www.zhihu.com/question/2111870026898732500)
1. [《雄狮少年》制作方易动文化被法院列为被执行人，到底是怎么回事？](https://www.zhihu.com/question/2107566929963659300)
1. [美联储宣布加息 25 个基点，三月内迎来第二次加息，将会对市场带来哪些影响？](https://www.zhihu.com/question/2114253866179094000)
1. [LPL 赛区，有哪些未完全兑现天赋的选手？](https://www.zhihu.com/question/2037128121997120300)
1. [有一张余额为1元的卡，如果你不动卡里的钱，余额将每天翻一倍，你会选择从第几天起，再去动这张卡里的钱？](https://www.zhihu.com/question/2112424919866857500)
1. [如何评价综艺《后会友期》第九期？](https://www.zhihu.com/question/2114327168419360800)
1. [如何评价《无限大》游戏内容介绍？](https://www.zhihu.com/question/2113563358171604000)
1. [公测首日登顶免费榜总榜，《星布谷地》做对了什么？](https://www.zhihu.com/question/2112286837972661000)
1. [剧版《哈利·波特》发布终极预告 12 月 25 日开播，你看好这部剧集的故事还原度吗？](https://www.zhihu.com/question/2113853471518615000)
1. [如何看待饶毅就仇子龙基因编辑致死一事发文，称应对涉事家长进行追责？国内现有IIT政策需要进一步完善吗？](https://www.zhihu.com/question/2112877880149665000)
1. [如何看待虎牙因提供含有危害社会公德内容的网络表演，被没收违法所得587.5元、并处罚款2万元？](https://www.zhihu.com/question/2113330070840525600)
1. [河南滑县学生多盛一碗饭被指重大违纪，教育局通报系教师表述不当，涉事教师已调离，如何看待此次处理结果？](https://www.zhihu.com/question/2113782904920740000)
1. [女子购「2 大 1 小」自助餐套餐被告知限 0.6 米以下儿童，这合理吗？这算文字游戏吗？](https://www.zhihu.com/question/2113638702958244400)
1. [中戏演员称自己能十分钟脱稿表演、反季节穿甲拍戏，但片酬一天600实在没法接，这个价格是高了还是低了？](https://www.zhihu.com/question/2112142056915329000)
1. [12月7日中央政治局会议释放了哪些信号？对普通人有何影响？](https://www.zhihu.com/question/2113292723277120300)
1. [湖南一男子凌晨躺卧小区，保洁两次询问遭拒，男子后因自身疾病离世，家属索赔34万被法院驳回，如何解读？](https://www.zhihu.com/question/2112229342038325000)
1. [中国电信发布星辰大模型 Xing4.1-Preview，全栈国产化训练有哪些亮点？](https://www.zhihu.com/question/2113239430312076800)
1. [如何评价 2026 年 12 月 9 日电影《流浪地球3》主创团队发布首支片段【蚂蚁】？](https://www.zhihu.com/question/2113943134354806500)
1. [闹天空时，神仙打不过孙悟空；取经路上，孙悟空打不过妖怪。到底是神仙放水了？还是孙悟空放水了?](https://www.zhihu.com/question/1922202699388138800)
1. [公司聚餐，大家一起给领导敬酒，悄悄把酒杯里的酒倒了被领导看见，影响大吗？](https://www.zhihu.com/question/10733111722)
1. [特朗普称梁杰财遇害案有录像为证，不需要什么调查，有道理吗？本案调查的流程是怎样的？](https://www.zhihu.com/question/2113972215268107500)
1. [受珠海华发影响，城投债发行规模跌至近 10 年最低，如何看待珠海华发的近况？](https://www.zhihu.com/question/2113935086961948000)
1. [小米任命原特斯拉高管孔艳双负责零售运营，意味着啥？加上此前加入的宋钢，小米为何持续引进特斯拉核心高管？](https://www.zhihu.com/question/2113927611986605300)
1. [于东来称「35岁前心眼小，35岁后为自己、国家和社会努力」，为啥前后这么大改变？35岁真是分水岭吗？](https://www.zhihu.com/question/2113304877782849000)
1. [腾讯音乐被曝流失 6400 万月活，是真的吗？为啥用户流失了这么多？](https://www.zhihu.com/question/2113732610417504800)
1. [如何看待《富爸爸穷爸爸》作者罗伯特·清崎发出警告称「英伟达恐成首个倒下的 AI 巨头」？](https://www.zhihu.com/question/2113933189555283700)
1. [明明手机很无聊，却还是忍不住刷来刷去，这是为什么？](https://www.zhihu.com/question/53362344)
1. [曝iPhone 18系列销量约为5个国产旗舰系列总和的3.1倍，榜单有参考性吗？背后的原因是什么？](https://www.zhihu.com/question/2113098347644973800)
1. [卫健委称福建三明医改后医生平均薪资翻倍，是真的吗？医生年薪制这么香吗？](https://www.zhihu.com/question/2113197241129346600)
1. [乌克兰即使赢了能得到什么？](https://www.zhihu.com/question/2113995332346451700)
1. [数码博主王自如称头等舱第一排几乎人手一台 iPhoneDuo，该观察参考价值有多大？](https://www.zhihu.com/question/2112631423416940000)
1. [中国黄金储备跃居全球第三，黄金占总储备比例仅 8%，后续继续增持的考量是什么？](https://www.zhihu.com/question/2113653755526829800)
1. [如何看待数学领域被 AI 攻克？](https://www.zhihu.com/question/2112863561722632000)
1. [妻儿因木桥断裂坠河离世，丈夫称木桥存在管理过失，当地表示已履行警示职责，政府无责，这个说法站得住脚吗？](https://www.zhihu.com/question/2111866023108526000)
1. [明知道100℃开水几十秒不能杀菌，人们饭前还是坚持用开水烫碗筷的原因是什么？](https://www.zhihu.com/question/2112213200116650000)
1. [为什么大家会抗拒AI写出来的文章？](https://www.zhihu.com/question/2097099946616944400)
1. [Corrádi–Kátai 猜想被发起「哥猜项目」的答主们一起形式化证明，如何理解这种协作的意义？](https://www.zhihu.com/question/2113745664840679700)
1. [有哪些小众蔬菜，是好吃的？](https://www.zhihu.com/question/2112262895417545000)
1. [华人厨师梁杰财的去世能推动美国社会正视长久以来在美华裔的生存境遇问题吗？](https://www.zhihu.com/question/2113686834001863400)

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
<!-- 最后更新时间 Thu Dec 10 2026 22:36:11 GMT+0800 (China Standard Time) -->

1. [中央经济工作会议举行](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%A4%AE%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C%E4%BC%9A%E8%AE%AE%E4%B8%BE%E8%A1%8C%23&Refer=new_time)
1. [夫妻长期凌晨1点睡觉先后患癌](https://s.weibo.com//weibo?q=%23%E5%A4%AB%E5%A6%BB%E9%95%BF%E6%9C%9F%E5%87%8C%E6%99%A81%E7%82%B9%E7%9D%A1%E8%A7%89%E5%85%88%E5%90%8E%E6%82%A3%E7%99%8C%23&t=31&band_rank=1&Refer=top)
1. [适当提高退休人员基本养老金](https://s.weibo.com//weibo?q=%E9%80%82%E5%BD%93%E6%8F%90%E9%AB%98%E9%80%80%E4%BC%91%E4%BA%BA%E5%91%98%E5%9F%BA%E6%9C%AC%E5%85%BB%E8%80%81%E9%87%91&t=31&band_rank=2&Refer=top)
1. [中国小镇遥控器硬控全球市场](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%B0%8F%E9%95%87%E9%81%A5%E6%8E%A7%E5%99%A8%E7%A1%AC%E6%8E%A7%E5%85%A8%E7%90%83%E5%B8%82%E5%9C%BA%23&t=31&band_rank=3&Refer=top)
1. [LGD为九尾发布律师函](https://s.weibo.com//weibo?q=%23LGD%E4%B8%BA%E4%B9%9D%E5%B0%BE%E5%8F%91%E5%B8%83%E5%BE%8B%E5%B8%88%E5%87%BD%23&t=31&band_rank=4&Refer=top)
1. [云初令1男亲2女](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A41%E7%94%B7%E4%BA%B22%E5%A5%B3%23&t=31&band_rank=5&Refer=top)
1. [许飞承认王牌事件自己有主动性](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%89%BF%E8%AE%A4%E7%8E%8B%E7%89%8C%E4%BA%8B%E4%BB%B6%E8%87%AA%E5%B7%B1%E6%9C%89%E4%B8%BB%E5%8A%A8%E6%80%A7%23&t=31&band_rank=6&Refer=top)
1. [小米手表6](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%89%8B%E8%A1%A86&t=31&band_rank=7&Refer=top)
1. [孙颖莎4比3陈幸同](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E4%E6%AF%943%E9%99%88%E5%B9%B8%E5%90%8C&t=31&band_rank=8&Refer=top)
1. [陈幸同vs孙颖莎](https://s.weibo.com//weibo?q=%E9%99%88%E5%B9%B8%E5%90%8Cvs%E5%AD%99%E9%A2%96%E8%8E%8E&t=31&band_rank=9&Refer=top)
1. [女子收420万彩礼离婚转移5套房](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%94%B6420%E4%B8%87%E5%BD%A9%E7%A4%BC%E7%A6%BB%E5%A9%9A%E8%BD%AC%E7%A7%BB5%E5%A5%97%E6%88%BF%23&t=31&band_rank=10&Refer=top)
1. [玛莎拉蒂](https://s.weibo.com//weibo?q=%E7%8E%9B%E8%8E%8E%E6%8B%89%E8%92%82&t=31&band_rank=11&Refer=top)
1. [谷江山 史泽鲲](https://s.weibo.com//weibo?q=%E8%B0%B7%E6%B1%9F%E5%B1%B1%20%E5%8F%B2%E6%B3%BD%E9%B2%B2&t=31&band_rank=12&Refer=top)
1. [马天宇看到热搜并不知道你们怎么了](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%9C%8B%E5%88%B0%E7%83%AD%E6%90%9C%E5%B9%B6%E4%B8%8D%E7%9F%A5%E9%81%93%E4%BD%A0%E4%BB%AC%E6%80%8E%E4%B9%88%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [黄婷婷 满头白发很酷](https://s.weibo.com//weibo?q=%E9%BB%84%E5%A9%B7%E5%A9%B7%20%E6%BB%A1%E5%A4%B4%E7%99%BD%E5%8F%91%E5%BE%88%E9%85%B7&t=31&band_rank=14&Refer=top)
1. [梁杰财儿子将赴美参加葬礼](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%84%BF%E5%AD%90%E5%B0%86%E8%B5%B4%E7%BE%8E%E5%8F%82%E5%8A%A0%E8%91%AC%E7%A4%BC%23&t=31&band_rank=15&Refer=top)
1. [曝谷江山已婚](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%B0%B7%E6%B1%9F%E5%B1%B1%E5%B7%B2%E5%A9%9A%23&t=31&band_rank=16&Refer=top)
1. [虞书欣演技](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%E6%BC%94%E6%8A%80&t=31&band_rank=17&Refer=top)
1. [学校不能逼教师当狠人后还辞退](https://s.weibo.com//weibo?q=%23%E5%AD%A6%E6%A0%A1%E4%B8%8D%E8%83%BD%E9%80%BC%E6%95%99%E5%B8%88%E5%BD%93%E7%8B%A0%E4%BA%BA%E5%90%8E%E8%BF%98%E8%BE%9E%E9%80%80%23&t=31&band_rank=18&Refer=top)
1. [成龙曾呼吁大家不要移民](https://s.weibo.com//weibo?q=%23%E6%88%90%E9%BE%99%E6%9B%BE%E5%91%BC%E5%90%81%E5%A4%A7%E5%AE%B6%E4%B8%8D%E8%A6%81%E7%A7%BB%E6%B0%91%23&t=31&band_rank=19&Refer=top)
1. [玛莎拉蒂鸿蒙智行](https://s.weibo.com//weibo?q=%23%E7%8E%9B%E8%8E%8E%E6%8B%89%E8%92%82%E9%B8%BF%E8%92%99%E6%99%BA%E8%A1%8C%23&t=31&band_rank=20&Refer=top)
1. [厉娜 赛级忍人](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E8%B5%9B%E7%BA%A7%E5%BF%8D%E4%BA%BA&t=31&band_rank=21&Refer=top)
1. [师生互扇遭解聘别让老师不敢再管](https://s.weibo.com//weibo?q=%23%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E9%81%AD%E8%A7%A3%E8%81%98%E5%88%AB%E8%AE%A9%E8%80%81%E5%B8%88%E4%B8%8D%E6%95%A2%E5%86%8D%E7%AE%A1%23&t=31&band_rank=22&Refer=top)
1. [梁杰财老家已为其母备好救护车医生](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%80%81%E5%AE%B6%E5%B7%B2%E4%B8%BA%E5%85%B6%E6%AF%8D%E5%A4%87%E5%A5%BD%E6%95%91%E6%8A%A4%E8%BD%A6%E5%8C%BB%E7%94%9F%23&t=31&band_rank=23&Refer=top)
1. [成龙不靠亚裔身份闯好莱坞](https://s.weibo.com//weibo?q=%E6%88%90%E9%BE%99%E4%B8%8D%E9%9D%A0%E4%BA%9A%E8%A3%94%E8%BA%AB%E4%BB%BD%E9%97%AF%E5%A5%BD%E8%8E%B1%E5%9D%9E&t=31&band_rank=24&Refer=top)
1. [剧集十日终焉](https://s.weibo.com//weibo?q=%E5%89%A7%E9%9B%86%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89&t=31&band_rank=25&Refer=top)
1. [白小纯打雷补枪三连暴走](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%89%93%E9%9B%B7%E8%A1%A5%E6%9E%AA%E4%B8%89%E8%BF%9E%E6%9A%B4%E8%B5%B0%23&t=31&band_rank=26&Refer=top)
1. [小米1用户换小米18](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B31%E7%94%A8%E6%88%B7%E6%8D%A2%E5%B0%8F%E7%B1%B318%23&t=31&band_rank=27&Refer=top)
1. [CPI](https://s.weibo.com//weibo?q=CPI&t=31&band_rank=28&Refer=top)
1. [傅园慧又有名场面了](https://s.weibo.com//weibo?q=%23%E5%82%85%E5%9B%AD%E6%85%A7%E5%8F%88%E6%9C%89%E5%90%8D%E5%9C%BA%E9%9D%A2%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [小米18新一代钉子户专用机](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B318%E6%96%B0%E4%B8%80%E4%BB%A3%E9%92%89%E5%AD%90%E6%88%B7%E4%B8%93%E7%94%A8%E6%9C%BA%23&t=31&band_rank=30&Refer=top)
1. [黄子韬刘耀文发布会上吵起来了](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%AD%90%E9%9F%AC%E5%88%98%E8%80%80%E6%96%87%E5%8F%91%E5%B8%83%E4%BC%9A%E4%B8%8A%E5%90%B5%E8%B5%B7%E6%9D%A5%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [小米18](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B318&t=31&band_rank=32&Refer=top)
1. [女警拍禁毒片憋笑憋到捂脸](https://s.weibo.com//weibo?q=%E5%A5%B3%E8%AD%A6%E6%8B%8D%E7%A6%81%E6%AF%92%E7%89%87%E6%86%8B%E7%AC%91%E6%86%8B%E5%88%B0%E6%8D%82%E8%84%B8&t=31&band_rank=33&Refer=top)
1. [尊界V800刹车踏板支架已换金属件](https://s.weibo.com//weibo?q=%23%E5%B0%8A%E7%95%8CV800%E5%88%B9%E8%BD%A6%E8%B8%8F%E6%9D%BF%E6%94%AF%E6%9E%B6%E5%B7%B2%E6%8D%A2%E9%87%91%E5%B1%9E%E4%BB%B6%23&t=31&band_rank=34&Refer=top)
1. [甲亢哥为了踹倒机器人累惨了](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E4%B8%BA%E4%BA%86%E8%B8%B9%E5%80%92%E6%9C%BA%E5%99%A8%E4%BA%BA%E7%B4%AF%E6%83%A8%E4%BA%86%23&t=31&band_rank=35&Refer=top)
1. [人工智能就业影响监测评估](https://s.weibo.com//weibo?q=%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%B0%B1%E4%B8%9A%E5%BD%B1%E5%93%8D%E7%9B%91%E6%B5%8B%E8%AF%84%E4%BC%B0&t=31&band_rank=36&Refer=top)
1. [许飞在机场大厅哭到凌晨1点](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E5%9C%A8%E6%9C%BA%E5%9C%BA%E5%A4%A7%E5%8E%85%E5%93%AD%E5%88%B0%E5%87%8C%E6%99%A81%E7%82%B9&t=31&band_rank=37&Refer=top)
1. [曝韩汶栩结婚了](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9F%A9%E6%B1%B6%E6%A0%A9%E7%BB%93%E5%A9%9A%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [提高劳动报酬和居民收入两个比重](https://s.weibo.com//weibo?q=%23%E6%8F%90%E9%AB%98%E5%8A%B3%E5%8A%A8%E6%8A%A5%E9%85%AC%E5%92%8C%E5%B1%85%E6%B0%91%E6%94%B6%E5%85%A5%E4%B8%A4%E4%B8%AA%E6%AF%94%E9%87%8D%23&t=31&band_rank=39&Refer=top)
1. [甲亢哥被深圳全景震撼到词穷](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E8%A2%AB%E6%B7%B1%E5%9C%B3%E5%85%A8%E6%99%AF%E9%9C%87%E6%92%BC%E5%88%B0%E8%AF%8D%E7%A9%B7%23&t=31&band_rank=40&Refer=top)
1. [张萌又在暗示什么](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E5%8F%88%E5%9C%A8%E6%9A%97%E7%A4%BA%E4%BB%80%E4%B9%88%23&t=31&band_rank=41&Refer=top)
1. [也轮到朱珠演吃爱情的苦了](https://s.weibo.com//weibo?q=%23%E4%B9%9F%E8%BD%AE%E5%88%B0%E6%9C%B1%E7%8F%A0%E6%BC%94%E5%90%83%E7%88%B1%E6%83%85%E7%9A%84%E8%8B%A6%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [梁杰财表弟难过到几乎当场昏厥](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E8%A1%A8%E5%BC%9F%E9%9A%BE%E8%BF%87%E5%88%B0%E5%87%A0%E4%B9%8E%E5%BD%93%E5%9C%BA%E6%98%8F%E5%8E%A5%23&t=31&band_rank=43&Refer=top)
1. [云初令首日播放量不如灿如繁星](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4%E9%A6%96%E6%97%A5%E6%92%AD%E6%94%BE%E9%87%8F%E4%B8%8D%E5%A6%82%E7%81%BF%E5%A6%82%E7%B9%81%E6%98%9F&t=31&band_rank=44&Refer=top)
1. [沐言开心酱爸爸为梁杰财发声](https://s.weibo.com//weibo?q=%23%E6%B2%90%E8%A8%80%E5%BC%80%E5%BF%83%E9%85%B1%E7%88%B8%E7%88%B8%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=45&Refer=top)
1. [张萌质问马天宇为什么和公司艺人泄密](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E8%B4%A8%E9%97%AE%E9%A9%AC%E5%A4%A9%E5%AE%87%E4%B8%BA%E4%BB%80%E4%B9%88%E5%92%8C%E5%85%AC%E5%8F%B8%E8%89%BA%E4%BA%BA%E6%B3%84%E5%AF%86%23&t=31&band_rank=46&Refer=top)
1. [网红让老人喝西梅汁致其腹泻并录像](https://s.weibo.com//weibo?q=%23%E7%BD%91%E7%BA%A2%E8%AE%A9%E8%80%81%E4%BA%BA%E5%96%9D%E8%A5%BF%E6%A2%85%E6%B1%81%E8%87%B4%E5%85%B6%E8%85%B9%E6%B3%BB%E5%B9%B6%E5%BD%95%E5%83%8F%23&t=31&band_rank=47&Refer=top)
1. [云初令爱奇艺热度破9500](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%88%B1%E5%A5%87%E8%89%BA%E7%83%AD%E5%BA%A6%E7%A0%B49500%23&t=31&band_rank=48&Refer=top)
1. [小米18电池稳稳用5年](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B318%E7%94%B5%E6%B1%A0%E7%A8%B3%E7%A8%B3%E7%94%A85%E5%B9%B4%23&t=31&band_rank=49&Refer=top)
1. [梁杰财12月18日入殡](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A212%E6%9C%8818%E6%97%A5%E5%85%A5%E6%AE%A1%23&t=31&band_rank=50&Refer=top)
1. [总书记这样勉励文艺工作者](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E8%BF%99%E6%A0%B7%E5%8B%89%E5%8A%B1%E6%96%87%E8%89%BA%E5%B7%A5%E4%BD%9C%E8%80%85%23&Refer=new_time)
1. [闻到这8种气味请立刻离开](https://s.weibo.com//weibo?q=%E9%97%BB%E5%88%B0%E8%BF%998%E7%A7%8D%E6%B0%94%E5%91%B3%E8%AF%B7%E7%AB%8B%E5%88%BB%E7%A6%BB%E5%BC%80&t=31&band_rank=1&Refer=top)
1. [A股稳市政策](https://s.weibo.com//weibo?q=A%E8%82%A1%E7%A8%B3%E5%B8%82%E6%94%BF%E7%AD%96&t=31&band_rank=2&Refer=top)
1. [解码中国能源安全底气](https://s.weibo.com//weibo?q=%23%E8%A7%A3%E7%A0%81%E4%B8%AD%E5%9B%BD%E8%83%BD%E6%BA%90%E5%AE%89%E5%85%A8%E5%BA%95%E6%B0%94%23&t=31&band_rank=3&Refer=top)
1. [美联储今年第二次加息](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E8%81%94%E5%82%A8%E4%BB%8A%E5%B9%B4%E7%AC%AC%E4%BA%8C%E6%AC%A1%E5%8A%A0%E6%81%AF%23&t=31&band_rank=4&Refer=top)
1. [云初令首日热度超逐玉](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%A6%96%E6%97%A5%E7%83%AD%E5%BA%A6%E8%B6%85%E9%80%90%E7%8E%89%23&t=31&band_rank=5&Refer=top)
1. [英雄联盟](https://s.weibo.com//weibo?q=%E8%8B%B1%E9%9B%84%E8%81%94%E7%9B%9F&t=31&band_rank=6&Refer=top)
1. [美国12月利率决议](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%9B%BD12%E6%9C%88%E5%88%A9%E7%8E%87%E5%86%B3%E8%AE%AE&t=31&band_rank=7&Refer=top)
1. [阿森纳2比4皇马](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B32%E6%AF%944%E7%9A%87%E9%A9%AC&t=31&band_rank=8&Refer=top)
1. [美主持人怒怼议员别管凶手想啥](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E4%B8%BB%E6%8C%81%E4%BA%BA%E6%80%92%E6%80%BC%E8%AE%AE%E5%91%98%E5%88%AB%E7%AE%A1%E5%87%B6%E6%89%8B%E6%83%B3%E5%95%A5%23&t=31&band_rank=9&Refer=top)
1. [云初令首日热度的含金量](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%A6%96%E6%97%A5%E7%83%AD%E5%BA%A6%E7%9A%84%E5%90%AB%E9%87%91%E9%87%8F%23&t=31&band_rank=10&Refer=top)
1. [钟鸿森 Faker](https://s.weibo.com//weibo?q=%E9%92%9F%E9%B8%BF%E6%A3%AE%20Faker&t=31&band_rank=11&Refer=top)
1. [刘亦菲三次发声全是逆风局](https://s.weibo.com//weibo?q=%23%E5%88%98%E4%BA%A6%E8%8F%B2%E4%B8%89%E6%AC%A1%E5%8F%91%E5%A3%B0%E5%85%A8%E6%98%AF%E9%80%86%E9%A3%8E%E5%B1%80%23&t=31&band_rank=12&Refer=top)
1. [阿森纳vs皇家马德里](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B3vs%E7%9A%87%E5%AE%B6%E9%A9%AC%E5%BE%B7%E9%87%8C&t=31&band_rank=13&Refer=top)
1. [印度人凌晨排队办中国签证](https://s.weibo.com//weibo?q=%E5%8D%B0%E5%BA%A6%E4%BA%BA%E5%87%8C%E6%99%A8%E6%8E%92%E9%98%9F%E5%8A%9E%E4%B8%AD%E5%9B%BD%E7%AD%BE%E8%AF%81&t=31&band_rank=14&Refer=top)
1. [好莱坞对梁杰财遇害集体冷漠](https://s.weibo.com//weibo?q=%E5%A5%BD%E8%8E%B1%E5%9D%9E%E5%AF%B9%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E9%9B%86%E4%BD%93%E5%86%B7%E6%BC%A0&t=31&band_rank=15&Refer=top)
1. [梁杰财的妻子没在广东](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E7%9A%84%E5%A6%BB%E5%AD%90%E6%B2%A1%E5%9C%A8%E5%B9%BF%E4%B8%9C%23&t=31&band_rank=16&Refer=top)
1. [美联储点阵图2027加息几次](https://s.weibo.com//weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E7%82%B9%E9%98%B5%E5%9B%BE2027%E5%8A%A0%E6%81%AF%E5%87%A0%E6%AC%A1&t=31&band_rank=17&Refer=top)
1. [孙颖莎 王楚钦](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%20%E7%8E%8B%E6%A5%9A%E9%92%A6&t=31&band_rank=18&Refer=top)
1. [WorkBuddy删完一天工作](https://s.weibo.com//weibo?q=WorkBuddy%E5%88%A0%E5%AE%8C%E4%B8%80%E5%A4%A9%E5%B7%A5%E4%BD%9C&t=31&band_rank=19&Refer=top)
1. [云初令拍出了虞书欣的人生镜头](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E6%8B%8D%E5%87%BA%E4%BA%86%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%9A%84%E4%BA%BA%E7%94%9F%E9%95%9C%E5%A4%B4%23&t=31&band_rank=20&Refer=top)
1. [被捅77刀女工儿子不相信妈妈去世](https://s.weibo.com//weibo?q=%23%E8%A2%AB%E6%8D%8577%E5%88%80%E5%A5%B3%E5%B7%A5%E5%84%BF%E5%AD%90%E4%B8%8D%E7%9B%B8%E4%BF%A1%E5%A6%88%E5%A6%88%E5%8E%BB%E4%B8%96%23&t=31&band_rank=21&Refer=top)
1. [美联储加息落地金价跳水](https://s.weibo.com//weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E5%8A%A0%E6%81%AF%E8%90%BD%E5%9C%B0%E9%87%91%E4%BB%B7%E8%B7%B3%E6%B0%B4&t=31&band_rank=22&Refer=top)
1. [王楚钦不适应温特防弧](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E4%B8%8D%E9%80%82%E5%BA%94%E6%B8%A9%E7%89%B9%E9%98%B2%E5%BC%A7&t=31&band_rank=23&Refer=top)
1. [亿万富翁继承人嫌保姆点龙虾沙拉](https://s.weibo.com//weibo?q=%E4%BA%BF%E4%B8%87%E5%AF%8C%E7%BF%81%E7%BB%A7%E6%89%BF%E4%BA%BA%E5%AB%8C%E4%BF%9D%E5%A7%86%E7%82%B9%E9%BE%99%E8%99%BE%E6%B2%99%E6%8B%89&t=31&band_rank=24&Refer=top)
1. [肖战遭AI盗脸剧方打码改名试图规避](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E9%81%ADAI%E7%9B%97%E8%84%B8%E5%89%A7%E6%96%B9%E6%89%93%E7%A0%81%E6%94%B9%E5%90%8D%E8%AF%95%E5%9B%BE%E8%A7%84%E9%81%BF%23&t=31&band_rank=25&Refer=top)
1. [孙颖莎 香港总决赛](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%20%E9%A6%99%E6%B8%AF%E6%80%BB%E5%86%B3%E8%B5%9B&t=31&band_rank=26&Refer=top)
1. [杨有林受贿22.14亿余元](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E6%9C%89%E6%9E%97%E5%8F%97%E8%B4%BF22.14%E4%BA%BF%E4%BD%99%E5%85%83%23&t=31&band_rank=27&Refer=top)
1. [小罗伯特唐尼发了和刘思慕互动](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E5%8F%91%E4%BA%86%E5%92%8C%E5%88%98%E6%80%9D%E6%85%95%E4%BA%92%E5%8A%A8&t=31&band_rank=28&Refer=top)
1. [林一王牌对王牌](https://s.weibo.com//weibo?q=%E6%9E%97%E4%B8%80%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C&t=31&band_rank=29&Refer=top)
1. [后会友期丢掉第一的原因](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E4%B8%A2%E6%8E%89%E7%AC%AC%E4%B8%80%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=30&Refer=top)
1. [1999年是张卫健带谢娜上的快本](https://s.weibo.com//weibo?q=%231999%E5%B9%B4%E6%98%AF%E5%BC%A0%E5%8D%AB%E5%81%A5%E5%B8%A6%E8%B0%A2%E5%A8%9C%E4%B8%8A%E7%9A%84%E5%BF%AB%E6%9C%AC%23&t=31&band_rank=31&Refer=top)
1. [33说不是所有人都是Faker](https://s.weibo.com//weibo?q=%2333%E8%AF%B4%E4%B8%8D%E6%98%AF%E6%89%80%E6%9C%89%E4%BA%BA%E9%83%BD%E6%98%AFFaker%23&t=31&band_rank=32&Refer=top)
1. [孙千素颜美成这样还会有什么烦恼](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E7%B4%A0%E9%A2%9C%E7%BE%8E%E6%88%90%E8%BF%99%E6%A0%B7%E8%BF%98%E4%BC%9A%E6%9C%89%E4%BB%80%E4%B9%88%E7%83%A6%E6%81%BC%23&t=31&band_rank=33&Refer=top)
1. [终于懂为啥有人那么爱妈妈了](https://s.weibo.com//weibo?q=%E7%BB%88%E4%BA%8E%E6%87%82%E4%B8%BA%E5%95%A5%E6%9C%89%E4%BA%BA%E9%82%A3%E4%B9%88%E7%88%B1%E5%A6%88%E5%A6%88%E4%BA%86&t=31&band_rank=34&Refer=top)
1. [白小纯同款的卫生巾](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%90%8C%E6%AC%BE%E7%9A%84%E5%8D%AB%E7%94%9F%E5%B7%BE%23&t=31&band_rank=35&Refer=top)
1. [离职沟通会上手机突然恢复出厂设置](https://s.weibo.com//weibo?q=%23%E7%A6%BB%E8%81%8C%E6%B2%9F%E9%80%9A%E4%BC%9A%E4%B8%8A%E6%89%8B%E6%9C%BA%E7%AA%81%E7%84%B6%E6%81%A2%E5%A4%8D%E5%87%BA%E5%8E%82%E8%AE%BE%E7%BD%AE%23&t=31&band_rank=36&Refer=top)
1. [字节办公椅闲鱼炒到350](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%82%E5%8A%9E%E5%85%AC%E6%A4%85%E9%97%B2%E9%B1%BC%E7%82%92%E5%88%B0350%23&t=31&band_rank=37&Refer=top)
1. [林诗栋被日本选手打无奈了](https://s.weibo.com//weibo?q=%23%E6%9E%97%E8%AF%97%E6%A0%8B%E8%A2%AB%E6%97%A5%E6%9C%AC%E9%80%89%E6%89%8B%E6%89%93%E6%97%A0%E5%A5%88%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [Suk说别管我是跟伞兵说的](https://s.weibo.com//weibo?q=%23Suk%E8%AF%B4%E5%88%AB%E7%AE%A1%E6%88%91%E6%98%AF%E8%B7%9F%E4%BC%9E%E5%85%B5%E8%AF%B4%E7%9A%84%23&t=31&band_rank=39&Refer=top)
1. [自助烤肉蘸料糊成高脂水泥](https://s.weibo.com//weibo?q=%E8%87%AA%E5%8A%A9%E7%83%A4%E8%82%89%E8%98%B8%E6%96%99%E7%B3%8A%E6%88%90%E9%AB%98%E8%84%82%E6%B0%B4%E6%B3%A5&t=31&band_rank=40&Refer=top)
1. [闺蜜办婚礼花50万老公只占一桌](https://s.weibo.com//weibo?q=%E9%97%BA%E8%9C%9C%E5%8A%9E%E5%A9%9A%E7%A4%BC%E8%8A%B150%E4%B8%87%E8%80%81%E5%85%AC%E5%8F%AA%E5%8D%A0%E4%B8%80%E6%A1%8C&t=31&band_rank=41&Refer=top)
1. [谷建芬起诉抖音](https://s.weibo.com//weibo?q=%23%E8%B0%B7%E5%BB%BA%E8%8A%AC%E8%B5%B7%E8%AF%89%E6%8A%96%E9%9F%B3%23&t=31&band_rank=42&Refer=top)
1. [入冬第一天27岁小伙一觉起来脑梗死](https://s.weibo.com//weibo?q=%23%E5%85%A5%E5%86%AC%E7%AC%AC%E4%B8%80%E5%A4%A927%E5%B2%81%E5%B0%8F%E4%BC%99%E4%B8%80%E8%A7%89%E8%B5%B7%E6%9D%A5%E8%84%91%E6%A2%97%E6%AD%BB%23&t=31&band_rank=43&Refer=top)
1. [张本智和赢球后瘫坐到地上](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C%E8%B5%A2%E7%90%83%E5%90%8E%E7%98%AB%E5%9D%90%E5%88%B0%E5%9C%B0%E4%B8%8A%23&t=31&band_rank=44&Refer=top)
1. [虞书欣张云龙云初令路人进场](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%BC%A0%E4%BA%91%E9%BE%99%E4%BA%91%E5%88%9D%E4%BB%A4%E8%B7%AF%E4%BA%BA%E8%BF%9B%E5%9C%BA%23&t=31&band_rank=45&Refer=top)
1. [梁杰财家属募款最新目标1210万美元](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%AE%B6%E5%B1%9E%E5%8B%9F%E6%AC%BE%E6%9C%80%E6%96%B0%E7%9B%AE%E6%A0%871210%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=46&Refer=top)
1. [喜茶加盟商亏到哭](https://s.weibo.com//weibo?q=%E5%96%9C%E8%8C%B6%E5%8A%A0%E7%9B%9F%E5%95%86%E4%BA%8F%E5%88%B0%E5%93%AD&t=31&band_rank=47&Refer=top)
1. [A股突然爆出天量发生了什么](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E7%AA%81%E7%84%B6%E7%88%86%E5%87%BA%E5%A4%A9%E9%87%8F%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23&t=31&band_rank=48&Refer=top)
1. [敖瑞鹏王玉雯刚开机就亲上了](https://s.weibo.com//weibo?q=%23%E6%95%96%E7%91%9E%E9%B9%8F%E7%8E%8B%E7%8E%89%E9%9B%AF%E5%88%9A%E5%BC%80%E6%9C%BA%E5%B0%B1%E4%BA%B2%E4%B8%8A%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [云初令 短剧感](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4%20%E7%9F%AD%E5%89%A7%E6%84%9F&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
