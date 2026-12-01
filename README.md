# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-01 07:26:49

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
<!-- 最后更新时间 Mon Nov 30 2026 22:20:14 GMT+0800 (China Standard Time) -->

1. [印度为何对中巴航天合作有心理落差](https://so.toutiao.com/search?keyword=印度为何对中巴航天合作有心理落差)
1. [孙颖莎打出11比0笑了](https://so.toutiao.com/search?keyword=孙颖莎打出11比0笑了)
1. [“人工智能+交通运输”竞相创新](https://so.toutiao.com/search?keyword=“人工智能+交通运输”竞相创新)
1. [广东气温将逼近30℃](https://so.toutiao.com/search?keyword=广东气温将逼近30℃)
1. [捡14万戒指女生拿到剩余5000酬金](https://so.toutiao.com/search?keyword=捡14万戒指女生拿到剩余5000酬金)
1. [外交部介绍金正恩访华安排](https://so.toutiao.com/search?keyword=外交部介绍金正恩访华安排)
1. [香港航天员太空出差189天回家](https://so.toutiao.com/search?keyword=香港航天员太空出差189天回家)
1. [部分腿式机器人相关物项出口受管制](https://so.toutiao.com/search?keyword=部分腿式机器人相关物项出口受管制)
1. [大摩：A股维稳信号史无前例](https://so.toutiao.com/search?keyword=大摩：A股维稳信号史无前例)
1. [A股再现0跌停](https://so.toutiao.com/search?keyword=A股再现0跌停)
1. [北京海淀守护一老一小网上冲浪](https://so.toutiao.com/search?keyword=北京海淀守护一老一小网上冲浪)
1. [王力宏李靓蕾为离婚官司出庭](https://so.toutiao.com/search?keyword=王力宏李靓蕾为离婚官司出庭)
1. [A股这波“V”能站住吗](https://so.toutiao.com/search?keyword=A股这波“V”能站住吗)
1. [航天员出舱为何要坐椅子](https://so.toutiao.com/search?keyword=航天员出舱为何要坐椅子)
1. [普京听到毛主席名言会心一笑](https://so.toutiao.com/search?keyword=普京听到毛主席名言会心一笑)
1. [国际油价或迎6月来首次月度下跌](https://so.toutiao.com/search?keyword=国际油价或迎6月来首次月度下跌)
1. [乌军能彻底摧毁克里米亚大桥吗](https://so.toutiao.com/search?keyword=乌军能彻底摧毁克里米亚大桥吗)
1. [A股放量大涨](https://so.toutiao.com/search?keyword=A股放量大涨)
1. [曝杜海涛沈梦辰没办婚礼的原因](https://so.toutiao.com/search?keyword=曝杜海涛沈梦辰没办婚礼的原因)
1. [亲友彻夜看直播守护张志远返航](https://so.toutiao.com/search?keyword=亲友彻夜看直播守护张志远返航)
1. [胖东来门前挤满00后学徒](https://so.toutiao.com/search?keyword=胖东来门前挤满00后学徒)
1. [外交部：台湾没有什么“总统选举”](https://so.toutiao.com/search?keyword=外交部：台湾没有什么“总统选举”)
1. [学者：大西洋两岸的政治风向在变](https://so.toutiao.com/search?keyword=学者：大西洋两岸的政治风向在变)
1. [今年是暖冬 前冬冷后冬暖](https://so.toutiao.com/search?keyword=今年是暖冬%20前冬冷后冬暖)
1. [重庆气温上演“一天过两季”](https://so.toutiao.com/search?keyword=重庆气温上演“一天过两季”)
1. [入冬后带状疱疹进入高发期](https://so.toutiao.com/search?keyword=入冬后带状疱疹进入高发期)
1. [田间问诊助农户应对超强厄尔尼诺](https://so.toutiao.com/search?keyword=田间问诊助农户应对超强厄尔尼诺)
1. [尾盘主力资金盯上6股](https://so.toutiao.com/search?keyword=尾盘主力资金盯上6股)
1. [一元人民币上的贵州女子已66岁](https://so.toutiao.com/search?keyword=一元人民币上的贵州女子已66岁)
1. [专家：西班牙吸引外资大方向不会变](https://so.toutiao.com/search?keyword=专家：西班牙吸引外资大方向不会变)
1. [大摩：美股调整已结束](https://so.toutiao.com/search?keyword=大摩：美股调整已结束)
1. [河南14家企业上榜中国500强](https://so.toutiao.com/search?keyword=河南14家企业上榜中国500强)
1. [机构：A股政策底已明确](https://so.toutiao.com/search?keyword=机构：A股政策底已明确)
1. [A股11月收官](https://so.toutiao.com/search?keyword=A股11月收官)
1. [美股盘前半导体、存储芯片股走高](https://so.toutiao.com/search?keyword=美股盘前半导体、存储芯片股走高)
1. [有望执掌西班牙的费霍是谁](https://so.toutiao.com/search?keyword=有望执掌西班牙的费霍是谁)
1. [稳市的国家队都买了啥](https://so.toutiao.com/search?keyword=稳市的国家队都买了啥)
1. [王楚钦王曼昱孙颖莎入选体坛榜样候选](https://so.toutiao.com/search?keyword=王楚钦王曼昱孙颖莎入选体坛榜样候选)
1. [中国台湾网红“馆长”入驻头条](https://so.toutiao.com/search?keyword=中国台湾网红“馆长”入驻头条)
1. [小伙不抽烟不喝酒无肝炎查出肝癌](https://so.toutiao.com/search?keyword=小伙不抽烟不喝酒无肝炎查出肝癌)
1. [中国男篮1分憾负黎巴嫩意味着什么](https://so.toutiao.com/search?keyword=中国男篮1分憾负黎巴嫩意味着什么)
1. [金正恩观摩示威飞行 女儿金主爱随行](https://so.toutiao.com/search?keyword=金正恩观摩示威飞行%20女儿金主爱随行)
1. [唐毅当选内蒙古自治区党委常委](https://so.toutiao.com/search?keyword=唐毅当选内蒙古自治区党委常委)
1. [相比巴大米巴航天员更爱吃中国米饭](https://so.toutiao.com/search?keyword=相比巴大米巴航天员更爱吃中国米饭)
1. [国际乒联混团世界杯带火成都体育消费](https://so.toutiao.com/search?keyword=国际乒联混团世界杯带火成都体育消费)
1. [越南1万亿美元出口盘子是怎么来的](https://so.toutiao.com/search?keyword=越南1万亿美元出口盘子是怎么来的)
1. [一觉醒来3名航天员回地球了](https://so.toutiao.com/search?keyword=一觉醒来3名航天员回地球了)
1. [混团世界杯3支球队已被淘汰](https://so.toutiao.com/search?keyword=混团世界杯3支球队已被淘汰)
1. [魏建军呼吁保持4年一换代的健康节奏](https://so.toutiao.com/search?keyword=魏建军呼吁保持4年一换代的健康节奏)
1. [霍家三“儿媳”3种国籍](https://so.toutiao.com/search?keyword=霍家三“儿媳”3种国籍)
1. [巴航天员出舱自己拉上拉链保暖](https://so.toutiao.com/search?keyword=巴航天员出舱自己拉上拉链保暖)
1. [蓄势聚能阔步行](https://so.toutiao.com/search?keyword=蓄势聚能阔步行)
1. [中国男篮致歉](https://so.toutiao.com/search?keyword=中国男篮致歉)
1. [专家：日中永不再战之碑最该立在东京](https://so.toutiao.com/search?keyword=专家：日中永不再战之碑最该立在东京)
1. [特朗普说桑切斯败选太棒了](https://so.toutiao.com/search?keyword=特朗普说桑切斯败选太棒了)
1. [黎家盈用粤语说“我返来喇”](https://so.toutiao.com/search?keyword=黎家盈用粤语说“我返来喇”)
1. [日本前首相为日本侵略历史道歉](https://so.toutiao.com/search?keyword=日本前首相为日本侵略历史道歉)
1. [西班牙首相桑切斯承认败选](https://so.toutiao.com/search?keyword=西班牙首相桑切斯承认败选)
1. [谣言扰人心 正道定前程](https://so.toutiao.com/search?keyword=谣言扰人心%20正道定前程)
1. [神23返回时的火流星有多震撼](https://so.toutiao.com/search?keyword=神23返回时的火流星有多震撼)
1. [中国游客为什么越来越喜欢去俄罗斯](https://so.toutiao.com/search?keyword=中国游客为什么越来越喜欢去俄罗斯)
1. [美国家长骑中国产三蹦子接孩子放学](https://so.toutiao.com/search?keyword=美国家长骑中国产三蹦子接孩子放学)
1. [李家超祝贺神二十三任务圆满成功](https://so.toutiao.com/search?keyword=李家超祝贺神二十三任务圆满成功)
1. [巴基斯坦出兵沙特释放什么信号](https://so.toutiao.com/search?keyword=巴基斯坦出兵沙特释放什么信号)
1. [中国女足小将西班牙杯赛夺冠](https://so.toutiao.com/search?keyword=中国女足小将西班牙杯赛夺冠)
1. [神二十三航天员返回地球意味着什么](https://so.toutiao.com/search?keyword=神二十三航天员返回地球意味着什么)
1. [安徽局地气温将直冲30℃](https://so.toutiao.com/search?keyword=安徽局地气温将直冲30℃)
1. [郑丽文难题加身如何谷底翻盘](https://so.toutiao.com/search?keyword=郑丽文难题加身如何谷底翻盘)
1. [神舟二十三号3圈快速返回有何意义](https://so.toutiao.com/search?keyword=神舟二十三号3圈快速返回有何意义)
1. [王楚钦孙颖莎时隔60多天再度搭档出战](https://so.toutiao.com/search?keyword=王楚钦孙颖莎时隔60多天再度搭档出战)
1. [金正恩将访华](https://so.toutiao.com/search?keyword=金正恩将访华)
1. [三名航天员返回后首餐吃什么](https://so.toutiao.com/search?keyword=三名航天员返回后首餐吃什么)
1. [杨鸣：男篮命运已不全由自己掌握](https://so.toutiao.com/search?keyword=杨鸣：男篮命运已不全由自己掌握)
1. [医生：早上可以不刷牙直接吃早餐](https://so.toutiao.com/search?keyword=医生：早上可以不刷牙直接吃早餐)
1. [张志远出舱揭晓神秘礼物](https://so.toutiao.com/search?keyword=张志远出舱揭晓神秘礼物)
1. [郭士强：我对输球负全部责任](https://so.toutiao.com/search?keyword=郭士强：我对输球负全部责任)
1. [南方多地将挑战12月最暖纪录](https://so.toutiao.com/search?keyword=南方多地将挑战12月最暖纪录)
1. [外籍航天员称他的心留在了天宫](https://so.toutiao.com/search?keyword=外籍航天员称他的心留在了天宫)
1. [天宫特产对后续科研有何意义](https://so.toutiao.com/search?keyword=天宫特产对后续科研有何意义)
1. [媒体人：中国男篮已无容错空间](https://so.toutiao.com/search?keyword=媒体人：中国男篮已无容错空间)
1. [鹳雀楼景区为航天员及家属终身免票](https://so.toutiao.com/search?keyword=鹳雀楼景区为航天员及家属终身免票)
1. [湖南新化就央视曝光问题成立调查组](https://so.toutiao.com/search?keyword=湖南新化就央视曝光问题成立调查组)
1. [中国男篮世界杯预选赛不敌黎巴嫩队](https://so.toutiao.com/search?keyword=中国男篮世界杯预选赛不敌黎巴嫩队)
1. [神舟二十三号着陆航天员经历了什么](https://so.toutiao.com/search?keyword=神舟二十三号着陆航天员经历了什么)
1. [华为为何自研HBM](https://so.toutiao.com/search?keyword=华为为何自研HBM)
1. [台媒体人说戴立安是民进党用过的纸巾](https://so.toutiao.com/search?keyword=台媒体人说戴立安是民进党用过的纸巾)
1. [专家：国考要选的是“懂国情的人”](https://so.toutiao.com/search?keyword=专家：国考要选的是“懂国情的人”)
1. [王旭任天津市委副书记](https://so.toutiao.com/search?keyword=王旭任天津市委副书记)
1. [机器人万亿大市场要来了](https://so.toutiao.com/search?keyword=机器人万亿大市场要来了)
1. [银行理财大面积回撤 网友集中晒惨](https://so.toutiao.com/search?keyword=银行理财大面积回撤%20网友集中晒惨)
1. [内蒙古黑龙江等地有中到大雪](https://so.toutiao.com/search?keyword=内蒙古黑龙江等地有中到大雪)
1. [混团世界杯国乒的“必争之地”](https://so.toutiao.com/search?keyword=混团世界杯国乒的“必争之地”)
1. [张国华不再担任河北省委常委](https://so.toutiao.com/search?keyword=张国华不再担任河北省委常委)
1. [马斯克旗下SpaceX传出多则大消息](https://so.toutiao.com/search?keyword=马斯克旗下SpaceX传出多则大消息)
1. [商业航天有哪些看点](https://so.toutiao.com/search?keyword=商业航天有哪些看点)
1. [开拓者112比109逆转鹈鹕](https://so.toutiao.com/search?keyword=开拓者112比109逆转鹈鹕)
1. [英锦赛30日赛程：丁俊晖迎战卡特](https://so.toutiao.com/search?keyword=英锦赛30日赛程：丁俊晖迎战卡特)
1. [公考考生为挤掉对手虚假报名700多次](https://so.toutiao.com/search?keyword=公考考生为挤掉对手虚假报名700多次)
1. [外媒关注中国经济持续向好积极信号](https://so.toutiao.com/search?keyword=外媒关注中国经济持续向好积极信号)
1. [李在明登山时鞋底突然开裂脱落](https://so.toutiao.com/search?keyword=李在明登山时鞋底突然开裂脱落)
1. [国常会明确稳市“子弹不限量”](https://so.toutiao.com/search?keyword=国常会明确稳市“子弹不限量”)
1. [巴基斯坦航天员返回后会做什么](https://so.toutiao.com/search?keyword=巴基斯坦航天员返回后会做什么)
1. [意大利总理怼泽连斯基：我受够了](https://so.toutiao.com/search?keyword=意大利总理怼泽连斯基：我受够了)
1. [河南一饮水工程成糊涂账](https://so.toutiao.com/search?keyword=河南一饮水工程成糊涂账)
1. [日媒民调：高市内阁不支持率创新高](https://so.toutiao.com/search?keyword=日媒民调：高市内阁不支持率创新高)
1. [《慌啥子嘛》歌红了争议也多了](https://so.toutiao.com/search?keyword=《慌啥子嘛》歌红了争议也多了)
1. [新教材错字连篇？官方辟谣](https://so.toutiao.com/search?keyword=新教材错字连篇？官方辟谣)
1. [出演《忠犬八公》的狗狗大黄去世](https://so.toutiao.com/search?keyword=出演《忠犬八公》的狗狗大黄去世)
1. [秦皇岛市委书记王曦当选河北省委常委](https://so.toutiao.com/search?keyword=秦皇岛市委书记王曦当选河北省委常委)
1. [国台办回应台湾“九合一”选举结果](https://so.toutiao.com/search?keyword=国台办回应台湾“九合一”选举结果)
1. [翁虹说前夫办婚礼净赚120万美金](https://so.toutiao.com/search?keyword=翁虹说前夫办婚礼净赚120万美金)
1. [塔克拉玛干沙漠7.38万亩沙地变良田](https://so.toutiao.com/search?keyword=塔克拉玛干沙漠7.38万亩沙地变良田)
1. [陕西大范围雨雪降温时间定了](https://so.toutiao.com/search?keyword=陕西大范围雨雪降温时间定了)
1. [被画进老版人民币的侗族女子亮相](https://so.toutiao.com/search?keyword=被画进老版人民币的侗族女子亮相)
1. [三明市市长陈岳峰当选福建省委常委](https://so.toutiao.com/search?keyword=三明市市长陈岳峰当选福建省委常委)
1. [三分钟快速干饭正在悄悄毁掉你的胃](https://so.toutiao.com/search?keyword=三分钟快速干饭正在悄悄毁掉你的胃)
1. [伊朗放开军事行动地理限制有何影响](https://so.toutiao.com/search?keyword=伊朗放开军事行动地理限制有何影响)
1. [男子醉驾上高速 代驾司机报警](https://so.toutiao.com/search?keyword=男子醉驾上高速%20代驾司机报警)
1. [人类是否已经进入技术奇点](https://so.toutiao.com/search?keyword=人类是否已经进入技术奇点)
1. [巴基斯坦宣布向沙特阿拉伯派遣部队](https://so.toutiao.com/search?keyword=巴基斯坦宣布向沙特阿拉伯派遣部队)
1. [全国高铁里程排名洗牌](https://so.toutiao.com/search?keyword=全国高铁里程排名洗牌)
1. [女子买保险发现两平台金额不一样](https://so.toutiao.com/search?keyword=女子买保险发现两平台金额不一样)
1. [人参果是水果里的优等生吗](https://so.toutiao.com/search?keyword=人参果是水果里的优等生吗)
1. [梁咏琪吴奇隆合唱《祝你一路顺风》](https://so.toutiao.com/search?keyword=梁咏琪吴奇隆合唱《祝你一路顺风》)
1. [特朗普女婿播客闯祸背后各方有何算计](https://so.toutiao.com/search?keyword=特朗普女婿播客闯祸背后各方有何算计)
1. [国乒8-1印度获两连胜](https://so.toutiao.com/search?keyword=国乒8-1印度获两连胜)
1. [油价回落电车就不值得买了吗](https://so.toutiao.com/search?keyword=油价回落电车就不值得买了吗)
1. [多地机关干部体验送外卖开网约车](https://so.toutiao.com/search?keyword=多地机关干部体验送外卖开网约车)
1. [沧州市委书记刘靖当选河北省委常委](https://so.toutiao.com/search?keyword=沧州市委书记刘靖当选河北省委常委)
1. [美高官为何纷纷搬入军营](https://so.toutiao.com/search?keyword=美高官为何纷纷搬入军营)
1. [邵永灵：乌克兰想当现代版欧洲宪兵](https://so.toutiao.com/search?keyword=邵永灵：乌克兰想当现代版欧洲宪兵)
1. [梅朗雄称没有人能在军事上击败中国](https://so.toutiao.com/search?keyword=梅朗雄称没有人能在军事上击败中国)
1. [霍启刚首次公开追求郭晶晶全过程](https://so.toutiao.com/search?keyword=霍启刚首次公开追求郭晶晶全过程)
1. [零跑D19成神舟二十三号搜救保障用车](https://so.toutiao.com/search?keyword=零跑D19成神舟二十三号搜救保障用车)
1. [湘潭市委书记胡贺波当选湖南省委常委](https://so.toutiao.com/search?keyword=湘潭市委书记胡贺波当选湖南省委常委)
1. [解放军驱离菲方飞机画面公布](https://so.toutiao.com/search?keyword=解放军驱离菲方飞机画面公布)
1. [缅甸天灯节烟花提前引爆至少16人烧伤](https://so.toutiao.com/search?keyword=缅甸天灯节烟花提前引爆至少16人烧伤)
1. [普洱市委书记李庆元当选云南省委常委](https://so.toutiao.com/search?keyword=普洱市委书记李庆元当选云南省委常委)
1. [韩国主播直播时iPhone Duo爆屏漏液](https://so.toutiao.com/search?keyword=韩国主播直播时iPhone%20Duo爆屏漏液)
1. [解放军位黄岩岛周边战备警巡](https://so.toutiao.com/search?keyword=解放军位黄岩岛周边战备警巡)
1. [个别地区民心饮水工程成摆设](https://so.toutiao.com/search?keyword=个别地区民心饮水工程成摆设)
1. [张明敏香港首办个人演唱会](https://so.toutiao.com/search?keyword=张明敏香港首办个人演唱会)
1. [苗延红不再担任福建省委常委](https://so.toutiao.com/search?keyword=苗延红不再担任福建省委常委)
1. [马斯克回怼《纽约时报》干涉外国内政](https://so.toutiao.com/search?keyword=马斯克回怼《纽约时报》干涉外国内政)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 01 2026 09:52:03 GMT+0800 (China Standard Time) -->

1. [巴基斯坦航天员天宫驻留5天](https://www.zhihu.com/search?q=%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E5%A4%A9%E5%AE%AB%E9%A9%BB%E7%95%995%E5%A4%A9)
1. [张雪给员工买茅台求大客户通道](https://www.zhihu.com/search?q=%E5%BC%A0%E9%9B%AA%E7%BB%99%E5%91%98%E5%B7%A5%E4%B9%B0%E8%8C%85%E5%8F%B0%E6%B1%82%E5%A4%A7%E5%AE%A2%E6%88%B7%E9%80%9A%E9%81%93)
1. [女子救命药被跑腿放电梯遭男子偷走](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E6%95%91%E5%91%BD%E8%8D%AF%E8%A2%AB%E8%B7%91%E8%85%BF%E6%94%BE%E7%94%B5%E6%A2%AF%E9%81%AD%E7%94%B7%E5%AD%90%E5%81%B7%E8%B5%B0)
1. [上海地铁](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E5%9C%B0%E9%93%81)
1. [瑞丽中缅跨国马拉松要求选手戴定位](https://www.zhihu.com/search?q=%E7%91%9E%E4%B8%BD%E4%B8%AD%E7%BC%85%E8%B7%A8%E5%9B%BD%E9%A9%AC%E6%8B%89%E6%9D%BE%E8%A6%81%E6%B1%82%E9%80%89%E6%89%8B%E6%88%B4%E5%AE%9A%E4%BD%8D)
1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [国资委要求央企坚决合并内卷板块](https://www.zhihu.com/search?q=%E5%9B%BD%E8%B5%84%E5%A7%94%E8%A6%81%E6%B1%82%E5%A4%AE%E4%BC%81%E5%9D%9A%E5%86%B3%E5%90%88%E5%B9%B6%E5%86%85%E5%8D%B7%E6%9D%BF%E5%9D%97)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [冯骥谈后AI时代最重要的问题](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E8%B0%88%E5%90%8EAI%E6%97%B6%E4%BB%A3%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E9%97%AE%E9%A2%98)
1. [34米人行道绿灯仅12秒致残疾人被撞身亡](https://www.zhihu.com/search?q=34%E7%B1%B3%E4%BA%BA%E8%A1%8C%E9%81%93%E7%BB%BF%E7%81%AF%E4%BB%8512%E7%A7%92%E8%87%B4%E6%AE%8B%E7%96%BE%E4%BA%BA%E8%A2%AB%E6%92%9E%E8%BA%AB%E4%BA%A1)
1. [达特茅斯暂停数学博士招生](https://www.zhihu.com/search?q=%E8%BE%BE%E7%89%B9%E8%8C%85%E6%96%AF%E6%9A%82%E5%81%9C%E6%95%B0%E5%AD%A6%E5%8D%9A%E5%A3%AB%E6%8B%9B%E7%94%9F)
1. [神舟二十三号返回舱成功着陆](https://www.zhihu.com/search?q=%E7%A5%9E%E8%88%9F%E4%BA%8C%E5%8D%81%E4%B8%89%E5%8F%B7%E8%BF%94%E5%9B%9E%E8%88%B1%E6%88%90%E5%8A%9F%E7%9D%80%E9%99%86)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Tue Dec 01 2026 07:26:49 GMT+0800 (China Standard Time) -->

1. [巴基斯坦航天员在「天宫」为何只待 5 天？他的任务定位是什么？](https://www.zhihu.com/question/2110771405088192500)
1. [几乎所有人都知道健身锻炼对身体好，为什么大多数人都坚持不下去呢？](https://www.zhihu.com/question/2088672422119609000)
1. [湖北一中学学生跨班凑单买演出服，用完集体退货，校方回应「非学校统一组织，是个人行为」，暴露了哪些问题？](https://www.zhihu.com/question/2110776308703684400)
1. [博主感慨香港餐饮冷清到令人唏嘘，直言现在澳门比香港餐饮做得好，这是香港餐饮普遍现状吗？破局点在哪？](https://www.zhihu.com/question/2110438963974334200)
1. [内塔尼亚胡放下第一大党优先原则，同意和埃森科特轮值总理，会给巴以局势和以色列对外政策带来哪些变化？](https://www.zhihu.com/question/2110298786153096400)
1. [曝 Diable 加入 BLG，是真的吗？你看好他和 BLG的化学反应吗？](https://www.zhihu.com/question/2110843469099016700)
1. [DeepSeek V4.1 Pro 的参数和能力会不会超过Kimi K3？甚至其它更牛的模型？](https://www.zhihu.com/question/2093374650101274400)
1. [如何看待明星刘仪伟最近声称重庆火锅的历史只有三十多年，都是现在的人编出来的传统？](https://www.zhihu.com/question/2110346684010124500)
1. [如何看待刘炽平称腾讯ai没有达到预期会降低开支，姚顺雨等ai程序员会被裁员/降薪吗？](https://www.zhihu.com/question/2107405929532737000)
1. [12月初全国多地将迎大回暖，湖北、湖南等地最高气温将超30℃，本轮回暖强度为何这么大？这正常吗？](https://www.zhihu.com/question/2110102151867454700)
1. [华为星芒O1 Pro首销三天激活量4700台，如何评价这款手机的市场表现，符合你的预期吗？](https://www.zhihu.com/question/2109980665508802600)
1. [法国正式陷入经济衰退，2026年第三季度GDP下降0.2%，主要原因是什么，有无复苏希望？](https://www.zhihu.com/question/2110024884151756000)
1. [如何看待电视剧《两京十五日》播出后，朱亚文版的朱瞻基火了？](https://www.zhihu.com/question/2109578734303037400)
1. [如何看待王楚钦赛后采访称运动员状态起伏很正常，在思想上出了些问题？你觉得他现在的状态有所好转吗？](https://www.zhihu.com/question/2110440602512744700)
1. [霍启山晒与娜然合影官宣恋情，对此你有哪些想说的？](https://www.zhihu.com/question/2110108915320841200)
1. [为什么大家不认可新水浒洗白？](https://www.zhihu.com/question/629150550)
1. [既然英伟达显卡这么贵，为啥大家不买AMD？](https://www.zhihu.com/question/2105640377566880300)
1. [「美国联合忠诚银行」倒闭，创特朗普上任以来最大银行出售案，发生了什么，其对美国金融系统有何影响？](https://www.zhihu.com/question/2110363168279220700)
1. [同事戴着能全天录音的AI眼镜来开会，你会介意吗？](https://www.zhihu.com/question/2100600481592644000)
1. [你跑步最远是多少？](https://www.zhihu.com/question/1993642585743455500)
1. [多年不联系同事突然问在不在怎么回？](https://www.zhihu.com/question/2109016142018879700)
1. [如果有领导问你上班是为了钱吗？应该怎么回答？](https://www.zhihu.com/question/1987923476296786700)
1. [小学孩子只做校内作业，要不要强行加额外练习？](https://www.zhihu.com/question/2042191427703158800)
1. [开服快两年了，如何评价现在的《无限暖暖》？好玩吗？](https://www.zhihu.com/question/2104181986709586400)
1. [如果提名一部最___的上海文学作品，你会挑选哪部作品「代表上海参赛」？](https://www.zhihu.com/question/2106741558875612200)
1. [豆腐你们平时怎么做好吃？](https://www.zhihu.com/question/1967544177773511000)
1. [如何评价崩坏星穹铁道4.7虚构叙事——虚事成理？](https://www.zhihu.com/question/2110628747128983800)
1. [中国男篮两连败，世预赛排名跌至小组第 5，出线难度有多大？](https://www.zhihu.com/question/2110646434391221800)
1. [不补课也不报兴趣班，却能次次考第一的孩子是怎么养成的？](https://www.zhihu.com/question/2108577805000766700)
1. [谁是真正导致蜀汉衰落的凶手？](https://www.zhihu.com/question/407339110)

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
<!-- 最后更新时间 Tue Dec 01 2026 10:34:32 GMT+0800 (China Standard Time) -->

1. [形成全社会尊法学法守法用法良好氛围](https://s.weibo.com//weibo?q=%23%E5%BD%A2%E6%88%90%E5%85%A8%E7%A4%BE%E4%BC%9A%E5%B0%8A%E6%B3%95%E5%AD%A6%E6%B3%95%E5%AE%88%E6%B3%95%E7%94%A8%E6%B3%95%E8%89%AF%E5%A5%BD%E6%B0%9B%E5%9B%B4%23&Refer=new_time)
1. [星光大赏 阵容](https://s.weibo.com//weibo?q=%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%20%E9%98%B5%E5%AE%B9&t=31&band_rank=1&Refer=top)
1. [曝追觅业务停摆近两月](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%BF%BD%E8%A7%85%E4%B8%9A%E5%8A%A1%E5%81%9C%E6%91%86%E8%BF%91%E4%B8%A4%E6%9C%88%23&t=31&band_rank=2&Refer=top)
1. [宪法点亮生活](https://s.weibo.com//weibo?q=%23%E5%AE%AA%E6%B3%95%E7%82%B9%E4%BA%AE%E7%94%9F%E6%B4%BB%23&t=31&band_rank=3&Refer=top)
1. [孩子没生殖器涉事医院已成被执行人](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E6%B6%89%E4%BA%8B%E5%8C%BB%E9%99%A2%E5%B7%B2%E6%88%90%E8%A2%AB%E6%89%A7%E8%A1%8C%E4%BA%BA%23&t=31&band_rank=4&Refer=top)
1. [suk道歉](https://s.weibo.com//weibo?q=%23suk%E9%81%93%E6%AD%89%23&t=31&band_rank=5&Refer=top)
1. [白小纯的嘉年华变成了公益基金](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9A%84%E5%98%89%E5%B9%B4%E5%8D%8E%E5%8F%98%E6%88%90%E4%BA%86%E5%85%AC%E7%9B%8A%E5%9F%BA%E9%87%91%23&t=31&band_rank=6&Refer=top)
1. [云初令定档](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%AE%9A%E6%A1%A3%23&t=31&band_rank=7&Refer=top)
1. [AI漫剧裁掉最会用AI的人](https://s.weibo.com//weibo?q=AI%E6%BC%AB%E5%89%A7%E8%A3%81%E6%8E%89%E6%9C%80%E4%BC%9A%E7%94%A8AI%E7%9A%84%E4%BA%BA&t=31&band_rank=8&Refer=top)
1. [迪卡侬回应男女同款不同价](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E5%8D%A1%E4%BE%AC%E5%9B%9E%E5%BA%94%E7%94%B7%E5%A5%B3%E5%90%8C%E6%AC%BE%E4%B8%8D%E5%90%8C%E4%BB%B7%23&t=31&band_rank=9&Refer=top)
1. [张本智和致敬樊振东引国乒机制热议](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C%E8%87%B4%E6%95%AC%E6%A8%8A%E6%8C%AF%E4%B8%9C%E5%BC%95%E5%9B%BD%E4%B9%92%E6%9C%BA%E5%88%B6%E7%83%AD%E8%AE%AE%23&t=31&band_rank=10&Refer=top)
1. [曝姚琛和女友聊天记录](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%A7%9A%E7%90%9B%E5%92%8C%E5%A5%B3%E5%8F%8B%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=11&Refer=top)
1. [曝王耀庆已离婚](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E7%8E%8B%E8%80%80%E5%BA%86%E5%B7%B2%E7%A6%BB%E5%A9%9A%23&t=31&band_rank=12&Refer=top)
1. [孩子没生殖器产检无异常母亲发声](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E4%BA%A7%E6%A3%80%E6%97%A0%E5%BC%82%E5%B8%B8%E6%AF%8D%E4%BA%B2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=13&Refer=top)
1. [小米汽车](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6&t=31&band_rank=14&Refer=top)
1. [上海地铁](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E5%9C%B0%E9%93%81&t=31&band_rank=15&Refer=top)
1. [厉娜的聊天记录](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E7%9A%84%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=16&Refer=top)
1. [于东来酒吧热舞风波澄清](https://s.weibo.com//weibo?q=%E4%BA%8E%E4%B8%9C%E6%9D%A5%E9%85%92%E5%90%A7%E7%83%AD%E8%88%9E%E9%A3%8E%E6%B3%A2%E6%BE%84%E6%B8%85&t=31&band_rank=17&Refer=top)
1. [老战友发文力挺许飞](https://s.weibo.com//weibo?q=%23%E8%80%81%E6%88%98%E5%8F%8B%E5%8F%91%E6%96%87%E5%8A%9B%E6%8C%BA%E8%AE%B8%E9%A3%9E%23&t=31&band_rank=18&Refer=top)
1. [金正恩乘专列离开平壤现场画面](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E4%B9%98%E4%B8%93%E5%88%97%E7%A6%BB%E5%BC%80%E5%B9%B3%E5%A3%A4%E7%8E%B0%E5%9C%BA%E7%94%BB%E9%9D%A2%23&t=31&band_rank=19&Refer=top)
1. [英伟达将在以色列部署超20万颗GPU](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%B0%86%E5%9C%A8%E4%BB%A5%E8%89%B2%E5%88%97%E9%83%A8%E7%BD%B2%E8%B6%8520%E4%B8%87%E9%A2%97GPU%23&t=31&band_rank=20&Refer=top)
1. [iPhone18全球首发9G内存](https://s.weibo.com//weibo?q=iPhone18%E5%85%A8%E7%90%83%E9%A6%96%E5%8F%919G%E5%86%85%E5%AD%98&t=31&band_rank=21&Refer=top)
1. [第一个被AI干掉的竟是演员行业](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E4%B8%AA%E8%A2%ABAI%E5%B9%B2%E6%8E%89%E7%9A%84%E7%AB%9F%E6%98%AF%E6%BC%94%E5%91%98%E8%A1%8C%E4%B8%9A&t=31&band_rank=22&Refer=top)
1. [白小纯回应爱心助学](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%9B%9E%E5%BA%94%E7%88%B1%E5%BF%83%E5%8A%A9%E5%AD%A6%23&t=31&band_rank=23&Refer=top)
1. [猪场夫妇被羁押获国家赔偿41万](https://s.weibo.com//weibo?q=%E7%8C%AA%E5%9C%BA%E5%A4%AB%E5%A6%87%E8%A2%AB%E7%BE%81%E6%8A%BC%E8%8E%B7%E5%9B%BD%E5%AE%B6%E8%B5%94%E5%81%BF41%E4%B8%87&t=31&band_rank=24&Refer=top)
1. [姚琛回应网传恋情](https://s.weibo.com//weibo?q=%23%E5%A7%9A%E7%90%9B%E5%9B%9E%E5%BA%94%E7%BD%91%E4%BC%A0%E6%81%8B%E6%83%85%23&t=31&band_rank=25&Refer=top)
1. [67岁孕妇产女7年后女儿已上小学](https://s.weibo.com//weibo?q=%2367%E5%B2%81%E5%AD%95%E5%A6%87%E4%BA%A7%E5%A5%B37%E5%B9%B4%E5%90%8E%E5%A5%B3%E5%84%BF%E5%B7%B2%E4%B8%8A%E5%B0%8F%E5%AD%A6%23&t=31&band_rank=26&Refer=top)
1. [有点理解演员为啥很容易因戏生情了](https://s.weibo.com//weibo?q=%23%E6%9C%89%E7%82%B9%E7%90%86%E8%A7%A3%E6%BC%94%E5%91%98%E4%B8%BA%E5%95%A5%E5%BE%88%E5%AE%B9%E6%98%93%E5%9B%A0%E6%88%8F%E7%94%9F%E6%83%85%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [hoshi因伤病退役](https://s.weibo.com//weibo?q=%23hoshi%E5%9B%A0%E4%BC%A4%E7%97%85%E9%80%80%E5%BD%B9%23&t=31&band_rank=28&Refer=top)
1. [越来越多人站厉娜了](https://s.weibo.com//weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E4%BA%BA%E7%AB%99%E5%8E%89%E5%A8%9C%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [官方通报12名师范生被口头解聘](https://s.weibo.com//weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A512%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E8%A2%AB%E5%8F%A3%E5%A4%B4%E8%A7%A3%E8%81%98%23&t=31&band_rank=30&Refer=top)
1. [汪海林说黄渤接不到戏也就你们信](https://s.weibo.com//weibo?q=%23%E6%B1%AA%E6%B5%B7%E6%9E%97%E8%AF%B4%E9%BB%84%E6%B8%A4%E6%8E%A5%E4%B8%8D%E5%88%B0%E6%88%8F%E4%B9%9F%E5%B0%B1%E4%BD%A0%E4%BB%AC%E4%BF%A1%23&t=31&band_rank=31&Refer=top)
1. [疑似王耀庆回应离婚传闻](https://s.weibo.com//weibo?q=%23%E7%96%91%E4%BC%BC%E7%8E%8B%E8%80%80%E5%BA%86%E5%9B%9E%E5%BA%94%E7%A6%BB%E5%A9%9A%E4%BC%A0%E9%97%BB%23&t=31&band_rank=32&Refer=top)
1. [林更新持股70却成特别出演](https://s.weibo.com//weibo?q=%E6%9E%97%E6%9B%B4%E6%96%B0%E6%8C%81%E8%82%A170%E5%8D%B4%E6%88%90%E7%89%B9%E5%88%AB%E5%87%BA%E6%BC%94&t=31&band_rank=33&Refer=top)
1. [黄仁勋被质询](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E8%A2%AB%E8%B4%A8%E8%AF%A2%23&t=31&band_rank=34&Refer=top)
1. [12名师范生入职三月等来一句不能聘](https://s.weibo.com//weibo?q=%2312%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E5%85%A5%E8%81%8C%E4%B8%89%E6%9C%88%E7%AD%89%E6%9D%A5%E4%B8%80%E5%8F%A5%E4%B8%8D%E8%83%BD%E8%81%98%23&t=31&band_rank=35&Refer=top)
1. [李靓蕾王力宏育有2女1子](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9D%93%E8%95%BE%E7%8E%8B%E5%8A%9B%E5%AE%8F%E8%82%B2%E6%9C%892%E5%A5%B31%E5%AD%90%23&t=31&band_rank=36&Refer=top)
1. [柳智敏身材舞台造型引热议](https://s.weibo.com//weibo?q=%E6%9F%B3%E6%99%BA%E6%95%8F%E8%BA%AB%E6%9D%90%E8%88%9E%E5%8F%B0%E9%80%A0%E5%9E%8B%E5%BC%95%E7%83%AD%E8%AE%AE&t=31&band_rank=37&Refer=top)
1. [金正恩启程访问中国](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%90%AF%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=38&Refer=top)
1. [支付宝藏着免费英语启蒙](https://s.weibo.com//weibo?q=%E6%94%AF%E4%BB%98%E5%AE%9D%E8%97%8F%E7%9D%80%E5%85%8D%E8%B4%B9%E8%8B%B1%E8%AF%AD%E5%90%AF%E8%92%99&t=31&band_rank=39&Refer=top)
1. [教育局回应12名师范生被口头解聘](https://s.weibo.com//weibo?q=%23%E6%95%99%E8%82%B2%E5%B1%80%E5%9B%9E%E5%BA%9412%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E8%A2%AB%E5%8F%A3%E5%A4%B4%E8%A7%A3%E8%81%98%23&t=31&band_rank=40&Refer=top)
1. [谢娜 你们不要再挑拨离间了](https://s.weibo.com//weibo?q=%E8%B0%A2%E5%A8%9C%20%E4%BD%A0%E4%BB%AC%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8C%91%E6%8B%A8%E7%A6%BB%E9%97%B4%E4%BA%86&t=31&band_rank=41&Refer=top)
1. [云初令](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4&t=31&band_rank=42&Refer=top)
1. [赵丽颖复工登央媒封面](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%A4%8D%E5%B7%A5%E7%99%BB%E5%A4%AE%E5%AA%92%E5%B0%81%E9%9D%A2&t=31&band_rank=43&Refer=top)
1. [75岁的天赐爸爸称争取活到110岁](https://s.weibo.com//weibo?q=%2375%E5%B2%81%E7%9A%84%E5%A4%A9%E8%B5%90%E7%88%B8%E7%88%B8%E7%A7%B0%E4%BA%89%E5%8F%96%E6%B4%BB%E5%88%B0110%E5%B2%81%23&t=31&band_rank=44&Refer=top)
1. [追觅MOVA商城停服](https://s.weibo.com//weibo?q=%E8%BF%BD%E8%A7%85MOVA%E5%95%86%E5%9F%8E%E5%81%9C%E6%9C%8D&t=31&band_rank=45&Refer=top)
1. [11月小米汽车交付量](https://s.weibo.com//weibo?q=%2311%E6%9C%88%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6%E4%BA%A4%E4%BB%98%E9%87%8F%23&t=31&band_rank=46&Refer=top)
1. [王虹菲尔兹奖后再获索菲热尔曼奖](https://s.weibo.com//weibo?q=%E7%8E%8B%E8%99%B9%E8%8F%B2%E5%B0%94%E5%85%B9%E5%A5%96%E5%90%8E%E5%86%8D%E8%8E%B7%E7%B4%A2%E8%8F%B2%E7%83%AD%E5%B0%94%E6%9B%BC%E5%A5%96&t=31&band_rank=47&Refer=top)
1. [王力宏李靓蕾离场方式](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%8A%9B%E5%AE%8F%E6%9D%8E%E9%9D%93%E8%95%BE%E7%A6%BB%E5%9C%BA%E6%96%B9%E5%BC%8F&t=31&band_rank=48&Refer=top)
1. [小米18Fold涨价了](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B318Fold%E6%B6%A8%E4%BB%B7%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [导演说朱瞻基除了成毅还能是谁](https://s.weibo.com//weibo?q=%23%E5%AF%BC%E6%BC%94%E8%AF%B4%E6%9C%B1%E7%9E%BB%E5%9F%BA%E9%99%A4%E4%BA%86%E6%88%90%E6%AF%85%E8%BF%98%E8%83%BD%E6%98%AF%E8%B0%81%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
