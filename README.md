# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2027-01-02 01:28:20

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
<!-- 最后更新时间 Fri Jan 01 2027 19:46:10 GMT+0800 (China Standard Time) -->

1. [新年贺词里提到哪些事](https://so.toutiao.com/search?keyword=新年贺词里提到哪些事)
1. [漠河-44.2℃云海奇观](https://so.toutiao.com/search?keyword=漠河-44.2℃云海奇观)
1. [美多架加油机被曝降落以色列](https://so.toutiao.com/search?keyword=美多架加油机被曝降落以色列)
1. [126岁长寿奶奶作息表](https://so.toutiao.com/search?keyword=126岁长寿奶奶作息表)
1. [国足终于不是养老院了](https://so.toutiao.com/search?keyword=国足终于不是养老院了)
1. [中国最高薪本科专业已易主](https://so.toutiao.com/search?keyword=中国最高薪本科专业已易主)
1. [比亚迪去年卖超460万辆](https://so.toutiao.com/search?keyword=比亚迪去年卖超460万辆)
1. [吉利汽车集团2026年销量312万辆](https://so.toutiao.com/search?keyword=吉利汽车集团2026年销量312万辆)
1. [129万抗癌针纳入医保后降价超100万](https://so.toutiao.com/search?keyword=129万抗癌针纳入医保后降价超100万)
1. [马斯克现身特朗普新年派对](https://so.toutiao.com/search?keyword=马斯克现身特朗普新年派对)
1. [新年启新程 开篇先清朗](https://so.toutiao.com/search?keyword=新年启新程%20开篇先清朗)
1. [沈腾贾玲时隔四年再合体](https://so.toutiao.com/search?keyword=沈腾贾玲时隔四年再合体)
1. [2026年两岸关系：新突破新进展新成效](https://so.toutiao.com/search?keyword=2026年两岸关系：新突破新进展新成效)
1. [潘晓婷两杆将2026打成2027](https://so.toutiao.com/search?keyword=潘晓婷两杆将2026打成2027)
1. [跨年晚会纯AI零真人](https://so.toutiao.com/search?keyword=跨年晚会纯AI零真人)
1. [美官员警告墨西哥海陆空突袭马上到](https://so.toutiao.com/search?keyword=美官员警告墨西哥海陆空突袭马上到)
1. [西藏普兰口岸举行新年升国旗仪式](https://so.toutiao.com/search?keyword=西藏普兰口岸举行新年升国旗仪式)
1. [特朗普称没听说伊朗多地爆炸](https://so.toutiao.com/search?keyword=特朗普称没听说伊朗多地爆炸)
1. [中国大使点明美企图重演洗衣粉事件](https://so.toutiao.com/search?keyword=中国大使点明美企图重演洗衣粉事件)
1. [英国世代禁烟法生效](https://so.toutiao.com/search?keyword=英国世代禁烟法生效)
1. [伊朗将举行地区国家外长会议](https://so.toutiao.com/search?keyword=伊朗将举行地区国家外长会议)
1. [蔚来乐道推出油转电政策](https://so.toutiao.com/search?keyword=蔚来乐道推出油转电政策)
1. [邓超回应“舞台疯了”](https://so.toutiao.com/search?keyword=邓超回应“舞台疯了”)
1. [黑龙江密山青山湖冬捕第一网太震撼](https://so.toutiao.com/search?keyword=黑龙江密山青山湖冬捕第一网太震撼)
1. [蔡磊已近两年没尝过饭菜的味道](https://so.toutiao.com/search?keyword=蔡磊已近两年没尝过饭菜的味道)
1. [满洲里上演中俄蒙万人跨年活动](https://so.toutiao.com/search?keyword=满洲里上演中俄蒙万人跨年活动)
1. [泽连斯基新年致辞：乌发生巨大转变](https://so.toutiao.com/search?keyword=泽连斯基新年致辞：乌发生巨大转变)
1. [周其仁谈沪网约车新规：避免只顾一头](https://so.toutiao.com/search?keyword=周其仁谈沪网约车新规：避免只顾一头)
1. [长沙跨年夜一江两岸灯光亮起](https://so.toutiao.com/search?keyword=长沙跨年夜一江两岸灯光亮起)
1. [青岛保时捷女销售连夺4年全国销冠](https://so.toutiao.com/search?keyword=青岛保时捷女销售连夺4年全国销冠)
1. [哈梅内伊遇害更多内幕披露 亲信被查](https://so.toutiao.com/search?keyword=哈梅内伊遇害更多内幕披露%20亲信被查)
1. [七旬香港夫妇第一次到北京看升旗](https://so.toutiao.com/search?keyword=七旬香港夫妇第一次到北京看升旗)
1. [微信官宣新功能](https://so.toutiao.com/search?keyword=微信官宣新功能)
1. [新能源二手车何去何从](https://so.toutiao.com/search?keyword=新能源二手车何去何从)
1. [跨年晚会镜头好真实](https://so.toutiao.com/search?keyword=跨年晚会镜头好真实)
1. [糖尿病人吃过降糖药后要牢记这几点](https://so.toutiao.com/search?keyword=糖尿病人吃过降糖药后要牢记这几点)
1. [美国为何撤回对长鑫科技的制裁](https://so.toutiao.com/search?keyword=美国为何撤回对长鑫科技的制裁)
1. [四川126岁老人庆生六代同堂](https://so.toutiao.com/search?keyword=四川126岁老人庆生六代同堂)
1. [军人家属证今起正式启用](https://so.toutiao.com/search?keyword=军人家属证今起正式启用)
1. [江苏：适当提高城乡居民基础养老金](https://so.toutiao.com/search?keyword=江苏：适当提高城乡居民基础养老金)
1. [美军在古巴近海部署海上基地](https://so.toutiao.com/search?keyword=美军在古巴近海部署海上基地)
1. [跨年夜柳州查处27起涉烟花爆竹案件](https://so.toutiao.com/search?keyword=跨年夜柳州查处27起涉烟花爆竹案件)
1. [专家提醒：糖尿病管理不止盯血糖](https://so.toutiao.com/search?keyword=专家提醒：糖尿病管理不止盯血糖)
1. [沈梦辰追星成功抱到张凌赫](https://so.toutiao.com/search?keyword=沈梦辰追星成功抱到张凌赫)
1. [塔县护边员新年心愿与国旗同升](https://so.toutiao.com/search?keyword=塔县护边员新年心愿与国旗同升)
1. [好好照顾自己从这6件小事开始](https://so.toutiao.com/search?keyword=好好照顾自己从这6件小事开始)
1. [北京执行新版医保药品目录](https://so.toutiao.com/search?keyword=北京执行新版医保药品目录)
1. [蔚来神州北极换电路线2027年贯通](https://so.toutiao.com/search?keyword=蔚来神州北极换电路线2027年贯通)
1. [车辆失控腾空坠落进收费站 无人受伤](https://so.toutiao.com/search?keyword=车辆失控腾空坠落进收费站%20无人受伤)
1. [2027年元旦各地怎么过](https://so.toutiao.com/search?keyword=2027年元旦各地怎么过)
1. [新年贺词金句来了](https://so.toutiao.com/search?keyword=新年贺词金句来了)
1. [天安门放飞10000羽和平鸽](https://so.toutiao.com/search?keyword=天安门放飞10000羽和平鸽)
1. [新年贺词完整视频](https://so.toutiao.com/search?keyword=新年贺词完整视频)
1. [特斯拉第三代人形机器人亮相](https://so.toutiao.com/search?keyword=特斯拉第三代人形机器人亮相)
1. [姑姑20年前旧衣被侄女穿火了](https://so.toutiao.com/search?keyword=姑姑20年前旧衣被侄女穿火了)
1. [八台跨年演唱会混战谁拿下大结果](https://so.toutiao.com/search?keyword=八台跨年演唱会混战谁拿下大结果)
1. [美国正式退出联合国教科文组织](https://so.toutiao.com/search?keyword=美国正式退出联合国教科文组织)
1. [马斯克发布的Grok 5效果如何](https://so.toutiao.com/search?keyword=马斯克发布的Grok%205效果如何)
1. [毛阿敏和1997年的刘欢隔空对唱](https://so.toutiao.com/search?keyword=毛阿敏和1997年的刘欢隔空对唱)
1. [阿信回应被质疑跨年舞台假唱](https://so.toutiao.com/search?keyword=阿信回应被质疑跨年舞台假唱)
1. [法院裁定恒大地产集团破产](https://so.toutiao.com/search?keyword=法院裁定恒大地产集团破产)
1. [陆毅女儿贝儿晒首场跨年晚会造型](https://so.toutiao.com/search?keyword=陆毅女儿贝儿晒首场跨年晚会造型)
1. [特朗普大晒“成绩单”](https://so.toutiao.com/search?keyword=特朗普大晒“成绩单”)
1. [中国股市的春天要来了吗](https://so.toutiao.com/search?keyword=中国股市的春天要来了吗)
1. [媒体：新年向“第一”而行](https://so.toutiao.com/search?keyword=媒体：新年向“第一”而行)
1. [邓超闫妮孟子义合唱抽象到一块了](https://so.toutiao.com/search?keyword=邓超闫妮孟子义合唱抽象到一块了)
1. [布油重返90美元 特朗普掀超级行情](https://so.toutiao.com/search?keyword=布油重返90美元%20特朗普掀超级行情)
1. [伊朗多地跨年夜传出爆炸声](https://so.toutiao.com/search?keyword=伊朗多地跨年夜传出爆炸声)
1. [董宇辉演唱《亲爱的你啊》](https://so.toutiao.com/search?keyword=董宇辉演唱《亲爱的你啊》)
1. [这是2027第一天的中国](https://so.toutiao.com/search?keyword=这是2027第一天的中国)
1. [消防员用热敏成像仪安检天安门广场](https://so.toutiao.com/search?keyword=消防员用热敏成像仪安检天安门广场)
1. [任何阻挠中国实现统一图谋都不会得逞](https://so.toutiao.com/search?keyword=任何阻挠中国实现统一图谋都不会得逞)
1. [香港维多利亚港灯火迎新年](https://so.toutiao.com/search?keyword=香港维多利亚港灯火迎新年)
1. [比亚迪电子执行董事江向荣被刑拘](https://so.toutiao.com/search?keyword=比亚迪电子执行董事江向荣被刑拘)
1. [美军全面入侵古巴的概率高吗](https://so.toutiao.com/search?keyword=美军全面入侵古巴的概率高吗)
1. [许飞厉娜同台合唱《泪海》](https://so.toutiao.com/search?keyword=许飞厉娜同台合唱《泪海》)
1. [粤港澳大湾区女子半程马拉松开跑](https://so.toutiao.com/search?keyword=粤港澳大湾区女子半程马拉松开跑)
1. [用户熟睡收到验证码卡上超10万被转走](https://so.toutiao.com/search?keyword=用户熟睡收到验证码卡上超10万被转走)
1. [男老师长期给女学生发暧昧微信被行拘](https://so.toutiao.com/search?keyword=男老师长期给女学生发暧昧微信被行拘)
1. [谭松韵跨年夜演唱《裹着心的光》](https://so.toutiao.com/search?keyword=谭松韵跨年夜演唱《裹着心的光》)
1. [国旗护卫队队员高唱《歌唱祖国》](https://so.toutiao.com/search?keyword=国旗护卫队队员高唱《歌唱祖国》)
1. [李雪琴赵大牛田娃王龙唱《慌啥子嘛》](https://so.toutiao.com/search?keyword=李雪琴赵大牛田娃王龙唱《慌啥子嘛》)
1. [乌鲁木齐各族市民齐聚共赏跨年灯光秀](https://so.toutiao.com/search?keyword=乌鲁木齐各族市民齐聚共赏跨年灯光秀)
1. [勇士将退役格林23号球衣](https://so.toutiao.com/search?keyword=勇士将退役格林23号球衣)
1. [英伟达2026年市值蒸发2.52万亿美元](https://so.toutiao.com/search?keyword=英伟达2026年市值蒸发2.52万亿美元)
1. [南昌八一广场新年第一场升旗仪式](https://so.toutiao.com/search?keyword=南昌八一广场新年第一场升旗仪式)
1. [浓眉正式加盟勇士](https://so.toutiao.com/search?keyword=浓眉正式加盟勇士)
1. [美联储会重演2006年的集体误判吗](https://so.toutiao.com/search?keyword=美联储会重演2006年的集体误判吗)
1. [摊主说孤独症同学没来吃饼会惦记](https://so.toutiao.com/search?keyword=摊主说孤独症同学没来吃饼会惦记)
1. [南方小姐姐零下20多度穿艾莎裙拍照](https://so.toutiao.com/search?keyword=南方小姐姐零下20多度穿艾莎裙拍照)
1. [美股三大股指全年涨幅创四年来最小](https://so.toutiao.com/search?keyword=美股三大股指全年涨幅创四年来最小)
1. [文班亚马：我正书写马刺队史](https://so.toutiao.com/search?keyword=文班亚马：我正书写马刺队史)
1. [何炅李维嘉等合唱经典主题曲](https://so.toutiao.com/search?keyword=何炅李维嘉等合唱经典主题曲)
1. [胡明轩替补19分钟轰23分](https://so.toutiao.com/search?keyword=胡明轩替补19分钟轰23分)
1. [美媒预测2027年NBA大事件](https://so.toutiao.com/search?keyword=美媒预测2027年NBA大事件)
1. [罗振宇中国纵深跨年演讲谈到重庆镓](https://so.toutiao.com/search?keyword=罗振宇中国纵深跨年演讲谈到重庆镓)
1. [宁夏原州区启动地震四级应急响应](https://so.toutiao.com/search?keyword=宁夏原州区启动地震四级应急响应)
1. [美国为何坚称正同古巴谈判](https://so.toutiao.com/search?keyword=美国为何坚称正同古巴谈判)
1. [幸福需要大家一起创造和守护](https://so.toutiao.com/search?keyword=幸福需要大家一起创造和守护)
1. [好日子不仅要物质富足还要精神富有](https://so.toutiao.com/search?keyword=好日子不仅要物质富足还要精神富有)
1. [带着热爱和期许一起奔赴2027](https://so.toutiao.com/search?keyword=带着热爱和期许一起奔赴2027)
1. [每天吃一个苹果会升高血糖吗](https://so.toutiao.com/search?keyword=每天吃一个苹果会升高血糖吗)
1. [特朗普六度打击“台独”](https://so.toutiao.com/search?keyword=特朗普六度打击“台独”)
1. [2027年全国两会召开时间公布](https://so.toutiao.com/search?keyword=2027年全国两会召开时间公布)
1. [多家手机厂商宣布降价](https://so.toutiao.com/search?keyword=多家手机厂商宣布降价)
1. [31国发言仅一国完全支持美国](https://so.toutiao.com/search?keyword=31国发言仅一国完全支持美国)
1. [陈吉宁等全国人大代表职务被罢免](https://so.toutiao.com/search?keyword=陈吉宁等全国人大代表职务被罢免)
1. [欠银行十几万没还用9999手机号抵债](https://so.toutiao.com/search?keyword=欠银行十几万没还用9999手机号抵债)
1. [多地禁烧冥币纸钱将被纠错](https://so.toutiao.com/search?keyword=多地禁烧冥币纸钱将被纠错)
1. [中交集团原董事长和总经理同日被双开](https://so.toutiao.com/search?keyword=中交集团原董事长和总经理同日被双开)
1. [GUCCI母公司CEO称客户为疯子后道歉](https://so.toutiao.com/search?keyword=GUCCI母公司CEO称客户为疯子后道歉)
1. [巴特尔任自然资源部部长](https://so.toutiao.com/search?keyword=巴特尔任自然资源部部长)
1. [老赖坐拥2000万房产欠600万不还获刑](https://so.toutiao.com/search?keyword=老赖坐拥2000万房产欠600万不还获刑)
1. [国防部回应南天门计划](https://so.toutiao.com/search?keyword=国防部回应南天门计划)
1. [国防部批日本大学生集体参拜靖国神社](https://so.toutiao.com/search?keyword=国防部批日本大学生集体参拜靖国神社)
1. [华为把手机电池做到了12100mAh](https://so.toutiao.com/search?keyword=华为把手机电池做到了12100mAh)
1. [一江相隔中俄两国烟花一起升空](https://so.toutiao.com/search?keyword=一江相隔中俄两国烟花一起升空)
1. [赖岳谦：若起冲突战场恐将在日本发生](https://so.toutiao.com/search?keyword=赖岳谦：若起冲突战场恐将在日本发生)
1. [国防部：美方臆测中国军力发展](https://so.toutiao.com/search?keyword=国防部：美方臆测中国军力发展)
1. [策划小米SU7对撞测试博主获刑](https://so.toutiao.com/search?keyword=策划小米SU7对撞测试博主获刑)
1. [华为营收破万亿 美国为何锁不住](https://so.toutiao.com/search?keyword=华为营收破万亿%20美国为何锁不住)
1. [邵永灵：中国还有两张反制美国的王牌](https://so.toutiao.com/search?keyword=邵永灵：中国还有两张反制美国的王牌)
1. [美国为何把中国车挡到2042年](https://so.toutiao.com/search?keyword=美国为何把中国车挡到2042年)
1. [中共中央组织部祝广大党员新年快乐](https://so.toutiao.com/search?keyword=中共中央组织部祝广大党员新年快乐)
1. [河南老君山千架无人机点亮夜空](https://so.toutiao.com/search?keyword=河南老君山千架无人机点亮夜空)
1. [中方回应“特朗普签署中国汽车禁令”](https://so.toutiao.com/search?keyword=中方回应“特朗普签署中国汽车禁令”)
1. [为什么中国买家此时买美国大豆](https://so.toutiao.com/search?keyword=为什么中国买家此时买美国大豆)
1. [武汉街头市民手持五星红旗拍照留念](https://so.toutiao.com/search?keyword=武汉街头市民手持五星红旗拍照留念)
1. [发薪日遇节假日或休息日应提前支付](https://so.toutiao.com/search?keyword=发薪日遇节假日或休息日应提前支付)
1. [美国袭击古巴会引发蝴蝶效应吗](https://so.toutiao.com/search?keyword=美国袭击古巴会引发蝴蝶效应吗)
1. [上海人跨年的仪式感](https://so.toutiao.com/search?keyword=上海人跨年的仪式感)
1. [国防部：台湾的前途在于国家统一](https://so.toutiao.com/search?keyword=国防部：台湾的前途在于国家统一)
1. [肖天亮、王小鸣被免去人大职务](https://so.toutiao.com/search?keyword=肖天亮、王小鸣被免去人大职务)
1. [国防部：一些势力选择性忽视日本扩军](https://so.toutiao.com/search?keyword=国防部：一些势力选择性忽视日本扩军)
1. [美议员：每任总统都坚持一个中国政策](https://so.toutiao.com/search?keyword=美议员：每任总统都坚持一个中国政策)
1. [特朗普口中的芯片中国制造有何算盘](https://so.toutiao.com/search?keyword=特朗普口中的芯片中国制造有何算盘)
1. [美国袭击古巴对全球市场影响几何](https://so.toutiao.com/search?keyword=美国袭击古巴对全球市场影响几何)
1. [节后A股怎么走](https://so.toutiao.com/search?keyword=节后A股怎么走)
1. [美国“中国军力报告”是给谁看的](https://so.toutiao.com/search?keyword=美国“中国军力报告”是给谁看的)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sat Jan 02 2027 01:19:05 GMT+0800 (China Standard Time) -->

1. [2027新年贺词](https://www.zhihu.com/search?q=2027%E6%96%B0%E5%B9%B4%E8%B4%BA%E8%AF%8D)
1. [多国提醒民众备现金](https://www.zhihu.com/search?q=%E5%A4%9A%E5%9B%BD%E6%8F%90%E9%86%92%E6%B0%91%E4%BC%97%E5%A4%87%E7%8E%B0%E9%87%91)
1. [华为公开DUV六重曝光光刻专利](https://www.zhihu.com/search?q=%E5%8D%8E%E4%B8%BA%E5%85%AC%E5%BC%80DUV%E5%85%AD%E9%87%8D%E6%9B%9D%E5%85%89%E5%85%89%E5%88%BB%E4%B8%93%E5%88%A9)
1. [北大教授宣称攻克朗兰兹函子性](https://www.zhihu.com/search?q=%E5%8C%97%E5%A4%A7%E6%95%99%E6%8E%88%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8B%E6%9C%97%E5%85%B0%E5%85%B9%E5%87%BD%E5%AD%90%E6%80%A7)
1. [九江舰官宣舷号111](https://www.zhihu.com/search?q=%E4%B9%9D%E6%B1%9F%E8%88%B0%E5%AE%98%E5%AE%A3%E8%88%B7%E5%8F%B7111)
1. [姚顺雨被质疑论文造假](https://www.zhihu.com/search?q=%E5%A7%9A%E9%A1%BA%E9%9B%A8%E8%A2%AB%E8%B4%A8%E7%96%91%E8%AE%BA%E6%96%87%E9%80%A0%E5%81%87)
1. [法院裁定恒大地产破产](https://www.zhihu.com/search?q=%E6%B3%95%E9%99%A2%E8%A3%81%E5%AE%9A%E6%81%92%E5%A4%A7%E5%9C%B0%E4%BA%A7%E7%A0%B4%E4%BA%A7)
1. [反诈老陈自曝辞职后亏损百万](https://www.zhihu.com/search?q=%E5%8F%8D%E8%AF%88%E8%80%81%E9%99%88%E8%87%AA%E6%9B%9D%E8%BE%9E%E8%81%8C%E5%90%8E%E4%BA%8F%E6%8D%9F%E7%99%BE%E4%B8%87)
1. [长江存储科创板IPO中止审核](https://www.zhihu.com/search?q=%E9%95%BF%E6%B1%9F%E5%AD%98%E5%82%A8%E7%A7%91%E5%88%9B%E6%9D%BFIPO%E4%B8%AD%E6%AD%A2%E5%AE%A1%E6%A0%B8)
1. [SpaceX发布Grok5](https://www.zhihu.com/search?q=SpaceX%E5%8F%91%E5%B8%83Grok5)
1. [曝谷歌Gemini权重实为随机数](https://www.zhihu.com/search?q=%E6%9B%9D%E8%B0%B7%E6%AD%8CGemini%E6%9D%83%E9%87%8D%E5%AE%9E%E4%B8%BA%E9%9A%8F%E6%9C%BA%E6%95%B0)
1. [OpenAI宣称推翻强弱宇宙监督猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%8E%A8%E7%BF%BB%E5%BC%BA%E5%BC%B1%E5%AE%87%E5%AE%99%E7%9B%91%E7%9D%A3%E7%8C%9C%E6%83%B3)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sat Jan 02 2027 01:28:20 GMT+0800 (China Standard Time) -->

1. [听完国家主席习近平发表的二〇二七年新年贺词，你有怎样的感触？对于自己的二〇二七年有什么期待？](https://www.zhihu.com/question/2122045653853409300)
1. [给 2027 年的自己，定一个「踮踮脚就够得着」的小目标，你会选什么？](https://www.zhihu.com/question/2121290747702015000)
1. [古代糖那么贵，冰糖葫芦真的是街头美食吗？](https://www.zhihu.com/question/449213329)
1. [智元发布超拟人机器人，定位「全球首个具身偶像」，全身自由度突破 100，如何评价这一新品？](https://www.zhihu.com/question/2121268018382628400)
1. [进价 381 元的羽绒服胖东来仅售 399 元，这种薄利定价模式值得其他零售品牌参考吗？](https://www.zhihu.com/question/2120554339207074000)
1. [2026 年，你有哪些开智时刻，获得了怎样的「大结果」？](https://www.zhihu.com/question/2119180341357442000)
1. [如何评价张子枫、马嘉祺主演的科幻剧《我们生活在南京》？](https://www.zhihu.com/question/2121998380222248200)
1. [我们看到的星星是几百万年前发出的光吗？](https://www.zhihu.com/question/2084697058473259500)
1. [为什么「一看就是 AI 写的」就能让人失去阅读兴趣？大家究竟在嫌弃什么？](https://www.zhihu.com/question/2118652093133354500)
1. [为什么穿越剧几乎没看到造无线电这么重要的物件的？](https://www.zhihu.com/question/2120181886567956700)
1. [原主人否认虐待「宫百万」，称「保护组织负责人经常撒谎」，双方各执一词，真相究竟如何？你相信哪一方说辞？](https://www.zhihu.com/question/2122033074171024100)
1. [2026年的心愿清单，完成了几个？是否有遗憾，是否有惊喜？](https://www.zhihu.com/question/2116565089423734500)
1. [老师是如何一眼看出学生的作业是在抄答案？](https://www.zhihu.com/question/446221874)
1. [福建一男子为讨吉利在新房点燃烟花，如果出事后果将多严重？为啥明知室内燃放烟花存在危险，仍抱着侥幸心理？](https://www.zhihu.com/question/2120831706395698200)
1. [如果地球直径增大到原来的10倍，人类体型应该变为多大才合适？](https://www.zhihu.com/question/2086155357366251800)
1. [古代中国走向大一统是必然事件还是偶然事件？](https://www.zhihu.com/question/1927615010739327000)
1. [怎么看待OpenAI宣称证伪了宇宙监督猜想？](https://www.zhihu.com/question/2122245020744996600)
1. [如何评价2026年小米汽车全年交付量超过43万台？](https://www.zhihu.com/question/2122254853355354000)
1. [如何评价罗振宇「2027 时间的朋友」跨年演讲？](https://www.zhihu.com/question/2122242049357488600)
1. [2026 年在数学史上将会被如何定性？](https://www.zhihu.com/question/2122238539706414300)
1. [DeepSeek 比Kimi 好在哪里？](https://www.zhihu.com/question/1885121338173290000)
1. [如何评价SpaceX刚发布的 Grok 5？](https://www.zhihu.com/question/2122227146932463400)
1. [华为Mate90系列降价，最高减一千元，你怎么看手机国补取消后厂家自行降价？其他厂商会跟进降价吗？](https://www.zhihu.com/question/2121914420951638800)
1. [怎么看中国首条 8 英寸 90nm 硅光量产线正式通线，外媒称中国找到无需EUV的 AI 算力道路？](https://www.zhihu.com/question/2121011224519374300)
1. [「愿望实现」一定要付出代价吗？还是可以通过系统设计，把「代价」变成「正向收获」？](https://www.zhihu.com/question/2057730902059438300)
1. [赵瑞龙为什么选择经商而不是从政？](https://www.zhihu.com/question/528158196)
1. [「最快女教师」韦洁婷福州马拉松再次击败张水华，如何评价本场比赛二人的表现？](https://www.zhihu.com/question/2120525179017246700)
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
<!-- 最后更新时间 Sat Jan 02 2027 04:03:32 GMT+0800 (China Standard Time) -->

1. [跟着习近平总书记奔赴2027](https://s.weibo.com//weibo?q=%23%E8%B7%9F%E7%9D%80%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%A5%94%E8%B5%B42027%23&Refer=new_time)
1. [3.5亿台iPhone或面临威胁](https://s.weibo.com//weibo?q=%233.5%E4%BA%BF%E5%8F%B0iPhone%E6%88%96%E9%9D%A2%E4%B8%B4%E5%A8%81%E8%83%81%23&t=31&band_rank=1&Refer=top)
1. [皮卡晨50万年薪入职新景区](https://s.weibo.com//weibo?q=%23%E7%9A%AE%E5%8D%A1%E6%99%A850%E4%B8%87%E5%B9%B4%E8%96%AA%E5%85%A5%E8%81%8C%E6%96%B0%E6%99%AF%E5%8C%BA%23&t=31&band_rank=2&Refer=top)
1. [足迹2026](https://s.weibo.com//weibo?q=%23%E8%B6%B3%E8%BF%B92026%23&t=31&band_rank=3&Refer=top)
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
