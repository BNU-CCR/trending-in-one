# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-29 01:52:01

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
<!-- 最后更新时间 Mon Dec 28 2026 20:19:04 GMT+0800 (China Standard Time) -->

1. [中方强烈谴责美对古巴动武](https://so.toutiao.com/search?keyword=中方强烈谴责美对古巴动武)
1. [网红铁头敲诈勒索获刑八年](https://so.toutiao.com/search?keyword=网红铁头敲诈勒索获刑八年)
1. [提升全民科学素质实施方案来了](https://so.toutiao.com/search?keyword=提升全民科学素质实施方案来了)
1. [古巴首都哈瓦那上空冒出滚滚白烟](https://so.toutiao.com/search?keyword=古巴首都哈瓦那上空冒出滚滚白烟)
1. [中方回应特朗普称台湾为中国一部分](https://so.toutiao.com/search?keyword=中方回应特朗普称台湾为中国一部分)
1. [媒体：演员终将回归普通职业](https://so.toutiao.com/search?keyword=媒体：演员终将回归普通职业)
1. [特朗普称美向古巴投下32枚智能炸弹](https://so.toutiao.com/search?keyword=特朗普称美向古巴投下32枚智能炸弹)
1. [古巴外交部将举行新闻发布会](https://so.toutiao.com/search?keyword=古巴外交部将举行新闻发布会)
1. [京沪高铁开进4小时 哪些航司受冲击](https://so.toutiao.com/search?keyword=京沪高铁开进4小时%20哪些航司受冲击)
1. [鲁比奥正与古巴领导人直接会谈](https://so.toutiao.com/search?keyword=鲁比奥正与古巴领导人直接会谈)
1. [“四川泸县地震致2死”不实](https://so.toutiao.com/search?keyword=“四川泸县地震致2死”不实)
1. [伊朗谴责美国侵略古巴](https://so.toutiao.com/search?keyword=伊朗谴责美国侵略古巴)
1. [美国对古巴动武对股市有何影响](https://so.toutiao.com/search?keyword=美国对古巴动武对股市有何影响)
1. [章子怡回应增肥变胖](https://so.toutiao.com/search?keyword=章子怡回应增肥变胖)
1. [黄金暴跌的后遗症开始浮出水面](https://so.toutiao.com/search?keyword=黄金暴跌的后遗症开始浮出水面)
1. [古巴：将对美国予以军事回应](https://so.toutiao.com/search?keyword=古巴：将对美国予以军事回应)
1. [A股军工股批量涨停](https://so.toutiao.com/search?keyword=A股军工股批量涨停)
1. [中国高铁第一大省又易主了](https://so.toutiao.com/search?keyword=中国高铁第一大省又易主了)
1. [特朗普绕过国会对古巴动武影响几何](https://so.toutiao.com/search?keyword=特朗普绕过国会对古巴动武影响几何)
1. [特朗普：所有人都视台湾为中国一部分](https://so.toutiao.com/search?keyword=特朗普：所有人都视台湾为中国一部分)
1. [吃花生有啥好处](https://so.toutiao.com/search?keyword=吃花生有啥好处)
1. [俄使馆提醒勿靠近古巴军事和政府设施](https://so.toutiao.com/search?keyword=俄使馆提醒勿靠近古巴军事和政府设施)
1. [陕西反强拆致死案代理律师发声](https://so.toutiao.com/search?keyword=陕西反强拆致死案代理律师发声)
1. [韩国航班顶着强风极限降落大连机场](https://so.toutiao.com/search?keyword=韩国航班顶着强风极限降落大连机场)
1. [美媒称美对古巴无进一步行动计划](https://so.toutiao.com/search?keyword=美媒称美对古巴无进一步行动计划)
1. [冬天洗澡有哪些讲究](https://so.toutiao.com/search?keyword=冬天洗澡有哪些讲究)
1. [比亚迪为什么选择智驾免费](https://so.toutiao.com/search?keyword=比亚迪为什么选择智驾免费)
1. [特朗普：袭击前美曾接触古巴领导人](https://so.toutiao.com/search?keyword=特朗普：袭击前美曾接触古巴领导人)
1. [多地明确医保缴费最低年限](https://so.toutiao.com/search?keyword=多地明确医保缴费最低年限)
1. [海南省长：必须查清谁在通风报信](https://so.toutiao.com/search?keyword=海南省长：必须查清谁在通风报信)
1. [古巴武装力量处于全面战备状态](https://so.toutiao.com/search?keyword=古巴武装力量处于全面战备状态)
1. [A股尾盘又爆天量](https://so.toutiao.com/search?keyword=A股尾盘又爆天量)
1. [男子打晕妻子抛崖致死一审获死刑](https://so.toutiao.com/search?keyword=男子打晕妻子抛崖致死一审获死刑)
1. [特朗普称古巴所有进攻性武器均被摧毁](https://so.toutiao.com/search?keyword=特朗普称古巴所有进攻性武器均被摧毁)
1. [学者：美打击古巴是特朗普的政绩秀](https://so.toutiao.com/search?keyword=学者：美打击古巴是特朗普的政绩秀)
1. [美芯片大棒为何挥向东南亚](https://so.toutiao.com/search?keyword=美芯片大棒为何挥向东南亚)
1. [美国对古巴开打 黄金白银为何不涨](https://so.toutiao.com/search?keyword=美国对古巴开打%20黄金白银为何不涨)
1. [A股缩量近千亿元超3300只个股下跌](https://so.toutiao.com/search?keyword=A股缩量近千亿元超3300只个股下跌)
1. [最佳的亲子关系是怎样的](https://so.toutiao.com/search?keyword=最佳的亲子关系是怎样的)
1. [古巴谴责美国发动侵略](https://so.toutiao.com/search?keyword=古巴谴责美国发动侵略)
1. [重庆至上海最快7小时58分可达](https://so.toutiao.com/search?keyword=重庆至上海最快7小时58分可达)
1. [世乒排名王楚钦男单第二](https://so.toutiao.com/search?keyword=世乒排名王楚钦男单第二)
1. [古巴副外长：为了祖国不惜牺牲](https://so.toutiao.com/search?keyword=古巴副外长：为了祖国不惜牺牲)
1. [被拐25年解清帅宣布当爸爸](https://so.toutiao.com/search?keyword=被拐25年解清帅宣布当爸爸)
1. [5股尾盘遭主力大幅出逃](https://so.toutiao.com/search?keyword=5股尾盘遭主力大幅出逃)
1. [特朗普在海湖庄园下令打击古巴](https://so.toutiao.com/search?keyword=特朗普在海湖庄园下令打击古巴)
1. [俄称不接受乌克兰“长期停火”方案](https://so.toutiao.com/search?keyword=俄称不接受乌克兰“长期停火”方案)
1. [国际市场开盘后全线杀跌](https://so.toutiao.com/search?keyword=国际市场开盘后全线杀跌)
1. [美官员：美军并未进入古巴领空](https://so.toutiao.com/search?keyword=美官员：美军并未进入古巴领空)
1. [被拐近30年男子终回家](https://so.toutiao.com/search?keyword=被拐近30年男子终回家)
1. [幽门螺杆菌致癌量排第一](https://so.toutiao.com/search?keyword=幽门螺杆菌致癌量排第一)
1. [2026一路向前一路收获](https://so.toutiao.com/search?keyword=2026一路向前一路收获)
1. [特朗普拒签芯片管制法案](https://so.toutiao.com/search?keyword=特朗普拒签芯片管制法案)
1. [古巴国家主席：不寻求但也不怕战争](https://so.toutiao.com/search?keyword=古巴国家主席：不寻求但也不怕战争)
1. [金价大幅回落 水贝柜台前人挤人](https://so.toutiao.com/search?keyword=金价大幅回落%20水贝柜台前人挤人)
1. [特朗普披露拒签芯片管制法案原因](https://so.toutiao.com/search?keyword=特朗普披露拒签芯片管制法案原因)
1. [美国想对古巴动武是为挖矿发展AI吗](https://so.toutiao.com/search?keyword=美国想对古巴动武是为挖矿发展AI吗)
1. [陕西34岁高中男教师坠亡 警方介入](https://so.toutiao.com/search?keyword=陕西34岁高中男教师坠亡%20警方介入)
1. [洗涤剂泡沫越多效果越好？假的](https://so.toutiao.com/search?keyword=洗涤剂泡沫越多效果越好？假的)
1. [特朗普：美国有机会“解放古巴”](https://so.toutiao.com/search?keyword=特朗普：美国有机会“解放古巴”)
1. [中国室友称马斯克大学就想造电动车](https://so.toutiao.com/search?keyword=中国室友称马斯克大学就想造电动车)
1. [王楚钦梁靖崑赛前同步啃香蕉](https://so.toutiao.com/search?keyword=王楚钦梁靖崑赛前同步啃香蕉)
1. [美前防长：对古巴动武或成全面战争](https://so.toutiao.com/search?keyword=美前防长：对古巴动武或成全面战争)
1. [日本网民反思：中国GDP约为日本5倍](https://so.toutiao.com/search?keyword=日本网民反思：中国GDP约为日本5倍)
1. [萨伊契奇当选塞尔维亚总统](https://so.toutiao.com/search?keyword=萨伊契奇当选塞尔维亚总统)
1. [加共体对美国军事威胁古巴表示关切](https://so.toutiao.com/search?keyword=加共体对美国军事威胁古巴表示关切)
1. [国内企业为何集体抵制Anthropic](https://so.toutiao.com/search?keyword=国内企业为何集体抵制Anthropic)
1. [京沪高铁可一站直达](https://so.toutiao.com/search?keyword=京沪高铁可一站直达)
1. [美国为何60年来极限施压古巴](https://so.toutiao.com/search?keyword=美国为何60年来极限施压古巴)
1. [水产批发行卖黄骨鱼检出可致癌违禁药](https://so.toutiao.com/search?keyword=水产批发行卖黄骨鱼检出可致癌违禁药)
1. [荷兰为何反对美升级对华芯片禁令](https://so.toutiao.com/search?keyword=荷兰为何反对美升级对华芯片禁令)
1. [查干湖冬捕70万斤渔获走上全国餐桌](https://so.toutiao.com/search?keyword=查干湖冬捕70万斤渔获走上全国餐桌)
1. [《美顺与长生》有何看点](https://so.toutiao.com/search?keyword=《美顺与长生》有何看点)
1. [比亚迪：L3有望2028年公告上牌](https://so.toutiao.com/search?keyword=比亚迪：L3有望2028年公告上牌)
1. [机器人为什么要长得像人](https://so.toutiao.com/search?keyword=机器人为什么要长得像人)
1. [加勒比多国安排在古巴留学生回国](https://so.toutiao.com/search?keyword=加勒比多国安排在古巴留学生回国)
1. [比亚迪副总裁称未来汽车是具身智能](https://so.toutiao.com/search?keyword=比亚迪副总裁称未来汽车是具身智能)
1. [明年起新车禁用全隐藏式门把手](https://so.toutiao.com/search?keyword=明年起新车禁用全隐藏式门把手)
1. [古巴紧急提升战备水平](https://so.toutiao.com/search?keyword=古巴紧急提升战备水平)
1. [普京：我信任特朗普 希望他也信任我](https://so.toutiao.com/search?keyword=普京：我信任特朗普%20希望他也信任我)
1. [专家：塞尔维亚拒绝甩锅俄让欧盟恼火](https://so.toutiao.com/search?keyword=专家：塞尔维亚拒绝甩锅俄让欧盟恼火)
1. [演员张磊称399元苹果与4元的味道一样](https://so.toutiao.com/search?keyword=演员张磊称399元苹果与4元的味道一样)
1. [王楚钦谈国乒新生代力量](https://so.toutiao.com/search?keyword=王楚钦谈国乒新生代力量)
1. [2025年GDP现价总量为1400573亿元](https://so.toutiao.com/search?keyword=2025年GDP现价总量为1400573亿元)
1. [导演晒金晨王楚然团队朋友圈截图](https://so.toutiao.com/search?keyword=导演晒金晨王楚然团队朋友圈截图)
1. [媒体：Anthropic正变成“人类公敌”](https://so.toutiao.com/search?keyword=媒体：Anthropic正变成“人类公敌”)
1. [普京：愿恢复与欧洲的全面关系](https://so.toutiao.com/search?keyword=普京：愿恢复与欧洲的全面关系)
1. [走路快慢与寿命长短有关吗](https://so.toutiao.com/search?keyword=走路快慢与寿命长短有关吗)
1. [热火123-129黄蜂](https://so.toutiao.com/search?keyword=热火123-129黄蜂)
1. [俄乌黎以也门三条战线同时更新](https://so.toutiao.com/search?keyword=俄乌黎以也门三条战线同时更新)
1. [黑龙江抚远发现野生东北虎](https://so.toutiao.com/search?keyword=黑龙江抚远发现野生东北虎)
1. [海南省省长带队督查存消防隐患物流园](https://so.toutiao.com/search?keyword=海南省省长带队督查存消防隐患物流园)
1. [董路谈不后悔做足球小将](https://so.toutiao.com/search?keyword=董路谈不后悔做足球小将)
1. [马奎尔：很开心大家终于能露出笑容](https://so.toutiao.com/search?keyword=马奎尔：很开心大家终于能露出笑容)
1. [中纪委网站：群众对蝇贪蚁腐深恶痛绝](https://so.toutiao.com/search?keyword=中纪委网站：群众对蝇贪蚁腐深恶痛绝)
1. [泽连斯基预测新年前将遭大规模袭击](https://so.toutiao.com/search?keyword=泽连斯基预测新年前将遭大规模袭击)
1. [中国机器人为什么这么火](https://so.toutiao.com/search?keyword=中国机器人为什么这么火)
1. [火箭自媒体称要赢雷霆50分已删推](https://so.toutiao.com/search?keyword=火箭自媒体称要赢雷霆50分已删推)
1. [前11个月 高技术产业引资同比增长26.5%](https://so.toutiao.com/search?keyword=前11个月%20高技术产业引资同比增长26.5%)
1. [老师意外拍到两名学生并肩扫雪](https://so.toutiao.com/search?keyword=老师意外拍到两名学生并肩扫雪)
1. [36岁百万粉丝网红小李教练心梗去世](https://so.toutiao.com/search?keyword=36岁百万粉丝网红小李教练心梗去世)
1. [男子连续3个月晚饭只吃黄瓜没瘦](https://so.toutiao.com/search?keyword=男子连续3个月晚饭只吃黄瓜没瘦)
1. [京沪高铁告别和谐号](https://so.toutiao.com/search?keyword=京沪高铁告别和谐号)
1. [雷军直播忘关礼物 脸上特效乱飞](https://so.toutiao.com/search?keyword=雷军直播忘关礼物%20脸上特效乱飞)
1. [那英唱了王菲的《主角》](https://so.toutiao.com/search?keyword=那英唱了王菲的《主角》)
1. [西安城墙没有老砖？不实](https://so.toutiao.com/search?keyword=西安城墙没有老砖？不实)
1. [想老得慢一点蛋白质要吃够](https://so.toutiao.com/search?keyword=想老得慢一点蛋白质要吃够)
1. [任泽平：2027经济十大预测](https://so.toutiao.com/search?keyword=任泽平：2027经济十大预测)
1. [跑山赛女子冠军因充电线被取消成绩](https://so.toutiao.com/search?keyword=跑山赛女子冠军因充电线被取消成绩)
1. [胖东来足金小羊吊坠卖爆了](https://so.toutiao.com/search?keyword=胖东来足金小羊吊坠卖爆了)
1. [比亚迪为三百万用户免费升级城市领航](https://so.toutiao.com/search?keyword=比亚迪为三百万用户免费升级城市领航)
1. [王树国：我们太低估年轻人了](https://so.toutiao.com/search?keyword=王树国：我们太低估年轻人了)
1. [茅台董事长：少喝酒喝好酒将成主流](https://so.toutiao.com/search?keyword=茅台董事长：少喝酒喝好酒将成主流)
1. [华晨宇肋骨摔断了](https://so.toutiao.com/search?keyword=华晨宇肋骨摔断了)
1. [2岁半男孩身高1米体重超40斤](https://so.toutiao.com/search?keyword=2岁半男孩身高1米体重超40斤)
1. [国内名山为何集体患上负债病](https://so.toutiao.com/search?keyword=国内名山为何集体患上负债病)
1. [金晨曾回应《庆余年2》换角事件](https://so.toutiao.com/search?keyword=金晨曾回应《庆余年2》换角事件)
1. [曝孙怡吴宜泽恋情](https://so.toutiao.com/search?keyword=曝孙怡吴宜泽恋情)
1. [中国车企洗牌谁是最大赢家](https://so.toutiao.com/search?keyword=中国车企洗牌谁是最大赢家)
1. [北京地铁22号线为何如此受人关注](https://so.toutiao.com/search?keyword=北京地铁22号线为何如此受人关注)
1. [余承东现身刘德华演唱会](https://so.toutiao.com/search?keyword=余承东现身刘德华演唱会)
1. [燃油车贬值速度超电车了吗](https://so.toutiao.com/search?keyword=燃油车贬值速度超电车了吗)
1. [古巴国家主席：不会投降](https://so.toutiao.com/search?keyword=古巴国家主席：不会投降)
1. [任珠峰落马 曾因江西39死火灾被问责](https://so.toutiao.com/search?keyword=任珠峰落马%20曾因江西39死火灾被问责)
1. [胖东来羽绒服降价顾客被退差价](https://so.toutiao.com/search?keyword=胖东来羽绒服降价顾客被退差价)
1. [古巴驻法大使：我们会保卫祖国](https://so.toutiao.com/search?keyword=古巴驻法大使：我们会保卫祖国)
1. [讲清“人老先老腿”的真相](https://so.toutiao.com/search?keyword=讲清“人老先老腿”的真相)
1. [山东魏桥夺乒超男团冠军](https://so.toutiao.com/search?keyword=山东魏桥夺乒超男团冠军)
1. [美国会对古巴复刻委内瑞拉模式吗](https://so.toutiao.com/search?keyword=美国会对古巴复刻委内瑞拉模式吗)
1. [一个“通”字道出两岸同胞美好愿望](https://so.toutiao.com/search?keyword=一个“通”字道出两岸同胞美好愿望)
1. [网红欧阳户外在潜水训练时意外离世](https://so.toutiao.com/search?keyword=网红欧阳户外在潜水训练时意外离世)
1. [央视起底“不怕查”的物流园](https://so.toutiao.com/search?keyword=央视起底“不怕查”的物流园)
1. [民营火箭一箭12星意味什么](https://so.toutiao.com/search?keyword=民营火箭一箭12星意味什么)
1. [有理儿有面：美国AI巨头搞知识垄断](https://so.toutiao.com/search?keyword=有理儿有面：美国AI巨头搞知识垄断)
1. [日本被特朗普狠敲一笔巨额保护费](https://so.toutiao.com/search?keyword=日本被特朗普狠敲一笔巨额保护费)
1. [员工脚踩胡萝卜走秀 企业回应](https://so.toutiao.com/search?keyword=员工脚踩胡萝卜走秀%20企业回应)
1. [鲁比奥为何在古巴问题上踩刹车](https://so.toutiao.com/search?keyword=鲁比奥为何在古巴问题上踩刹车)
1. [江西省委原常委任珠峰被查](https://so.toutiao.com/search?keyword=江西省委原常委任珠峰被查)
1. [人形机器人迎量产爬坡前最后一段路](https://so.toutiao.com/search?keyword=人形机器人迎量产爬坡前最后一段路)
1. [厦金大桥（厦门段）燃起“中国红”](https://so.toutiao.com/search?keyword=厦金大桥（厦门段）燃起“中国红”)
1. [美军大批空中加油机调往佛罗里达](https://so.toutiao.com/search?keyword=美军大批空中加油机调往佛罗里达)
1. [黑客攻击事件对金蝶用友意味着什么](https://so.toutiao.com/search?keyword=黑客攻击事件对金蝶用友意味着什么)
1. [杨采钰晒雪地抱小孩照](https://so.toutiao.com/search?keyword=杨采钰晒雪地抱小孩照)
1. [上海近7000人赶考网约车证](https://so.toutiao.com/search?keyword=上海近7000人赶考网约车证)
1. [荷兰日本公开质疑美管制法案](https://so.toutiao.com/search?keyword=荷兰日本公开质疑美管制法案)
1. [网络安全会是明年最硬的赛道吗](https://so.toutiao.com/search?keyword=网络安全会是明年最硬的赛道吗)
1. [美军要对古巴动手了吗](https://so.toutiao.com/search?keyword=美军要对古巴动手了吗)
1. [以色列百余名前政要为何警告内战风险](https://so.toutiao.com/search?keyword=以色列百余名前政要为何警告内战风险)
1. [AI时代谁来保管人类知识](https://so.toutiao.com/search?keyword=AI时代谁来保管人类知识)
1. [特朗普涉古巴表态遭普京智囊反击](https://so.toutiao.com/search?keyword=特朗普涉古巴表态遭普京智囊反击)
1. [国民党籍新北正副议长皆成功连任](https://so.toutiao.com/search?keyword=国民党籍新北正副议长皆成功连任)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 29 2026 01:41:40 GMT+0800 (China Standard Time) -->

1. [特朗普称对古巴打击完全成功](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E5%AF%B9%E5%8F%A4%E5%B7%B4%E6%89%93%E5%87%BB%E5%AE%8C%E5%85%A8%E6%88%90%E5%8A%9F)
1. [米津玄师疑似发表不当言论](https://www.zhihu.com/search?q=%E7%B1%B3%E6%B4%A5%E7%8E%84%E5%B8%88%E7%96%91%E4%BC%BC%E5%8F%91%E8%A1%A8%E4%B8%8D%E5%BD%93%E8%A8%80%E8%AE%BA)
1. [古巴宣布将予以军事回应](https://www.zhihu.com/search?q=%E5%8F%A4%E5%B7%B4%E5%AE%A3%E5%B8%83%E5%B0%86%E4%BA%88%E4%BB%A5%E5%86%9B%E4%BA%8B%E5%9B%9E%E5%BA%94)
1. [多家银企直联账户遭AI攻击](https://www.zhihu.com/search?q=%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB)
1. [古巴首都哈瓦那传出爆炸声](https://www.zhihu.com/search?q=%E5%8F%A4%E5%B7%B4%E9%A6%96%E9%83%BD%E5%93%88%E7%93%A6%E9%82%A3%E4%BC%A0%E5%87%BA%E7%88%86%E7%82%B8%E5%A3%B0)
1. [解锁我的知乎好奇物种](https://www.zhihu.com/search?q=%E8%A7%A3%E9%94%81%E6%88%91%E7%9A%84%E7%9F%A5%E4%B9%8E%E5%A5%BD%E5%A5%87%E7%89%A9%E7%A7%8D)
1. [特朗普拒签芯片管制法案](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E6%8B%92%E7%AD%BE%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88)
1. [女生怕被哥嫂吃绝户立遗嘱](https://www.zhihu.com/search?q=%E5%A5%B3%E7%94%9F%E6%80%95%E8%A2%AB%E5%93%A5%E5%AB%82%E5%90%83%E7%BB%9D%E6%88%B7%E7%AB%8B%E9%81%97%E5%98%B1)
1. [港中深一学生疑似遭遇职场霸凌跳楼身亡](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E4%B8%80%E5%AD%A6%E7%94%9F%E7%96%91%E4%BC%BC%E9%81%AD%E9%81%87%E8%81%8C%E5%9C%BA%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E8%BA%AB%E4%BA%A1)
1. [蒙古国79%国土遭白灾覆盖](https://www.zhihu.com/search?q=%E8%92%99%E5%8F%A4%E5%9B%BD79%25%E5%9B%BD%E5%9C%9F%E9%81%AD%E7%99%BD%E7%81%BE%E8%A6%86%E7%9B%96)
1. [Token制造校园新不平等](https://www.zhihu.com/search?q=Token%E5%88%B6%E9%80%A0%E6%A0%A1%E5%9B%AD%E6%96%B0%E4%B8%8D%E5%B9%B3%E7%AD%89)
1. [黄仁勋宣布英伟达将转型前沿AI模型公司](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%A3%E5%B8%83%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%B0%86%E8%BD%AC%E5%9E%8B%E5%89%8D%E6%B2%BFAI%E6%A8%A1%E5%9E%8B%E5%85%AC%E5%8F%B8)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Tue Dec 29 2026 01:52:01 GMT+0800 (China Standard Time) -->

1. [美国总统特朗普称对古巴的打击完全成功，所有进攻性武器均已被摧毁，有哪些信息值得关注？](https://www.zhihu.com/question/2120901671320666400)
1. [试卷上问「10℃ 的两倍是多少」，侄子写「293.15℃」被老师判「错」，怎么办？](https://www.zhihu.com/question/10945556179)
1. [如果每天给你60000块，代价是一辈子要去学校上学，你愿意吗？](https://www.zhihu.com/question/2115755952972493600)
1. [美国打击古巴，古巴宣布将予以军事回应，特朗普称或发动更多军事打击，以古巴的军事力量能撑多久？](https://www.zhihu.com/question/2120904374054676000)
1. [如何评价 Deepseek 刘胜与的年终总结《在这广袤的原野上，在这时代的浪涛中》？](https://www.zhihu.com/question/2120869524287382300)
1. [华为何刚坦言鸿蒙 PC 体验仍有较大差距，发货量仅130万台，为什么国产操作系统做电脑生态比手机更难？](https://www.zhihu.com/question/2120849290436407600)
1. [京沪高铁告别和谐号，仅需 4 小时 08 分即可「一站直达」，意味着啥？将给乘客带来哪些便利？](https://www.zhihu.com/question/2120780257141847000)
1. [如何理解比亚迪表示，当下销售的 L3 级架构车未来也无法通过 OTA 升级至 L3 级？](https://www.zhihu.com/question/2120793174608310500)
1. [宋朝官员被贬岭南，都说岭南瘴气弥漫,现在广东怎么没有瘴气之说了?](https://www.zhihu.com/question/2115876463077503200)
1. [美国为何要打击古巴？](https://www.zhihu.com/question/2120352109874919200)
1. [怎么看谷歌也开始限制 Gemini 进行部分数学研究，类似 P=NP 这样的千禧年难题不允许再研究？](https://www.zhihu.com/question/2120802897441060900)
1. [既然病毒不能在体外生存，那么第一个病毒是怎么来的？](https://www.zhihu.com/question/21233313)
1. [如何看待比亚迪承诺天神之眼 C 终身免费？在智驾订阅收费的趋势下，这会改变行业定价逻辑吗？](https://www.zhihu.com/question/2120632567330247200)
1. [上海有线电视发布公告「游戏风云」频道将下线，对此你有什么想说的？](https://www.zhihu.com/question/2120832981397009000)
1. [当国产新能源车集体冲向“532”，为什么 Model 3/Y 的“尺寸克制”反而成了杀伤力？](https://www.zhihu.com/question/2120250825360553500)
1. [个人所得税 App 更名为「个人税费」，为什么改名？](https://www.zhihu.com/question/2120261987703714600)
1. [如何评价韩剧《信号 第二季》？](https://www.zhihu.com/question/2113378114499899400)
1. [小店员工刚缴社保就说怀孕，店主称其压力大难承受，你怎么看待孕期劳动者权益与小微个体户用工成本间的矛盾？](https://www.zhihu.com/question/2119082943712907800)
1. [网传新版《哈利·波特》黑人斯内普试映反馈不佳，经典角色改编该贴近原有印象还是允许新诠释？](https://www.zhihu.com/question/2116334293404358000)
1. [国力上升期的中国，为什么反而更“不用”武力？](https://www.zhihu.com/question/2119751046784472000)
1. [天津一幼儿园老师针扎幼儿，涉事班主任、副班老师及保育员被刑拘，暴露出背后哪些问题？后续需查明哪些问题？](https://www.zhihu.com/question/2120833735100851700)
1. [「求你们都去吃水煮蛋」登上社交平台热搜，水煮蛋有什么营养价值？水煮蛋最好该怎么吃？什么时候吃？](https://www.zhihu.com/question/2119179127756539400)
1. [电暖器一度电只能发一度电的热，号称更贵的省电款省在哪里？](https://www.zhihu.com/question/2115861483498366700)
1. [目前你看过最夯的红果短剧是哪一部？](https://www.zhihu.com/question/2102129179626050000)
1. [DeepMind 前研究员吴永辉被字节 CEO 接替 Seed 负责人并离职，Seed 方向会变吗？](https://www.zhihu.com/question/2119546966149436400)
1. [什么样的生活可以称为幸福生活？](https://www.zhihu.com/question/606920232)
1. [如何比较 DC 和漫威（Marvel）的漫画？](https://www.zhihu.com/question/23452220)
1. [DeepSeek 月内五次宕机，让打工人工作直接卡壳，如今我们是在用工具还是在丧失独立干活的能力？](https://www.zhihu.com/question/2118356832431501600)
1. [如何看待蔡泽凡称「彻底解决KV Cache问题，KV Cache 缩小了 10 倍」？](https://www.zhihu.com/question/2120335283216462000)
1. [如何评价罗素兄弟称《复仇者联盟 5》公映版就是「导剪版」，不会学扎克 · 施耐德那样推出导演剪辑版？](https://www.zhihu.com/question/2119259219727736800)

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
<!-- 最后更新时间 Tue Dec 29 2026 06:43:47 GMT+0800 (China Standard Time) -->

1. [2026年有个热词叫向东看](https://s.weibo.com//weibo?q=%232026%E5%B9%B4%E6%9C%89%E4%B8%AA%E7%83%AD%E8%AF%8D%E5%8F%AB%E5%90%91%E4%B8%9C%E7%9C%8B%23&Refer=new_time)
1. [山姆499元羊毛大衣被抢断货](https://s.weibo.com//weibo?q=%23%E5%B1%B1%E5%A7%86499%E5%85%83%E7%BE%8A%E6%AF%9B%E5%A4%A7%E8%A1%A3%E8%A2%AB%E6%8A%A2%E6%96%AD%E8%B4%A7%23&t=31&band_rank=1&Refer=top)
1. [美国对古巴敌对政策根源](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%9B%BD%E5%AF%B9%E5%8F%A4%E5%B7%B4%E6%95%8C%E5%AF%B9%E6%94%BF%E7%AD%96%E6%A0%B9%E6%BA%90&t=31&band_rank=2&Refer=top)
1. [我国黑土地体检指标不断转优](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E9%BB%91%E5%9C%9F%E5%9C%B0%E4%BD%93%E6%A3%80%E6%8C%87%E6%A0%87%E4%B8%8D%E6%96%AD%E8%BD%AC%E4%BC%98%23&t=31&band_rank=3&Refer=top)
1. [美国打击古巴](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%89%93%E5%87%BB%E5%8F%A4%E5%B7%B4%23&t=31&band_rank=4&Refer=top)
1. [白小纯彩排慢下来等青稚](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BD%A9%E6%8E%92%E6%85%A2%E4%B8%8B%E6%9D%A5%E7%AD%89%E9%9D%92%E7%A8%9A%23&t=31&band_rank=5&Refer=top)
1. [李飞 马东](https://s.weibo.com//weibo?q=%E6%9D%8E%E9%A3%9E%20%E9%A9%AC%E4%B8%9C&t=31&band_rank=6&Refer=top)
1. [黄轩新剧相亲对象是张雪迎](https://s.weibo.com//weibo?q=%23%E9%BB%84%E8%BD%A9%E6%96%B0%E5%89%A7%E7%9B%B8%E4%BA%B2%E5%AF%B9%E8%B1%A1%E6%98%AF%E5%BC%A0%E9%9B%AA%E8%BF%8E%23&t=31&band_rank=7&Refer=top)
1. [古巴与美国断交](https://s.weibo.com//weibo?q=%23%E5%8F%A4%E5%B7%B4%E4%B8%8E%E7%BE%8E%E5%9B%BD%E6%96%AD%E4%BA%A4%23&t=31&band_rank=8&Refer=top)
1. [环球足球奖](https://s.weibo.com//weibo?q=%E7%8E%AF%E7%90%83%E8%B6%B3%E7%90%83%E5%A5%96&t=31&band_rank=9&Refer=top)
1. [美外交人员必须立即撤离古巴](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%A4%96%E4%BA%A4%E4%BA%BA%E5%91%98%E5%BF%85%E9%A1%BB%E7%AB%8B%E5%8D%B3%E6%92%A4%E7%A6%BB%E5%8F%A4%E5%B7%B4%23&t=31&band_rank=10&Refer=top)
1. [围堵女教师涉事学生停课家长道歉](https://s.weibo.com//weibo?q=%23%E5%9B%B4%E5%A0%B5%E5%A5%B3%E6%95%99%E5%B8%88%E6%B6%89%E4%BA%8B%E5%AD%A6%E7%94%9F%E5%81%9C%E8%AF%BE%E5%AE%B6%E9%95%BF%E9%81%93%E6%AD%89%23&t=31&band_rank=11&Refer=top)
1. [日本一女议员穿内衣拍照引争议](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%80%E5%A5%B3%E8%AE%AE%E5%91%98%E7%A9%BF%E5%86%85%E8%A1%A3%E6%8B%8D%E7%85%A7%E5%BC%95%E4%BA%89%E8%AE%AE%23&t=31&band_rank=12&Refer=top)
1. [马东 李飞你完了](https://s.weibo.com//weibo?q=%E9%A9%AC%E4%B8%9C%20%E6%9D%8E%E9%A3%9E%E4%BD%A0%E5%AE%8C%E4%BA%86&t=31&band_rank=13&Refer=top)
1. [美顺儿子北京户口上不了](https://s.weibo.com//weibo?q=%E7%BE%8E%E9%A1%BA%E5%84%BF%E5%AD%90%E5%8C%97%E4%BA%AC%E6%88%B7%E5%8F%A3%E4%B8%8A%E4%B8%8D%E4%BA%86&t=31&band_rank=14&Refer=top)
1. [王一博新春系列大片](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%98%A5%E7%B3%BB%E5%88%97%E5%A4%A7%E7%89%87%23&t=31&band_rank=15&Refer=top)
1. [特朗普把台湾放进括号里](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%8A%8A%E5%8F%B0%E6%B9%BE%E6%94%BE%E8%BF%9B%E6%8B%AC%E5%8F%B7%E9%87%8C%23&t=31&band_rank=16&Refer=top)
1. [炎亚纶纠正吴尊错字](https://s.weibo.com//weibo?q=%23%E7%82%8E%E4%BA%9A%E7%BA%B6%E7%BA%A0%E6%AD%A3%E5%90%B4%E5%B0%8A%E9%94%99%E5%AD%97%23&t=31&band_rank=17&Refer=top)
1. [美国逼迫古巴作出实质性妥协](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E9%80%BC%E8%BF%AB%E5%8F%A4%E5%B7%B4%E4%BD%9C%E5%87%BA%E5%AE%9E%E8%B4%A8%E6%80%A7%E5%A6%A5%E5%8D%8F%23&t=31&band_rank=18&Refer=top)
1. [粥饼伦自曝流量退潮后生意平淡](https://s.weibo.com//weibo?q=%23%E7%B2%A5%E9%A5%BC%E4%BC%A6%E8%87%AA%E6%9B%9D%E6%B5%81%E9%87%8F%E9%80%80%E6%BD%AE%E5%90%8E%E7%94%9F%E6%84%8F%E5%B9%B3%E6%B7%A1%23&t=31&band_rank=19&Refer=top)
1. [傅园慧衣柜里全是同款衣服](https://s.weibo.com//weibo?q=%23%E5%82%85%E5%9B%AD%E6%85%A7%E8%A1%A3%E6%9F%9C%E9%87%8C%E5%85%A8%E6%98%AF%E5%90%8C%E6%AC%BE%E8%A1%A3%E6%9C%8D%23&t=31&band_rank=20&Refer=top)
1. [多地宣布结婚发钱了](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A%E5%8F%91%E9%92%B1%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [韩国女子遭男友长期虐待后服药身亡](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E5%9B%BD%E5%A5%B3%E5%AD%90%E9%81%AD%E7%94%B7%E5%8F%8B%E9%95%BF%E6%9C%9F%E8%99%90%E5%BE%85%E5%90%8E%E6%9C%8D%E8%8D%AF%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=22&Refer=top)
1. [古巴政府警告美国人民](https://s.weibo.com//weibo?q=%23%E5%8F%A4%E5%B7%B4%E6%94%BF%E5%BA%9C%E8%AD%A6%E5%91%8A%E7%BE%8E%E5%9B%BD%E4%BA%BA%E6%B0%91%23&t=31&band_rank=23&Refer=top)
1. [原来我一直在无效保暖](https://s.weibo.com//weibo?q=%E5%8E%9F%E6%9D%A5%E6%88%91%E4%B8%80%E7%9B%B4%E5%9C%A8%E6%97%A0%E6%95%88%E4%BF%9D%E6%9A%96&t=31&band_rank=24&Refer=top)
1. [古巴宣布将予以军事回应](https://s.weibo.com//weibo?q=%23%E5%8F%A4%E5%B7%B4%E5%AE%A3%E5%B8%83%E5%B0%86%E4%BA%88%E4%BB%A5%E5%86%9B%E4%BA%8B%E5%9B%9E%E5%BA%94%23&t=31&band_rank=25&Refer=top)
1. [正确睡眠姿势最关键的一点](https://s.weibo.com//weibo?q=%23%E6%AD%A3%E7%A1%AE%E7%9D%A1%E7%9C%A0%E5%A7%BF%E5%8A%BF%E6%9C%80%E5%85%B3%E9%94%AE%E7%9A%84%E4%B8%80%E7%82%B9%23&t=31&band_rank=26&Refer=top)
1. [迈阿密古巴裔凌晨为轰炸欢呼](https://s.weibo.com//weibo?q=%E8%BF%88%E9%98%BF%E5%AF%86%E5%8F%A4%E5%B7%B4%E8%A3%94%E5%87%8C%E6%99%A8%E4%B8%BA%E8%BD%B0%E7%82%B8%E6%AC%A2%E5%91%BC&t=31&band_rank=27&Refer=top)
1. [白小纯青稚跨年彩排0互动](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E9%9D%92%E7%A8%9A%E8%B7%A8%E5%B9%B4%E5%BD%A9%E6%8E%920%E4%BA%92%E5%8A%A8%23&t=31&band_rank=28&Refer=top)
1. [文王美颜掉了](https://s.weibo.com//weibo?q=%23%E6%96%87%E7%8E%8B%E7%BE%8E%E9%A2%9C%E6%8E%89%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [这个位置你都多余请大师](https://s.weibo.com//weibo?q=%E8%BF%99%E4%B8%AA%E4%BD%8D%E7%BD%AE%E4%BD%A0%E9%83%BD%E5%A4%9A%E4%BD%99%E8%AF%B7%E5%A4%A7%E5%B8%88&t=31&band_rank=30&Refer=top)
1. [古巴领导人目前都在古巴](https://s.weibo.com//weibo?q=%23%E5%8F%A4%E5%B7%B4%E9%A2%86%E5%AF%BC%E4%BA%BA%E7%9B%AE%E5%89%8D%E9%83%BD%E5%9C%A8%E5%8F%A4%E5%B7%B4%23&t=31&band_rank=31&Refer=top)
1. [赔偿20%正好够超时一小时](https://s.weibo.com//weibo?q=%E8%B5%94%E5%81%BF20%25%E6%AD%A3%E5%A5%BD%E5%A4%9F%E8%B6%85%E6%97%B6%E4%B8%80%E5%B0%8F%E6%97%B6&t=31&band_rank=32&Refer=top)
1. [大象被电后转头把朋友往围栏推](https://s.weibo.com//weibo?q=%E5%A4%A7%E8%B1%A1%E8%A2%AB%E7%94%B5%E5%90%8E%E8%BD%AC%E5%A4%B4%E6%8A%8A%E6%9C%8B%E5%8F%8B%E5%BE%80%E5%9B%B4%E6%A0%8F%E6%8E%A8&t=31&band_rank=33&Refer=top)
1. [油车降多少你才会弃电选油](https://s.weibo.com//weibo?q=%E6%B2%B9%E8%BD%A6%E9%99%8D%E5%A4%9A%E5%B0%91%E4%BD%A0%E6%89%8D%E4%BC%9A%E5%BC%83%E7%94%B5%E9%80%89%E6%B2%B9&t=31&band_rank=34&Refer=top)
1. [专家解读美军打击后古巴将如何应对](https://s.weibo.com//weibo?q=%23%E4%B8%93%E5%AE%B6%E8%A7%A3%E8%AF%BB%E7%BE%8E%E5%86%9B%E6%89%93%E5%87%BB%E5%90%8E%E5%8F%A4%E5%B7%B4%E5%B0%86%E5%A6%82%E4%BD%95%E5%BA%94%E5%AF%B9%23&t=31&band_rank=35&Refer=top)
1. [复仇者联盟5](https://s.weibo.com//weibo?q=%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5&t=31&band_rank=36&Refer=top)
1. [孙怡带女儿回娘家奔驰大G停门口](https://s.weibo.com//weibo?q=%23%E5%AD%99%E6%80%A1%E5%B8%A6%E5%A5%B3%E5%84%BF%E5%9B%9E%E5%A8%98%E5%AE%B6%E5%A5%94%E9%A9%B0%E5%A4%A7G%E5%81%9C%E9%97%A8%E5%8F%A3%23&t=31&band_rank=37&Refer=top)
1. [曝后会友期2原班人马](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F2%E5%8E%9F%E7%8F%AD%E4%BA%BA%E9%A9%AC%23&t=31&band_rank=38&Refer=top)
1. [宋雨琦竟然和关晓彤看起来差不多高](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E9%9B%A8%E7%90%A6%E7%AB%9F%E7%84%B6%E5%92%8C%E5%85%B3%E6%99%93%E5%BD%A4%E7%9C%8B%E8%B5%B7%E6%9D%A5%E5%B7%AE%E4%B8%8D%E5%A4%9A%E9%AB%98%23&t=31&band_rank=39&Refer=top)
1. [中方回应特朗普重申台湾是中国一部分](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E6%96%B9%E5%9B%9E%E5%BA%94%E7%89%B9%E6%9C%97%E6%99%AE%E9%87%8D%E7%94%B3%E5%8F%B0%E6%B9%BE%E6%98%AF%E4%B8%AD%E5%9B%BD%E4%B8%80%E9%83%A8%E5%88%86%23&t=31&band_rank=40&Refer=top)
1. [哈利波特](https://s.weibo.com//weibo?q=%E5%93%88%E5%88%A9%E6%B3%A2%E7%89%B9&t=31&band_rank=41&Refer=top)
1. [年度报告](https://s.weibo.com//weibo?q=%23%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A%23&t=31&band_rank=42&Refer=top)
1. [贾静雯妈妈曾陪她赴美寻女一年](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E9%9D%99%E9%9B%AF%E5%A6%88%E5%A6%88%E6%9B%BE%E9%99%AA%E5%A5%B9%E8%B5%B4%E7%BE%8E%E5%AF%BB%E5%A5%B3%E4%B8%80%E5%B9%B4%23&t=31&band_rank=43&Refer=top)
1. [郑钦文在澳大利亚邂逅考拉](https://s.weibo.com//weibo?q=%23%E9%83%91%E9%92%A6%E6%96%87%E5%9C%A8%E6%BE%B3%E5%A4%A7%E5%88%A9%E4%BA%9A%E9%82%82%E9%80%85%E8%80%83%E6%8B%89%23&t=31&band_rank=44&Refer=top)
1. [杜江问陈立农张艺凡是不是谈了](https://s.weibo.com//weibo?q=%23%E6%9D%9C%E6%B1%9F%E9%97%AE%E9%99%88%E7%AB%8B%E5%86%9C%E5%BC%A0%E8%89%BA%E5%87%A1%E6%98%AF%E4%B8%8D%E6%98%AF%E8%B0%88%E4%BA%86%23&t=31&band_rank=45&Refer=top)
1. [打假网红铁头以曝黑料威胁索要黄金](https://s.weibo.com//weibo?q=%23%E6%89%93%E5%81%87%E7%BD%91%E7%BA%A2%E9%93%81%E5%A4%B4%E4%BB%A5%E6%9B%9D%E9%BB%91%E6%96%99%E5%A8%81%E8%83%81%E7%B4%A2%E8%A6%81%E9%BB%84%E9%87%91%23&t=31&band_rank=46&Refer=top)
1. [许飞厉娜跨年同台不合唱](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E8%B7%A8%E5%B9%B4%E5%90%8C%E5%8F%B0%E4%B8%8D%E5%90%88%E5%94%B1%23&t=31&band_rank=47&Refer=top)
1. [杨采钰难怪生产之后就立刻复出了](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E9%87%87%E9%92%B0%E9%9A%BE%E6%80%AA%E7%94%9F%E4%BA%A7%E4%B9%8B%E5%90%8E%E5%B0%B1%E7%AB%8B%E5%88%BB%E5%A4%8D%E5%87%BA%E4%BA%86%23&t=31&band_rank=48&Refer=top)
1. [美顺与长生](https://s.weibo.com//weibo?q=%E7%BE%8E%E9%A1%BA%E4%B8%8E%E9%95%BF%E7%94%9F&t=31&band_rank=49&Refer=top)
1. [外源性脂肪吸收率](https://s.weibo.com//weibo?q=%23%E5%A4%96%E6%BA%90%E6%80%A7%E8%84%82%E8%82%AA%E5%90%B8%E6%94%B6%E7%8E%87%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
