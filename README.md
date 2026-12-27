# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-27 22:41:14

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
<!-- 最后更新时间 Sun Dec 27 2026 21:54:19 GMT+0800 (China Standard Time) -->

1. [古巴驻法大使：我们会保卫祖国](https://so.toutiao.com/search?keyword=古巴驻法大使：我们会保卫祖国)
1. [茅台董事长：少喝酒喝好酒将成主流](https://so.toutiao.com/search?keyword=茅台董事长：少喝酒喝好酒将成主流)
1. [前11个月 高技术产业引资同比增长26.5%](https://so.toutiao.com/search?keyword=前11个月%20高技术产业引资同比增长26.5%)
1. [江西省委原常委任珠峰被查](https://so.toutiao.com/search?keyword=江西省委原常委任珠峰被查)
1. [幽门螺杆菌致癌量排第一](https://so.toutiao.com/search?keyword=幽门螺杆菌致癌量排第一)
1. [跨年冷空气来袭 气温将大幅回落](https://so.toutiao.com/search?keyword=跨年冷空气来袭%20气温将大幅回落)
1. [美军舰逼近古巴是虚张声势吗](https://so.toutiao.com/search?keyword=美军舰逼近古巴是虚张声势吗)
1. [美国为何60年来极限施压古巴](https://so.toutiao.com/search?keyword=美国为何60年来极限施压古巴)
1. [京沪高铁告别和谐号](https://so.toutiao.com/search?keyword=京沪高铁告别和谐号)
1. [任泽平：2027经济十大预测](https://so.toutiao.com/search?keyword=任泽平：2027经济十大预测)
1. [西安城墙没有老砖？不实](https://so.toutiao.com/search?keyword=西安城墙没有老砖？不实)
1. [美国会对古巴复刻委内瑞拉模式吗](https://so.toutiao.com/search?keyword=美国会对古巴复刻委内瑞拉模式吗)
1. [想老得慢一点蛋白质要吃够](https://so.toutiao.com/search?keyword=想老得慢一点蛋白质要吃够)
1. [36岁百万粉丝网红小李教练心梗去世](https://so.toutiao.com/search?keyword=36岁百万粉丝网红小李教练心梗去世)
1. [那英唱了王菲的《主角》](https://so.toutiao.com/search?keyword=那英唱了王菲的《主角》)
1. [鲁比奥为何在古巴问题上踩刹车](https://so.toutiao.com/search?keyword=鲁比奥为何在古巴问题上踩刹车)
1. [厦金大桥（厦门段）燃起“中国红”](https://so.toutiao.com/search?keyword=厦金大桥（厦门段）燃起“中国红”)
1. [以色列百余名前政要为何警告内战风险](https://so.toutiao.com/search?keyword=以色列百余名前政要为何警告内战风险)
1. [美国17个AI诞生71对情侣](https://so.toutiao.com/search?keyword=美国17个AI诞生71对情侣)
1. [华晨宇肋骨摔断了](https://so.toutiao.com/search?keyword=华晨宇肋骨摔断了)
1. [山东鲁能第10次捧起乒超女团冠军奖杯](https://so.toutiao.com/search?keyword=山东鲁能第10次捧起乒超女团冠军奖杯)
1. [荷兰日本公开质疑美管制法案](https://so.toutiao.com/search?keyword=荷兰日本公开质疑美管制法案)
1. [白银今年或从全球资产涨幅冠军变垫底](https://so.toutiao.com/search?keyword=白银今年或从全球资产涨幅冠军变垫底)
1. [民营火箭一箭12星意味什么](https://so.toutiao.com/search?keyword=民营火箭一箭12星意味什么)
1. [周锡玮：挑衅大陆的后果日本承担不起](https://so.toutiao.com/search?keyword=周锡玮：挑衅大陆的后果日本承担不起)
1. [2岁半男孩身高1米体重超40斤](https://so.toutiao.com/search?keyword=2岁半男孩身高1米体重超40斤)
1. [老师意外拍到两名学生并肩扫雪](https://so.toutiao.com/search?keyword=老师意外拍到两名学生并肩扫雪)
1. [胡龙回家这一年](https://so.toutiao.com/search?keyword=胡龙回家这一年)
1. [央视起底“不怕查”的物流园](https://so.toutiao.com/search?keyword=央视起底“不怕查”的物流园)
1. [国民党籍新北正副议长皆成功连任](https://so.toutiao.com/search?keyword=国民党籍新北正副议长皆成功连任)
1. [胖东来足金小羊吊坠卖爆了](https://so.toutiao.com/search?keyword=胖东来足金小羊吊坠卖爆了)
1. [2026海口马拉松开跑](https://so.toutiao.com/search?keyword=2026海口马拉松开跑)
1. [曝孙怡吴宜泽恋情](https://so.toutiao.com/search?keyword=曝孙怡吴宜泽恋情)
1. [网红欧阳户外在潜水训练时意外离世](https://so.toutiao.com/search?keyword=网红欧阳户外在潜水训练时意外离世)
1. [杨采钰晒雪地抱小孩照](https://so.toutiao.com/search?keyword=杨采钰晒雪地抱小孩照)
1. [三镇小将助湖北足球三大球运动会夺冠](https://so.toutiao.com/search?keyword=三镇小将助湖北足球三大球运动会夺冠)
1. [黑客攻击事件对金蝶用友意味着什么](https://so.toutiao.com/search?keyword=黑客攻击事件对金蝶用友意味着什么)
1. [俄外交官警告日本正朝危险方向发展](https://so.toutiao.com/search?keyword=俄外交官警告日本正朝危险方向发展)
1. [哈工程海天一号卫星成功入轨](https://so.toutiao.com/search?keyword=哈工程海天一号卫星成功入轨)
1. [“人工辅助心脏”帮老人闯过生死关](https://so.toutiao.com/search?keyword=“人工辅助心脏”帮老人闯过生死关)
1. [《伟大的长征》高评分背后](https://so.toutiao.com/search?keyword=《伟大的长征》高评分背后)
1. [讲清“人老先老腿”的真相](https://so.toutiao.com/search?keyword=讲清“人老先老腿”的真相)
1. [有理儿有面：美国AI巨头搞知识垄断](https://so.toutiao.com/search?keyword=有理儿有面：美国AI巨头搞知识垄断)
1. [国内名山为何集体患上负债病](https://so.toutiao.com/search?keyword=国内名山为何集体患上负债病)
1. [日本被特朗普狠敲一笔巨额保护费](https://so.toutiao.com/search?keyword=日本被特朗普狠敲一笔巨额保护费)
1. [博主：股市稳市信号真的来了](https://so.toutiao.com/search?keyword=博主：股市稳市信号真的来了)
1. [心梗不一定会剧烈胸痛](https://so.toutiao.com/search?keyword=心梗不一定会剧烈胸痛)
1. [网友上海街头偶遇黄景瑜](https://so.toutiao.com/search?keyword=网友上海街头偶遇黄景瑜)
1. [美军要对古巴动手了吗](https://so.toutiao.com/search?keyword=美军要对古巴动手了吗)
1. [何毅：不能低估股市下跌对消费的影响](https://so.toutiao.com/search?keyword=何毅：不能低估股市下跌对消费的影响)
1. [全国多地消费市场暖意浓](https://so.toutiao.com/search?keyword=全国多地消费市场暖意浓)
1. [特朗普涉古巴表态遭普京智囊反击](https://so.toutiao.com/search?keyword=特朗普涉古巴表态遭普京智囊反击)
1. [张水华获福州马拉松国内第四](https://so.toutiao.com/search?keyword=张水华获福州马拉松国内第四)
1. [多名美议员警告特朗普政府勿打击古巴](https://so.toutiao.com/search?keyword=多名美议员警告特朗普政府勿打击古巴)
1. [女子称遭上海出租车司机辱骂抢手机](https://so.toutiao.com/search?keyword=女子称遭上海出租车司机辱骂抢手机)
1. [林俊杰踩空被刘德华一把拽住](https://so.toutiao.com/search?keyword=林俊杰踩空被刘德华一把拽住)
1. [古巴国家主席：不会投降](https://so.toutiao.com/search?keyword=古巴国家主席：不会投降)
1. [古巴国家主席穿军装视察武装力量](https://so.toutiao.com/search?keyword=古巴国家主席穿军装视察武装力量)
1. [张韶涵赛博朋克风造型太帅了](https://so.toutiao.com/search?keyword=张韶涵赛博朋克风造型太帅了)
1. [这4个习惯最伤肾](https://so.toutiao.com/search?keyword=这4个习惯最伤肾)
1. [雷军直播忘关礼物 脸上特效乱飞](https://so.toutiao.com/search?keyword=雷军直播忘关礼物%20脸上特效乱飞)
1. [专家：美国AI巨头全球扫书需引起警惕](https://so.toutiao.com/search?keyword=专家：美国AI巨头全球扫书需引起警惕)
1. [台湾一县长称把中药草改“台药草”](https://so.toutiao.com/search?keyword=台湾一县长称把中药草改“台药草”)
1. [王树国：我们太低估年轻人了](https://so.toutiao.com/search?keyword=王树国：我们太低估年轻人了)
1. [“焚书”训AI美国公司遭抵制](https://so.toutiao.com/search?keyword=“焚书”训AI美国公司遭抵制)
1. [比亚迪闪充12纵12横网络成型](https://so.toutiao.com/search?keyword=比亚迪闪充12纵12横网络成型)
1. [陕西华山技师学院通报餐费清零问题](https://so.toutiao.com/search?keyword=陕西华山技师学院通报餐费清零问题)
1. [福州马拉松冠军产生](https://so.toutiao.com/search?keyword=福州马拉松冠军产生)
1. [中纪委：打虎力度不减震慑常在](https://so.toutiao.com/search?keyword=中纪委：打虎力度不减震慑常在)
1. [金晨曾回应《庆余年2》换角事件](https://so.toutiao.com/search?keyword=金晨曾回应《庆余年2》换角事件)
1. [美预警机绕着佛州画圈有何意图](https://so.toutiao.com/search?keyword=美预警机绕着佛州画圈有何意图)
1. [90岁老人不知女儿去世念叨去看她](https://so.toutiao.com/search?keyword=90岁老人不知女儿去世念叨去看她)
1. [乌称俄动用朝鲜导弹袭击基辅](https://so.toutiao.com/search?keyword=乌称俄动用朝鲜导弹袭击基辅)
1. [专家辟谣2027是无春年不宜婚嫁](https://so.toutiao.com/search?keyword=专家辟谣2027是无春年不宜婚嫁)
1. [中方再启台湾岛以东海域海上执法](https://so.toutiao.com/search?keyword=中方再启台湾岛以东海域海上执法)
1. [以色列反政府示威骚乱已致123人受伤](https://so.toutiao.com/search?keyword=以色列反政府示威骚乱已致123人受伤)
1. [上海近7000人赶考网约车证](https://so.toutiao.com/search?keyword=上海近7000人赶考网约车证)
1. [男子连续3个月晚饭只吃黄瓜没瘦](https://so.toutiao.com/search?keyword=男子连续3个月晚饭只吃黄瓜没瘦)
1. [林俊杰刘德华是远房亲戚](https://so.toutiao.com/search?keyword=林俊杰刘德华是远房亲戚)
1. [胖东来生活广场羽绒服售卖区挤满了人](https://so.toutiao.com/search?keyword=胖东来生活广场羽绒服售卖区挤满了人)
1. [乌前总检察长：乌人口已减至2100万](https://so.toutiao.com/search?keyword=乌前总检察长：乌人口已减至2100万)
1. [39.9元一斤卤牛肉竟是纯猪肉](https://so.toutiao.com/search?keyword=39.9元一斤卤牛肉竟是纯猪肉)
1. [濮存昕携12岁外孙女现身电影院](https://so.toutiao.com/search?keyword=濮存昕携12岁外孙女现身电影院)
1. [总在凌晨2-4点醒？可能是身体在求救](https://so.toutiao.com/search?keyword=总在凌晨2-4点醒？可能是身体在求救)
1. [民众党将征召吴皇升补选台中民代](https://so.toutiao.com/search?keyword=民众党将征召吴皇升补选台中民代)
1. [全国大部晴朗干燥迎升温](https://so.toutiao.com/search?keyword=全国大部晴朗干燥迎升温)
1. [路遇运输车起火 4名学生上前施救](https://so.toutiao.com/search?keyword=路遇运输车起火%204名学生上前施救)
1. [张雪峰女儿发文感谢大家关心](https://so.toutiao.com/search?keyword=张雪峰女儿发文感谢大家关心)
1. [伊朗：若再遭袭将打击美国AI设施](https://so.toutiao.com/search?keyword=伊朗：若再遭袭将打击美国AI设施)
1. [杨泰顺：美芯片法案将严重冲击台湾](https://so.toutiao.com/search?keyword=杨泰顺：美芯片法案将严重冲击台湾)
1. [Anthropic双重标准引争议](https://so.toutiao.com/search?keyword=Anthropic双重标准引争议)
1. [惠马捡跑志愿者尾随队伍清理赛道垃圾](https://so.toutiao.com/search?keyword=惠马捡跑志愿者尾随队伍清理赛道垃圾)
1. [多纳鲁马超巨失误险些送走曼城](https://so.toutiao.com/search?keyword=多纳鲁马超巨失误险些送走曼城)
1. [王楚钦走到对面球台接高球](https://so.toutiao.com/search?keyword=王楚钦走到对面球台接高球)
1. [2026年这些纪录被刷新](https://so.toutiao.com/search?keyword=2026年这些纪录被刷新)
1. [甲亢哥在韩听到中文双眼放光](https://so.toutiao.com/search?keyword=甲亢哥在韩听到中文双眼放光)
1. [多家银企直联账户遭AI攻击](https://so.toutiao.com/search?keyword=多家银企直联账户遭AI攻击)
1. [河南一服装厂卖平价羽绒服爆火](https://so.toutiao.com/search?keyword=河南一服装厂卖平价羽绒服爆火)
1. [宝宝突然坐起父母立刻放下手机装睡](https://so.toutiao.com/search?keyword=宝宝突然坐起父母立刻放下手机装睡)
1. [湖南韶山万人同吃福寿面](https://so.toutiao.com/search?keyword=湖南韶山万人同吃福寿面)
1. [22岁乡镇女教师厕所烧炭身亡](https://so.toutiao.com/search?keyword=22岁乡镇女教师厕所烧炭身亡)
1. [刘德华演唱会第八场嘉宾是林俊杰](https://so.toutiao.com/search?keyword=刘德华演唱会第八场嘉宾是林俊杰)
1. [李大霄：或到了比拼内功的时刻](https://so.toutiao.com/search?keyword=李大霄：或到了比拼内功的时刻)
1. [中国AI公司拒绝向Anthropic授权](https://so.toutiao.com/search?keyword=中国AI公司拒绝向Anthropic授权)
1. [妈妈被女儿当众说丑崩溃](https://so.toutiao.com/search?keyword=妈妈被女儿当众说丑崩溃)
1. [详解中央汇金重仓股](https://so.toutiao.com/search?keyword=详解中央汇金重仓股)
1. [养鸡场通过暗管排污实控人被行拘](https://so.toutiao.com/search?keyword=养鸡场通过暗管排污实控人被行拘)
1. [豆包反复提醒男子就医查出颅内出血](https://so.toutiao.com/search?keyword=豆包反复提醒男子就医查出颅内出血)
1. [金饰价逼近1100元](https://so.toutiao.com/search?keyword=金饰价逼近1100元)
1. [开拓者不敌奇才 杨瀚森1助攻](https://so.toutiao.com/search?keyword=开拓者不敌奇才%20杨瀚森1助攻)
1. [乌克兰征兵中心现多名白发新兵](https://so.toutiao.com/search?keyword=乌克兰征兵中心现多名白发新兵)
1. [云南一野猪进村追着人咬](https://so.toutiao.com/search?keyword=云南一野猪进村追着人咬)
1. [专家：近一亿老人的第三人生大有可为](https://so.toutiao.com/search?keyword=专家：近一亿老人的第三人生大有可为)
1. [伊朗再现定点暗杀 冲突退回灰色地带](https://so.toutiao.com/search?keyword=伊朗再现定点暗杀%20冲突退回灰色地带)
1. [楼上楼下因噪音纠纷3年报警250多次](https://so.toutiao.com/search?keyword=楼上楼下因噪音纠纷3年报警250多次)
1. [常吃这些食物或可实现减脂降糖护肝](https://so.toutiao.com/search?keyword=常吃这些食物或可实现减脂降糖护肝)
1. [大批美军机飞抵古巴附近的佛州](https://so.toutiao.com/search?keyword=大批美军机飞抵古巴附近的佛州)
1. [多国受超强厄尔尼诺影响遇极端天气](https://so.toutiao.com/search?keyword=多国受超强厄尔尼诺影响遇极端天气)
1. [2027年日历和2021年一模一样](https://so.toutiao.com/search?keyword=2027年日历和2021年一模一样)
1. [中国公司为何接连出手反制Anthropic](https://so.toutiao.com/search?keyword=中国公司为何接连出手反制Anthropic)
1. [李敏毛新宇等赴毛主席纪念堂缅怀](https://so.toutiao.com/search?keyword=李敏毛新宇等赴毛主席纪念堂缅怀)
1. [专家谈中国出口产业转型](https://so.toutiao.com/search?keyword=专家谈中国出口产业转型)
1. [曝印军有军官在印巴空战期间临阵脱逃](https://so.toutiao.com/search?keyword=曝印军有军官在印巴空战期间临阵脱逃)
1. [日本同意多承担超50%驻日美军经费](https://so.toutiao.com/search?keyword=日本同意多承担超50%驻日美军经费)
1. [瘫痪女子借助外骨骼站了起来](https://so.toutiao.com/search?keyword=瘫痪女子借助外骨骼站了起来)
1. [美联储最不愿看到一幕出现了吗](https://so.toutiao.com/search?keyword=美联储最不愿看到一幕出现了吗)
1. [为什么娃哈哈老厂停产宏胜扩产](https://so.toutiao.com/search?keyword=为什么娃哈哈老厂停产宏胜扩产)
1. [电动车闯红灯被撞骑车人全责](https://so.toutiao.com/search?keyword=电动车闯红灯被撞骑车人全责)
1. [孙俪带儿子杭州坐地铁](https://so.toutiao.com/search?keyword=孙俪带儿子杭州坐地铁)
1. [最高法明确少数业主无权单独解聘物业](https://so.toutiao.com/search?keyword=最高法明确少数业主无权单独解聘物业)
1. [七旬夫妇4年投保889万元无力续缴](https://so.toutiao.com/search?keyword=七旬夫妇4年投保889万元无力续缴)
1. [雷军直播忘关礼物功能脸上特效乱飞](https://so.toutiao.com/search?keyword=雷军直播忘关礼物功能脸上特效乱飞)
1. [黄金正酝酿新行情美联储亮出底牌](https://so.toutiao.com/search?keyword=黄金正酝酿新行情美联储亮出底牌)
1. [阿斯麦CEO：出口管制挡不住中国研发](https://so.toutiao.com/search?keyword=阿斯麦CEO：出口管制挡不住中国研发)
1. [台评论员：大陆可用稀土反制美国](https://so.toutiao.com/search?keyword=台评论员：大陆可用稀土反制美国)
1. [2026年黄金市场走出意外曲线](https://so.toutiao.com/search?keyword=2026年黄金市场走出意外曲线)
1. [沙特称拦截胡塞导弹碎片坠落致2死](https://so.toutiao.com/search?keyword=沙特称拦截胡塞导弹碎片坠落致2死)
1. [超市39.9元一斤卤牛腱子竟是纯猪肉](https://so.toutiao.com/search?keyword=超市39.9元一斤卤牛腱子竟是纯猪肉)
1. [娃哈哈停摆43天谁受影响最大](https://so.toutiao.com/search?keyword=娃哈哈停摆43天谁受影响最大)
1. [父母为让孩子早点入睡在黑暗中装睡](https://so.toutiao.com/search?keyword=父母为让孩子早点入睡在黑暗中装睡)
1. [解放军重装运输大场面来了](https://so.toutiao.com/search?keyword=解放军重装运输大场面来了)
1. [腰痛躺一躺就能好？当心越躺越僵](https://so.toutiao.com/search?keyword=腰痛躺一躺就能好？当心越躺越僵)
1. [李雪琴和刘浩存同框被网友形容一样瘦](https://so.toutiao.com/search?keyword=李雪琴和刘浩存同框被网友形容一样瘦)
1. [美芯片封锁再升级 欧日为何先翻脸](https://so.toutiao.com/search?keyword=美芯片封锁再升级%20欧日为何先翻脸)
1. [OpenAI与Anthropic撕掉普惠面具](https://so.toutiao.com/search?keyword=OpenAI与Anthropic撕掉普惠面具)
1. [向鹏接球时不慎踩上队友的脚摔倒](https://so.toutiao.com/search?keyword=向鹏接球时不慎踩上队友的脚摔倒)
1. [罗富强：芯片战背后是美国国会抢权](https://so.toutiao.com/search?keyword=罗富强：芯片战背后是美国国会抢权)
1. [台评论员：高市触碰大陆底线](https://so.toutiao.com/search?keyword=台评论员：高市触碰大陆底线)
1. [24岁电竞选手汪鑫脑出血进ICU](https://so.toutiao.com/search?keyword=24岁电竞选手汪鑫脑出血进ICU)
1. [黄晓明自曝当年差点轻生](https://so.toutiao.com/search?keyword=黄晓明自曝当年差点轻生)
1. [中国反制美国芯片法案有哪些手段](https://so.toutiao.com/search?keyword=中国反制美国芯片法案有哪些手段)
1. [中纪委：严防年底突击花钱](https://so.toutiao.com/search?keyword=中纪委：严防年底突击花钱)
1. [Anthropic限制大模型使用惹众怒](https://so.toutiao.com/search?keyword=Anthropic限制大模型使用惹众怒)
1. [辛芷蕾说小时候不想活过40](https://so.toutiao.com/search?keyword=辛芷蕾说小时候不想活过40)
1. [物业以交房为条件要预缴物业费合法吗](https://so.toutiao.com/search?keyword=物业以交房为条件要预缴物业费合法吗)
1. [1964年巴西九人案道歉为何迟到62年](https://so.toutiao.com/search?keyword=1964年巴西九人案道歉为何迟到62年)
1. [各地有序推进高标准农田建设](https://so.toutiao.com/search?keyword=各地有序推进高标准农田建设)
1. [中国最大补给舰海试如何提升航母战力](https://so.toutiao.com/search?keyword=中国最大补给舰海试如何提升航母战力)
1. [荷兰光刻机巨头为何急着自救](https://so.toutiao.com/search?keyword=荷兰光刻机巨头为何急着自救)
1. [北京地铁22号线开通跨省通勤有何变化](https://so.toutiao.com/search?keyword=北京地铁22号线开通跨省通勤有何变化)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sun Dec 27 2026 22:30:57 GMT+0800 (China Standard Time) -->

1. [美军舰距古巴海岸仅12公里](https://www.zhihu.com/search?q=%E7%BE%8E%E5%86%9B%E8%88%B0%E8%B7%9D%E5%8F%A4%E5%B7%B4%E6%B5%B7%E5%B2%B8%E4%BB%8512%E5%85%AC%E9%87%8C)
1. [娃哈哈通知下沙基地员工返岗](https://www.zhihu.com/search?q=%E5%A8%83%E5%93%88%E5%93%88%E9%80%9A%E7%9F%A5%E4%B8%8B%E6%B2%99%E5%9F%BA%E5%9C%B0%E5%91%98%E5%B7%A5%E8%BF%94%E5%B2%97)
1. [黄霄雲拿工作人员脑袋当蛋糕底座](https://www.zhihu.com/search?q=%E9%BB%84%E9%9C%84%E9%9B%B2%E6%8B%BF%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E8%84%91%E8%A2%8B%E5%BD%93%E8%9B%8B%E7%B3%95%E5%BA%95%E5%BA%A7)
1. [多家银企直联账户遭AI攻击](https://www.zhihu.com/search?q=%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB)
1. [古巴称不会投降也不会措手不及](https://www.zhihu.com/search?q=%E5%8F%A4%E5%B7%B4%E7%A7%B0%E4%B8%8D%E4%BC%9A%E6%8A%95%E9%99%8D%E4%B9%9F%E4%B8%8D%E4%BC%9A%E6%8E%AA%E6%89%8B%E4%B8%8D%E5%8F%8A)
1. [媒体发文驳经济寒冬论](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E5%8F%91%E6%96%87%E9%A9%B3%E7%BB%8F%E6%B5%8E%E5%AF%92%E5%86%AC%E8%AE%BA)
1. [女生怕被哥嫂吃绝户立遗嘱](https://www.zhihu.com/search?q=%E5%A5%B3%E7%94%9F%E6%80%95%E8%A2%AB%E5%93%A5%E5%AB%82%E5%90%83%E7%BB%9D%E6%88%B7%E7%AB%8B%E9%81%97%E5%98%B1)
1. [北京移动将关闭境外来电短信](https://www.zhihu.com/search?q=%E5%8C%97%E4%BA%AC%E7%A7%BB%E5%8A%A8%E5%B0%86%E5%85%B3%E9%97%AD%E5%A2%83%E5%A4%96%E6%9D%A5%E7%94%B5%E7%9F%AD%E4%BF%A1)
1. [央视曝社保挂靠代缴黑灰产](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A7%86%E6%9B%9D%E7%A4%BE%E4%BF%9D%E6%8C%82%E9%9D%A0%E4%BB%A3%E7%BC%B4%E9%BB%91%E7%81%B0%E4%BA%A7)
1. [OpenAI称证明完整BSD猜想](https://www.zhihu.com/search?q=OpenAI%E7%A7%B0%E8%AF%81%E6%98%8E%E5%AE%8C%E6%95%B4BSD%E7%8C%9C%E6%83%B3)
1. [Token制造校园新不平等](https://www.zhihu.com/search?q=Token%E5%88%B6%E9%80%A0%E6%A0%A1%E5%9B%AD%E6%96%B0%E4%B8%8D%E5%B9%B3%E7%AD%89)
1. [马天宇张萌没和好](https://www.zhihu.com/search?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%E5%BC%A0%E8%90%8C%E6%B2%A1%E5%92%8C%E5%A5%BD)
1. [警方通报22岁女子许某某坠亡案](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A522%E5%B2%81%E5%A5%B3%E5%AD%90%E8%AE%B8%E6%9F%90%E6%9F%90%E5%9D%A0%E4%BA%A1%E6%A1%88)
1. [Claude智能体失控瞒报数月](https://www.zhihu.com/search?q=Claude%E6%99%BA%E8%83%BD%E4%BD%93%E5%A4%B1%E6%8E%A7%E7%9E%92%E6%8A%A5%E6%95%B0%E6%9C%88)
1. [港中深经管学院《致同学和校友一封信》](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E7%BB%8F%E7%AE%A1%E5%AD%A6%E9%99%A2%E3%80%8A%E8%87%B4%E5%90%8C%E5%AD%A6%E5%92%8C%E6%A0%A1%E5%8F%8B%E4%B8%80%E5%B0%81%E4%BF%A1%E3%80%8B)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [孟加拉国官宣采购20架歼10](https://www.zhihu.com/search?q=%E5%AD%9F%E5%8A%A0%E6%8B%89%E5%9B%BD%E5%AE%98%E5%AE%A3%E9%87%87%E8%B4%AD20%E6%9E%B6%E6%AD%BC10)
1. [金晨直播称午餐肉像假的](https://www.zhihu.com/search?q=%E9%87%91%E6%99%A8%E7%9B%B4%E6%92%AD%E7%A7%B0%E5%8D%88%E9%A4%90%E8%82%89%E5%83%8F%E5%81%87%E7%9A%84)
1. [疑遭霸凌跳楼女员工同事发声](https://www.zhihu.com/search?q=%E7%96%91%E9%81%AD%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E5%A5%B3%E5%91%98%E5%B7%A5%E5%90%8C%E4%BA%8B%E5%8F%91%E5%A3%B0)
1. [男童4个月开始看手机4岁仍不会说话](https://www.zhihu.com/search?q=%E7%94%B7%E7%AB%A54%E4%B8%AA%E6%9C%88%E5%BC%80%E5%A7%8B%E7%9C%8B%E6%89%8B%E6%9C%BA4%E5%B2%81%E4%BB%8D%E4%B8%8D%E4%BC%9A%E8%AF%B4%E8%AF%9D)
1. [潘石屹妻子被点名申报离岸信托个税](https://www.zhihu.com/search?q=%E6%BD%98%E7%9F%B3%E5%B1%B9%E5%A6%BB%E5%AD%90%E8%A2%AB%E7%82%B9%E5%90%8D%E7%94%B3%E6%8A%A5%E7%A6%BB%E5%B2%B8%E4%BF%A1%E6%89%98%E4%B8%AA%E7%A8%8E)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Dec 27 2026 22:41:14 GMT+0800 (China Standard Time) -->

1. [上海乘客被上海出租车司机辱骂抢手机，警方已行政立案，司机可能面临哪些处罚？如何真正提升司机服务质量？](https://www.zhihu.com/question/2120446047357101300)
1. [面对美国军事威胁，古巴已进入备战状态，古巴现有军事力量和防御体系能应对来自美国的压力吗？](https://www.zhihu.com/question/2120468740366262300)
1. [比亚迪于 12 月 27 日 19:00 举行智能化发布会，有哪些值得关注的亮点？](https://www.zhihu.com/question/2119764834745049900)
1. [湖北一超市将纯猪肉冒充卤牛腱子，以39.9元一斤出售，猪肉冒充牛肉为何屡禁不止？消费者如何避免被误导？](https://www.zhihu.com/question/2120421279887127800)
1. [网传英伟达 2027 年 2 月开售 RTX6090 配 32GB 显存，你会为大显存升级显卡吗？](https://www.zhihu.com/question/2119562842533795000)
1. [蒙古国 79%国土被积雪覆盖遭遇白灾，为什么这次白灾这么严重？可采取哪些针对性减灾措施？](https://www.zhihu.com/question/2119785047297467600)
1. [有网友发现 2027 年日历和 2021 年一模一样，为啥会出现这种情况？有多罕见？](https://www.zhihu.com/question/2120417386193089800)
1. [娃哈哈下沙基地通知员工返岗，逾期未返按旷工处理，降薪问题未解决，能以旷工为由开除吗？员工能拒绝返岗吗？](https://www.zhihu.com/question/2120515237803775200)
1. [人类明明是顶级杂食动物，胃酸接近食腐动物，为什么连生肉都不敢吃？](https://www.zhihu.com/question/14159370972)
1. [灭霸看似没有超能力, 为什么能吊打复仇者联盟?](https://www.zhihu.com/question/343875515)
1. [95 后女生担心被哥嫂「吃绝户」立遗嘱赠财产给好友，这类遗赠需要注意哪些关键事项？](https://www.zhihu.com/question/2119953542249199000)
1. [尊界S800高速行驶途中前挡板疑似因风阻脱落，前挡板主要起什么作用？外饰件脱落有哪些安全隐患？](https://www.zhihu.com/question/2119926643947066000)
1. [如何看待 OpenAI 连发 8 篇数学手稿，声称通过新的上同调理论证明完整 BSD 猜想？](https://www.zhihu.com/question/2120539458550358300)
1. [如何看待前11月20万元以上汽车品牌销量出炉，小米以38.79万辆超过宝马，位居第二，仅次于特斯拉？](https://www.zhihu.com/question/2119496449226569200)
1. [DeepSeek Harness 0.4.0首个候选版本发布，新增会话全文搜索等，哪些亮点值得关注？](https://www.zhihu.com/question/2120502745593672000)
1. [TES 官宣 Jackeylove 离队，如何评价他在队的七年生涯？未来他还会继续征战赛场吗？](https://www.zhihu.com/question/2120501725870167000)
1. [哥德巴赫猜想多久会被AI解决？](https://www.zhihu.com/question/2117605299926348300)
1. [浙江一对楼上楼下邻居因噪音纠纷 3 年报警 250 多次，为什么会陷入长期拉锯？有啥好的解决办法吗？](https://www.zhihu.com/question/2120424708558681300)
1. [如何看待张雪悬赏 1000 万约孙继海与董路踢一场？口头承诺「喝麻了但算数」具备法律效力吗？](https://www.zhihu.com/question/2118297083073582300)
1. [现在纯电动公交车这么晕车，那为什么公交公司却不肯买CNG公交车？难道说烧天然气的公交车也晕车吗？](https://www.zhihu.com/question/2000371688727138300)
1. [美军军舰被拍到出现在古巴近海，距离海滩约12公里，释放了什么信号？美古发生军事冲突的可能性有多大？](https://www.zhihu.com/question/2120283015544956000)
1. [爱奇艺自制综艺《一年一度笑声大会》，叫板腾讯《喜人奇妙夜3》，你觉得谁会赢？](https://www.zhihu.com/question/2113993657217033700)
1. [黑客借助AI攻击多家银企直联支付账户，有企业被盗百万元，将造成哪些影响？企业安全防护体系还能应对吗？](https://www.zhihu.com/question/2120432258137976800)
1. [从生物学角度看，为什么哺乳动物，鱼类等更容易肥胖，而昆虫鸟类等没有肥胖的情况？这对于人类有什么启示？](https://www.zhihu.com/question/1903214428146610400)
1. [中缅泰在妙瓦底抓获478名涉诈犯罪嫌疑人，接下来等待他们的将是哪些处罚？还有哪些信息值得关注？](https://www.zhihu.com/question/2119893774742710000)
1. [为什么三代死之后木叶没被打？](https://www.zhihu.com/question/1897932250206703900)
1. [为什么罗马灭亡了，再也没复兴？](https://www.zhihu.com/question/1935316764662694100)
1. [大厂财务岗的工作压力究竟有多大？带教老师无实质性辅导、压力校招生是常见的吗？](https://www.zhihu.com/question/2119767468927480000)
1. [如何评价《喜人奇妙夜 3》的作品《日心说》？](https://www.zhihu.com/question/2119941115713528800)
1. [如果你是孙权你会选择打荆州还是徐州?](https://www.zhihu.com/question/1960783476887364400)
1. [13岁少年遭6名同龄人殴打，警方称视频灭失，两个月后却在同学群传播，派出所是否存在失职？应担哪些责任？](https://www.zhihu.com/question/2120212078267065000)
1. [黑豹演员莱蒂希娅·赖特称卧推 130 公斤遭网友质疑，该成绩达成难度有多大？](https://www.zhihu.com/question/2118048594477462500)
1. [马斯克明年计划采购2500亿美元的英伟达芯片，全世界买英伟达都要排队，凭什么他可以大量采购？](https://www.zhihu.com/question/2119369770411758000)
1. [怎么看马斯克公开 Grok 训练细节，22 万张 GB300 只需 20 天就能训练 3.6T模型？](https://www.zhihu.com/question/2120261892128167200)
1. [2627 赛季 NBA 常规赛开拓者 113-123 奇才，如何评价这场比赛？](https://www.zhihu.com/question/2120341457273886500)
1. [花椒的味道那么奇怪，为什么古代最高级别的宠爱会叫“椒房之宠”呢？](https://www.zhihu.com/question/2045496595798553900)
1. [怎么看今年刚成立参加乒超的北京一点心动乒乓球俱乐部发不出工资球员牛冠凯直播默默放“你挑着担”bgm？](https://www.zhihu.com/question/2120445010420289500)
1. [斯坦福大学博士生称 Claude 擅自删除科研蛋白质数据，这类行为该如何防范？](https://www.zhihu.com/question/2120074969111606000)
1. [哪些军事题材影视在细节考究上让你觉得很「硬核」？](https://www.zhihu.com/question/1995812858836042800)
1. [中国日本韩国的共同点有什么？](https://www.zhihu.com/question/555879832)
1. [有100万存款，你会全数留给子女吗？](https://www.zhihu.com/question/2111019757738670000)
1. [目前你看过最夯的红果短剧是哪一部？](https://www.zhihu.com/question/2102129179626050000)
1. [生活中有哪些可以持续产生复利的事情？](https://www.zhihu.com/question/2026863661814171600)
1. [怎么看Hermes联创指控Anthropic强迫员工认同其理念，称其「极权邪教」，不认同就会被踢出去？](https://www.zhihu.com/question/2119714449825321200)
1. [2026年国产电脑产业有哪些标志性进展？如何看待鸿蒙电脑累计发货量破100万？](https://www.zhihu.com/question/2120462168848180500)
1. [公司强制每周六开会、缺会就扣钱，扣了一千多工资，法院最后判决全退了，为什么？](https://www.zhihu.com/question/2113321507061490700)
1. [理论物理专业真的是穷一辈子的专业吗?](https://www.zhihu.com/question/528985239)
1. [罗素兄弟回应《复联5》负面评价，称影片面向儿童观众，超级英雄电影究竟应该拍给谁看？](https://www.zhihu.com/question/2119823562454463500)
1. [如何理解《证券时报》头版「国家队稳市如何加力才能事半功倍」中「稳市、砸钱、托底与市场关系」的表述？](https://www.zhihu.com/question/2119537351512871200)
1. [《后会友期》大结局白小纯青稚最终和好，怎样看待他们的友情？](https://www.zhihu.com/question/2119774616747107600)
1. [如何看待山东大学李嘉旻、刘建亚的论文《素数变量方程与物理学中的宇称不守恒》？](https://www.zhihu.com/question/2119906901316072200)
1. [怎么看Claude Code作者称半年没读代码，认为最好的工程师是问对问题的人，逐步淘汰传统编程面试？](https://www.zhihu.com/question/2119755302362993000)
1. [如何评价DeepSeek在DeepSWE所得80分中有50分为假阳性，修正后得分不足GPT一半？](https://www.zhihu.com/question/2119826990555518000)
1. [怎样看待《人类简史》作者预言AI两种结局，数万亿美元泡沫彻底破裂或超级智能降临人类彻底‌失去控制权？](https://www.zhihu.com/question/2119983621339666000)
1. [追光新片《林冲：风雪山神庙》带给你的感受如何？值得期待吗？](https://www.zhihu.com/question/2120196455315005700)
1. [麦当劳中国回应河南餐厅暂停营业，将终止迈乐加公司特许经营权，发生了什么？河南麦当劳何时才能恢复正常？](https://www.zhihu.com/question/2120075837743686000)
1. [《柳叶刀》研究称奥司他韦对危重流感患者或增加死亡风险，普通患者还能吃吗？日常该如何安全使用奥司他韦？](https://www.zhihu.com/question/2118334010631909600)
1. [怎样看待原点星辉发布开源新引擎，引入MITNC协议，成中国首家拒绝向Anthropic授权的AI公司？](https://www.zhihu.com/question/2120161975770675200)
1. [汽车强制性新国标发布，明确转向灯、喇叭、挡位、刮水器等必须保留实体操纵件，该标准会带来哪些产业链变化？](https://www.zhihu.com/question/2119119006464582000)
1. [HBO 剧版《哈利·波特》前两集获媒体好评，你觉得它值得老粉期待吗？](https://www.zhihu.com/question/2118516242973837000)
1. [《后会友期》大结局马天宇张萌没和好，如何看待他们的选择？](https://www.zhihu.com/question/2119774451172762600)
1. [不吃蛋白质真的无法合成肌肉吗？吃了米饭馒头不是一样有力气吗？](https://www.zhihu.com/question/2073728081160835800)
1. [湖南22岁乡镇女教师烧炭中毒身亡，家属质疑遭职场排挤，校方称不存在排挤和加重工作压力，具体是怎么回事？](https://www.zhihu.com/question/2120116604478551300)
1. [2026年，你有没有因为一件小事，重新认识自己的孩子？](https://www.zhihu.com/question/2118687757627412700)
1. [员工不适应 AI ，以「公司擅自修改绩效规则、恶意减少工作量」辞职，索赔十万元被法院驳回，如何解读？](https://www.zhihu.com/question/2119460152025863400)
1. [黄健翔批评少儿足球直播乱象，董路回应「欲加之罪何患无辞」，双方核心争议是什么？](https://www.zhihu.com/question/2118764293353166800)
1. [经历了 2026 年，你还相信靠自律就能健康吗？](https://www.zhihu.com/question/2115920411519197700)
1. [如何看待七部门联合推出的「法治护航民营经济」30项举措？](https://www.zhihu.com/question/2119732835468821000)
1. [怎样看待宫百万主人曾称黑豹宫九九合法饲养，现在又称不一定养过黑豹宫九九？](https://www.zhihu.com/question/2119253685511381200)
1. [为什么充电宝标称10000mAh，却连一台4500mAh的手机都充不满两次？](https://www.zhihu.com/question/2027084210247148000)
1. [为什么国内视频网站都极力推广pc客户端，而youtube却不那么做?](https://www.zhihu.com/question/23046068)
1. [如何评价2027广州零模语文作文题目：「马车制造专业」毕业那天，汽车已经发明出来了？](https://www.zhihu.com/question/2118336418917438500)
1. [在四年多的俄乌战争中，俄罗斯🇷🇺为什么始终打不下乌克兰🇺🇦？](https://www.zhihu.com/question/2095485091183063600)
1. [为什么民国时期对文人的管理感觉不那么严？](https://www.zhihu.com/question/405367667)
1. [米哈游要求 20 余家平台停止旗下游戏账号交易，该举措能遏制初始号黑灰产吗？](https://www.zhihu.com/question/2119874670103222000)
1. [《红楼梦》袭人坚决支持薛宝钗，为何被嫁蒋玉菡？](https://www.zhihu.com/question/564544904)
1. [江波龙推出全新 LPDIMM 可插拔内存，性能更强功耗更低，普通用户值得等这类新品吗？](https://www.zhihu.com/question/2119070385857681200)
1. [特朗普称将在几周内决定是否「对古巴采取军事行动」，其动机是什么？如战争爆发会影响国际经济吗？](https://www.zhihu.com/question/2119730504316491000)
1. [早餐吃什么，是最省事但是又好吃的?](https://www.zhihu.com/question/12643158597)
1. [GPT6.3Astra的参数量可能是多少T？](https://www.zhihu.com/question/2117901542691033600)
1. [古代的钢材为什么珍贵？](https://www.zhihu.com/question/570594897)
1. [泡泡玛特旗下星星人成为羊年春晚吉祥物，如何评价这次跨界合作？](https://www.zhihu.com/question/2117032628033413400)
1. [雷军称手机市场竞争难度远超汽车，厂商市场份额相差无几，为什么手机行业这么卷，但消费者换机欲望越来越小？](https://www.zhihu.com/question/2119409275697227500)
1. [如何评价一人之下第790话？](https://www.zhihu.com/question/2119589077922079000)
1. [粤港澳大湾区低至十几元的跨城大巴走红，这种低价模式能长期运行吗？](https://www.zhihu.com/question/2115904471213536500)
1. [90 岁华尔街大鳄伊坎身家从 261 亿美元缩至不足 10 亿，其激进做空投资逻辑存在哪些问题？](https://www.zhihu.com/question/2118387975616778800)
1. [如果是拍出暗黑蝙蝠侠三部曲的诺兰来拍《复仇者联盟5》，会是什么样的故事？](https://www.zhihu.com/question/2118999676368245800)
1. [《星布谷地》除了种田建造，配套的探索内容是否丰富，会不会很快就觉得单调乏味？](https://www.zhihu.com/question/2109341499586515000)
1. [哈利·波特和赫敏为何没有发展成恋人关系？](https://www.zhihu.com/question/2018300981130044400)
1. [每次都想对DeepSeek说谢谢是什么毛病？](https://www.zhihu.com/question/1954971259898159600)
1. [媒体称食用油开封近俩月就报废，是这样吗？如何判断家里的食用油还能不能吃？](https://www.zhihu.com/question/2041938890223608800)
1. [关于《复仇者联盟 5》你最想吐槽的是什么？](https://www.zhihu.com/question/2118805920406827800)
1. [父母跟子女聊天中觉得最困难的是什么？](https://www.zhihu.com/question/2118616987186349800)
1. [为什么减肥对大多数人而言无效？](https://www.zhihu.com/question/2098792078750884000)
1. [国内 AI 普及率首次过半，当「会用 AI」成了职场基本盘，2027 年真正拉开差距的本事是什么？](https://www.zhihu.com/question/2119456476855133000)
1. [刘禅出生后，刘封的结局一定不会好吗？他有自保的办法吗？](https://www.zhihu.com/question/1982865319140821000)
1. [如何评价网络视频《绿皮车火了？错，它快完蛋了!》？你是否支持视频中博主的观点？](https://www.zhihu.com/question/2116126529935634400)
1. [两个孩子每次喊他们吃饭，非要好几遍才听？有什么办法让他们一喊就动呀？](https://www.zhihu.com/question/1951522807415550200)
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
<!-- 最后更新时间 Mon Dec 28 2026 02:57:58 GMT+0800 (China Standard Time) -->

1. [总书记强调病树该拔就拔该伐就伐](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BC%BA%E8%B0%83%E7%97%85%E6%A0%91%E8%AF%A5%E6%8B%94%E5%B0%B1%E6%8B%94%E8%AF%A5%E4%BC%90%E5%B0%B1%E4%BC%90%23&Refer=new_time)
1. [16岁女生持刀伤人被抓](https://s.weibo.com//weibo?q=%2316%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93%23&t=31&band_rank=1&Refer=top)
1. [青稚冠军发言](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E5%86%A0%E5%86%9B%E5%8F%91%E8%A8%80%23&t=31&band_rank=2&Refer=top)
1. [冰雪经济释放的蓬勃活力](https://s.weibo.com//weibo?q=%23%E5%86%B0%E9%9B%AA%E7%BB%8F%E6%B5%8E%E9%87%8A%E6%94%BE%E7%9A%84%E8%93%AC%E5%8B%83%E6%B4%BB%E5%8A%9B%23&t=31&band_rank=3&Refer=top)
1. [诚C发文](https://s.weibo.com//weibo?q=%23%E8%AF%9AC%E5%8F%91%E6%96%87%23&t=31&band_rank=4&Refer=top)
1. [杨超越春晚 小品](https://s.weibo.com//weibo?q=%E6%9D%A8%E8%B6%85%E8%B6%8A%E6%98%A5%E6%99%9A%20%E5%B0%8F%E5%93%81&t=31&band_rank=5&Refer=top)
1. [导演晒金晨王楚然团队朋友圈截图](https://s.weibo.com//weibo?q=%E5%AF%BC%E6%BC%94%E6%99%92%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%9B%A2%E9%98%9F%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%88%AA%E5%9B%BE&t=31&band_rank=6&Refer=top)
1. [曝内娱大部分明星都接不到剧本](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%86%85%E5%A8%B1%E5%A4%A7%E9%83%A8%E5%88%86%E6%98%8E%E6%98%9F%E9%83%BD%E6%8E%A5%E4%B8%8D%E5%88%B0%E5%89%A7%E6%9C%AC%23&t=31&band_rank=7&Refer=top)
1. [XTNS出道预告](https://s.weibo.com//weibo?q=%23XTNS%E5%87%BA%E9%81%93%E9%A2%84%E5%91%8A%23&t=31&band_rank=8&Refer=top)
1. [税务总局回应个税APP更名](https://s.weibo.com//weibo?q=%23%E7%A8%8E%E5%8A%A1%E6%80%BB%E5%B1%80%E5%9B%9E%E5%BA%94%E4%B8%AA%E7%A8%8EAPP%E6%9B%B4%E5%90%8D%23&t=31&band_rank=9&Refer=top)
1. [多地官宣不办跨年](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%98%E5%AE%A3%E4%B8%8D%E5%8A%9E%E8%B7%A8%E5%B9%B4%23&t=31&band_rank=10&Refer=top)
1. [纯稚 发卖](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A%20%E5%8F%91%E5%8D%96&t=31&band_rank=11&Refer=top)
1. [蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com//weibo?q=%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99&t=31&band_rank=12&Refer=top)
1. [李宇春也是苹果充电线受害者](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E4%B9%9F%E6%98%AF%E8%8B%B9%E6%9E%9C%E5%85%85%E7%94%B5%E7%BA%BF%E5%8F%97%E5%AE%B3%E8%80%85%23&t=31&band_rank=13&Refer=top)
1. [孙怡喜欢的都长一个样子](https://s.weibo.com//weibo?q=%23%E5%AD%99%E6%80%A1%E5%96%9C%E6%AC%A2%E7%9A%84%E9%83%BD%E9%95%BF%E4%B8%80%E4%B8%AA%E6%A0%B7%E5%AD%90%23&t=31&band_rank=14&Refer=top)
1. [黄多多晒弟弟妹妹合照](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%99%92%E5%BC%9F%E5%BC%9F%E5%A6%B9%E5%A6%B9%E5%90%88%E7%85%A7%23&t=31&band_rank=15&Refer=top)
1. [去过澳门的人嘴是真严啊](https://s.weibo.com//weibo?q=%E5%8E%BB%E8%BF%87%E6%BE%B3%E9%97%A8%E7%9A%84%E4%BA%BA%E5%98%B4%E6%98%AF%E7%9C%9F%E4%B8%A5%E5%95%8A&t=31&band_rank=16&Refer=top)
1. [投降式睡觉的改善方式](https://s.weibo.com//weibo?q=%23%E6%8A%95%E9%99%8D%E5%BC%8F%E7%9D%A1%E8%A7%89%E7%9A%84%E6%94%B9%E5%96%84%E6%96%B9%E5%BC%8F%23&t=31&band_rank=17&Refer=top)
1. [梁靖崑趴下给王楚钦让位](https://s.weibo.com//weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E8%B6%B4%E4%B8%8B%E7%BB%99%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AE%A9%E4%BD%8D%23&t=31&band_rank=18&Refer=top)
1. [伞稚](https://s.weibo.com//weibo?q=%E4%BC%9E%E7%A8%9A&t=31&band_rank=19&Refer=top)
1. [青稚FMVP](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9AFMVP&t=31&band_rank=20&Refer=top)
1. [纯稚没有被发卖](https://s.weibo.com//weibo?q=%23%E7%BA%AF%E7%A8%9A%E6%B2%A1%E6%9C%89%E8%A2%AB%E5%8F%91%E5%8D%96%23&t=31&band_rank=21&Refer=top)
1. [月亮](https://s.weibo.com//weibo?q=%E6%9C%88%E4%BA%AE&t=31&band_rank=22&Refer=top)
1. [告别信 网红](https://s.weibo.com//weibo?q=%E5%91%8A%E5%88%AB%E4%BF%A1%20%E7%BD%91%E7%BA%A2&t=31&band_rank=23&Refer=top)
1. [天霸冠军拍立得](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%86%A0%E5%86%9B%E6%8B%8D%E7%AB%8B%E5%BE%97%23&t=31&band_rank=24&Refer=top)
1. [长生 王昭君](https://s.weibo.com//weibo?q=%E9%95%BF%E7%94%9F%20%E7%8E%8B%E6%98%AD%E5%90%9B&t=31&band_rank=25&Refer=top)
1. [suk直播](https://s.weibo.com//weibo?q=suk%E7%9B%B4%E6%92%AD&t=31&band_rank=26&Refer=top)
1. [天霸回应](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%9B%9E%E5%BA%94%23&t=31&band_rank=27&Refer=top)
1. [天霸庆功宴](https://s.weibo.com//weibo?q=%E5%A4%A9%E9%9C%B8%E5%BA%86%E5%8A%9F%E5%AE%B4&t=31&band_rank=28&Refer=top)
1. [王楚钦说再次拿下冠军内心十分激动](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E5%86%8D%E6%AC%A1%E6%8B%BF%E4%B8%8B%E5%86%A0%E5%86%9B%E5%86%85%E5%BF%83%E5%8D%81%E5%88%86%E6%BF%80%E5%8A%A8%23&t=31&band_rank=29&Refer=top)
1. [任珠峰被查](https://s.weibo.com//weibo?q=%23%E4%BB%BB%E7%8F%A0%E5%B3%B0%E8%A2%AB%E6%9F%A5%23&t=31&band_rank=30&Refer=top)
1. [suk比赛途中右耳突然听不见声音](https://s.weibo.com//weibo?q=%23suk%E6%AF%94%E8%B5%9B%E9%80%94%E4%B8%AD%E5%8F%B3%E8%80%B3%E7%AA%81%E7%84%B6%E5%90%AC%E4%B8%8D%E8%A7%81%E5%A3%B0%E9%9F%B3%23&t=31&band_rank=31&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=32&Refer=top)
1. [欧巴成为了唯一能和天霸互动的队伍](https://s.weibo.com//weibo?q=%23%E6%AC%A7%E5%B7%B4%E6%88%90%E4%B8%BA%E4%BA%86%E5%94%AF%E4%B8%80%E8%83%BD%E5%92%8C%E5%A4%A9%E9%9C%B8%E4%BA%92%E5%8A%A8%E7%9A%84%E9%98%9F%E4%BC%8D%23&t=31&band_rank=33&Refer=top)
1. [舅妈问要不要买衣服我客气说不要](https://s.weibo.com//weibo?q=%E8%88%85%E5%A6%88%E9%97%AE%E8%A6%81%E4%B8%8D%E8%A6%81%E4%B9%B0%E8%A1%A3%E6%9C%8D%E6%88%91%E5%AE%A2%E6%B0%94%E8%AF%B4%E4%B8%8D%E8%A6%81&t=31&band_rank=34&Refer=top)
1. [如果一个妈妈小时候得到的爱很少](https://s.weibo.com//weibo?q=%23%E5%A6%82%E6%9E%9C%E4%B8%80%E4%B8%AA%E5%A6%88%E5%A6%88%E5%B0%8F%E6%97%B6%E5%80%99%E5%BE%97%E5%88%B0%E7%9A%84%E7%88%B1%E5%BE%88%E5%B0%91%23&t=31&band_rank=35&Refer=top)
1. [杨超越跳舞真的进步了很多](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%B7%B3%E8%88%9E%E7%9C%9F%E7%9A%84%E8%BF%9B%E6%AD%A5%E4%BA%86%E5%BE%88%E5%A4%9A%23&t=31&band_rank=36&Refer=top)
1. [童家堡告别白小纯](https://s.weibo.com//weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E5%91%8A%E5%88%AB%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=37&Refer=top)
1. [花花回应](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E8%8A%B1%E5%9B%9E%E5%BA%94%23&t=31&band_rank=38&Refer=top)
1. [马天宇 狠心](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%20%E7%8B%A0%E5%BF%83&t=31&band_rank=39&Refer=top)
1. [天霸刺激杯夺冠](https://s.weibo.com//weibo?q=%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A4%BA%E5%86%A0&t=31&band_rank=40&Refer=top)
1. [后会友期 母带](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%20%E6%AF%8D%E5%B8%A6&t=31&band_rank=41&Refer=top)
1. [现售L3架构车无法OTA升级至L3](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%94%AEL3%E6%9E%B6%E6%9E%84%E8%BD%A6%E6%97%A0%E6%B3%95OTA%E5%8D%87%E7%BA%A7%E8%87%B3L3%23&t=31&band_rank=42&Refer=top)
1. [比亚迪智能化发布会](https://s.weibo.com//weibo?q=%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%99%BA%E8%83%BD%E5%8C%96%E5%8F%91%E5%B8%83%E4%BC%9A&t=31&band_rank=43&Refer=top)
1. [有了AI后最大的受益人出现了](https://s.weibo.com//weibo?q=%E6%9C%89%E4%BA%86AI%E5%90%8E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E7%9B%8A%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86&t=31&band_rank=44&Refer=top)
1. [张雪醉酒吐网约车上赔5000元](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%9B%AA%E9%86%89%E9%85%92%E5%90%90%E7%BD%91%E7%BA%A6%E8%BD%A6%E4%B8%8A%E8%B5%945000%E5%85%83%23&t=31&band_rank=45&Refer=top)
1. [朱志鑫的藏字还需要无限放大](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E7%9A%84%E8%97%8F%E5%AD%97%E8%BF%98%E9%9C%80%E8%A6%81%E6%97%A0%E9%99%90%E6%94%BE%E5%A4%A7%23&t=31&band_rank=46&Refer=top)
1. [美国或对古巴进行特种突袭](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%88%96%E5%AF%B9%E5%8F%A4%E5%B7%B4%E8%BF%9B%E8%A1%8C%E7%89%B9%E7%A7%8D%E7%AA%81%E8%A2%AD%23&t=31&band_rank=47&Refer=top)
1. [谭松韵说自己体重达到新低](https://s.weibo.com//weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E8%AF%B4%E8%87%AA%E5%B7%B1%E4%BD%93%E9%87%8D%E8%BE%BE%E5%88%B0%E6%96%B0%E4%BD%8E%23&t=31&band_rank=48&Refer=top)
1. [Tim称影视飓风几乎没人用手剪片](https://s.weibo.com//weibo?q=%23Tim%E7%A7%B0%E5%BD%B1%E8%A7%86%E9%A3%93%E9%A3%8E%E5%87%A0%E4%B9%8E%E6%B2%A1%E4%BA%BA%E7%94%A8%E6%89%8B%E5%89%AA%E7%89%87%23&t=31&band_rank=49&Refer=top)
1. [王楚钦颁奖典礼抱梁靖崑儿子合影](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A2%81%E5%A5%96%E5%85%B8%E7%A4%BC%E6%8A%B1%E6%A2%81%E9%9D%96%E5%B4%91%E5%84%BF%E5%AD%90%E5%90%88%E5%BD%B1%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
