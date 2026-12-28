# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-28 14:39:19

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
<!-- 最后更新时间 Mon Dec 28 2026 11:12:59 GMT+0800 (China Standard Time) -->

1. [幽门螺杆菌致癌量排第一](https://so.toutiao.com/search?keyword=幽门螺杆菌致癌量排第一)
1. [特朗普：所有人都视台湾为中国一部分](https://so.toutiao.com/search?keyword=特朗普：所有人都视台湾为中国一部分)
1. [2026一路向前一路收获](https://so.toutiao.com/search?keyword=2026一路向前一路收获)
1. [海南省长：必须查清谁在通风报信](https://so.toutiao.com/search?keyword=海南省长：必须查清谁在通风报信)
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
<!-- 最后更新时间 Mon Dec 28 2026 14:09:12 GMT+0800 (China Standard Time) -->

1. [美军舰距古巴海岸仅12公里](https://www.zhihu.com/search?q=%E7%BE%8E%E5%86%9B%E8%88%B0%E8%B7%9D%E5%8F%A4%E5%B7%B4%E6%B5%B7%E5%B2%B8%E4%BB%8512%E5%85%AC%E9%87%8C)
1. [多家银企直联账户遭AI攻击](https://www.zhihu.com/search?q=%E5%A4%9A%E5%AE%B6%E9%93%B6%E4%BC%81%E7%9B%B4%E8%81%94%E8%B4%A6%E6%88%B7%E9%81%ADAI%E6%94%BB%E5%87%BB)
1. [古巴称不会投降也不会措手不及](https://www.zhihu.com/search?q=%E5%8F%A4%E5%B7%B4%E7%A7%B0%E4%B8%8D%E4%BC%9A%E6%8A%95%E9%99%8D%E4%B9%9F%E4%B8%8D%E4%BC%9A%E6%8E%AA%E6%89%8B%E4%B8%8D%E5%8F%8A)
1. [黄霄雲拿工作人员脑袋当蛋糕底座](https://www.zhihu.com/search?q=%E9%BB%84%E9%9C%84%E9%9B%B2%E6%8B%BF%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E8%84%91%E8%A2%8B%E5%BD%93%E8%9B%8B%E7%B3%95%E5%BA%95%E5%BA%A7)
1. [女生怕被哥嫂吃绝户立遗嘱](https://www.zhihu.com/search?q=%E5%A5%B3%E7%94%9F%E6%80%95%E8%A2%AB%E5%93%A5%E5%AB%82%E5%90%83%E7%BB%9D%E6%88%B7%E7%AB%8B%E9%81%97%E5%98%B1)
1. [特朗普拒签芯片管制法案](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E6%8B%92%E7%AD%BE%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88)
1. [Token制造校园新不平等](https://www.zhihu.com/search?q=Token%E5%88%B6%E9%80%A0%E6%A0%A1%E5%9B%AD%E6%96%B0%E4%B8%8D%E5%B9%B3%E7%AD%89)
1. [娃哈哈通知下沙基地员工返岗](https://www.zhihu.com/search?q=%E5%A8%83%E5%93%88%E5%93%88%E9%80%9A%E7%9F%A5%E4%B8%8B%E6%B2%99%E5%9F%BA%E5%9C%B0%E5%91%98%E5%B7%A5%E8%BF%94%E5%B2%97)
1. [海外爆发东西审美大战](https://www.zhihu.com/search?q=%E6%B5%B7%E5%A4%96%E7%88%86%E5%8F%91%E4%B8%9C%E8%A5%BF%E5%AE%A1%E7%BE%8E%E5%A4%A7%E6%88%98)
1. [蒙古国79%国土遭白灾覆盖](https://www.zhihu.com/search?q=%E8%92%99%E5%8F%A4%E5%9B%BD79%25%E5%9B%BD%E5%9C%9F%E9%81%AD%E7%99%BD%E7%81%BE%E8%A6%86%E7%9B%96)
1. [OpenAI称证明完整BSD猜想](https://www.zhihu.com/search?q=OpenAI%E7%A7%B0%E8%AF%81%E6%98%8E%E5%AE%8C%E6%95%B4BSD%E7%8C%9C%E6%83%B3)
1. [乘客称被上海出租车司机辱骂抢手机](https://www.zhihu.com/search?q=%E4%B9%98%E5%AE%A2%E7%A7%B0%E8%A2%AB%E4%B8%8A%E6%B5%B7%E5%87%BA%E7%A7%9F%E8%BD%A6%E5%8F%B8%E6%9C%BA%E8%BE%B1%E9%AA%82%E6%8A%A2%E6%89%8B%E6%9C%BA)
1. [媒体发文驳经济寒冬论](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E5%8F%91%E6%96%87%E9%A9%B3%E7%BB%8F%E6%B5%8E%E5%AF%92%E5%86%AC%E8%AE%BA)
1. [央视曝社保挂靠代缴黑灰产](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A7%86%E6%9B%9D%E7%A4%BE%E4%BF%9D%E6%8C%82%E9%9D%A0%E4%BB%A3%E7%BC%B4%E9%BB%91%E7%81%B0%E4%BA%A7)
1. [港中深一学生疑似遭遇职场霸凌跳楼身亡](https://www.zhihu.com/search?q=%E6%B8%AF%E4%B8%AD%E6%B7%B1%E4%B8%80%E5%AD%A6%E7%94%9F%E7%96%91%E4%BC%BC%E9%81%AD%E9%81%87%E8%81%8C%E5%9C%BA%E9%9C%B8%E5%87%8C%E8%B7%B3%E6%A5%BC%E8%BA%AB%E4%BA%A1)
1. [「新型攀比」在学生间流行](https://www.zhihu.com/search?q=%E3%80%8C%E6%96%B0%E5%9E%8B%E6%94%80%E6%AF%94%E3%80%8D%E5%9C%A8%E5%AD%A6%E7%94%9F%E9%97%B4%E6%B5%81%E8%A1%8C)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Dec 28 2026 14:39:19 GMT+0800 (China Standard Time) -->

1. [怎么看《Science》发现，患者在反复反驳后，AI 在 83% 的对话中放弃正确医疗建议？](https://www.zhihu.com/question/2120450882655490600)
1. [比亚迪匈牙利工厂停产，因组装车间缺乏供暖，从巴西工厂事件到匈牙利工厂停产，如何看待比亚迪出海之路？](https://www.zhihu.com/question/2120565150449264000)
1. [高空抛物砸残骑车男子，找不到抛物人，55 户邻居各赔 1437 元，如何评价此事？](https://www.zhihu.com/question/2119210821498754300)
1. [深圳100越野赛陈霖因没带充电宝充电线被取消冠军，她称强制装备清单并未明确要求携带充电线，判罚合理吗？](https://www.zhihu.com/question/2120584693955420200)
1. [试卷上问「10℃ 的两倍是多少」，侄子写「293.15℃」被老师判「错」，怎么办？](https://www.zhihu.com/question/10945556179)
1. [特朗普拒签《2026 年出口管制现代化法案》，却允许其自动成为法律，意味着什么？释放了什么信号？](https://www.zhihu.com/question/2120784037061194800)
1. [何刚称余承东当年临时宣布只做鸿蒙未提前和团队商量，这类决策有哪些利弊？](https://www.zhihu.com/question/2120202979970229500)
1. [个人所得税 App 更名为「个人税费」，为什么改名？](https://www.zhihu.com/question/2120261987703714600)
1. [有冬瓜、南瓜和西瓜，那么“北瓜”这个名字为什么没有流传开来？](https://www.zhihu.com/question/2031881054601134800)
1. [作为一名科技从业者，如何总结你的 2026？](https://www.zhihu.com/question/2111045646341728300)
1. [如何评价比亚迪天神之眼 C 的准城市领航12 月陆续全量推送，300 万辆老车主这次能真正用上吗？](https://www.zhihu.com/question/2120606149661741300)
1. [如何评价俄罗斯著名学者杜金称「美国拿下古巴，俄罗斯拿下波罗的海国家」？](https://www.zhihu.com/question/2120515155012407800)
1. [大空头「迈克尔·伯里」做多AI仅隔7日就再次做空，并警告AI泡沫已破裂，2027将真相大白，你怎么看？](https://www.zhihu.com/question/2118723447006221000)
1. [乌克兰人口较战前减少近一半，乌克兰该如何解决大规模人口流失问题？仅是俄乌停战能让海外流民重回乌克兰吗？](https://www.zhihu.com/question/2120604546082924300)
1. [假如黄眉如愿以偿吃了唐僧并代替唐僧去取经，到了西天大雷音寺他敢推门进去吗？](https://www.zhihu.com/question/14449867144)
1. [京沪高铁告别和谐号，仅需 4 小时 08 分即可「一站直达」，意味着啥？将给乘客带来哪些便利？](https://www.zhihu.com/question/2120780257141847000)
1. [蒙古国 79%国土被积雪覆盖遭遇白灾，为什么这次白灾这么严重？可采取哪些针对性减灾措施？](https://www.zhihu.com/question/2119785047297467600)
1. [网传新版《哈利·波特》黑人斯内普试映反馈不佳，经典角色改编该贴近原有印象还是允许新诠释？](https://www.zhihu.com/question/2116334293404358000)
1. [中国足协副主席许基仁称部分小球员因失德失范进不了国家队，如何评价这一选人标准？](https://www.zhihu.com/question/2120120332002580200)
1. [为什么王熙凤觉得贾瑞爱上她是一种污辱？](https://www.zhihu.com/question/378083967)
1. [上海一家水果店一盒6个苹果售价2178元，单个最高卖到599元，贵价苹果究竟是啥品种？定价合理吗？](https://www.zhihu.com/question/2120630377958085400)
1. [小店员工刚缴社保就说怀孕，店主称其压力大难承受，你怎么看待孕期劳动者权益与小微个体户用工成本间的矛盾？](https://www.zhihu.com/question/2119082943712907800)
1. [八部门发文支持民企牵头承担国家重大技术攻关任务，落地要扫清哪些现存参与障碍？](https://www.zhihu.com/question/2118897219910768000)
1. [「求你们都去吃水煮蛋」登上社交平台热搜，水煮蛋有什么营养价值？水煮蛋最好该怎么吃？什么时候吃？](https://www.zhihu.com/question/2119179127756539400)
1. [天津一幼儿园老师针扎幼儿，涉事班主任、副班老师及保育员被刑拘，暴露出背后哪些问题？后续需查明哪些问题？](https://www.zhihu.com/question/2120833735100851700)
1. [怎么看Anthropic员工称开源实验室反对限制 AI，是因为认知不足，缺乏想象力，不相信超级智能？](https://www.zhihu.com/question/2120546603031336200)
1. [为什么人类没有发展出攻击性的器官？](https://www.zhihu.com/question/406918539)
1. [2026年，WorkBuddy有哪些让你直呼「还可以这样」的神操作？](https://www.zhihu.com/question/2120531383890211000)
1. [有哪些学校从来不教，出了社会却需要天天要用到的技能？](https://www.zhihu.com/question/2118674280439354600)
1. [2627 赛季 NBA 常规赛开拓者 97-104 活塞，如何评价这场比赛？](https://www.zhihu.com/question/2120794651191931400)
1. [上海警方通报 CP33 漫展伤人事件，一未成年因索要周边未果持刀砍摊主，涉事人将面临哪些处罚？](https://www.zhihu.com/question/2120614204596151300)
1. [上海乘客被上海出租车司机辱骂抢手机，警方已行政立案，司机可能面临哪些处罚？如何真正提升司机服务质量？](https://www.zhihu.com/question/2120446047357101300)
1. [人类明明是顶级杂食动物，胃酸接近食腐动物，为什么连生肉都不敢吃？](https://www.zhihu.com/question/14159370972)
1. [DeepSeek Harness 0.4.0首个候选版本发布，新增会话全文搜索等，哪些亮点值得关注？](https://www.zhihu.com/question/2120502745593672000)
1. [如何看待前11月20万元以上汽车品牌销量出炉，小米以38.79万辆超过宝马，位居第二，仅次于特斯拉？](https://www.zhihu.com/question/2119496449226569200)
1. [网传英伟达 2027 年 2 月开售 RTX6090 配 32GB 显存，你会为大显存升级显卡吗？](https://www.zhihu.com/question/2119562842533795000)
1. [如何看待张雪悬赏 1000 万约孙继海与董路踢一场？口头承诺「喝麻了但算数」具备法律效力吗？](https://www.zhihu.com/question/2118297083073582300)
1. [有网友发现 2027 年日历和 2021 年一模一样，为啥会出现这种情况？有多罕见？](https://www.zhihu.com/question/2120417386193089800)
1. [95 后女生担心被哥嫂「吃绝户」立遗嘱赠财产给好友，这类遗赠需要注意哪些关键事项？](https://www.zhihu.com/question/2119953542249199000)
1. [尊界S800高速行驶途中前挡板疑似因风阻脱落，前挡板主要起什么作用？外饰件脱落有哪些安全隐患？](https://www.zhihu.com/question/2119926643947066000)
1. [娃哈哈下沙基地通知员工返岗，逾期未返按旷工处理，降薪问题未解决，能以旷工为由开除吗？员工能拒绝返岗吗？](https://www.zhihu.com/question/2120515237803775200)
1. [苻坚为什么连关中都保不住？](https://www.zhihu.com/question/2025500192019952000)
1. [灭霸看似没有超能力, 为什么能吊打复仇者联盟?](https://www.zhihu.com/question/343875515)
1. [TES 官宣 Jackeylove 离队，如何评价他在队的七年生涯？未来他还会继续征战赛场吗？](https://www.zhihu.com/question/2120501725870167000)
1. [爱奇艺自制综艺《一年一度笑声大会》，叫板腾讯《喜人奇妙夜3》，你觉得谁会赢？](https://www.zhihu.com/question/2113993657217033700)
1. [美军军舰被拍到出现在古巴近海，距离海滩约12公里，释放了什么信号？美古发生军事冲突的可能性有多大？](https://www.zhihu.com/question/2120283015544956000)
1. [浙江一对楼上楼下邻居因噪音纠纷 3 年报警 250 多次，为什么会陷入长期拉锯？有啥好的解决办法吗？](https://www.zhihu.com/question/2120424708558681300)
1. [马斯克明年计划采购2500亿美元的英伟达芯片，全世界买英伟达都要排队，凭什么他可以大量采购？](https://www.zhihu.com/question/2119369770411758000)
1. [中缅泰在妙瓦底抓获478名涉诈犯罪嫌疑人，接下来等待他们的将是哪些处罚？还有哪些信息值得关注？](https://www.zhihu.com/question/2119893774742710000)
1. [13岁少年遭6名同龄人殴打，警方称视频灭失，两个月后却在同学群传播，派出所是否存在失职？应担哪些责任？](https://www.zhihu.com/question/2120212078267065000)
1. [黑豹演员莱蒂希娅·赖特称卧推 130 公斤遭网友质疑，该成绩达成难度有多大？](https://www.zhihu.com/question/2118048594477462500)
1. [湖北一超市将纯猪肉冒充卤牛腱子，以39.9元一斤出售，猪肉冒充牛肉为何屡禁不止？消费者如何避免被误导？](https://www.zhihu.com/question/2120421279887127800)
1. [原神7.3结束了，如何给七国八地主线质量排序？](https://www.zhihu.com/question/2120497886219724500)
1. [为什么三代死之后木叶没被打？](https://www.zhihu.com/question/1897932250206703900)
1. [公司强制每周六开会、缺会就扣钱，扣了一千多工资，法院最后判决全退了，为什么？](https://www.zhihu.com/question/2113321507061490700)
1. [为什么罗马灭亡了，再也没复兴？](https://www.zhihu.com/question/1935316764662694100)
1. [哪些军事题材影视在细节考究上让你觉得很「硬核」？](https://www.zhihu.com/question/1995812858836042800)
1. [比亚迪于 12 月 27 日 19:00 举行智能化发布会，有哪些值得关注的亮点？](https://www.zhihu.com/question/2119764834745049900)
1. [如何看待 OpenAI 连发 8 篇数学手稿，声称通过新的上同调理论证明完整 BSD 猜想？](https://www.zhihu.com/question/2120539458550358300)
1. [现在纯电动公交车这么晕车，那为什么公交公司却不肯买CNG公交车？难道说烧天然气的公交车也晕车吗？](https://www.zhihu.com/question/2000371688727138300)
1. [如何评价《海贼王》第1203话？](https://www.zhihu.com/question/2119526183142438000)
1. [语言表达能力强跟什么有关系？](https://www.zhihu.com/question/2000672358944502800)
1. [如何评价Mercor 将于12月底停止向中国销售由专家制作的 AI 训练数据？](https://www.zhihu.com/question/2119759308506260200)
1. [诸葛亮和郝昭的军事能力相比，谁更胜一筹？](https://www.zhihu.com/question/2040777256499418000)
1. [怎么看Hermes联创指控Anthropic强迫员工认同其理念，称其「极权邪教」，不认同就会被踢出去？](https://www.zhihu.com/question/2119714449825321200)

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
<!-- 最后更新时间 Mon Dec 28 2026 10:57:22 GMT+0800 (China Standard Time) -->

1. [与中国同行就是与未来同行](https://s.weibo.com//weibo?q=%23%E4%B8%8E%E4%B8%AD%E5%9B%BD%E5%90%8C%E8%A1%8C%E5%B0%B1%E6%98%AF%E4%B8%8E%E6%9C%AA%E6%9D%A5%E5%90%8C%E8%A1%8C%23&Refer=new_time)
1. [男子为讨吉利在新房放烟花女儿气炸](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E4%B8%BA%E8%AE%A8%E5%90%89%E5%88%A9%E5%9C%A8%E6%96%B0%E6%88%BF%E6%94%BE%E7%83%9F%E8%8A%B1%E5%A5%B3%E5%84%BF%E6%B0%94%E7%82%B8%23&t=31&band_rank=1&Refer=top)
1. [海南省省长要求查清谁在通风报信](https://s.weibo.com//weibo?q=%23%E6%B5%B7%E5%8D%97%E7%9C%81%E7%9C%81%E9%95%BF%E8%A6%81%E6%B1%82%E6%9F%A5%E6%B8%85%E8%B0%81%E5%9C%A8%E9%80%9A%E9%A3%8E%E6%8A%A5%E4%BF%A1%23&t=31&band_rank=2&Refer=top)
1. [冬季户外运动释放文旅消费新活力](https://s.weibo.com//weibo?q=%23%E5%86%AC%E5%AD%A3%E6%88%B7%E5%A4%96%E8%BF%90%E5%8A%A8%E9%87%8A%E6%94%BE%E6%96%87%E6%97%85%E6%B6%88%E8%B4%B9%E6%96%B0%E6%B4%BB%E5%8A%9B%23&t=31&band_rank=3&Refer=top)
1. [陕西34岁高中教师坠亡](https://s.weibo.com//weibo?q=%23%E9%99%95%E8%A5%BF34%E5%B2%81%E9%AB%98%E4%B8%AD%E6%95%99%E5%B8%88%E5%9D%A0%E4%BA%A1%23&t=31&band_rank=4&Refer=top)
1. [特朗普拒签芯片管制法案](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%8B%92%E7%AD%BE%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88%23&t=31&band_rank=5&Refer=top)
1. [千万别穿珊瑚绒睡衣做饭了](https://s.weibo.com//weibo?q=%23%E5%8D%83%E4%B8%87%E5%88%AB%E7%A9%BF%E7%8F%8A%E7%91%9A%E7%BB%92%E7%9D%A1%E8%A1%A3%E5%81%9A%E9%A5%AD%E4%BA%86%23&t=31&band_rank=6&Refer=top)
1. [我一会会会会会计的小李](https://s.weibo.com//weibo?q=%E6%88%91%E4%B8%80%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E8%AE%A1%E7%9A%84%E5%B0%8F%E6%9D%8E&t=31&band_rank=7&Refer=top)
1. [杨瀚森上场](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%80%9A%E6%A3%AE%E4%B8%8A%E5%9C%BA%23&t=31&band_rank=8&Refer=top)
1. [金枝欲孽掌心雪](https://s.weibo.com//weibo?q=%E9%87%91%E6%9E%9D%E6%AC%B2%E5%AD%BD%E6%8E%8C%E5%BF%83%E9%9B%AA&t=31&band_rank=9&Refer=top)
1. [李宇春倪妮认识十几年](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E5%80%AA%E5%A6%AE%E8%AE%A4%E8%AF%86%E5%8D%81%E5%87%A0%E5%B9%B4%23&t=31&band_rank=10&Refer=top)
1. [许飞 退群](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%20%E9%80%80%E7%BE%A4&t=31&band_rank=11&Refer=top)
1. [梁靖崑晒乒超总决赛合照](https://s.weibo.com//weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E6%99%92%E4%B9%92%E8%B6%85%E6%80%BB%E5%86%B3%E8%B5%9B%E5%90%88%E7%85%A7%23&t=31&band_rank=12&Refer=top)
1. [刘浩存新剧被指美化未成年嫁傻子](https://s.weibo.com//weibo?q=%E5%88%98%E6%B5%A9%E5%AD%98%E6%96%B0%E5%89%A7%E8%A2%AB%E6%8C%87%E7%BE%8E%E5%8C%96%E6%9C%AA%E6%88%90%E5%B9%B4%E5%AB%81%E5%82%BB%E5%AD%90&t=31&band_rank=13&Refer=top)
1. [演员杨采钰和丈夫张弘正](https://s.weibo.com//weibo?q=%23%E6%BC%94%E5%91%98%E6%9D%A8%E9%87%87%E9%92%B0%E5%92%8C%E4%B8%88%E5%A4%AB%E5%BC%A0%E5%BC%98%E6%AD%A3%23&t=31&band_rank=14&Refer=top)
1. [华山负债80亿门票钱不归自己](https://s.weibo.com//weibo?q=%E5%8D%8E%E5%B1%B1%E8%B4%9F%E5%80%BA80%E4%BA%BF%E9%97%A8%E7%A5%A8%E9%92%B1%E4%B8%8D%E5%BD%92%E8%87%AA%E5%B7%B1&t=31&band_rank=15&Refer=top)
1. [上海女子拒强生道歉要法律严惩](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E5%A5%B3%E5%AD%90%E6%8B%92%E5%BC%BA%E7%94%9F%E9%81%93%E6%AD%89%E8%A6%81%E6%B3%95%E5%BE%8B%E4%B8%A5%E6%83%A9&t=31&band_rank=16&Refer=top)
1. [文王](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B&t=31&band_rank=17&Refer=top)
1. [大厂裁员说成释放去外部生态](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%8E%82%E8%A3%81%E5%91%98%E8%AF%B4%E6%88%90%E9%87%8A%E6%94%BE%E5%8E%BB%E5%A4%96%E9%83%A8%E7%94%9F%E6%80%81&t=31&band_rank=18&Refer=top)
1. [明星代言时间最长的品牌](https://s.weibo.com//weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%A3%E8%A8%80%E6%97%B6%E9%97%B4%E6%9C%80%E9%95%BF%E7%9A%84%E5%93%81%E7%89%8C%23&t=31&band_rank=19&Refer=top)
1. [A股](https://s.weibo.com//weibo?q=A%E8%82%A1&t=31&band_rank=20&Refer=top)
1. [在北京上班一年从全妆到洗脸](https://s.weibo.com//weibo?q=%E5%9C%A8%E5%8C%97%E4%BA%AC%E4%B8%8A%E7%8F%AD%E4%B8%80%E5%B9%B4%E4%BB%8E%E5%85%A8%E5%A6%86%E5%88%B0%E6%B4%97%E8%84%B8&t=31&band_rank=21&Refer=top)
1. [青稚竟然被赵冬苓夸了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%AB%9F%E7%84%B6%E8%A2%AB%E8%B5%B5%E5%86%AC%E8%8B%93%E5%A4%B8%E4%BA%86%23&t=31&band_rank=22&Refer=top)
1. [曝内娱大部分明星都接不到剧本](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%86%85%E5%A8%B1%E5%A4%A7%E9%83%A8%E5%88%86%E6%98%8E%E6%98%9F%E9%83%BD%E6%8E%A5%E4%B8%8D%E5%88%B0%E5%89%A7%E6%9C%AC%23&t=31&band_rank=23&Refer=top)
1. [纯稚 发卖](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A%20%E5%8F%91%E5%8D%96&t=31&band_rank=24&Refer=top)
1. [蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com//weibo?q=%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99&t=31&band_rank=25&Refer=top)
1. [网传上海陆家嘴外卖被管制](https://s.weibo.com//weibo?q=%E7%BD%91%E4%BC%A0%E4%B8%8A%E6%B5%B7%E9%99%86%E5%AE%B6%E5%98%B4%E5%A4%96%E5%8D%96%E8%A2%AB%E7%AE%A1%E5%88%B6&t=31&band_rank=26&Refer=top)
1. [曝青稚白小纯有合体代言](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9D%92%E7%A8%9A%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%9C%89%E5%90%88%E4%BD%93%E4%BB%A3%E8%A8%80%23&t=31&band_rank=27&Refer=top)
1. [16岁女生持刀伤人被抓](https://s.weibo.com//weibo?q=%2316%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93%23&t=31&band_rank=28&Refer=top)
1. [我是磊儿我也反对我是贾静雯我也谈](https://s.weibo.com//weibo?q=%23%E6%88%91%E6%98%AF%E7%A3%8A%E5%84%BF%E6%88%91%E4%B9%9F%E5%8F%8D%E5%AF%B9%E6%88%91%E6%98%AF%E8%B4%BE%E9%9D%99%E9%9B%AF%E6%88%91%E4%B9%9F%E8%B0%88%23&t=31&band_rank=29&Refer=top)
1. [虞书欣秉灯游定女选男](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%A7%89%E7%81%AF%E6%B8%B8%E5%AE%9A%E5%A5%B3%E9%80%89%E7%94%B7&t=31&band_rank=30&Refer=top)
1. [特朗普再次强调台湾属于中国](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%86%8D%E6%AC%A1%E5%BC%BA%E8%B0%83%E5%8F%B0%E6%B9%BE%E5%B1%9E%E4%BA%8E%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=31&Refer=top)
1. [上海虹桥站打车超1200人排队](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E8%99%B9%E6%A1%A5%E7%AB%99%E6%89%93%E8%BD%A6%E8%B6%851200%E4%BA%BA%E6%8E%92%E9%98%9F&t=31&band_rank=32&Refer=top)
1. [古巴](https://s.weibo.com//weibo?q=%E5%8F%A4%E5%B7%B4&t=31&band_rank=33&Refer=top)
1. [老员工为什么不愿带新人了](https://s.weibo.com//weibo?q=%E8%80%81%E5%91%98%E5%B7%A5%E4%B8%BA%E4%BB%80%E4%B9%88%E4%B8%8D%E6%84%BF%E5%B8%A6%E6%96%B0%E4%BA%BA%E4%BA%86&t=31&band_rank=34&Refer=top)
1. [三文鱼 产地人从不生吃](https://s.weibo.com//weibo?q=%E4%B8%89%E6%96%87%E9%B1%BC%20%E4%BA%A7%E5%9C%B0%E4%BA%BA%E4%BB%8E%E4%B8%8D%E7%94%9F%E5%90%83&t=31&band_rank=35&Refer=top)
1. [吴宜泽 孙怡](https://s.weibo.com//weibo?q=%E5%90%B4%E5%AE%9C%E6%B3%BD%20%E5%AD%99%E6%80%A1&t=31&band_rank=36&Refer=top)
1. [大学生救8辆特斯拉只求喊爷们](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%AD%A6%E7%94%9F%E6%95%918%E8%BE%86%E7%89%B9%E6%96%AF%E6%8B%89%E5%8F%AA%E6%B1%82%E5%96%8A%E7%88%B7%E4%BB%AC&t=31&band_rank=37&Refer=top)
1. [王者荣耀](https://s.weibo.com//weibo?q=%E7%8E%8B%E8%80%85%E8%8D%A3%E8%80%80&t=31&band_rank=38&Refer=top)
1. [导演晒金晨王楚然团队朋友圈截图](https://s.weibo.com//weibo?q=%E5%AF%BC%E6%BC%94%E6%99%92%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%9B%A2%E9%98%9F%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%88%AA%E5%9B%BE&t=31&band_rank=39&Refer=top)
1. [宁静54岁没有法令纹的保养方法](https://s.weibo.com//weibo?q=%23%E5%AE%81%E9%9D%9954%E5%B2%81%E6%B2%A1%E6%9C%89%E6%B3%95%E4%BB%A4%E7%BA%B9%E7%9A%84%E4%BF%9D%E5%85%BB%E6%96%B9%E6%B3%95%23&t=31&band_rank=40&Refer=top)
1. [母亲陪嫁别墅50万带娃住阳台](https://s.weibo.com//weibo?q=%E6%AF%8D%E4%BA%B2%E9%99%AA%E5%AB%81%E5%88%AB%E5%A2%8550%E4%B8%87%E5%B8%A6%E5%A8%83%E4%BD%8F%E9%98%B3%E5%8F%B0&t=31&band_rank=41&Refer=top)
1. [东风日产NX7把冬季出行变舒适区](https://s.weibo.com//weibo?q=%23%E4%B8%9C%E9%A3%8E%E6%97%A5%E4%BA%A7NX7%E6%8A%8A%E5%86%AC%E5%AD%A3%E5%87%BA%E8%A1%8C%E5%8F%98%E8%88%92%E9%80%82%E5%8C%BA%23&t=31&band_rank=42&Refer=top)
1. [蒙古国回应白灾](https://s.weibo.com//weibo?q=%23%E8%92%99%E5%8F%A4%E5%9B%BD%E5%9B%9E%E5%BA%94%E7%99%BD%E7%81%BE%23&t=31&band_rank=43&Refer=top)
1. [舒淇吴彦姝刘雯于适刘浩存神仙组合](https://s.weibo.com//weibo?q=%23%E8%88%92%E6%B7%87%E5%90%B4%E5%BD%A6%E5%A7%9D%E5%88%98%E9%9B%AF%E4%BA%8E%E9%80%82%E5%88%98%E6%B5%A9%E5%AD%98%E7%A5%9E%E4%BB%99%E7%BB%84%E5%90%88%23&t=31&band_rank=44&Refer=top)
1. [SM新男团](https://s.weibo.com//weibo?q=SM%E6%96%B0%E7%94%B7%E5%9B%A2&t=31&band_rank=45&Refer=top)
1. [檀健次六色应援棒买齐1668](https://s.weibo.com//weibo?q=%E6%AA%80%E5%81%A5%E6%AC%A1%E5%85%AD%E8%89%B2%E5%BA%94%E6%8F%B4%E6%A3%92%E4%B9%B0%E9%BD%901668&t=31&band_rank=46&Refer=top)
1. [横店上万演员无戏可拍](https://s.weibo.com//weibo?q=%23%E6%A8%AA%E5%BA%97%E4%B8%8A%E4%B8%87%E6%BC%94%E5%91%98%E6%97%A0%E6%88%8F%E5%8F%AF%E6%8B%8D%23&t=31&band_rank=47&Refer=top)
1. [李宇春也是苹果充电线受害者](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E4%B9%9F%E6%98%AF%E8%8B%B9%E6%9E%9C%E5%85%85%E7%94%B5%E7%BA%BF%E5%8F%97%E5%AE%B3%E8%80%85%23&t=31&band_rank=48&Refer=top)
1. [桂林3人遇害案家属披露事发经过](https://s.weibo.com//weibo?q=%E6%A1%82%E6%9E%973%E4%BA%BA%E9%81%87%E5%AE%B3%E6%A1%88%E5%AE%B6%E5%B1%9E%E6%8A%AB%E9%9C%B2%E4%BA%8B%E5%8F%91%E7%BB%8F%E8%BF%87&t=31&band_rank=49&Refer=top)
1. [紫色大丽花辛丽花被骗后搞事业](https://s.weibo.com//weibo?q=%23%E7%B4%AB%E8%89%B2%E5%A4%A7%E4%B8%BD%E8%8A%B1%E8%BE%9B%E4%B8%BD%E8%8A%B1%E8%A2%AB%E9%AA%97%E5%90%8E%E6%90%9E%E4%BA%8B%E4%B8%9A%23&t=31&band_rank=50&Refer=top)
1. [总书记强调病树该拔就拔该伐就伐](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%BC%BA%E8%B0%83%E7%97%85%E6%A0%91%E8%AF%A5%E6%8B%94%E5%B0%B1%E6%8B%94%E8%AF%A5%E4%BC%90%E5%B0%B1%E4%BC%90%23&Refer=new_time)
1. [16岁女生持刀伤人被抓](https://s.weibo.com//weibo?q=%2316%E5%B2%81%E5%A5%B3%E7%94%9F%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E8%A2%AB%E6%8A%93%23&t=31&band_rank=1&Refer=top)
1. [梁靖崑趴下给王楚钦让位](https://s.weibo.com//weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E8%B6%B4%E4%B8%8B%E7%BB%99%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AE%A9%E4%BD%8D%23&t=31&band_rank=2&Refer=top)
1. [我国多领域突破纪录](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E5%A4%9A%E9%A2%86%E5%9F%9F%E7%AA%81%E7%A0%B4%E7%BA%AA%E5%BD%95%23&t=31&band_rank=3&Refer=top)
1. [长大后才懂老师看我们的眼神](https://s.weibo.com//weibo?q=%23%E9%95%BF%E5%A4%A7%E5%90%8E%E6%89%8D%E6%87%82%E8%80%81%E5%B8%88%E7%9C%8B%E6%88%91%E4%BB%AC%E7%9A%84%E7%9C%BC%E7%A5%9E%23&t=31&band_rank=4&Refer=top)
1. [美国或对古巴进行特种突袭](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E6%88%96%E5%AF%B9%E5%8F%A4%E5%B7%B4%E8%BF%9B%E8%A1%8C%E7%89%B9%E7%A7%8D%E7%AA%81%E8%A2%AD%23&t=31&band_rank=5&Refer=top)
1. [曝内娱大部分明星都接不到剧本](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%86%85%E5%A8%B1%E5%A4%A7%E9%83%A8%E5%88%86%E6%98%8E%E6%98%9F%E9%83%BD%E6%8E%A5%E4%B8%8D%E5%88%B0%E5%89%A7%E6%9C%AC%23&t=31&band_rank=6&Refer=top)
1. [李宇春也是苹果充电线受害者](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%87%E6%98%A5%E4%B9%9F%E6%98%AF%E8%8B%B9%E6%9E%9C%E5%85%85%E7%94%B5%E7%BA%BF%E5%8F%97%E5%AE%B3%E8%80%85%23&t=31&band_rank=7&Refer=top)
1. [怪不得杨超越要上春晚了](https://s.weibo.com//weibo?q=%23%E6%80%AA%E4%B8%8D%E5%BE%97%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%A6%81%E4%B8%8A%E6%98%A5%E6%99%9A%E4%BA%86%23&t=31&band_rank=8&Refer=top)
1. [导演晒金晨王楚然团队朋友圈截图](https://s.weibo.com//weibo?q=%E5%AF%BC%E6%BC%94%E6%99%92%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%9B%A2%E9%98%9F%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%88%AA%E5%9B%BE&t=31&band_rank=9&Refer=top)
1. [我一会会会会会计的小李](https://s.weibo.com//weibo?q=%E6%88%91%E4%B8%80%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E4%BC%9A%E8%AE%A1%E7%9A%84%E5%B0%8F%E6%9D%8E&t=31&band_rank=10&Refer=top)
1. [蒙古国白灾黄羊跳围栏涌入内蒙](https://s.weibo.com//weibo?q=%E8%92%99%E5%8F%A4%E5%9B%BD%E7%99%BD%E7%81%BE%E9%BB%84%E7%BE%8A%E8%B7%B3%E5%9B%B4%E6%A0%8F%E6%B6%8C%E5%85%A5%E5%86%85%E8%92%99&t=31&band_rank=11&Refer=top)
1. [投降式睡觉的改善方式](https://s.weibo.com//weibo?q=%23%E6%8A%95%E9%99%8D%E5%BC%8F%E7%9D%A1%E8%A7%89%E7%9A%84%E6%94%B9%E5%96%84%E6%96%B9%E5%BC%8F%23&t=31&band_rank=12&Refer=top)
1. [纯稚 发卖](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A%20%E5%8F%91%E5%8D%96&t=31&band_rank=13&Refer=top)
1. [黄多多晒弟弟妹妹合照](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E6%99%92%E5%BC%9F%E5%BC%9F%E5%A6%B9%E5%A6%B9%E5%90%88%E7%85%A7%23&t=31&band_rank=14&Refer=top)
1. [诚C发文](https://s.weibo.com//weibo?q=%23%E8%AF%9AC%E5%8F%91%E6%96%87%23&t=31&band_rank=15&Refer=top)
1. [天霸刺激杯夺冠](https://s.weibo.com//weibo?q=%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A4%BA%E5%86%A0&t=31&band_rank=16&Refer=top)
1. [现售L3架构车无法OTA升级至L3](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%94%AEL3%E6%9E%B6%E6%9E%84%E8%BD%A6%E6%97%A0%E6%B3%95OTA%E5%8D%87%E7%BA%A7%E8%87%B3L3%23&t=31&band_rank=17&Refer=top)
1. [去过澳门的人嘴是真严啊](https://s.weibo.com//weibo?q=%E5%8E%BB%E8%BF%87%E6%BE%B3%E9%97%A8%E7%9A%84%E4%BA%BA%E5%98%B4%E6%98%AF%E7%9C%9F%E4%B8%A5%E5%95%8A&t=31&band_rank=18&Refer=top)
1. [有了AI后最大的受益人出现了](https://s.weibo.com//weibo?q=%E6%9C%89%E4%BA%86AI%E5%90%8E%E6%9C%80%E5%A4%A7%E7%9A%84%E5%8F%97%E7%9B%8A%E4%BA%BA%E5%87%BA%E7%8E%B0%E4%BA%86&t=31&band_rank=19&Refer=top)
1. [青稚冠军发言](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E5%86%A0%E5%86%9B%E5%8F%91%E8%A8%80%23&t=31&band_rank=20&Refer=top)
1. [如果一个妈妈小时候得到的爱很少](https://s.weibo.com//weibo?q=%23%E5%A6%82%E6%9E%9C%E4%B8%80%E4%B8%AA%E5%A6%88%E5%A6%88%E5%B0%8F%E6%97%B6%E5%80%99%E5%BE%97%E5%88%B0%E7%9A%84%E7%88%B1%E5%BE%88%E5%B0%91%23&t=31&band_rank=21&Refer=top)
1. [纯稚没有被发卖](https://s.weibo.com//weibo?q=%23%E7%BA%AF%E7%A8%9A%E6%B2%A1%E6%9C%89%E8%A2%AB%E5%8F%91%E5%8D%96%23&t=31&band_rank=22&Refer=top)
1. [朱志鑫的藏字还需要无限放大](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E7%9A%84%E8%97%8F%E5%AD%97%E8%BF%98%E9%9C%80%E8%A6%81%E6%97%A0%E9%99%90%E6%94%BE%E5%A4%A7%23&t=31&band_rank=23&Refer=top)
1. [孙怡喜欢的都长一个样子](https://s.weibo.com//weibo?q=%23%E5%AD%99%E6%80%A1%E5%96%9C%E6%AC%A2%E7%9A%84%E9%83%BD%E9%95%BF%E4%B8%80%E4%B8%AA%E6%A0%B7%E5%AD%90%23&t=31&band_rank=24&Refer=top)
1. [多地官宣不办跨年](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%9C%B0%E5%AE%98%E5%AE%A3%E4%B8%8D%E5%8A%9E%E8%B7%A8%E5%B9%B4%23&t=31&band_rank=25&Refer=top)
1. [王楚钦梁靖崑拿了7分](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%A2%81%E9%9D%96%E5%B4%91%E6%8B%BF%E4%BA%867%E5%88%86%23&t=31&band_rank=26&Refer=top)
1. [天霸冠军拍立得](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%86%A0%E5%86%9B%E6%8B%8D%E7%AB%8B%E5%BE%97%23&t=31&band_rank=27&Refer=top)
1. [马天宇 狠心](https://s.weibo.com//weibo?q=%E9%A9%AC%E5%A4%A9%E5%AE%87%20%E7%8B%A0%E5%BF%83&t=31&band_rank=28&Refer=top)
1. [税务总局回应个税APP更名](https://s.weibo.com//weibo?q=%23%E7%A8%8E%E5%8A%A1%E6%80%BB%E5%B1%80%E5%9B%9E%E5%BA%94%E4%B8%AA%E7%A8%8EAPP%E6%9B%B4%E5%90%8D%23&t=31&band_rank=29&Refer=top)
1. [任珠峰被查](https://s.weibo.com//weibo?q=%23%E4%BB%BB%E7%8F%A0%E5%B3%B0%E8%A2%AB%E6%9F%A5%23&t=31&band_rank=30&Refer=top)
1. [月亮](https://s.weibo.com//weibo?q=%E6%9C%88%E4%BA%AE&t=31&band_rank=31&Refer=top)
1. [比亚迪智能化发布会](https://s.weibo.com//weibo?q=%E6%AF%94%E4%BA%9A%E8%BF%AA%E6%99%BA%E8%83%BD%E5%8C%96%E5%8F%91%E5%B8%83%E4%BC%9A&t=31&band_rank=32&Refer=top)
1. [告别信 网红](https://s.weibo.com//weibo?q=%E5%91%8A%E5%88%AB%E4%BF%A1%20%E7%BD%91%E7%BA%A2&t=31&band_rank=33&Refer=top)
1. [青稚FMVP](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9AFMVP&t=31&band_rank=34&Refer=top)
1. [suk比赛途中右耳突然听不见声音](https://s.weibo.com//weibo?q=%23suk%E6%AF%94%E8%B5%9B%E9%80%94%E4%B8%AD%E5%8F%B3%E8%80%B3%E7%AA%81%E7%84%B6%E5%90%AC%E4%B8%8D%E8%A7%81%E5%A3%B0%E9%9F%B3%23&t=31&band_rank=35&Refer=top)
1. [舅妈问要不要买衣服我客气说不要](https://s.weibo.com//weibo?q=%E8%88%85%E5%A6%88%E9%97%AE%E8%A6%81%E4%B8%8D%E8%A6%81%E4%B9%B0%E8%A1%A3%E6%9C%8D%E6%88%91%E5%AE%A2%E6%B0%94%E8%AF%B4%E4%B8%8D%E8%A6%81&t=31&band_rank=36&Refer=top)
1. [天霸回应](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%9B%9E%E5%BA%94%23&t=31&band_rank=37&Refer=top)
1. [朱志鑫一看就是原图直出](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E4%B8%80%E7%9C%8B%E5%B0%B1%E6%98%AF%E5%8E%9F%E5%9B%BE%E7%9B%B4%E5%87%BA%23&t=31&band_rank=38&Refer=top)
1. [王楚钦颁奖典礼抱梁靖崑儿子合影](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A2%81%E5%A5%96%E5%85%B8%E7%A4%BC%E6%8A%B1%E6%A2%81%E9%9D%96%E5%B4%91%E5%84%BF%E5%AD%90%E5%90%88%E5%BD%B1%23&t=31&band_rank=39&Refer=top)
1. [XTNS出道预告](https://s.weibo.com//weibo?q=%23XTNS%E5%87%BA%E9%81%93%E9%A2%84%E5%91%8A%23&t=31&band_rank=40&Refer=top)
1. [杨超越春晚 小品](https://s.weibo.com//weibo?q=%E6%9D%A8%E8%B6%85%E8%B6%8A%E6%98%A5%E6%99%9A%20%E5%B0%8F%E5%93%81&t=31&band_rank=41&Refer=top)
1. [王楚钦摸林诗栋头](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%91%B8%E6%9E%97%E8%AF%97%E6%A0%8B%E5%A4%B4&t=31&band_rank=42&Refer=top)
1. [王楚钦说再次拿下冠军内心十分激动](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E5%86%8D%E6%AC%A1%E6%8B%BF%E4%B8%8B%E5%86%A0%E5%86%9B%E5%86%85%E5%BF%83%E5%8D%81%E5%88%86%E6%BF%80%E5%8A%A8%23&t=31&band_rank=43&Refer=top)
1. [长生 王昭君](https://s.weibo.com//weibo?q=%E9%95%BF%E7%94%9F%20%E7%8E%8B%E6%98%AD%E5%90%9B&t=31&band_rank=44&Refer=top)
1. [梁靖崑拿下对局儿子现场见证欢呼](https://s.weibo.com//weibo?q=%23%E6%A2%81%E9%9D%96%E5%B4%91%E6%8B%BF%E4%B8%8B%E5%AF%B9%E5%B1%80%E5%84%BF%E5%AD%90%E7%8E%B0%E5%9C%BA%E8%A7%81%E8%AF%81%E6%AC%A2%E5%91%BC%23&t=31&band_rank=45&Refer=top)
1. [林诗栋随上海地产获亚军](https://s.weibo.com//weibo?q=%23%E6%9E%97%E8%AF%97%E6%A0%8B%E9%9A%8F%E4%B8%8A%E6%B5%B7%E5%9C%B0%E4%BA%A7%E8%8E%B7%E4%BA%9A%E5%86%9B%23&t=31&band_rank=46&Refer=top)
1. [谭松韵说自己体重达到新低](https://s.weibo.com//weibo?q=%23%E8%B0%AD%E6%9D%BE%E9%9F%B5%E8%AF%B4%E8%87%AA%E5%B7%B1%E4%BD%93%E9%87%8D%E8%BE%BE%E5%88%B0%E6%96%B0%E4%BD%8E%23&t=31&band_rank=47&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=48&Refer=top)
1. [伞稚](https://s.weibo.com//weibo?q=%E4%BC%9E%E7%A8%9A&t=31&band_rank=49&Refer=top)
1. [天霸刺激杯夺冠发文](https://s.weibo.com//weibo?q=%23%E5%A4%A9%E9%9C%B8%E5%88%BA%E6%BF%80%E6%9D%AF%E5%A4%BA%E5%86%A0%E5%8F%91%E6%96%87%23&t=31&band_rank=50&Refer=top)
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
