# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-07 01:12:15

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
<!-- 最后更新时间 Sun Dec 06 2026 20:31:38 GMT+0800 (China Standard Time) -->

1. [纽约市长回应华人厨师被殴身亡](https://so.toutiao.com/search?keyword=纽约市长回应华人厨师被殴身亡)
1. [男子毕业22年后偶遇老师被喊出名字](https://so.toutiao.com/search?keyword=男子毕业22年后偶遇老师被喊出名字)
1. [外媒关注中国航空航天技术进步](https://so.toutiao.com/search?keyword=外媒关注中国航空航天技术进步)
1. [女孩退婚未退20万彩礼反诉男方强奸](https://so.toutiao.com/search?keyword=女孩退婚未退20万彩礼反诉男方强奸)
1. [福建省委书记：坚决整治安全隐患](https://so.toutiao.com/search?keyword=福建省委书记：坚决整治安全隐患)
1. [珠海舰女舰员：我们有底气有能力](https://so.toutiao.com/search?keyword=珠海舰女舰员：我们有底气有能力)
1. [杭州穿短袖北京下大雪](https://so.toutiao.com/search?keyword=杭州穿短袖北京下大雪)
1. [古代怎样测量一场雪有多大](https://so.toutiao.com/search?keyword=古代怎样测量一场雪有多大)
1. [珠海发布致全体市民的倡议书](https://so.toutiao.com/search?keyword=珠海发布致全体市民的倡议书)
1. [36岁满头白发母亲坟前看望去世孩子](https://so.toutiao.com/search?keyword=36岁满头白发母亲坟前看望去世孩子)
1. [中国科协：香蕉将会灭绝系谣言](https://so.toutiao.com/search?keyword=中国科协：香蕉将会灭绝系谣言)
1. [徐冬冬宣布明年退出演员行业](https://so.toutiao.com/search?keyword=徐冬冬宣布明年退出演员行业)
1. [英国退役空军专程来中国看航展](https://so.toutiao.com/search?keyword=英国退役空军专程来中国看航展)
1. [牛弹琴：42岁华人厨师的命震醒无数人](https://so.toutiao.com/search?keyword=牛弹琴：42岁华人厨师的命震醒无数人)
1. [陆毅女儿陆雨萱登央视完成出道首秀](https://so.toutiao.com/search?keyword=陆毅女儿陆雨萱登央视完成出道首秀)
1. [航展现场拍摄到国产无人机蜂群列阵](https://so.toutiao.com/search?keyword=航展现场拍摄到国产无人机蜂群列阵)
1. [南京零元面馆沿街店铺均关店](https://so.toutiao.com/search?keyword=南京零元面馆沿街店铺均关店)
1. [北京降雪将影响周一早高峰出行](https://so.toutiao.com/search?keyword=北京降雪将影响周一早高峰出行)
1. [杭州12月热到30°C](https://so.toutiao.com/search?keyword=杭州12月热到30°C)
1. [外籍车手驾张雪机车赛道狂飙](https://so.toutiao.com/search?keyword=外籍车手驾张雪机车赛道狂飙)
1. [周锡玮：美国打压中国大陆不会成功](https://so.toutiao.com/search?keyword=周锡玮：美国打压中国大陆不会成功)
1. [中纪委网站：沈晓明被查表明有腐必反](https://so.toutiao.com/search?keyword=中纪委网站：沈晓明被查表明有腐必反)
1. [日本防卫相妻子驾车撞伤2人](https://so.toutiao.com/search?keyword=日本防卫相妻子驾车撞伤2人)
1. [韩乒8-3德国夺得混团世界杯铜牌](https://so.toutiao.com/search?keyword=韩乒8-3德国夺得混团世界杯铜牌)
1. [河北张家口迎来大雪节气前的降雪](https://so.toutiao.com/search?keyword=河北张家口迎来大雪节气前的降雪)
1. [运-20B首次开放展示飞机货舱](https://so.toutiao.com/search?keyword=运-20B首次开放展示飞机货舱)
1. [男子腹痛进ICU体内抽出黑色液体](https://so.toutiao.com/search?keyword=男子腹痛进ICU体内抽出黑色液体)
1. [莫斯科再遭大规模无人机袭击](https://so.toutiao.com/search?keyword=莫斯科再遭大规模无人机袭击)
1. [冬季也会出现强对流吗](https://so.toutiao.com/search?keyword=冬季也会出现强对流吗)
1. [英如镝回应英达梁天断绝关系传闻](https://so.toutiao.com/search?keyword=英如镝回应英达梁天断绝关系传闻)
1. [你知道几个关于雪的雅称](https://so.toutiao.com/search?keyword=你知道几个关于雪的雅称)
1. [何为优质晚年](https://so.toutiao.com/search?keyword=何为优质晚年)
1. [中国航展含金量有多高](https://so.toutiao.com/search?keyword=中国航展含金量有多高)
1. [张雪揭秘顶级拉力赛有多残酷](https://so.toutiao.com/search?keyword=张雪揭秘顶级拉力赛有多残酷)
1. [黄金会重演2020年一幕吗](https://so.toutiao.com/search?keyword=黄金会重演2020年一幕吗)
1. [055型万吨大驱有何黑科技](https://so.toutiao.com/search?keyword=055型万吨大驱有何黑科技)
1. [斯诺克要成我们新国球了吗](https://so.toutiao.com/search?keyword=斯诺克要成我们新国球了吗)
1. [北京石景山雕塑公园瑞雪降临美如画](https://so.toutiao.com/search?keyword=北京石景山雕塑公园瑞雪降临美如画)
1. [张雪叮嘱小朋友玩机车要戴头盔](https://so.toutiao.com/search?keyword=张雪叮嘱小朋友玩机车要戴头盔)
1. [高铁一等座女乘客脱鞋翘脚上桌板](https://so.toutiao.com/search?keyword=高铁一等座女乘客脱鞋翘脚上桌板)
1. [李在明夫妇正式入住青瓦台总统官邸](https://so.toutiao.com/search?keyword=李在明夫妇正式入住青瓦台总统官邸)
1. [雪后北京陶然亭景致静怡](https://so.toutiao.com/search?keyword=雪后北京陶然亭景致静怡)
1. [撞脸张雪当事人拉1吨多甘蔗去加油](https://so.toutiao.com/search?keyword=撞脸张雪当事人拉1吨多甘蔗去加油)
1. [国家植物园迎降雪](https://so.toutiao.com/search?keyword=国家植物园迎降雪)
1. [本轮雨雪为何范围广持续时间长](https://so.toutiao.com/search?keyword=本轮雨雪为何范围广持续时间长)
1. [刘亦菲发文为唐嫣庆生](https://so.toutiao.com/search?keyword=刘亦菲发文为唐嫣庆生)
1. [法拉第未来收到纳斯达克退市决定](https://so.toutiao.com/search?keyword=法拉第未来收到纳斯达克退市决定)
1. [江华儿子陈耀淙结婚](https://so.toutiao.com/search?keyword=江华儿子陈耀淙结婚)
1. [张水华回应深马赛后落泪](https://so.toutiao.com/search?keyword=张水华回应深马赛后落泪)
1. [中国队打破女子混合泳接力亚洲纪录](https://so.toutiao.com/search?keyword=中国队打破女子混合泳接力亚洲纪录)
1. [纽约万人游行为遇害华人厨师讨公道](https://so.toutiao.com/search?keyword=纽约万人游行为遇害华人厨师讨公道)
1. [吴宜泽首登斯诺克世界第一](https://so.toutiao.com/search?keyword=吴宜泽首登斯诺克世界第一)
1. [多角度感知中国活力](https://so.toutiao.com/search?keyword=多角度感知中国活力)
1. [任泽平：比特币危险了](https://so.toutiao.com/search?keyword=任泽平：比特币危险了)
1. [麻阳县委书记回应甩头哥商标被抢注](https://so.toutiao.com/search?keyword=麻阳县委书记回应甩头哥商标被抢注)
1. [宝来与CC为何倒在同一个月](https://so.toutiao.com/search?keyword=宝来与CC为何倒在同一个月)
1. [隧道起火如何科学自救](https://so.toutiao.com/search?keyword=隧道起火如何科学自救)
1. [马航MH370今日重启搜寻](https://so.toutiao.com/search?keyword=马航MH370今日重启搜寻)
1. [北京发布暴雪蓝色预警](https://so.toutiao.com/search?keyword=北京发布暴雪蓝色预警)
1. [南天门计划一战机可原地垂直起飞](https://so.toutiao.com/search?keyword=南天门计划一战机可原地垂直起飞)
1. [拆解关于流感疫苗的常见谣言](https://so.toutiao.com/search?keyword=拆解关于流感疫苗的常见谣言)
1. [沈腾尖叫之夜落座就剥糖吃](https://so.toutiao.com/search?keyword=沈腾尖叫之夜落座就剥糖吃)
1. [未来房价还会不会涨](https://so.toutiao.com/search?keyword=未来房价还会不会涨)
1. [大雾暴雪寒潮强对流四预警齐发](https://so.toutiao.com/search?keyword=大雾暴雪寒潮强对流四预警齐发)
1. [王楚钦：中国队永远是最强的](https://so.toutiao.com/search?keyword=王楚钦：中国队永远是最强的)
1. [俄罗斯列宁格勒号核动力破冰船下水](https://so.toutiao.com/search?keyword=俄罗斯列宁格勒号核动力破冰船下水)
1. [南方近500站打破12月高温纪录](https://so.toutiao.com/search?keyword=南方近500站打破12月高温纪录)
1. [娃哈哈下沙基地部分员工已签离职](https://so.toutiao.com/search?keyword=娃哈哈下沙基地部分员工已签离职)
1. [中国航展30周年经典机型回顾](https://so.toutiao.com/search?keyword=中国航展30周年经典机型回顾)
1. [江苏最高温近30℃](https://so.toutiao.com/search?keyword=江苏最高温近30℃)
1. [沈腾尖叫之夜分配任务笑点炸裂](https://so.toutiao.com/search?keyword=沈腾尖叫之夜分配任务笑点炸裂)
1. [河北发布暴雪黄色预警](https://so.toutiao.com/search?keyword=河北发布暴雪黄色预警)
1. [直20硬核吊运突击车被兵哥哥抢镜](https://so.toutiao.com/search?keyword=直20硬核吊运突击车被兵哥哥抢镜)
1. [《逐玉》尖叫之夜获年度剧王](https://so.toutiao.com/search?keyword=《逐玉》尖叫之夜获年度剧王)
1. [媒体：县城是不是围城](https://so.toutiao.com/search?keyword=媒体：县城是不是围城)
1. [特朗普考虑恢复打击伊朗](https://so.toutiao.com/search?keyword=特朗普考虑恢复打击伊朗)
1. [国务院安委会挂牌督办26死隧道事故](https://so.toutiao.com/search?keyword=国务院安委会挂牌督办26死隧道事故)
1. [混团世界杯中日对决悬念拉满](https://so.toutiao.com/search?keyword=混团世界杯中日对决悬念拉满)
1. [美国节目吐槽中美AI差距](https://so.toutiao.com/search?keyword=美国节目吐槽中美AI差距)
1. [月球正面背面月壤同框亮相中国航展](https://so.toutiao.com/search?keyword=月球正面背面月壤同框亮相中国航展)
1. [十五五规划纲要重大工程茁壮生长](https://so.toutiao.com/search?keyword=十五五规划纲要重大工程茁壮生长)
1. [胡歌亮相爱奇艺尖叫大会](https://so.toutiao.com/search?keyword=胡歌亮相爱奇艺尖叫大会)
1. [乌克兰基辅市内连续响起爆炸声](https://so.toutiao.com/search?keyword=乌克兰基辅市内连续响起爆炸声)
1. [杨鸣：进国家队得是同位置最好球员](https://so.toutiao.com/search?keyword=杨鸣：进国家队得是同位置最好球员)
1. [国产9000公斤级涡扇发动机亮相航展](https://so.toutiao.com/search?keyword=国产9000公斤级涡扇发动机亮相航展)
1. [杨紫笑谈和胡歌尬聊名场面](https://so.toutiao.com/search?keyword=杨紫笑谈和胡歌尬聊名场面)
1. [湘潭队荣获2026湘超冠军](https://so.toutiao.com/search?keyword=湘潭队荣获2026湘超冠军)
1. [上海马拉松鸣枪起跑](https://so.toutiao.com/search?keyword=上海马拉松鸣枪起跑)
1. [人形机器兵亮相中国航展意味什么](https://so.toutiao.com/search?keyword=人形机器兵亮相中国航展意味什么)
1. [郭麒麟尖叫之夜催播剧](https://so.toutiao.com/search?keyword=郭麒麟尖叫之夜催播剧)
1. [岭南鳌鱼和歌曲《如愿》适配度拉满](https://so.toutiao.com/search?keyword=岭南鳌鱼和歌曲《如愿》适配度拉满)
1. [《情深深雨濛濛》梦萍扮演者近况](https://so.toutiao.com/search?keyword=《情深深雨濛濛》梦萍扮演者近况)
1. [评论员：高市谋划日澳菲三国结盟](https://so.toutiao.com/search?keyword=评论员：高市谋划日澳菲三国结盟)
1. [华为昇腾产业链怎么选不踩坑](https://so.toutiao.com/search?keyword=华为昇腾产业链怎么选不踩坑)
1. [国内大模型公司集体盯上机器人](https://so.toutiao.com/search?keyword=国内大模型公司集体盯上机器人)
1. [国家队进场为何受到市场追随](https://so.toutiao.com/search?keyword=国家队进场为何受到市场追随)
1. [记者近距离实拍机器狼“狼窝”](https://so.toutiao.com/search?keyword=记者近距离实拍机器狼“狼窝”)
1. [越南制造到底有多少是自己的](https://so.toutiao.com/search?keyword=越南制造到底有多少是自己的)
1. [伊称五艘油轮在霍尔木兹海峡以东爆炸](https://so.toutiao.com/search?keyword=伊称五艘油轮在霍尔木兹海峡以东爆炸)
1. [专家：美联储未来数月内或连续加息](https://so.toutiao.com/search?keyword=专家：美联储未来数月内或连续加息)
1. [专家：歼-35性能大大超过美国F-35](https://so.toutiao.com/search?keyword=专家：歼-35性能大大超过美国F-35)
1. [2026航展这些首秀有亿点震撼](https://so.toutiao.com/search?keyword=2026航展这些首秀有亿点震撼)
1. [小伙吃一次槟榔最终确诊口腔癌](https://so.toutiao.com/search?keyword=小伙吃一次槟榔最终确诊口腔癌)
1. [顶尖华人AI人才为何集体离开美国](https://so.toutiao.com/search?keyword=顶尖华人AI人才为何集体离开美国)
1. [业内：后续房价或全面上涨](https://so.toutiao.com/search?keyword=业内：后续房价或全面上涨)
1. [未来10年孩子要往这些方向培养](https://so.toutiao.com/search?keyword=未来10年孩子要往这些方向培养)
1. [小老虎进村睡觉被相关部门带走救助](https://so.toutiao.com/search?keyword=小老虎进村睡觉被相关部门带走救助)
1. [特斯拉辅助驾驶在华推送意味什么](https://so.toutiao.com/search?keyword=特斯拉辅助驾驶在华推送意味什么)
1. [多国同意加码打击俄“影子舰队”](https://so.toutiao.com/search?keyword=多国同意加码打击俄“影子舰队”)
1. [南昌某地起火致3名消防员牺牲？假](https://so.toutiao.com/search?keyword=南昌某地起火致3名消防员牺牲？假)
1. [马斯克为在美遇袭身亡华人厨师发声](https://so.toutiao.com/search?keyword=马斯克为在美遇袭身亡华人厨师发声)
1. [人类为啥至今无法根治糖尿病](https://so.toutiao.com/search?keyword=人类为啥至今无法根治糖尿病)
1. [神舟二十三航天员着陆时为何连续喊发](https://so.toutiao.com/search?keyword=神舟二十三航天员着陆时为何连续喊发)
1. [这类粗粮会让血糖飙升](https://so.toutiao.com/search?keyword=这类粗粮会让血糖飙升)
1. [黄景瑜关晓彤同框](https://so.toutiao.com/search?keyword=黄景瑜关晓彤同框)
1. [鸿蒙盛典竖屏直播设备是22台手机](https://so.toutiao.com/search?keyword=鸿蒙盛典竖屏直播设备是22台手机)
1. [霍启山娜然婚礼邀请函曝光](https://so.toutiao.com/search?keyword=霍启山娜然婚礼邀请函曝光)
1. [加油加满和加200有什么区别](https://so.toutiao.com/search?keyword=加油加满和加200有什么区别)
1. [最帅保洁大叔决定继续干保洁](https://so.toutiao.com/search?keyword=最帅保洁大叔决定继续干保洁)
1. [“机器虎”亮相中国航展](https://so.toutiao.com/search?keyword=“机器虎”亮相中国航展)
1. [郑丽文喊话2028年只许成功](https://so.toutiao.com/search?keyword=郑丽文喊话2028年只许成功)
1. [比尔·盖茨炮轰马斯克撒谎](https://so.toutiao.com/search?keyword=比尔·盖茨炮轰马斯克撒谎)
1. [国产M4吞吐反超英伟达三倍有何意义](https://so.toutiao.com/search?keyword=国产M4吞吐反超英伟达三倍有何意义)
1. [宝宝表情加手势催促妈妈哄睡觉](https://so.toutiao.com/search?keyword=宝宝表情加手势催促妈妈哄睡觉)
1. [广西甘蔗丰收现场有多壮观](https://so.toutiao.com/search?keyword=广西甘蔗丰收现场有多壮观)
1. [巩俐将出演个人首部电视剧](https://so.toutiao.com/search?keyword=巩俐将出演个人首部电视剧)
1. [大众为何在中国市场突然失灵](https://so.toutiao.com/search?keyword=大众为何在中国市场突然失灵)
1. [孙千黑色抹胸礼服冷艳飒爽](https://so.toutiao.com/search?keyword=孙千黑色抹胸礼服冷艳飒爽)
1. [全红婵再晒新疆滑雪照](https://so.toutiao.com/search?keyword=全红婵再晒新疆滑雪照)
1. [2029年全国高中将迎入学高峰](https://so.toutiao.com/search?keyword=2029年全国高中将迎入学高峰)
1. [AI为什么还治不好癌症](https://so.toutiao.com/search?keyword=AI为什么还治不好癌症)
1. [银行股和白酒股会成资金避风港吗](https://so.toutiao.com/search?keyword=银行股和白酒股会成资金避风港吗)
1. [菲船抵近中方科考船 中方喷射水炮](https://so.toutiao.com/search?keyword=菲船抵近中方科考船%20中方喷射水炮)
1. [055万吨大驱首次向公众开放](https://so.toutiao.com/search?keyword=055万吨大驱首次向公众开放)
1. [基础教育迎来全方位改革](https://so.toutiao.com/search?keyword=基础教育迎来全方位改革)
1. [娜扎飞吻又美又萌](https://so.toutiao.com/search?keyword=娜扎飞吻又美又萌)
1. [新一代科幻战机金乌亮相航展](https://so.toutiao.com/search?keyword=新一代科幻战机金乌亮相航展)
1. [卢秀燕：反“台独”是最重要工作](https://so.toutiao.com/search?keyword=卢秀燕：反“台独”是最重要工作)
1. [李乃文调侃成毅是正中基](https://so.toutiao.com/search?keyword=李乃文调侃成毅是正中基)
1. [中国航展看点亮点抢先看](https://so.toutiao.com/search?keyword=中国航展看点亮点抢先看)
1. [孙楠李佳薇再次搭档唱《海阔天空》](https://so.toutiao.com/search?keyword=孙楠李佳薇再次搭档唱《海阔天空》)
1. [运-9反潜巡逻机现场开弹舱](https://so.toutiao.com/search?keyword=运-9反潜巡逻机现场开弹舱)
1. [张凌赫亮相尖叫之夜红毯](https://so.toutiao.com/search?keyword=张凌赫亮相尖叫之夜红毯)
1. [欧洲政治右转带来哪些影响](https://so.toutiao.com/search?keyword=欧洲政治右转带来哪些影响)
1. [马斯克承认HW3硬件有缺陷](https://so.toutiao.com/search?keyword=马斯克承认HW3硬件有缺陷)
1. [肖战被曝追星孙燕姿约21年](https://so.toutiao.com/search?keyword=肖战被曝追星孙燕姿约21年)
1. [首钢男篮德比战守住不败金身](https://so.toutiao.com/search?keyword=首钢男篮德比战守住不败金身)
1. [美联储加息预期生变](https://so.toutiao.com/search?keyword=美联储加息预期生变)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Mon Dec 07 2026 03:15:16 GMT+0800 (China Standard Time) -->

1. [福建隧道火灾致26死](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB)
1. [沈海高速隧道事故5人被控制](https://www.zhihu.com/search?q=%E6%B2%88%E6%B5%B7%E9%AB%98%E9%80%9F%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%855%E4%BA%BA%E8%A2%AB%E6%8E%A7%E5%88%B6)
1. [小林制药毒保健品已致数百人死亡](https://www.zhihu.com/search?q=%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%AF%92%E4%BF%9D%E5%81%A5%E5%93%81%E5%B7%B2%E8%87%B4%E6%95%B0%E7%99%BE%E4%BA%BA%E6%AD%BB%E4%BA%A1)
1. [河北秦皇岛昌黎发生3.3级地震](https://www.zhihu.com/search?q=%E6%B2%B3%E5%8C%97%E7%A7%A6%E7%9A%87%E5%B2%9B%E6%98%8C%E9%BB%8E%E5%8F%91%E7%94%9F3.3%E7%BA%A7%E5%9C%B0%E9%9C%87)
1. [黄仁勋被问觉得猫王还活着吗](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E8%A2%AB%E9%97%AE%E8%A7%89%E5%BE%97%E7%8C%AB%E7%8E%8B%E8%BF%98%E6%B4%BB%E7%9D%80%E5%90%97)
1. [国乒混团4连冠](https://www.zhihu.com/search?q=%E5%9B%BD%E4%B9%92%E6%B7%B7%E5%9B%A24%E8%BF%9E%E5%86%A0)
1. [美航逼华人女子降舱给白人让座](https://www.zhihu.com/search?q=%E7%BE%8E%E8%88%AA%E9%80%BC%E5%8D%8E%E4%BA%BA%E5%A5%B3%E5%AD%90%E9%99%8D%E8%88%B1%E7%BB%99%E7%99%BD%E4%BA%BA%E8%AE%A9%E5%BA%A7)
1. [2026珠海航展](https://www.zhihu.com/search?q=2026%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95)
1. [黄仁勋安全许可已被撤销](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80)
1. [黄仁勋离职概率再飙升](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A6%BB%E8%81%8C%E6%A6%82%E7%8E%87%E5%86%8D%E9%A3%99%E5%8D%87)
1. [VOGUE编辑挂求职邮件](https://www.zhihu.com/search?q=VOGUE%E7%BC%96%E8%BE%91%E6%8C%82%E6%B1%82%E8%81%8C%E9%82%AE%E4%BB%B6)
1. [比特币跌破4.1万美元](https://www.zhihu.com/search?q=%E6%AF%94%E7%89%B9%E5%B8%81%E8%B7%8C%E7%A0%B44.1%E4%B8%87%E7%BE%8E%E5%85%83)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Dec 07 2026 01:12:15 GMT+0800 (China Standard Time) -->

1. [美航逼华人女子从头等舱降舱给白人让座，事后仅额外补偿300美元旅行抵用金，这合理吗？当事人该如何维权？](https://www.zhihu.com/question/2112651933676861000)
1. [成都混团世界杯决赛，中国队以 8:1 战胜劲敌日本队，收获四连冠，如何评价这场对决？](https://www.zhihu.com/question/2112834756408767200)
1. [新华社发文《国际「油荒」下，中国为何不慌？》，中国是如何抵御全球能源价格波动的？](https://www.zhihu.com/question/2112467866675172600)
1. [「天使女孩」蓝妮妮账号停更数月，家人称孩子大了不愿被拍，但没收入焦虑孩子未来，这种困境有啥办法解决吗？](https://www.zhihu.com/question/2112164665505731300)
1. [怎么看抖音 CLI 上线 12 小时后，功能被大幅度削减，核心能力几乎被砍光？](https://www.zhihu.com/question/2112618749786329300)
1. [怎么看谷歌 DeepMind 正在用 AI 大规模审核人类数学论文，发现错误并构造反例？](https://www.zhihu.com/question/2112841219906736400)
1. [网友拆快递手脚脸被玻璃纤维扎伤，商家赔600元，合理吗？暴露了背后哪些问题？被玻璃纤维扎伤后应怎么办？](https://www.zhihu.com/question/2111855711206630100)
1. [东北娃发烧对黄桃罐头有「执念」，这反映了东北地区怎样的饮食文化？](https://www.zhihu.com/question/1990984882067890400)
1. [教育部宣布中小学幼儿园全面设置公安机关护学岗，这一政策落地有哪些难点？警力是否足够支撑？](https://www.zhihu.com/question/2112344261580670200)
1. [沈海高速吉坑隧道车祸，货车车轮起火引燃车载编织袋，造成大量浓烟，轮胎起火可能原因是啥？暴露出哪些问题？](https://www.zhihu.com/question/2112573170251330000)
1. [一个人的发型会影响整体颜值吗？](https://www.zhihu.com/question/2074463021548806700)
1. [除了熟知的那些关于明朝的谣言，还有哪些被大众接受，但实际上是造谣的呢？](https://www.zhihu.com/question/2096596334224712000)
1. [神舟二十三号返回舱落地后为何01号航天员连喊好几遍“发"？](https://www.zhihu.com/question/2110792657110880800)
1. [杨超越凭《今天是太阳雨》演技口碑逆袭，算角色适配还是演技真的实现了突破？](https://www.zhihu.com/question/2105914711619397600)
1. [吴彦祖自曝因没有专业学过表演自卑，患「冒充者综合征」，什么是冒充者综合征？会有哪些表现？](https://www.zhihu.com/question/2112546575939659000)
1. [怎么可以做到上班不烦躁？](https://www.zhihu.com/question/1956688852690408000)
1. [现在还有正经写传统科幻的作者或作品吗？](https://www.zhihu.com/question/2083987871225091000)
1. [槟榔破坏口腔黏膜，康复新液修复口腔黏膜，那为啥这么多年过去槟榔公司还没推出康复新液版槟榔？](https://www.zhihu.com/question/2111883353607763500)
1. [为啥 AI 剧里的人脸长得都很像？是训练素材或模型局限只能生成这样的，还是工作人员偷懒只生成这样的？](https://www.zhihu.com/question/2110839680786875000)
1. [中国什么时间能迎来科幻片大爆发？](https://www.zhihu.com/question/2111846080329544000)
1. [比尔盖茨炮轰马斯克，双方互指「不是好人」，如何看待这场公开争执？两人有何恩怨？](https://www.zhihu.com/question/2112570788415017700)
1. [北京城区迎来今冬首场降雪，短时内遍地银装，你那里雪大吗？拍到了哪些好看的雪景？](https://www.zhihu.com/question/2112887395834263300)
1. [大衣怎么就突然卖不动了，你认为人们不买大衣的原因是什么？](https://www.zhihu.com/question/2111215123067048400)
1. [特种兵每天训练那么严重，会给身体留下后遗症吗？](https://www.zhihu.com/question/2010024709601894400)
1. [英伟达推迟提交10‑Q季报，称内控存在重大缺陷，股价下跌近8%，影响有多大？英伟达可能会做哪些调整？](https://www.zhihu.com/question/2112321945593181700)
1. [为什么机加工国标误差定的那么严格啊？](https://www.zhihu.com/question/13241430560)
1. [一身神装的张无忌，打个“速成班”周芷若，咋就那么费劲呢？](https://www.zhihu.com/question/1992976297853462300)
1. [白月光烂掉是什么感觉？](https://www.zhihu.com/question/1897126780223067600)
1. [巴菲特在投资之外，有哪些真正值得普通人借鉴的人生经验？](https://www.zhihu.com/question/2111362805760619300)
1. [张雪宣布新厂将开工，投资超 9 亿元，年产能 50 万台，这对机车行业来说意味着什么？](https://www.zhihu.com/question/2111131872831062300)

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
<!-- 最后更新时间 Mon Dec 07 2026 03:24:00 GMT+0800 (China Standard Time) -->

1. [人民文艺为人民](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%96%87%E8%89%BA%E4%B8%BA%E4%BA%BA%E6%B0%91%23&Refer=new_time)
1. [赘婿出冠名权娶上亿千金](https://s.weibo.com//weibo?q=%E8%B5%98%E5%A9%BF%E5%87%BA%E5%86%A0%E5%90%8D%E6%9D%83%E5%A8%B6%E4%B8%8A%E4%BA%BF%E5%8D%83%E9%87%91&t=31&band_rank=1&Refer=top)
1. [12岁男孩踩死华人厨师最多只关18个月](https://s.weibo.com//weibo?q=%2312%E5%B2%81%E7%94%B7%E5%AD%A9%E8%B8%A9%E6%AD%BB%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%B318%E4%B8%AA%E6%9C%88%23&t=31&band_rank=2&Refer=top)
1. [九大海军参展机型抢先看](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E5%A4%A7%E6%B5%B7%E5%86%9B%E5%8F%82%E5%B1%95%E6%9C%BA%E5%9E%8B%E6%8A%A2%E5%85%88%E7%9C%8B%23&t=31&band_rank=3&Refer=top)
1. [田曦薇李一桐真的回不去了吗](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%8E%E4%B8%80%E6%A1%90%E7%9C%9F%E7%9A%84%E5%9B%9E%E4%B8%8D%E5%8E%BB%E4%BA%86%E5%90%97%23&t=31&band_rank=4&Refer=top)
1. [孙颖莎把张本美和打到快哭了](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8A%8A%E5%BC%A0%E6%9C%AC%E7%BE%8E%E5%92%8C%E6%89%93%E5%88%B0%E5%BF%AB%E5%93%AD%E4%BA%86&t=31&band_rank=5&Refer=top)
1. [曝吃播邓炫疯假吃](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%83%E6%92%AD%E9%82%93%E7%82%AB%E7%96%AF%E5%81%87%E5%90%83%23&t=31&band_rank=6&Refer=top)
1. [浪琴致歉](https://s.weibo.com//weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%23&t=31&band_rank=7&Refer=top)
1. [陆毅女儿长相酷似张家齐](https://s.weibo.com//weibo?q=%23%E9%99%86%E6%AF%85%E5%A5%B3%E5%84%BF%E9%95%BF%E7%9B%B8%E9%85%B7%E4%BC%BC%E5%BC%A0%E5%AE%B6%E9%BD%90%23&t=31&band_rank=8&Refer=top)
1. [赵丽颖粉丝不买账浪琴道歉](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%B2%89%E4%B8%9D%E4%B8%8D%E4%B9%B0%E8%B4%A6%E6%B5%AA%E7%90%B4%E9%81%93%E6%AD%89&t=31&band_rank=9&Refer=top)
1. [被理发师贴嘴唇卡里还有九百块](https://s.weibo.com//weibo?q=%E8%A2%AB%E7%90%86%E5%8F%91%E5%B8%88%E8%B4%B4%E5%98%B4%E5%94%87%E5%8D%A1%E9%87%8C%E8%BF%98%E6%9C%89%E4%B9%9D%E7%99%BE%E5%9D%97&t=31&band_rank=10&Refer=top)
1. [曝柳河岚jayjay通话记录](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9F%B3%E6%B2%B3%E5%B2%9Ajayjay%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%23&t=31&band_rank=11&Refer=top)
1. [国家电网考试](https://s.weibo.com//weibo?q=%E5%9B%BD%E5%AE%B6%E7%94%B5%E7%BD%91%E8%80%83%E8%AF%95&t=31&band_rank=12&Refer=top)
1. [高迪 大美](https://s.weibo.com//weibo?q=%E9%AB%98%E8%BF%AA%20%E5%A4%A7%E7%BE%8E&t=31&band_rank=13&Refer=top)
1. [青稚回复粉丝引争议](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E5%9B%9E%E5%A4%8D%E7%B2%89%E4%B8%9D%E5%BC%95%E4%BA%89%E8%AE%AE&t=31&band_rank=14&Refer=top)
1. [英超公布曼城违规完整裁决](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E8%B6%85%E5%85%AC%E5%B8%83%E6%9B%BC%E5%9F%8E%E8%BF%9D%E8%A7%84%E5%AE%8C%E6%95%B4%E8%A3%81%E5%86%B3%23&t=31&band_rank=15&Refer=top)
1. [王楚钦vs张本智和](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6vs%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C&t=31&band_rank=16&Refer=top)
1. [jayjay李河民粉丝现状](https://s.weibo.com//weibo?q=%23jayjay%E6%9D%8E%E6%B2%B3%E6%B0%91%E7%B2%89%E4%B8%9D%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=17&Refer=top)
1. [suk涨粉](https://s.weibo.com//weibo?q=%23suk%E6%B6%A8%E7%B2%89%23&t=31&band_rank=18&Refer=top)
1. [国乒混团夺冠与五星红旗合影](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E4%B9%92%E6%B7%B7%E5%9B%A2%E5%A4%BA%E5%86%A0%E4%B8%8E%E4%BA%94%E6%98%9F%E7%BA%A2%E6%97%97%E5%90%88%E5%BD%B1%23&t=31&band_rank=19&Refer=top)
1. [张凌赫白鹿好浓的be宿命感](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%99%BD%E9%B9%BF%E5%A5%BD%E6%B5%93%E7%9A%84be%E5%AE%BF%E5%91%BD%E6%84%9F%23&t=31&band_rank=20&Refer=top)
1. [男的不是不爱吃是没吃过](https://s.weibo.com//weibo?q=%E7%94%B7%E7%9A%84%E4%B8%8D%E6%98%AF%E4%B8%8D%E7%88%B1%E5%90%83%E6%98%AF%E6%B2%A1%E5%90%83%E8%BF%87&t=31&band_rank=21&Refer=top)
1. [闺蜜八年不吃辣新男友做到了](https://s.weibo.com//weibo?q=%E9%97%BA%E8%9C%9C%E5%85%AB%E5%B9%B4%E4%B8%8D%E5%90%83%E8%BE%A3%E6%96%B0%E7%94%B7%E5%8F%8B%E5%81%9A%E5%88%B0%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [手机外放把情侣逼分房睡](https://s.weibo.com//weibo?q=%E6%89%8B%E6%9C%BA%E5%A4%96%E6%94%BE%E6%8A%8A%E6%83%85%E4%BE%A3%E9%80%BC%E5%88%86%E6%88%BF%E7%9D%A1&t=31&band_rank=23&Refer=top)
1. [现在就出发4热度新高](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914%E7%83%AD%E5%BA%A6%E6%96%B0%E9%AB%98%23&t=31&band_rank=24&Refer=top)
1. [PEL](https://s.weibo.com//weibo?q=PEL&t=31&band_rank=25&Refer=top)
1. [白小纯原话被层层加码](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8E%9F%E8%AF%9D%E8%A2%AB%E5%B1%82%E5%B1%82%E5%8A%A0%E7%A0%81%23&t=31&band_rank=26&Refer=top)
1. [王楚钦赛后感谢混双队友](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%B5%9B%E5%90%8E%E6%84%9F%E8%B0%A2%E6%B7%B7%E5%8F%8C%E9%98%9F%E5%8F%8B&t=31&band_rank=27&Refer=top)
1. [孙颖莎说没想到能这样赢日本](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E6%B2%A1%E6%83%B3%E5%88%B0%E8%83%BD%E8%BF%99%E6%A0%B7%E8%B5%A2%E6%97%A5%E6%9C%AC&t=31&band_rank=28&Refer=top)
1. [肖战去交通茶馆拓印](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E5%8E%BB%E4%BA%A4%E9%80%9A%E8%8C%B6%E9%A6%86%E6%8B%93%E5%8D%B0%23&t=31&band_rank=29&Refer=top)
1. [米粒影业宣布倒闭](https://s.weibo.com//weibo?q=%23%E7%B1%B3%E7%B2%92%E5%BD%B1%E4%B8%9A%E5%AE%A3%E5%B8%83%E5%80%92%E9%97%AD%23&t=31&band_rank=30&Refer=top)
1. [Suk点赞粉丝](https://s.weibo.com//weibo?q=%23Suk%E7%82%B9%E8%B5%9E%E7%B2%89%E4%B8%9D%23&t=31&band_rank=31&Refer=top)
1. [舍友以为椰子就是椰奶味](https://s.weibo.com//weibo?q=%E8%88%8D%E5%8F%8B%E4%BB%A5%E4%B8%BA%E6%A4%B0%E5%AD%90%E5%B0%B1%E6%98%AF%E6%A4%B0%E5%A5%B6%E5%91%B3&t=31&band_rank=32&Refer=top)
1. [青稚一个人都能进](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%80%E4%B8%AA%E4%BA%BA%E9%83%BD%E8%83%BD%E8%BF%9B%23&t=31&band_rank=33&Refer=top)
1. [小猫脚受伤看病被大狗插队](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%8C%AB%E8%84%9A%E5%8F%97%E4%BC%A4%E7%9C%8B%E7%97%85%E8%A2%AB%E5%A4%A7%E7%8B%97%E6%8F%92%E9%98%9F&t=31&band_rank=34&Refer=top)
1. [张极瘦得能看见肋骨了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9E%81%E7%98%A6%E5%BE%97%E8%83%BD%E7%9C%8B%E8%A7%81%E8%82%8B%E9%AA%A8%E4%BA%86%23&t=31&band_rank=35&Refer=top)
1. [WBG躺进胜者组](https://s.weibo.com//weibo?q=WBG%E8%BA%BA%E8%BF%9B%E8%83%9C%E8%80%85%E7%BB%84&t=31&band_rank=36&Refer=top)
1. [热刺1比1阿森纳](https://s.weibo.com//weibo?q=%E7%83%AD%E5%88%BA1%E6%AF%941%E9%98%BF%E6%A3%AE%E7%BA%B3&t=31&band_rank=37&Refer=top)
1. [毕尔巴鄂竞技vs皇马](https://s.weibo.com//weibo?q=%23%E6%AF%95%E5%B0%94%E5%B7%B4%E9%84%82%E7%AB%9E%E6%8A%80vs%E7%9A%87%E9%A9%AC%23&t=31&band_rank=38&Refer=top)
1. [国产旗舰总和不及iPhone18](https://s.weibo.com//weibo?q=%E5%9B%BD%E4%BA%A7%E6%97%97%E8%88%B0%E6%80%BB%E5%92%8C%E4%B8%8D%E5%8F%8AiPhone18&t=31&band_rank=39&Refer=top)
1. [伞兵杯总冠军](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E6%9D%AF%E6%80%BB%E5%86%A0%E5%86%9B%23&t=31&band_rank=40&Refer=top)
1. [纽约华人集会声援遇害厨师](https://s.weibo.com//weibo?q=%E7%BA%BD%E7%BA%A6%E5%8D%8E%E4%BA%BA%E9%9B%86%E4%BC%9A%E5%A3%B0%E6%8F%B4%E9%81%87%E5%AE%B3%E5%8E%A8%E5%B8%88&t=31&band_rank=41&Refer=top)
1. [孙颖莎挨个和陪练击掌](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8C%A8%E4%B8%AA%E5%92%8C%E9%99%AA%E7%BB%83%E5%87%BB%E6%8E%8C%23&t=31&band_rank=42&Refer=top)
1. [国乒与奖杯大合照](https://s.weibo.com//weibo?q=%E5%9B%BD%E4%B9%92%E4%B8%8E%E5%A5%96%E6%9D%AF%E5%A4%A7%E5%90%88%E7%85%A7&t=31&band_rank=43&Refer=top)
1. [无限暖暖](https://s.weibo.com//weibo?q=%E6%97%A0%E9%99%90%E6%9A%96%E6%9A%96&t=31&band_rank=44&Refer=top)
1. [郭京飞下沉口碑](https://s.weibo.com//weibo?q=%23%E9%83%AD%E4%BA%AC%E9%A3%9E%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=45&Refer=top)
1. [浪琴未官宣杨紫代言](https://s.weibo.com//weibo?q=%E6%B5%AA%E7%90%B4%E6%9C%AA%E5%AE%98%E5%AE%A3%E6%9D%A8%E7%B4%AB%E4%BB%A3%E8%A8%80&t=31&band_rank=46&Refer=top)
1. [徐冬冬现状](https://s.weibo.com//weibo?q=%23%E5%BE%90%E5%86%AC%E5%86%AC%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=47&Refer=top)
1. [汪顺在Interlace闭幕走秀](https://s.weibo.com//weibo?q=%23%E6%B1%AA%E9%A1%BA%E5%9C%A8Interlace%E9%97%AD%E5%B9%95%E8%B5%B0%E7%A7%80%23&t=31&band_rank=48&Refer=top)
1. [F1](https://s.weibo.com//weibo?q=F1&t=31&band_rank=49&Refer=top)
1. [女方父亲称彩礼已花完](https://s.weibo.com//weibo?q=%E5%A5%B3%E6%96%B9%E7%88%B6%E4%BA%B2%E7%A7%B0%E5%BD%A9%E7%A4%BC%E5%B7%B2%E8%8A%B1%E5%AE%8C&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
