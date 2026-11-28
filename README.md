# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-11-29 04:06:11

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
<!-- 最后更新时间 Sat Nov 28 2026 22:29:15 GMT+0800 (China Standard Time) -->

1. [女子身高153难买衣服怒而自己做](https://so.toutiao.com/search?keyword=女子身高153难买衣服怒而自己做)
1. [我军45架艘次军机舰船位台岛周边活动](https://so.toutiao.com/search?keyword=我军45架艘次军机舰船位台岛周边活动)
1. [“冰雪+”释放消费热动能](https://so.toutiao.com/search?keyword=“冰雪+”释放消费热动能)
1. [巴航天员为何只在中国空间站待几天](https://so.toutiao.com/search?keyword=巴航天员为何只在中国空间站待几天)
1. [胸外科专家陈乾坤离世](https://so.toutiao.com/search?keyword=胸外科专家陈乾坤离世)
1. [霍启山娜然宣布恋情](https://so.toutiao.com/search?keyword=霍启山娜然宣布恋情)
1. [航天员返航为何要等待返回窗口](https://so.toutiao.com/search?keyword=航天员返航为何要等待返回窗口)
1. [汤洪波祝贺巴航天员完成任务](https://so.toutiao.com/search?keyword=汤洪波祝贺巴航天员完成任务)
1. [张凯丽否认92岁母亲二次换肾](https://so.toutiao.com/search?keyword=张凯丽否认92岁母亲二次换肾)
1. [张怡宁久违露面出席活动](https://so.toutiao.com/search?keyword=张怡宁久违露面出席活动)
1. [新疆一高速公路发生泥石流？假的](https://so.toutiao.com/search?keyword=新疆一高速公路发生泥石流？假的)
1. [塞尔维亚反对派为何迅速清算武契奇](https://so.toutiao.com/search?keyword=塞尔维亚反对派为何迅速清算武契奇)
1. [王霜任意球破门](https://so.toutiao.com/search?keyword=王霜任意球破门)
1. [52人摘橘仅留10元警方提级办理](https://so.toutiao.com/search?keyword=52人摘橘仅留10元警方提级办理)
1. [前深绿媒体人称主张和平统一](https://so.toutiao.com/search?keyword=前深绿媒体人称主张和平统一)
1. [印度加速载人航天进程难度有多大](https://so.toutiao.com/search?keyword=印度加速载人航天进程难度有多大)
1. [神舟对接从两天到三个半小时背后](https://so.toutiao.com/search?keyword=神舟对接从两天到三个半小时背后)
1. [官方通报小学卖惨骗捐](https://so.toutiao.com/search?keyword=官方通报小学卖惨骗捐)
1. [国乒职业生涯不再单行道](https://so.toutiao.com/search?keyword=国乒职业生涯不再单行道)
1. [珠海籍歼-10C飞行员郭晓军排面拉满](https://so.toutiao.com/search?keyword=珠海籍歼-10C飞行员郭晓军排面拉满)
1. [金饰克价涨到1093元](https://so.toutiao.com/search?keyword=金饰克价涨到1093元)
1. [iPhone Duo开合超63万次无法闭合](https://so.toutiao.com/search?keyword=iPhone%20Duo开合超63万次无法闭合)
1. [陈吉宁等被查 中纪委发声](https://so.toutiao.com/search?keyword=陈吉宁等被查%20中纪委发声)
1. [男子打扫卫生滑倒被垃圾铲刺穿身体](https://so.toutiao.com/search?keyword=男子打扫卫生滑倒被垃圾铲刺穿身体)
1. [10岁姐姐教育不想上学的弟弟气场拉满](https://so.toutiao.com/search?keyword=10岁姐姐教育不想上学的弟弟气场拉满)
1. [歼-35A是什么定位](https://so.toutiao.com/search?keyword=歼-35A是什么定位)
1. [伊朗伊斯兰革命卫队推出新型无人机](https://so.toutiao.com/search?keyword=伊朗伊斯兰革命卫队推出新型无人机)
1. [法国为何要欢迎中国车企建厂](https://so.toutiao.com/search?keyword=法国为何要欢迎中国车企建厂)
1. [大众被印度要求补税12亿美元意味什么](https://so.toutiao.com/search?keyword=大众被印度要求补税12亿美元意味什么)
1. [男子花42元买彩票中625万](https://so.toutiao.com/search?keyword=男子花42元买彩票中625万)
1. [司机捡手机要100元辛苦费 乘客报警](https://so.toutiao.com/search?keyword=司机捡手机要100元辛苦费%20乘客报警)
1. [著名表演艺术家章兰逝世](https://so.toutiao.com/search?keyword=著名表演艺术家章兰逝世)
1. [专家：中国无惧特朗普新关税讹诈](https://so.toutiao.com/search?keyword=专家：中国无惧特朗普新关税讹诈)
1. [学者：英伟达的信用担保风险还在](https://so.toutiao.com/search?keyword=学者：英伟达的信用担保风险还在)
1. [巴基斯坦将11月25日设为航天纪念日](https://so.toutiao.com/search?keyword=巴基斯坦将11月25日设为航天纪念日)
1. [血压130/81mmHg不再算正常了吗](https://so.toutiao.com/search?keyword=血压130/81mmHg不再算正常了吗)
1. [国常会稳市力度与前景分析](https://so.toutiao.com/search?keyword=国常会稳市力度与前景分析)
1. [实测小米海信海尔电视开机仍有广告](https://so.toutiao.com/search?keyword=实测小米海信海尔电视开机仍有广告)
1. [3名回地球航天员收到天宫神秘礼物](https://so.toutiao.com/search?keyword=3名回地球航天员收到天宫神秘礼物)
1. [网传徐嘉余王冰冰登记结婚](https://so.toutiao.com/search?keyword=网传徐嘉余王冰冰登记结婚)
1. [贸易壁垒不断涌现中国经济怎么走](https://so.toutiao.com/search?keyword=贸易壁垒不断涌现中国经济怎么走)
1. [神二十三号飞船将带回神秘礼物](https://so.toutiao.com/search?keyword=神二十三号飞船将带回神秘礼物)
1. [雪饼猴用金箍棒当雪杖](https://so.toutiao.com/search?keyword=雪饼猴用金箍棒当雪杖)
1. [微博国际文化交流之夜在香港举行](https://so.toutiao.com/search?keyword=微博国际文化交流之夜在香港举行)
1. [交接后航天员飞成一圈对镜头打招呼](https://so.toutiao.com/search?keyword=交接后航天员飞成一圈对镜头打招呼)
1. [乌克兰男性为躲征召和岳母结婚](https://so.toutiao.com/search?keyword=乌克兰男性为躲征召和岳母结婚)
1. [14岁220cm高女孩攻防两端统治赛场](https://so.toutiao.com/search?keyword=14岁220cm高女孩攻防两端统治赛场)
1. [专家：中国应打响对美金融科技反击战](https://so.toutiao.com/search?keyword=专家：中国应打响对美金融科技反击战)
1. [国乒小将在乒乓球世青赛收获9金](https://so.toutiao.com/search?keyword=国乒小将在乒乓球世青赛收获9金)
1. [燃油车未来将何去何从](https://so.toutiao.com/search?keyword=燃油车未来将何去何从)
1. [特朗普又连发深圳APEC照片](https://so.toutiao.com/search?keyword=特朗普又连发深圳APEC照片)
1. [“数”读前10月规上工业企业利润](https://so.toutiao.com/search?keyword=“数”读前10月规上工业企业利润)
1. [魏建军回应长城销量从第一掉到第九](https://so.toutiao.com/search?keyword=魏建军回应长城销量从第一掉到第九)
1. [三只松鼠让员工住毛坯房是鼠目寸光](https://so.toutiao.com/search?keyword=三只松鼠让员工住毛坯房是鼠目寸光)
1. [央行新规取消贷款罚息利率上下限](https://so.toutiao.com/search?keyword=央行新规取消贷款罚息利率上下限)
1. [过半美国人认为中国正在胜出](https://so.toutiao.com/search?keyword=过半美国人认为中国正在胜出)
1. [油价将于12月10日24时调整](https://so.toutiao.com/search?keyword=油价将于12月10日24时调整)
1. [魏德尔：乌应将“俄语地区”割让给俄](https://so.toutiao.com/search?keyword=魏德尔：乌应将“俄语地区”割让给俄)
1. [于东来现身深圳分享蹦迪视频](https://so.toutiao.com/search?keyword=于东来现身深圳分享蹦迪视频)
1. [76人大胜步行者 詹姆斯迎篮板里程碑](https://so.toutiao.com/search?keyword=76人大胜步行者%20詹姆斯迎篮板里程碑)
1. [孔子其实根本不姓孔](https://so.toutiao.com/search?keyword=孔子其实根本不姓孔)
1. [牺牲99年后烈士英名镌刻进烈士陵园](https://so.toutiao.com/search?keyword=牺牲99年后烈士英名镌刻进烈士陵园)
1. [科创板一天收复全年跌幅](https://so.toutiao.com/search?keyword=科创板一天收复全年跌幅)
1. [梁咏琪红馆演唱会母女同台](https://so.toutiao.com/search?keyword=梁咏琪红馆演唱会母女同台)
1. [骑手送餐途中遇火情教科书式处理](https://so.toutiao.com/search?keyword=骑手送餐途中遇火情教科书式处理)
1. [专家：这轮底部大概率稳了](https://so.toutiao.com/search?keyword=专家：这轮底部大概率稳了)
1. [媒体：跳槽不是“偷人”](https://so.toutiao.com/search?keyword=媒体：跳槽不是“偷人”)
1. [69岁葛优带儿子逛商场](https://so.toutiao.com/search?keyword=69岁葛优带儿子逛商场)
1. [河南气温开启过山车模式](https://so.toutiao.com/search?keyword=河南气温开启过山车模式)
1. [董明珠回应不招留学生争议](https://so.toutiao.com/search?keyword=董明珠回应不招留学生争议)
1. [媒体：把遥控器的第一下还给观众](https://so.toutiao.com/search?keyword=媒体：把遥控器的第一下还给观众)
1. [梁靖崑将赴俄超打球](https://so.toutiao.com/search?keyword=梁靖崑将赴俄超打球)
1. [印尼前总统佐科心腹被指密谋叛国](https://so.toutiao.com/search?keyword=印尼前总统佐科心腹被指密谋叛国)
1. [广电新规首日部分电视仍有开机广告](https://so.toutiao.com/search?keyword=广电新规首日部分电视仍有开机广告)
1. [厉娜前经纪人张阿瞳发文](https://so.toutiao.com/search?keyword=厉娜前经纪人张阿瞳发文)
1. [黄金强势反击应验了什么](https://so.toutiao.com/search?keyword=黄金强势反击应验了什么)
1. [日本大幅抛售美债背后](https://so.toutiao.com/search?keyword=日本大幅抛售美债背后)
1. [普京与印度AI领域天才少年自拍](https://so.toutiao.com/search?keyword=普京与印度AI领域天才少年自拍)
1. [曝76人有意交易得到杰伦·史密斯](https://so.toutiao.com/search?keyword=曝76人有意交易得到杰伦·史密斯)
1. [《两京十五日》如何重塑传奇剧品格](https://so.toutiao.com/search?keyword=《两京十五日》如何重塑传奇剧品格)
1. [哪些解放军主力装备将亮相中国航展](https://so.toutiao.com/search?keyword=哪些解放军主力装备将亮相中国航展)
1. [商家出餐晚了配送超时由谁担责](https://so.toutiao.com/search?keyword=商家出餐晚了配送超时由谁担责)
1. [陈数回应和成毅是天选母子](https://so.toutiao.com/search?keyword=陈数回应和成毅是天选母子)
1. [AI服务器卖爆了为何厂商却不赚钱](https://so.toutiao.com/search?keyword=AI服务器卖爆了为何厂商却不赚钱)
1. [NBA杯小组赛出线形势](https://so.toutiao.com/search?keyword=NBA杯小组赛出线形势)
1. [苏起点出台湾最大盲点](https://so.toutiao.com/search?keyword=苏起点出台湾最大盲点)
1. [乌称无意将俄乌冲突扩展至利比亚](https://so.toutiao.com/search?keyword=乌称无意将俄乌冲突扩展至利比亚)
1. [田志希谈混团世界杯感受](https://so.toutiao.com/search?keyword=田志希谈混团世界杯感受)
1. [媒体：新规把电视第一屏还给直播](https://so.toutiao.com/search?keyword=媒体：新规把电视第一屏还给直播)
1. [意总理：俄乌冲突绝不能蔓延到地中海](https://so.toutiao.com/search?keyword=意总理：俄乌冲突绝不能蔓延到地中海)
1. [车展外国观众纷纷围观小鹏机器人](https://so.toutiao.com/search?keyword=车展外国观众纷纷围观小鹏机器人)
1. [个人大额存单起点降至10万元](https://so.toutiao.com/search?keyword=个人大额存单起点降至10万元)
1. [邵永灵：乌将战火外溢引盟友不满](https://so.toutiao.com/search?keyword=邵永灵：乌将战火外溢引盟友不满)
1. [女子怀疑大爷偷拍 民警查手机无证据](https://so.toutiao.com/search?keyword=女子怀疑大爷偷拍%20民警查手机无证据)
1. [SpaceX星链业务核心高管离职](https://so.toutiao.com/search?keyword=SpaceX星链业务核心高管离职)
1. [光纤为何成为俄乌疯抢的军需物资](https://so.toutiao.com/search?keyword=光纤为何成为俄乌疯抢的军需物资)
1. [国家队抄底力度已超“924”](https://so.toutiao.com/search?keyword=国家队抄底力度已超“924”)
1. [武契奇称一旦绝食将不接受救治](https://so.toutiao.com/search?keyword=武契奇称一旦绝食将不接受救治)
1. [我国知识产权创造量质齐升](https://so.toutiao.com/search?keyword=我国知识产权创造量质齐升)
1. [博主：现金为王时代到来](https://so.toutiao.com/search?keyword=博主：现金为王时代到来)
1. [原来鹅毛大雪是真的](https://so.toutiao.com/search?keyword=原来鹅毛大雪是真的)
1. [又一家车企宣布停产燃油车](https://so.toutiao.com/search?keyword=又一家车企宣布停产燃油车)
1. [正部级蓝天立被判死缓](https://so.toutiao.com/search?keyword=正部级蓝天立被判死缓)
1. [董明珠当魏建军面数次训斥员工](https://so.toutiao.com/search?keyword=董明珠当魏建军面数次训斥员工)
1. [新版九年级下册教材未正式出版](https://so.toutiao.com/search?keyword=新版九年级下册教材未正式出版)
1. [刘亦菲黑色短裙造型](https://so.toutiao.com/search?keyword=刘亦菲黑色短裙造型)
1. [50余人摘走数百斤橘子仅留下10元](https://so.toutiao.com/search?keyword=50余人摘走数百斤橘子仅留下10元)
1. [被ICE拘留的中国博士被挖出新背景](https://so.toutiao.com/search?keyword=被ICE拘留的中国博士被挖出新背景)
1. [巴基斯坦航天员离开地球的48小时](https://so.toutiao.com/search?keyword=巴基斯坦航天员离开地球的48小时)
1. [央行发布人民币存贷款利率管理规定](https://so.toutiao.com/search?keyword=央行发布人民币存贷款利率管理规定)
1. [菲军方为何主动替解放军行动找理由](https://so.toutiao.com/search?keyword=菲军方为何主动替解放军行动找理由)
1. [特朗普女婿为何罕见警告以色列](https://so.toutiao.com/search?keyword=特朗普女婿为何罕见警告以色列)
1. [大众被建议卖身中国让德国人吵翻了](https://so.toutiao.com/search?keyword=大众被建议卖身中国让德国人吵翻了)
1. [特朗普：普京若想来G20当然可以](https://so.toutiao.com/search?keyword=特朗普：普京若想来G20当然可以)
1. [孕妇生下裹着完整胎膜的宝宝](https://so.toutiao.com/search?keyword=孕妇生下裹着完整胎膜的宝宝)
1. [华为概念股集体涨停](https://so.toutiao.com/search?keyword=华为概念股集体涨停)
1. [胡歌刘涛新剧吻戏路透](https://so.toutiao.com/search?keyword=胡歌刘涛新剧吻戏路透)
1. [电视开机广告被禁意义有多大](https://so.toutiao.com/search?keyword=电视开机广告被禁意义有多大)
1. [如何养出健康好肝脏](https://so.toutiao.com/search?keyword=如何养出健康好肝脏)
1. [海康威视取消大小周遭员工抵制](https://so.toutiao.com/search?keyword=海康威视取消大小周遭员工抵制)
1. [为何说内塔尼亚胡竞选翻盘可能性不小](https://so.toutiao.com/search?keyword=为何说内塔尼亚胡竞选翻盘可能性不小)
1. [三只松鼠就员工宿舍脏乱差致歉](https://so.toutiao.com/search?keyword=三只松鼠就员工宿舍脏乱差致歉)
1. [国家队抄底A股释放什么信号](https://so.toutiao.com/search?keyword=国家队抄底A股释放什么信号)
1. [靳伟辞去北京市副市长职务](https://so.toutiao.com/search?keyword=靳伟辞去北京市副市长职务)
1. [王菲22年前专访视频再引关注](https://so.toutiao.com/search?keyword=王菲22年前专访视频再引关注)
1. [特朗普称奥巴马把普京踢出G8是羞辱](https://so.toutiao.com/search?keyword=特朗普称奥巴马把普京踢出G8是羞辱)
1. [奥迪Q9首发亮相](https://so.toutiao.com/search?keyword=奥迪Q9首发亮相)
1. [3.8万管孕妇血样被偷运的三重警示](https://so.toutiao.com/search?keyword=3.8万管孕妇血样被偷运的三重警示)
1. [解放军借珠海航展要传达什么信号](https://so.toutiao.com/search?keyword=解放军借珠海航展要传达什么信号)
1. [马光远：此次稳市政策释放重磅信号](https://so.toutiao.com/search?keyword=马光远：此次稳市政策释放重磅信号)
1. [红军烈士后人终于找到先辈安息之所](https://so.toutiao.com/search?keyword=红军烈士后人终于找到先辈安息之所)
1. [比亚迪仰望汽车高管：仰望就是仰望](https://so.toutiao.com/search?keyword=比亚迪仰望汽车高管：仰望就是仰望)
1. [俄方为何一边展示善意一边敲打日本](https://so.toutiao.com/search?keyword=俄方为何一边展示善意一边敲打日本)
1. [岛内舆论：唯两岸合作能破除美方勒索](https://so.toutiao.com/search?keyword=岛内舆论：唯两岸合作能破除美方勒索)
1. [新一届江苏省委常委亮相](https://so.toutiao.com/search?keyword=新一届江苏省委常委亮相)
1. [神24到底有多重要](https://so.toutiao.com/search?keyword=神24到底有多重要)
1. [胡兵自曝已15年没谈过恋爱](https://so.toutiao.com/search?keyword=胡兵自曝已15年没谈过恋爱)
1. [俄军空天军副司令为何被查](https://so.toutiao.com/search?keyword=俄军空天军副司令为何被查)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sun Nov 29 2026 04:54:11 GMT+0800 (China Standard Time) -->

1. [台湾地区九合一选举](https://www.zhihu.com/search?q=%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E4%B9%9D%E5%90%88%E4%B8%80%E9%80%89%E4%B8%BE)
1. [腾讯元宝被曝大裁员](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E5%85%83%E5%AE%9D%E8%A2%AB%E6%9B%9D%E5%A4%A7%E8%A3%81%E5%91%98)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [DeepSeek调整API定价](https://www.zhihu.com/search?q=DeepSeek%E8%B0%83%E6%95%B4API%E5%AE%9A%E4%BB%B7)
1. [商务部称机关单位带头过紧日子](https://www.zhihu.com/search?q=%E5%95%86%E5%8A%A1%E9%83%A8%E7%A7%B0%E6%9C%BA%E5%85%B3%E5%8D%95%E4%BD%8D%E5%B8%A6%E5%A4%B4%E8%BF%87%E7%B4%A7%E6%97%A5%E5%AD%90)
1. [梁靖崑将赴俄超打球](https://www.zhihu.com/search?q=%E6%A2%81%E9%9D%96%E5%B4%91%E5%B0%86%E8%B5%B4%E4%BF%84%E8%B6%85%E6%89%93%E7%90%83)
1. [央行取消贷款罚息利率上下限](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A1%8C%E5%8F%96%E6%B6%88%E8%B4%B7%E6%AC%BE%E7%BD%9A%E6%81%AF%E5%88%A9%E7%8E%87%E4%B8%8A%E4%B8%8B%E9%99%90)
1. [Deepseek被曝隐私安全问题](https://www.zhihu.com/search?q=Deepseek%E8%A2%AB%E6%9B%9D%E9%9A%90%E7%A7%81%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98)
1. [三星堆金面具正在变脆](https://www.zhihu.com/search?q=%E4%B8%89%E6%98%9F%E5%A0%86%E9%87%91%E9%9D%A2%E5%85%B7%E6%AD%A3%E5%9C%A8%E5%8F%98%E8%84%86)
1. [知乎与DeepSeek开展合作](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E%E4%B8%8EDeepSeek%E5%BC%80%E5%B1%95%E5%90%88%E4%BD%9C)
1. [曝徐嘉余王冰冰已结婚两年](https://www.zhihu.com/search?q=%E6%9B%9D%E5%BE%90%E5%98%89%E4%BD%99%E7%8E%8B%E5%86%B0%E5%86%B0%E5%B7%B2%E7%BB%93%E5%A9%9A%E4%B8%A4%E5%B9%B4)
1. [模特七海脸被AI成恶角](https://www.zhihu.com/search?q=%E6%A8%A1%E7%89%B9%E4%B8%83%E6%B5%B7%E8%84%B8%E8%A2%ABAI%E6%88%90%E6%81%B6%E8%A7%92)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Nov 29 2026 04:06:11 GMT+0800 (China Standard Time) -->

1. [怎么看DeepSeek 将多个核心算子优化至华为昇腾 950 的硬件极限，这对国产算力意味着什么？](https://www.zhihu.com/question/2110027159284863200)
1. [如何看待省文科状元石松称同窗年薪百万，自己月光，普通人参加文科高考的出路是什么?](https://www.zhihu.com/question/2109360222162764000)
1. [安徽、上海等地借助 AI 抓贪官，具体是怎么抓的？有哪些优点和局限性？该如何应对不断变化的作案手法？](https://www.zhihu.com/question/2109199188017635800)
1. [曝一大厂裁员谈判时用信号干扰器防员工录音，录音能通过技术手段恢复正常吗？碰到这种情况员工如何维权？](https://www.zhihu.com/question/2109732540470620400)
1. [浙江一地被曝开始推行「1+5」模式，初中只读一年，就直接读高中课程，是真的吗？这种模式对学生真的好吗？](https://www.zhihu.com/question/2109991849590875100)
1. [厌蠢症这个词为啥让我生理不适？](https://www.zhihu.com/question/578797959)
1. [两个人随便吃点就是一百多，为什么现在的烧烤这么贵？](https://www.zhihu.com/question/625101958)
1. [老版《西游记》里车迟国一战，为什么孙悟空会不认得三清雕像？](https://www.zhihu.com/question/483257090)
1. [销冠遭情绪疗愈师洗脑，听信「丈夫被恶灵附身」离婚，花 1400 万元买水晶，这种洗脑为何让人深信不疑？](https://www.zhihu.com/question/2109650280723780600)
1. [极客湾预估 PC 版《GTA6》2K60 帧整机预算约 1.4 万元，你会为玩这款游戏升级整机吗？](https://www.zhihu.com/question/2109080119901939000)
1. [董明珠直播中数次训斥员工，魏建军帮忙解围，怎样看待魏建军的处理和董明珠对员工的管理方式？](https://www.zhihu.com/question/2109929626264760600)
1. [中国一旦解决EUV光刻机技术，高端芯片能实现白菜价吗？](https://www.zhihu.com/question/2020866489717139000)
1. [模特七海发博表示 「我的脸已经成 AI 短剧里的赛博恶役」，AI 融脸为什么维权难？](https://www.zhihu.com/question/2109242936701478400)
1. [在《大明王朝 1566》中，赵贞吉在殿前面圣说的都是套话，为什么嘉靖却没有怪罪他？](https://www.zhihu.com/question/1993281214887530800)
1. [读过的书记不住内容，是不是书就白读了？读书还有何意义，如何改善？](https://www.zhihu.com/question/570289639)
1. [如何看待BBC援引据称俄统计局泄露数据估算俄军死亡超49万，克宫回应只有俄国防部有权公布损失数据？](https://www.zhihu.com/question/2109562275988255200)
1. [如何解决近未来太阳系内战太空设定里地球太过强大的问题？](https://www.zhihu.com/question/2107502101169492000)
1. [如何看待女子称因年龄超 40 岁被酒店拒绝入住？预订平台没有醒目提示，这种规定合法吗？](https://www.zhihu.com/question/2109585824480236000)
1. [你知道古代一些奇奇怪怪的冷知识吗？](https://www.zhihu.com/question/2035128981389846500)
1. [南开大学几代学者攒 80 年藏 120 万只「臭大姐」标本，研究这类昆虫有哪些实际价值？](https://www.zhihu.com/question/2108859777627448300)
1. [美股三大指数收涨，纳指涨超 2%，Anthropic 涨近11%，如何解读这波行情？大家觉得能撑多久？](https://www.zhihu.com/question/2109781679367610600)
1. [央行《大额存单管理办法》公布，个人投资人认购大额存单起点降为不低于10万元，如何解读？将带来哪些影响？](https://www.zhihu.com/question/2109719982065940000)
1. [被戏称为「北美大豆包」的谷歌杀回 AI 牌桌中央，这次逆袭的核心路径是什么？](https://www.zhihu.com/question/2106715996711142000)
1. [既然生孩子又费钱、又费力、又费时间，为什么还有人愿意生？有孩子的人真实感受里，幸福更多还是苦恼更多？](https://www.zhihu.com/question/2108881590663242500)
1. [商品房楼板国标普遍仅10-12cm，为什么不统一再加厚15cm？加厚楼板能否彻底解决楼层噪音困扰？](https://www.zhihu.com/question/2066353729507422700)
1. [女生如何练背以及肩膀？](https://www.zhihu.com/question/30209238)
1. [为什么计算机现在已经不如土木了？](https://www.zhihu.com/question/2101179129135642400)
1. [长鑫科技将回购金额上限从20亿元上调至50亿元，释放了什么信号？](https://www.zhihu.com/question/2106894072740894700)
1. [家常炒鸡怎么做才好吃？](https://www.zhihu.com/question/469852321)
1. [你吃过最奢侈的一道菜是什么？](https://www.zhihu.com/question/284676187)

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
<!-- 最后更新时间 Sat Nov 28 2026 21:15:47 GMT+0800 (China Standard Time) -->

1. [从深圳时间到天宫迎客](https://s.weibo.com//weibo?q=%23%E4%BB%8E%E6%B7%B1%E5%9C%B3%E6%97%B6%E9%97%B4%E5%88%B0%E5%A4%A9%E5%AE%AB%E8%BF%8E%E5%AE%A2%23&Refer=new_time)
1. [后会友期未播路透](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%9C%AA%E6%92%AD%E8%B7%AF%E9%80%8F&t=31&band_rank=1&Refer=top)
1. [女子将40万黄金放车顶开一路忘拿](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B0%8640%E4%B8%87%E9%BB%84%E9%87%91%E6%94%BE%E8%BD%A6%E9%A1%B6%E5%BC%80%E4%B8%80%E8%B7%AF%E5%BF%98%E6%8B%BF%23&t=31&band_rank=2&Refer=top)
1. [三重变化勾勒消费市场新图景](https://s.weibo.com//weibo?q=%23%E4%B8%89%E9%87%8D%E5%8F%98%E5%8C%96%E5%8B%BE%E5%8B%92%E6%B6%88%E8%B4%B9%E5%B8%82%E5%9C%BA%E6%96%B0%E5%9B%BE%E6%99%AF%23&t=31&band_rank=3&Refer=top)
1. [白小纯的19岁好苦](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9A%8419%E5%B2%81%E5%A5%BD%E8%8B%A6%23&t=31&band_rank=4&Refer=top)
1. [原来孔子不姓孔](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E5%AD%94%E5%AD%90%E4%B8%8D%E5%A7%93%E5%AD%94%23&t=31&band_rank=5&Refer=top)
1. [成毅听到两京十五日破万的反应](https://s.weibo.com//weibo?q=%23%E6%88%90%E6%AF%85%E5%90%AC%E5%88%B0%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E7%A0%B4%E4%B8%87%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=6&Refer=top)
1. [全国电视开机率已降至30%](https://s.weibo.com//weibo?q=%23%E5%85%A8%E5%9B%BD%E7%94%B5%E8%A7%86%E5%BC%80%E6%9C%BA%E7%8E%87%E5%B7%B2%E9%99%8D%E8%87%B330%25%23&t=31&band_rank=7&Refer=top)
1. [中国首位太空常住户](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E9%A6%96%E4%BD%8D%E5%A4%AA%E7%A9%BA%E5%B8%B8%E4%BD%8F%E6%88%B7%23&t=31&band_rank=8&Refer=top)
1. [大额存单10万元就能买了](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E9%A2%9D%E5%AD%98%E5%8D%9510%E4%B8%87%E5%85%83%E5%B0%B1%E8%83%BD%E4%B9%B0%E4%BA%86%23&t=31&band_rank=9&Refer=top)
1. [微博国际文化交流之夜](https://s.weibo.com//weibo?q=%E5%BE%AE%E5%8D%9A%E5%9B%BD%E9%99%85%E6%96%87%E5%8C%96%E4%BA%A4%E6%B5%81%E4%B9%8B%E5%A4%9C&t=31&band_rank=10&Refer=top)
1. [霍启山娜然宣布恋情](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%AE%A3%E5%B8%83%E6%81%8B%E6%83%85%23&t=31&band_rank=11&Refer=top)
1. [小学骗捐4人被逮捕5人被立案审查](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E5%AD%A6%E9%AA%97%E6%8D%904%E4%BA%BA%E8%A2%AB%E9%80%AE%E6%8D%955%E4%BA%BA%E8%A2%AB%E7%AB%8B%E6%A1%88%E5%AE%A1%E6%9F%A5%23&t=31&band_rank=12&Refer=top)
1. [易烊千玺回复了王俊凯王源](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E5%9B%9E%E5%A4%8D%E4%BA%86%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%23&t=31&band_rank=13&Refer=top)
1. [张凯丽辟谣母亲92岁接受肾移植](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%AF%E4%B8%BD%E8%BE%9F%E8%B0%A3%E6%AF%8D%E4%BA%B292%E5%B2%81%E6%8E%A5%E5%8F%97%E8%82%BE%E7%A7%BB%E6%A4%8D%23&t=31&band_rank=14&Refer=top)
1. [小米回应电视开机仍有广告](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B3%E5%9B%9E%E5%BA%94%E7%94%B5%E8%A7%86%E5%BC%80%E6%9C%BA%E4%BB%8D%E6%9C%89%E5%B9%BF%E5%91%8A%23&t=31&band_rank=15&Refer=top)
1. [戚薇林子君 短剧](https://s.weibo.com//weibo?q=%E6%88%9A%E8%96%87%E6%9E%97%E5%AD%90%E5%90%9B%20%E7%9F%AD%E5%89%A7&t=31&band_rank=16&Refer=top)
1. [张怡宁时隔14年的好久不见](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%80%A1%E5%AE%81%E6%97%B6%E9%9A%9414%E5%B9%B4%E7%9A%84%E5%A5%BD%E4%B9%85%E4%B8%8D%E8%A7%81%23&t=31&band_rank=17&Refer=top)
1. [白鹿叶童张伟丽自拍](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E5%8F%B6%E7%AB%A5%E5%BC%A0%E4%BC%9F%E4%B8%BD%E8%87%AA%E6%8B%8D%23&t=31&band_rank=18&Refer=top)
1. [一只实验猴飙涨至26万元](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%8F%AA%E5%AE%9E%E9%AA%8C%E7%8C%B4%E9%A3%99%E6%B6%A8%E8%87%B326%E4%B8%87%E5%85%83%23&t=31&band_rank=19&Refer=top)
1. [白小纯只记得沙特道歉的原因](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%AA%E8%AE%B0%E5%BE%97%E6%B2%99%E7%89%B9%E9%81%93%E6%AD%89%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=20&Refer=top)
1. [芒果要做浪妹了](https://s.weibo.com//weibo?q=%23%E8%8A%92%E6%9E%9C%E8%A6%81%E5%81%9A%E6%B5%AA%E5%A6%B9%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [许飞朋友和厉娜朋友发言对比](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E6%9C%8B%E5%8F%8B%E5%92%8C%E5%8E%89%E5%A8%9C%E6%9C%8B%E5%8F%8B%E5%8F%91%E8%A8%80%E5%AF%B9%E6%AF%94&t=31&band_rank=22&Refer=top)
1. [结婚千万不能找同村的](https://s.weibo.com//weibo?q=%E7%BB%93%E5%A9%9A%E5%8D%83%E4%B8%87%E4%B8%8D%E8%83%BD%E6%89%BE%E5%90%8C%E6%9D%91%E7%9A%84&t=31&band_rank=23&Refer=top)
1. [178万买房次日得知拆迁买方发声](https://s.weibo.com//weibo?q=%23178%E4%B8%87%E4%B9%B0%E6%88%BF%E6%AC%A1%E6%97%A5%E5%BE%97%E7%9F%A5%E6%8B%86%E8%BF%81%E4%B9%B0%E6%96%B9%E5%8F%91%E5%A3%B0%23&t=31&band_rank=24&Refer=top)
1. [两京十五日热度破万](https://s.weibo.com//weibo?q=%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E7%83%AD%E5%BA%A6%E7%A0%B4%E4%B8%87&t=31&band_rank=25&Refer=top)
1. [为什么很少看到青海IP](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BE%88%E5%B0%91%E7%9C%8B%E5%88%B0%E9%9D%92%E6%B5%B7IP&t=31&band_rank=26&Refer=top)
1. [厉娜大哭 惊恐发作](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E5%A4%A7%E5%93%AD%20%E6%83%8A%E6%81%90%E5%8F%91%E4%BD%9C&t=31&band_rank=27&Refer=top)
1. [许飞20周年演唱会](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E20%E5%91%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A&t=31&band_rank=28&Refer=top)
1. [中老年糖友带状疱疹风险可高出60%](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E8%80%81%E5%B9%B4%E7%B3%96%E5%8F%8B%E5%B8%A6%E7%8A%B6%E7%96%B1%E7%96%B9%E9%A3%8E%E9%99%A9%E5%8F%AF%E9%AB%98%E5%87%BA60%25%23&t=31&band_rank=29&Refer=top)
1. [大额存单新规2027年3月起施行](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E9%A2%9D%E5%AD%98%E5%8D%95%E6%96%B0%E8%A7%842027%E5%B9%B43%E6%9C%88%E8%B5%B7%E6%96%BD%E8%A1%8C%23&t=31&band_rank=30&Refer=top)
1. [青稚以为挡住了密码结果输入法暴露了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BB%A5%E4%B8%BA%E6%8C%A1%E4%BD%8F%E4%BA%86%E5%AF%86%E7%A0%81%E7%BB%93%E6%9E%9C%E8%BE%93%E5%85%A5%E6%B3%95%E6%9A%B4%E9%9C%B2%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [张伟丽公主抱白鹿](https://s.weibo.com//weibo?q=%E5%BC%A0%E4%BC%9F%E4%B8%BD%E5%85%AC%E4%B8%BB%E6%8A%B1%E7%99%BD%E9%B9%BF&t=31&band_rank=32&Refer=top)
1. [杨紫刘涛同框梦回欢乐颂](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%88%98%E6%B6%9B%E5%90%8C%E6%A1%86%E6%A2%A6%E5%9B%9E%E6%AC%A2%E4%B9%90%E9%A2%82%23&t=31&band_rank=33&Refer=top)
1. [曾艳芬删黄婷婷微信](https://s.weibo.com//weibo?q=%23%E6%9B%BE%E8%89%B3%E8%8A%AC%E5%88%A0%E9%BB%84%E5%A9%B7%E5%A9%B7%E5%BE%AE%E4%BF%A1%23&t=31&band_rank=34&Refer=top)
1. [恋与制作人九周年直播](https://s.weibo.com//weibo?q=%23%E6%81%8B%E4%B8%8E%E5%88%B6%E4%BD%9C%E4%BA%BA%E4%B9%9D%E5%91%A8%E5%B9%B4%E7%9B%B4%E6%92%AD%23&t=31&band_rank=35&Refer=top)
1. [郑恺问张真源哪来的自信](https://s.weibo.com//weibo?q=%23%E9%83%91%E6%81%BA%E9%97%AE%E5%BC%A0%E7%9C%9F%E6%BA%90%E5%93%AA%E6%9D%A5%E7%9A%84%E8%87%AA%E4%BF%A1%23&t=31&band_rank=36&Refer=top)
1. [刘美含离开天娱是因为年收入不满12万](https://s.weibo.com//weibo?q=%23%E5%88%98%E7%BE%8E%E5%90%AB%E7%A6%BB%E5%BC%80%E5%A4%A9%E5%A8%B1%E6%98%AF%E5%9B%A0%E4%B8%BA%E5%B9%B4%E6%94%B6%E5%85%A5%E4%B8%8D%E6%BB%A112%E4%B8%87%23&t=31&band_rank=37&Refer=top)
1. [张函瑞跟王橹杰吵架了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%BD%E7%91%9E%E8%B7%9F%E7%8E%8B%E6%A9%B9%E6%9D%B0%E5%90%B5%E6%9E%B6%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [杨幂又捡猫了](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E5%B9%82%E5%8F%88%E6%8D%A1%E7%8C%AB%E4%BA%86%23&t=31&band_rank=39&Refer=top)
1. [董明珠称骂人并无恶意](https://s.weibo.com//weibo?q=%23%E8%91%A3%E6%98%8E%E7%8F%A0%E7%A7%B0%E9%AA%82%E4%BA%BA%E5%B9%B6%E6%97%A0%E6%81%B6%E6%84%8F%23&t=31&band_rank=40&Refer=top)
1. [蔡徐坤香港演唱会](https://s.weibo.com//weibo?q=%E8%94%A1%E5%BE%90%E5%9D%A4%E9%A6%99%E6%B8%AF%E6%BC%94%E5%94%B1%E4%BC%9A&t=31&band_rank=41&Refer=top)
1. [陈咏开问许飞失去哪条腿](https://s.weibo.com//weibo?q=%E9%99%88%E5%92%8F%E5%BC%80%E9%97%AE%E8%AE%B8%E9%A3%9E%E5%A4%B1%E5%8E%BB%E5%93%AA%E6%9D%A1%E8%85%BF&t=31&band_rank=42&Refer=top)
1. [网传人工智能倒查贪腐](https://s.weibo.com//weibo?q=%E7%BD%91%E4%BC%A0%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD%E5%80%92%E6%9F%A5%E8%B4%AA%E8%85%90&t=31&band_rank=43&Refer=top)
1. [看见IP那一刻我喷了](https://s.weibo.com//weibo?q=%E7%9C%8B%E8%A7%81IP%E9%82%A3%E4%B8%80%E5%88%BB%E6%88%91%E5%96%B7%E4%BA%86&t=31&band_rank=44&Refer=top)
1. [千万别乱坐外面的椅子](https://s.weibo.com//weibo?q=%E5%8D%83%E4%B8%87%E5%88%AB%E4%B9%B1%E5%9D%90%E5%A4%96%E9%9D%A2%E7%9A%84%E6%A4%85%E5%AD%90&t=31&band_rank=45&Refer=top)
1. [Tarzan AL](https://s.weibo.com//weibo?q=Tarzan%20AL&t=31&band_rank=46&Refer=top)
1. [张怡宁是molly头号粉丝](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%80%A1%E5%AE%81%E6%98%AFmolly%E5%A4%B4%E5%8F%B7%E7%B2%89%E4%B8%9D%23&t=31&band_rank=47&Refer=top)
1. [伊朗14岁女子产后10天被丈夫打死](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E6%9C%9714%E5%B2%81%E5%A5%B3%E5%AD%90%E4%BA%A7%E5%90%8E10%E5%A4%A9%E8%A2%AB%E4%B8%88%E5%A4%AB%E6%89%93%E6%AD%BB%23&t=31&band_rank=48&Refer=top)
1. [国际文化交流之夜天猫解锁明星大片](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E9%99%85%E6%96%87%E5%8C%96%E4%BA%A4%E6%B5%81%E4%B9%8B%E5%A4%9C%E5%A4%A9%E7%8C%AB%E8%A7%A3%E9%94%81%E6%98%8E%E6%98%9F%E5%A4%A7%E7%89%87%23&t=31&band_rank=49&Refer=top)
1. [恋与制作人九周年](https://s.weibo.com//weibo?q=%23%E6%81%8B%E4%B8%8E%E5%88%B6%E4%BD%9C%E4%BA%BA%E4%B9%9D%E5%91%A8%E5%B9%B4%23&t=31&band_rank=50&Refer=top)
1. [让伊春老林区焕发青春活力](https://s.weibo.com//weibo?q=%23%E8%AE%A9%E4%BC%8A%E6%98%A5%E8%80%81%E6%9E%97%E5%8C%BA%E7%84%95%E5%8F%91%E9%9D%92%E6%98%A5%E6%B4%BB%E5%8A%9B%23&Refer=new_time)
1. [女子身高153难买衣服怒而自己做](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%BA%AB%E9%AB%98153%E9%9A%BE%E4%B9%B0%E8%A1%A3%E6%9C%8D%E6%80%92%E8%80%8C%E8%87%AA%E5%B7%B1%E5%81%9A%23&t=31&band_rank=1&Refer=top)
1. [梁靖崑加盟俄罗斯联赛](https://s.weibo.com//weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E5%8A%A0%E7%9B%9F%E4%BF%84%E7%BD%97%E6%96%AF%E8%81%94%E8%B5%9B%23&t=31&band_rank=2&Refer=top)
1. [工业经济新动能澎湃](https://s.weibo.com//weibo?q=%23%E5%B7%A5%E4%B8%9A%E7%BB%8F%E6%B5%8E%E6%96%B0%E5%8A%A8%E8%83%BD%E6%BE%8E%E6%B9%83%23&t=31&band_rank=3&Refer=top)
1. [178万卖房次日得知拆迁房主反悔](https://s.weibo.com//weibo?q=%23178%E4%B8%87%E5%8D%96%E6%88%BF%E6%AC%A1%E6%97%A5%E5%BE%97%E7%9F%A5%E6%8B%86%E8%BF%81%E6%88%BF%E4%B8%BB%E5%8F%8D%E6%82%94%23&t=31&band_rank=4&Refer=top)
1. [马天宇说后会友期和某人起争执了](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%E8%AF%B4%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%92%8C%E6%9F%90%E4%BA%BA%E8%B5%B7%E4%BA%89%E6%89%A7%E4%BA%86&t=31&band_rank=5&Refer=top)
1. [董明珠让拿手机员工没动她急了](https://s.weibo.com//weibo?q=%23%E8%91%A3%E6%98%8E%E7%8F%A0%E8%AE%A9%E6%8B%BF%E6%89%8B%E6%9C%BA%E5%91%98%E5%B7%A5%E6%B2%A1%E5%8A%A8%E5%A5%B9%E6%80%A5%E4%BA%86%23&t=31&band_rank=6&Refer=top)
1. [曝苹果器重iPhone20Pro系列](https://s.weibo.com//weibo?q=%E6%9B%9D%E8%8B%B9%E6%9E%9C%E5%99%A8%E9%87%8DiPhone20Pro%E7%B3%BB%E5%88%97&t=31&band_rank=7&Refer=top)
1. [牧民遇4只雪豹五方都愣住了](https://s.weibo.com//weibo?q=%23%E7%89%A7%E6%B0%91%E9%81%874%E5%8F%AA%E9%9B%AA%E8%B1%B9%E4%BA%94%E6%96%B9%E9%83%BD%E6%84%A3%E4%BD%8F%E4%BA%86%23&t=31&band_rank=8&Refer=top)
1. [千万不要用纸巾包贵重物品](https://s.weibo.com//weibo?q=%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E7%94%A8%E7%BA%B8%E5%B7%BE%E5%8C%85%E8%B4%B5%E9%87%8D%E7%89%A9%E5%93%81&t=31&band_rank=9&Refer=top)
1. [外网评价肖战研讨会背头造型](https://s.weibo.com//weibo?q=%E5%A4%96%E7%BD%91%E8%AF%84%E4%BB%B7%E8%82%96%E6%88%98%E7%A0%94%E8%AE%A8%E4%BC%9A%E8%83%8C%E5%A4%B4%E9%80%A0%E5%9E%8B&t=31&band_rank=10&Refer=top)
1. [网友扒出厉娜雪藏期间行程图](https://s.weibo.com//weibo?q=%23%E7%BD%91%E5%8F%8B%E6%89%92%E5%87%BA%E5%8E%89%E5%A8%9C%E9%9B%AA%E8%97%8F%E6%9C%9F%E9%97%B4%E8%A1%8C%E7%A8%8B%E5%9B%BE%23&t=31&band_rank=11&Refer=top)
1. [马天宇能不能让许飞摸一下小孩](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E8%83%BD%E4%B8%8D%E8%83%BD%E8%AE%A9%E8%AE%B8%E9%A3%9E%E6%91%B8%E4%B8%80%E4%B8%8B%E5%B0%8F%E5%AD%A9%23&t=31&band_rank=12&Refer=top)
1. [青稚白小纯说话信息密度很高](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%AF%B4%E8%AF%9D%E4%BF%A1%E6%81%AF%E5%AF%86%E5%BA%A6%E5%BE%88%E9%AB%98%23&t=31&band_rank=13&Refer=top)
1. [湖人 马刺](https://s.weibo.com//weibo?q=%E6%B9%96%E4%BA%BA%20%E9%A9%AC%E5%88%BA&t=31&band_rank=14&Refer=top)
1. [国考公共科目笔试](https://s.weibo.com//weibo?q=%E5%9B%BD%E8%80%83%E5%85%AC%E5%85%B1%E7%A7%91%E7%9B%AE%E7%AC%94%E8%AF%95&t=31&band_rank=15&Refer=top)
1. [金价](https://s.weibo.com//weibo?q=%E9%87%91%E4%BB%B7&t=31&band_rank=16&Refer=top)
1. [易烊千玺生日单曲MV](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E7%94%9F%E6%97%A5%E5%8D%95%E6%9B%B2MV%23&t=31&band_rank=17&Refer=top)
1. [冯骥长文谈AI时代人怎么办](https://s.weibo.com//weibo?q=%E5%86%AF%E9%AA%A5%E9%95%BF%E6%96%87%E8%B0%88AI%E6%97%B6%E4%BB%A3%E4%BA%BA%E6%80%8E%E4%B9%88%E5%8A%9E&t=31&band_rank=18&Refer=top)
1. [詹俊谈切尔西2比3诺丁汉森林](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E4%BF%8A%E8%B0%88%E5%88%87%E5%B0%94%E8%A5%BF2%E6%AF%943%E8%AF%BA%E4%B8%81%E6%B1%89%E6%A3%AE%E6%9E%97%23&t=31&band_rank=19&Refer=top)
1. [沈阳火车站这一背太暖了](https://s.weibo.com//weibo?q=%23%E6%B2%88%E9%98%B3%E7%81%AB%E8%BD%A6%E7%AB%99%E8%BF%99%E4%B8%80%E8%83%8C%E5%A4%AA%E6%9A%96%E4%BA%86%23&t=31&band_rank=20&Refer=top)
1. [厉娜 龙丹妮](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%20%E9%BE%99%E4%B8%B9%E5%A6%AE&t=31&band_rank=21&Refer=top)
1. [金价真的大涨了](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7%E7%9C%9F%E7%9A%84%E5%A4%A7%E6%B6%A8%E4%BA%86%23&t=31&band_rank=22&Refer=top)
1. [陆翊称拒绝调解文吉儿王子璇](https://s.weibo.com//weibo?q=%E9%99%86%E7%BF%8A%E7%A7%B0%E6%8B%92%E7%BB%9D%E8%B0%83%E8%A7%A3%E6%96%87%E5%90%89%E5%84%BF%E7%8E%8B%E5%AD%90%E7%92%87&t=31&band_rank=23&Refer=top)
1. [泄露身份证后四位有多危险](https://s.weibo.com//weibo?q=%23%E6%B3%84%E9%9C%B2%E8%BA%AB%E4%BB%BD%E8%AF%81%E5%90%8E%E5%9B%9B%E4%BD%8D%E6%9C%89%E5%A4%9A%E5%8D%B1%E9%99%A9%23&t=31&band_rank=24&Refer=top)
1. [女子查账单发现三年点近半吨奶茶](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%9F%A5%E8%B4%A6%E5%8D%95%E5%8F%91%E7%8E%B0%E4%B8%89%E5%B9%B4%E7%82%B9%E8%BF%91%E5%8D%8A%E5%90%A8%E5%A5%B6%E8%8C%B6%23&t=31&band_rank=25&Refer=top)
1. [长崎将南京大屠杀篡改为南京事件](https://s.weibo.com//weibo?q=%23%E9%95%BF%E5%B4%8E%E5%B0%86%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80%E7%AF%A1%E6%94%B9%E4%B8%BA%E5%8D%97%E4%BA%AC%E4%BA%8B%E4%BB%B6%23&t=31&band_rank=26&Refer=top)
1. [宋慧乔和孔刘的新剧来了](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E6%85%A7%E4%B9%94%E5%92%8C%E5%AD%94%E5%88%98%E7%9A%84%E6%96%B0%E5%89%A7%E6%9D%A5%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [天霸 体坛](https://s.weibo.com//weibo?q=%E5%A4%A9%E9%9C%B8%20%E4%BD%93%E5%9D%9B&t=31&band_rank=28&Refer=top)
1. [魏建军回应长城销量从第一跌至第九](https://s.weibo.com//weibo?q=%23%E9%AD%8F%E5%BB%BA%E5%86%9B%E5%9B%9E%E5%BA%94%E9%95%BF%E5%9F%8E%E9%94%80%E9%87%8F%E4%BB%8E%E7%AC%AC%E4%B8%80%E8%B7%8C%E8%87%B3%E7%AC%AC%E4%B9%9D%23&t=31&band_rank=29&Refer=top)
1. [第一次听说吃雪蛤直接抵制](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%90%AC%E8%AF%B4%E5%90%83%E9%9B%AA%E8%9B%A4%E7%9B%B4%E6%8E%A5%E6%8A%B5%E5%88%B6&t=31&band_rank=30&Refer=top)
1. [王源 易烊千玺](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%BA%90%20%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA&t=31&band_rank=31&Refer=top)
1. [公司里真正好相处的就三种人](https://s.weibo.com//weibo?q=%E5%85%AC%E5%8F%B8%E9%87%8C%E7%9C%9F%E6%AD%A3%E5%A5%BD%E7%9B%B8%E5%A4%84%E7%9A%84%E5%B0%B1%E4%B8%89%E7%A7%8D%E4%BA%BA&t=31&band_rank=32&Refer=top)
1. [歼35A首次近距离展示](https://s.weibo.com//weibo?q=%23%E6%AD%BC35A%E9%A6%96%E6%AC%A1%E8%BF%91%E8%B7%9D%E7%A6%BB%E5%B1%95%E7%A4%BA%23&t=31&band_rank=33&Refer=top)
1. [男子被自家猫咬了一口后截指](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E8%A2%AB%E8%87%AA%E5%AE%B6%E7%8C%AB%E5%92%AC%E4%BA%86%E4%B8%80%E5%8F%A3%E5%90%8E%E6%88%AA%E6%8C%87%23&t=31&band_rank=34&Refer=top)
1. [美国资助沈伯洋干预2026台湾选举](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E8%B5%84%E5%8A%A9%E6%B2%88%E4%BC%AF%E6%B4%8B%E5%B9%B2%E9%A2%842026%E5%8F%B0%E6%B9%BE%E9%80%89%E4%B8%BE%23&t=31&band_rank=35&Refer=top)
1. [方博称打不过樊振东但不服](https://s.weibo.com//weibo?q=%23%E6%96%B9%E5%8D%9A%E7%A7%B0%E6%89%93%E4%B8%8D%E8%BF%87%E6%A8%8A%E6%8C%AF%E4%B8%9C%E4%BD%86%E4%B8%8D%E6%9C%8D%23&t=31&band_rank=36&Refer=top)
1. [教育系统内鬼出卖3.5万学生信息](https://s.weibo.com//weibo?q=%23%E6%95%99%E8%82%B2%E7%B3%BB%E7%BB%9F%E5%86%85%E9%AC%BC%E5%87%BA%E5%8D%963.5%E4%B8%87%E5%AD%A6%E7%94%9F%E4%BF%A1%E6%81%AF%23&t=31&band_rank=37&Refer=top)
1. [本来以为张馨予已经够惊艳了](https://s.weibo.com//weibo?q=%23%E6%9C%AC%E6%9D%A5%E4%BB%A5%E4%B8%BA%E5%BC%A0%E9%A6%A8%E4%BA%88%E5%B7%B2%E7%BB%8F%E5%A4%9F%E6%83%8A%E8%89%B3%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [王一珩妈妈周深超话12级](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E7%8F%A9%E5%A6%88%E5%A6%88%E5%91%A8%E6%B7%B1%E8%B6%85%E8%AF%9D12%E7%BA%A7%23&t=31&band_rank=39&Refer=top)
1. [印度人呼吁禁播议员女儿婚礼视频](https://s.weibo.com//weibo?q=%E5%8D%B0%E5%BA%A6%E4%BA%BA%E5%91%BC%E5%90%81%E7%A6%81%E6%92%AD%E8%AE%AE%E5%91%98%E5%A5%B3%E5%84%BF%E5%A9%9A%E7%A4%BC%E8%A7%86%E9%A2%91&t=31&band_rank=40&Refer=top)
1. [微博国际文化交流之夜全阵容](https://s.weibo.com//weibo?q=%E5%BE%AE%E5%8D%9A%E5%9B%BD%E9%99%85%E6%96%87%E5%8C%96%E4%BA%A4%E6%B5%81%E4%B9%8B%E5%A4%9C%E5%85%A8%E9%98%B5%E5%AE%B9&t=31&band_rank=41&Refer=top)
1. [卢旺达参谋长连合掌都学到了](https://s.weibo.com//weibo?q=%E5%8D%A2%E6%97%BA%E8%BE%BE%E5%8F%82%E8%B0%8B%E9%95%BF%E8%BF%9E%E5%90%88%E6%8E%8C%E9%83%BD%E5%AD%A6%E5%88%B0%E4%BA%86&t=31&band_rank=42&Refer=top)
1. [许飞 天娱前员工](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%20%E5%A4%A9%E5%A8%B1%E5%89%8D%E5%91%98%E5%B7%A5&t=31&band_rank=43&Refer=top)
1. [哥伦布机员vs迈阿密国际](https://s.weibo.com//weibo?q=%E5%93%A5%E4%BC%A6%E5%B8%83%E6%9C%BA%E5%91%98vs%E8%BF%88%E9%98%BF%E5%AF%86%E5%9B%BD%E9%99%85&t=31&band_rank=44&Refer=top)
1. [王子璇每天淡淡地梭哈](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E6%AF%8F%E5%A4%A9%E6%B7%A1%E6%B7%A1%E5%9C%B0%E6%A2%AD%E5%93%88%23&t=31&band_rank=45&Refer=top)
1. [冯骥后AI时代最重要的问题](https://s.weibo.com//weibo?q=%E5%86%AF%E9%AA%A5%E5%90%8EAI%E6%97%B6%E4%BB%A3%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E9%97%AE%E9%A2%98&t=31&band_rank=46&Refer=top)
1. [陈龙陪着吴奇隆在上海逛吃](https://s.weibo.com//weibo?q=%23%E9%99%88%E9%BE%99%E9%99%AA%E7%9D%80%E5%90%B4%E5%A5%87%E9%9A%86%E5%9C%A8%E4%B8%8A%E6%B5%B7%E9%80%9B%E5%90%83%23&t=31&band_rank=47&Refer=top)
1. [詹姆斯第三进攻选择](https://s.weibo.com//weibo?q=%E8%A9%B9%E5%A7%86%E6%96%AF%E7%AC%AC%E4%B8%89%E8%BF%9B%E6%94%BB%E9%80%89%E6%8B%A9&t=31&band_rank=48&Refer=top)
1. [小学班主任1天没收3本纸质短剧](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E5%AD%A6%E7%8F%AD%E4%B8%BB%E4%BB%BB1%E5%A4%A9%E6%B2%A1%E6%94%B63%E6%9C%AC%E7%BA%B8%E8%B4%A8%E7%9F%AD%E5%89%A7%23&t=31&band_rank=49&Refer=top)
1. [得过流感还需要打流感疫苗吗](https://s.weibo.com//weibo?q=%23%E5%BE%97%E8%BF%87%E6%B5%81%E6%84%9F%E8%BF%98%E9%9C%80%E8%A6%81%E6%89%93%E6%B5%81%E6%84%9F%E7%96%AB%E8%8B%97%E5%90%97%23&t=31&band_rank=50&Refer=top)
1. [亚太合作鹏程万里](https://s.weibo.com//weibo?q=%23%E4%BA%9A%E5%A4%AA%E5%90%88%E4%BD%9C%E9%B9%8F%E7%A8%8B%E4%B8%87%E9%87%8C%23&Refer=new_time)
1. [董明珠现场发火魏建军解围](https://s.weibo.com//weibo?q=%E8%91%A3%E6%98%8E%E7%8F%A0%E7%8E%B0%E5%9C%BA%E5%8F%91%E7%81%AB%E9%AD%8F%E5%BB%BA%E5%86%9B%E8%A7%A3%E5%9B%B4&t=31&band_rank=1&Refer=top)
1. [后会友期第三次飞行嘉宾阵容](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E7%AC%AC%E4%B8%89%E6%AC%A1%E9%A3%9E%E8%A1%8C%E5%98%89%E5%AE%BE%E9%98%B5%E5%AE%B9%23&t=31&band_rank=2&Refer=top)
1. [180秒回顾神24发射任务](https://s.weibo.com//weibo?q=%23180%E7%A7%92%E5%9B%9E%E9%A1%BE%E7%A5%9E24%E5%8F%91%E5%B0%84%E4%BB%BB%E5%8A%A1%23&t=31&band_rank=3&Refer=top)
1. [千万不要用纸巾包贵重物品](https://s.weibo.com//weibo?q=%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E7%94%A8%E7%BA%B8%E5%B7%BE%E5%8C%85%E8%B4%B5%E9%87%8D%E7%89%A9%E5%93%81&t=31&band_rank=4&Refer=top)
1. [多平台已下架纸质短剧](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%B9%B3%E5%8F%B0%E5%B7%B2%E4%B8%8B%E6%9E%B6%E7%BA%B8%E8%B4%A8%E7%9F%AD%E5%89%A7%23&t=31&band_rank=5&Refer=top)
1. [厉娜前经纪人张阿瞳发文](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E5%89%8D%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%BC%A0%E9%98%BF%E7%9E%B3%E5%8F%91%E6%96%87%23&t=31&band_rank=6&Refer=top)
1. [马天宇 我都40了肯定有过亲密关系啊](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%20%E6%88%91%E9%83%BD40%E4%BA%86%E8%82%AF%E5%AE%9A%E6%9C%89%E8%BF%87%E4%BA%B2%E5%AF%86%E5%85%B3%E7%B3%BB%E5%95%8A&t=31&band_rank=7&Refer=top)
1. [秦牛正威回应订婚再退婚](https://s.weibo.com//weibo?q=%23%E7%A7%A6%E7%89%9B%E6%AD%A3%E5%A8%81%E5%9B%9E%E5%BA%94%E8%AE%A2%E5%A9%9A%E5%86%8D%E9%80%80%E5%A9%9A%23&t=31&band_rank=8&Refer=top)
1. [中国母女阿根廷旅游被5名劫匪围攻](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E6%AF%8D%E5%A5%B3%E9%98%BF%E6%A0%B9%E5%BB%B7%E6%97%85%E6%B8%B8%E8%A2%AB5%E5%90%8D%E5%8A%AB%E5%8C%AA%E5%9B%B4%E6%94%BB%23&t=31&band_rank=9&Refer=top)
1. [见到真正的非暴力沟通了](https://s.weibo.com//weibo?q=%E8%A7%81%E5%88%B0%E7%9C%9F%E6%AD%A3%E7%9A%84%E9%9D%9E%E6%9A%B4%E5%8A%9B%E6%B2%9F%E9%80%9A%E4%BA%86&t=31&band_rank=10&Refer=top)
1. [央行新规取消贷款罚息利率上下限](https://s.weibo.com//weibo?q=%23%E5%A4%AE%E8%A1%8C%E6%96%B0%E8%A7%84%E5%8F%96%E6%B6%88%E8%B4%B7%E6%AC%BE%E7%BD%9A%E6%81%AF%E5%88%A9%E7%8E%87%E4%B8%8A%E4%B8%8B%E9%99%90%23&t=31&band_rank=11&Refer=top)
1. [金价真的大涨了](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7%E7%9C%9F%E7%9A%84%E5%A4%A7%E6%B6%A8%E4%BA%86%23&t=31&band_rank=12&Refer=top)
1. [三只松鼠一夜整改反而让人唏嘘](https://s.weibo.com//weibo?q=%23%E4%B8%89%E5%8F%AA%E6%9D%BE%E9%BC%A0%E4%B8%80%E5%A4%9C%E6%95%B4%E6%94%B9%E5%8F%8D%E8%80%8C%E8%AE%A9%E4%BA%BA%E5%94%8F%E5%98%98%23&t=31&band_rank=13&Refer=top)
1. [第一次听说吃雪蛤直接抵制](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%90%AC%E8%AF%B4%E5%90%83%E9%9B%AA%E8%9B%A4%E7%9B%B4%E6%8E%A5%E6%8A%B5%E5%88%B6&t=31&band_rank=14&Refer=top)
1. [赵昭仪说剧组不吃槟榔的人很少见](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E6%98%AD%E4%BB%AA%E8%AF%B4%E5%89%A7%E7%BB%84%E4%B8%8D%E5%90%83%E6%A7%9F%E6%A6%94%E7%9A%84%E4%BA%BA%E5%BE%88%E5%B0%91%E8%A7%81%23&t=31&band_rank=15&Refer=top)
1. [U17世界杯亚洲区7队出线](https://s.weibo.com//weibo?q=U17%E4%B8%96%E7%95%8C%E6%9D%AF%E4%BA%9A%E6%B4%B2%E5%8C%BA7%E9%98%9F%E5%87%BA%E7%BA%BF&t=31&band_rank=16&Refer=top)
1. [济南医保骂人主播被解除劳动关系](https://s.weibo.com//weibo?q=%23%E6%B5%8E%E5%8D%97%E5%8C%BB%E4%BF%9D%E9%AA%82%E4%BA%BA%E4%B8%BB%E6%92%AD%E8%A2%AB%E8%A7%A3%E9%99%A4%E5%8A%B3%E5%8A%A8%E5%85%B3%E7%B3%BB%23&t=31&band_rank=17&Refer=top)
1. [Knight力挺JackeyLove](https://s.weibo.com//weibo?q=%23Knight%E5%8A%9B%E6%8C%BAJackeyLove%23&t=31&band_rank=18&Refer=top)
1. [辛芷蕾花少又迎来宣发期](https://s.weibo.com//weibo?q=%23%E8%BE%9B%E8%8A%B7%E8%95%BE%E8%8A%B1%E5%B0%91%E5%8F%88%E8%BF%8E%E6%9D%A5%E5%AE%A3%E5%8F%91%E6%9C%9F%23&t=31&band_rank=19&Refer=top)
1. [赖冠霖摄像不抽烟不喝酒不吃槟榔](https://s.weibo.com//weibo?q=%23%E8%B5%96%E5%86%A0%E9%9C%96%E6%91%84%E5%83%8F%E4%B8%8D%E6%8A%BD%E7%83%9F%E4%B8%8D%E5%96%9D%E9%85%92%E4%B8%8D%E5%90%83%E6%A7%9F%E6%A6%94%23&t=31&band_rank=20&Refer=top)
1. [妈妈用四十二岁回应二十一岁](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E7%94%A8%E5%9B%9B%E5%8D%81%E4%BA%8C%E5%B2%81%E5%9B%9E%E5%BA%94%E4%BA%8C%E5%8D%81%E4%B8%80%E5%B2%81&t=31&band_rank=21&Refer=top)
1. [妻子出轨生子丈夫选择抚养第三者急了](https://s.weibo.com//weibo?q=%23%E5%A6%BB%E5%AD%90%E5%87%BA%E8%BD%A8%E7%94%9F%E5%AD%90%E4%B8%88%E5%A4%AB%E9%80%89%E6%8B%A9%E6%8A%9A%E5%85%BB%E7%AC%AC%E4%B8%89%E8%80%85%E6%80%A5%E4%BA%86%23&t=31&band_rank=22&Refer=top)
1. [一方不服离婚称仍要追她](https://s.weibo.com//weibo?q=%E4%B8%80%E6%96%B9%E4%B8%8D%E6%9C%8D%E7%A6%BB%E5%A9%9A%E7%A7%B0%E4%BB%8D%E8%A6%81%E8%BF%BD%E5%A5%B9&t=31&band_rank=23&Refer=top)
1. [AG直晋世界赛总决赛](https://s.weibo.com//weibo?q=%23AG%E7%9B%B4%E6%99%8B%E4%B8%96%E7%95%8C%E8%B5%9B%E6%80%BB%E5%86%B3%E8%B5%9B%23&t=31&band_rank=24&Refer=top)
1. [3c](https://s.weibo.com//weibo?q=3c&t=31&band_rank=25&Refer=top)
1. [A股迎史诗级暴涨](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E8%BF%8E%E5%8F%B2%E8%AF%97%E7%BA%A7%E6%9A%B4%E6%B6%A8%23&t=31&band_rank=26&Refer=top)
1. [白小纯真的有人疼](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9C%9F%E7%9A%84%E6%9C%89%E4%BA%BA%E7%96%BC%23&t=31&band_rank=27&Refer=top)
1. [花花精英赛MVP](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E8%8A%B1%E7%B2%BE%E8%8B%B1%E8%B5%9BMVP%23&t=31&band_rank=28&Refer=top)
1. [曾经大胃王如今吃一口都奢侈](https://s.weibo.com//weibo?q=%E6%9B%BE%E7%BB%8F%E5%A4%A7%E8%83%83%E7%8E%8B%E5%A6%82%E4%BB%8A%E5%90%83%E4%B8%80%E5%8F%A3%E9%83%BD%E5%A5%A2%E4%BE%88&t=31&band_rank=29&Refer=top)
1. [伞兵看后会友期气到表情失控](https://s.weibo.com//weibo?q=%E4%BC%9E%E5%85%B5%E7%9C%8B%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%B0%94%E5%88%B0%E8%A1%A8%E6%83%85%E5%A4%B1%E6%8E%A7&t=31&band_rank=30&Refer=top)
1. [猫妈气场拉满教训偷跑小猫](https://s.weibo.com//weibo?q=%E7%8C%AB%E5%A6%88%E6%B0%94%E5%9C%BA%E6%8B%89%E6%BB%A1%E6%95%99%E8%AE%AD%E5%81%B7%E8%B7%91%E5%B0%8F%E7%8C%AB&t=31&band_rank=31&Refer=top)
1. [A股放量暴涨 国家队稳市](https://s.weibo.com//weibo?q=A%E8%82%A1%E6%94%BE%E9%87%8F%E6%9A%B4%E6%B6%A8%20%E5%9B%BD%E5%AE%B6%E9%98%9F%E7%A8%B3%E5%B8%82&t=31&band_rank=32&Refer=top)
1. [许飞厉娜对谈剪辑争议](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%AF%B9%E8%B0%88%E5%89%AA%E8%BE%91%E4%BA%89%E8%AE%AE&t=31&band_rank=33&Refer=top)
1. [长子长孙没先结婚被说会断亲](https://s.weibo.com//weibo?q=%E9%95%BF%E5%AD%90%E9%95%BF%E5%AD%99%E6%B2%A1%E5%85%88%E7%BB%93%E5%A9%9A%E8%A2%AB%E8%AF%B4%E4%BC%9A%E6%96%AD%E4%BA%B2&t=31&band_rank=34&Refer=top)
1. [小伊伊老公发离婚判决书](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E4%BC%8A%E4%BC%8A%E8%80%81%E5%85%AC%E5%8F%91%E7%A6%BB%E5%A9%9A%E5%88%A4%E5%86%B3%E4%B9%A6%23&t=31&band_rank=35&Refer=top)
1. [爱上辛芷蕾真的是必然的](https://s.weibo.com//weibo?q=%E7%88%B1%E4%B8%8A%E8%BE%9B%E8%8A%B7%E8%95%BE%E7%9C%9F%E7%9A%84%E6%98%AF%E5%BF%85%E7%84%B6%E7%9A%84&t=31&band_rank=36&Refer=top)
1. [KPL选手直播禁玩三角洲](https://s.weibo.com//weibo?q=%23KPL%E9%80%89%E6%89%8B%E7%9B%B4%E6%92%AD%E7%A6%81%E7%8E%A9%E4%B8%89%E8%A7%92%E6%B4%B2%23&t=31&band_rank=37&Refer=top)
1. [郭律毒舌谈生理性喜欢](https://s.weibo.com//weibo?q=%E9%83%AD%E5%BE%8B%E6%AF%92%E8%88%8C%E8%B0%88%E7%94%9F%E7%90%86%E6%80%A7%E5%96%9C%E6%AC%A2&t=31&band_rank=38&Refer=top)
1. [青稚投喂白小纯](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E6%8A%95%E5%96%82%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=39&Refer=top)
1. [王俊凯王源易烊千玺现状](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=40&Refer=top)
1. [男子去世前曾为已去世女友守灵3天](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E5%8E%BB%E4%B8%96%E5%89%8D%E6%9B%BE%E4%B8%BA%E5%B7%B2%E5%8E%BB%E4%B8%96%E5%A5%B3%E5%8F%8B%E5%AE%88%E7%81%B53%E5%A4%A9%23&t=31&band_rank=41&Refer=top)
1. [后会友期要录回门宴](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%A6%81%E5%BD%95%E5%9B%9E%E9%97%A8%E5%AE%B4%23&t=31&band_rank=42&Refer=top)
1. [曝369婉拒BLG](https://s.weibo.com//weibo?q=%23%E6%9B%9D369%E5%A9%89%E6%8B%92BLG%23&t=31&band_rank=43&Refer=top)
1. [第五人格赛事](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%BA%94%E4%BA%BA%E6%A0%BC%E8%B5%9B%E4%BA%8B&t=31&band_rank=44&Refer=top)
1. [文吉儿说王子璇都是假意](https://s.weibo.com//weibo?q=%23%E6%96%87%E5%90%89%E5%84%BF%E8%AF%B4%E7%8E%8B%E5%AD%90%E7%92%87%E9%83%BD%E6%98%AF%E5%81%87%E6%84%8F%23&t=31&band_rank=45&Refer=top)
1. [马天宇回应财务自由](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%9B%9E%E5%BA%94%E8%B4%A2%E5%8A%A1%E8%87%AA%E7%94%B1%23&t=31&band_rank=46&Refer=top)
1. [发现了换手机的最佳时机](https://s.weibo.com//weibo?q=%E5%8F%91%E7%8E%B0%E4%BA%86%E6%8D%A2%E6%89%8B%E6%9C%BA%E7%9A%84%E6%9C%80%E4%BD%B3%E6%97%B6%E6%9C%BA&t=31&band_rank=47&Refer=top)
1. [赖冠霖对赵昭仪说自己剧组随便坐](https://s.weibo.com//weibo?q=%23%E8%B5%96%E5%86%A0%E9%9C%96%E5%AF%B9%E8%B5%B5%E6%98%AD%E4%BB%AA%E8%AF%B4%E8%87%AA%E5%B7%B1%E5%89%A7%E7%BB%84%E9%9A%8F%E4%BE%BF%E5%9D%90%23&t=31&band_rank=48&Refer=top)
1. [2026f1卡塔尔大奖赛](https://s.weibo.com//weibo?q=2026f1%E5%8D%A1%E5%A1%94%E5%B0%94%E5%A4%A7%E5%A5%96%E8%B5%9B&t=31&band_rank=49&Refer=top)
1. [法医刘良称九成学生都是女生](https://s.weibo.com//weibo?q=%23%E6%B3%95%E5%8C%BB%E5%88%98%E8%89%AF%E7%A7%B0%E4%B9%9D%E6%88%90%E5%AD%A6%E7%94%9F%E9%83%BD%E6%98%AF%E5%A5%B3%E7%94%9F%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
