# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-11-30 17:54:17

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
<!-- 最后更新时间 Mon Nov 30 2026 10:55:27 GMT+0800 (China Standard Time) -->

1. [一觉醒来3名航天员回地球了](https://so.toutiao.com/search?keyword=一觉醒来3名航天员回地球了)
1. [巴航天员出舱自己拉上拉链保暖](https://so.toutiao.com/search?keyword=巴航天员出舱自己拉上拉链保暖)
1. [蓄势聚能阔步行](https://so.toutiao.com/search?keyword=蓄势聚能阔步行)
1. [中国男篮致歉](https://so.toutiao.com/search?keyword=中国男篮致歉)
1. [相比巴大米巴航天员更爱吃中国米饭](https://so.toutiao.com/search?keyword=相比巴大米巴航天员更爱吃中国米饭)
1. [专家：日中永不再战之碑最该立在东京](https://so.toutiao.com/search?keyword=专家：日中永不再战之碑最该立在东京)
1. [特朗普说桑切斯败选太棒了](https://so.toutiao.com/search?keyword=特朗普说桑切斯败选太棒了)
1. [黎家盈用粤语说“我返来喇”](https://so.toutiao.com/search?keyword=黎家盈用粤语说“我返来喇”)
1. [日本前首相为日本侵略历史道歉](https://so.toutiao.com/search?keyword=日本前首相为日本侵略历史道歉)
1. [西班牙首相桑切斯承认败选](https://so.toutiao.com/search?keyword=西班牙首相桑切斯承认败选)
1. [谣言扰人心 正道定前程](https://so.toutiao.com/search?keyword=谣言扰人心%20正道定前程)
1. [霍家三“儿媳”3种国籍](https://so.toutiao.com/search?keyword=霍家三“儿媳”3种国籍)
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
<!-- 最后更新时间 Mon Nov 30 2026 19:30:15 GMT+0800 (China Standard Time) -->

1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [曝徐嘉余王冰冰已结婚两年](https://www.zhihu.com/search?q=%E6%9B%9D%E5%BE%90%E5%98%89%E4%BD%99%E7%8E%8B%E5%86%B0%E5%86%B0%E5%B7%B2%E7%BB%93%E5%A9%9A%E4%B8%A4%E5%B9%B4)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [国资委要求央企坚决合并内卷板块](https://www.zhihu.com/search?q=%E5%9B%BD%E8%B5%84%E5%A7%94%E8%A6%81%E6%B1%82%E5%A4%AE%E4%BC%81%E5%9D%9A%E5%86%B3%E5%90%88%E5%B9%B6%E5%86%85%E5%8D%B7%E6%9D%BF%E5%9D%97)
1. [34米人行道绿灯仅12秒致残疾人被撞身亡](https://www.zhihu.com/search?q=34%E7%B1%B3%E4%BA%BA%E8%A1%8C%E9%81%93%E7%BB%BF%E7%81%AF%E4%BB%8512%E7%A7%92%E8%87%B4%E6%AE%8B%E7%96%BE%E4%BA%BA%E8%A2%AB%E6%92%9E%E8%BA%AB%E4%BA%A1)
1. [2027国考](https://www.zhihu.com/search?q=2027%E5%9B%BD%E8%80%83)
1. [冯骥谈后AI时代最重要的问题](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E8%B0%88%E5%90%8EAI%E6%97%B6%E4%BB%A3%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E9%97%AE%E9%A2%98)
1. [达特茅斯暂停数学博士招生](https://www.zhihu.com/search?q=%E8%BE%BE%E7%89%B9%E8%8C%85%E6%96%AF%E6%9A%82%E5%81%9C%E6%95%B0%E5%AD%A6%E5%8D%9A%E5%A3%AB%E6%8B%9B%E7%94%9F)
1. [塔利班要求以昵称取代女性本名](https://www.zhihu.com/search?q=%E5%A1%94%E5%88%A9%E7%8F%AD%E8%A6%81%E6%B1%82%E4%BB%A5%E6%98%B5%E7%A7%B0%E5%8F%96%E4%BB%A3%E5%A5%B3%E6%80%A7%E6%9C%AC%E5%90%8D)
1. [中国男篮不敌黎巴嫩](https://www.zhihu.com/search?q=%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E4%B8%8D%E6%95%8C%E9%BB%8E%E5%B7%B4%E5%AB%A9)
1. [梅朗雄称没人能在军事上击败中国](https://www.zhihu.com/search?q=%E6%A2%85%E6%9C%97%E9%9B%84%E7%A7%B0%E6%B2%A1%E4%BA%BA%E8%83%BD%E5%9C%A8%E5%86%9B%E4%BA%8B%E4%B8%8A%E5%87%BB%E8%B4%A5%E4%B8%AD%E5%9B%BD)
1. [神舟二十三号返回舱成功着陆](https://www.zhihu.com/search?q=%E7%A5%9E%E8%88%9F%E4%BA%8C%E5%8D%81%E4%B8%89%E5%8F%B7%E8%BF%94%E5%9B%9E%E8%88%B1%E6%88%90%E5%8A%9F%E7%9D%80%E9%99%86)
1. [台湾地区九合一选举](https://www.zhihu.com/search?q=%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E4%B9%9D%E5%90%88%E4%B8%80%E9%80%89%E4%B8%BE)
1. [Deepseek被曝隐私安全问题](https://www.zhihu.com/search?q=Deepseek%E8%A2%AB%E6%9B%9D%E9%9A%90%E7%A7%81%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98)
1. [商务部称机关单位带头过紧日子](https://www.zhihu.com/search?q=%E5%95%86%E5%8A%A1%E9%83%A8%E7%A7%B0%E6%9C%BA%E5%85%B3%E5%8D%95%E4%BD%8D%E5%B8%A6%E5%A4%B4%E8%BF%87%E7%B4%A7%E6%97%A5%E5%AD%90)
1. [央行取消贷款罚息利率上下限](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A1%8C%E5%8F%96%E6%B6%88%E8%B4%B7%E6%AC%BE%E7%BD%9A%E6%81%AF%E5%88%A9%E7%8E%87%E4%B8%8A%E4%B8%8B%E9%99%90)
1. [50多人摘走果农数百斤蜜桔仅留10元](https://www.zhihu.com/search?q=50%E5%A4%9A%E4%BA%BA%E6%91%98%E8%B5%B0%E6%9E%9C%E5%86%9C%E6%95%B0%E7%99%BE%E6%96%A4%E8%9C%9C%E6%A1%94%E4%BB%85%E7%95%9910%E5%85%83)
1. [小米汽车利润突然掉头](https://www.zhihu.com/search?q=%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6%E5%88%A9%E6%B6%A6%E7%AA%81%E7%84%B6%E6%8E%89%E5%A4%B4)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Nov 30 2026 17:54:17 GMT+0800 (China Standard Time) -->

1. [阿斯麦 CEO 提出对华出售老一代设备保代差延缓中国自研，这一逻辑站得住脚吗？](https://www.zhihu.com/question/2110045059974426600)
1. [怎么看搜狐张朝阳再表示「有点庆幸搜狐没做大模型，这个钱是烧不完的」？对搜狐而言不入局大模型是好选择吗？](https://www.zhihu.com/question/2110361214081618200)
1. [长崎核爆资料馆启动把南京大屠杀改称「南京事件」，如何看待这一举动？](https://www.zhihu.com/question/2110050858050311400)
1. [如何评价问界M9疑似使用圆线电机惹争议，而几万元比亚迪海鸥已经用上扁线，圆线和扁线两者有什么区别？](https://www.zhihu.com/question/2109236976251622000)
1. [网传 RSA 已被 OpenAI 与 Anthropic 攻破，该传闻可信度如何？](https://www.zhihu.com/question/2109395585832858400)
1. [韩国主播展开iPhoneDuo时手机当场爆屏，问题出在哪里？苹果是否有必要主动召回或更换问题批次手机？](https://www.zhihu.com/question/2110293899809920000)
1. [12月初全国多地将迎大回暖，湖北、湖南等地最高气温将超30℃，本轮回暖强度为何这么大？这正常吗？](https://www.zhihu.com/question/2110102151867454700)
1. [国务院国资委要求央企对产能过剩低价竞争板块坚决合并精简，这类整合落地需重点关注哪些问题？](https://www.zhihu.com/question/2109674559091762700)
1. [为什么古人相信水银、明矾、硫磺等物质可以炼出长生不老药？](https://www.zhihu.com/question/314302015)
1. [为什么南方人喜欢开窗通风，即使是在最冷的冬天？](https://www.zhihu.com/question/68619237)
1. [如何看待电视剧《两京十五日》播出后，朱亚文版的朱瞻基火了？](https://www.zhihu.com/question/2109578734303037400)
1. [霍启山晒与娜然合影官宣恋情，对此你有哪些想说的？](https://www.zhihu.com/question/2110108915320841200)
1. [AI 是不是让大家智力平权了？](https://www.zhihu.com/question/2099445636198409200)
1. [‌河南洛宁投资2800万建饮水工程，完工却没水喝，湖南新化也有类似情况，两地成立调查组，具体情况如何？](https://www.zhihu.com/question/2110667449498428700)
1. [网友提出民间可移植《GTA6》，R 星可能取消官方 PC 版，该说法有依据吗？](https://www.zhihu.com/question/2109449033815279000)
1. [为什么赛博朋克2077的非洲成为了发达地区？](https://www.zhihu.com/question/2109757768488034800)
1. [「美国联合忠诚银行」倒闭，创特朗普上任以来最大银行出售案，发生了什么，其对美国金融系统有何影响？](https://www.zhihu.com/question/2110363168279220700)
1. [怎么看马斯克也透露，从多处听闻 RSA 2048 被 AI 攻破了，有什么影响？](https://www.zhihu.com/question/2110645751722386400)
1. [如何看待11月29日结束的西班牙大选，右翼联盟获半数以上席位？](https://www.zhihu.com/question/2110654491099919600)
1. [状元为什么非要挤翰林院啊？](https://www.zhihu.com/question/8518187985)
1. [如何看待东北地区“咒语流歌词”兴起和网上的“弗雷尔卓德TV”？](https://www.zhihu.com/question/2106678562942211800)
1. [法国正式陷入经济衰退，2026年第三季度GDP下降0.2%，主要原因是什么，有无复苏希望？](https://www.zhihu.com/question/2110024884151756000)
1. [AI攻陷黎曼猜想后，作为理论物理或者计算物理领域的研究者，我们的科研范式会有多大变化？](https://www.zhihu.com/question/2108213053598741000)
1. [既然英伟达显卡这么贵，为啥大家不买AMD？](https://www.zhihu.com/question/2105640377566880300)
1. [跨过导师去请教其他老师指导论文是可以的吗？怎么平衡好这里的人际关系？](https://www.zhihu.com/question/2105458643671966200)
1. [如何看待哈塞特「Anthropic与OpenAI盈利丰厚，简直像在印钞票，与互联网泡沫不同」的观点？](https://www.zhihu.com/question/2110672477047056100)
1. [博主感慨香港餐饮冷清到令人唏嘘，直言现在澳门比香港餐饮做得好，这是香港餐饮普遍现状吗？破局点在哪？](https://www.zhihu.com/question/2110438963974334200)
1. [2627赛季NBA常规赛快船 103:105 勇士，如何评价这场比赛？](https://www.zhihu.com/question/2110670483989467400)
1. [如何评价《两京十五日》大结局？](https://www.zhihu.com/question/2110480369992427300)
1. [凡人修仙传动画202集观众满意吗？](https://www.zhihu.com/question/2108556373709550600)
1. [男篮世预赛，中国男篮加时 100-101 黎巴嫩男篮，李弘权30分，周琦21+15，如何评价本场比赛？](https://www.zhihu.com/question/2110493581592848400)
1. [如何评价刚播出的俄剧《斯大林》？](https://www.zhihu.com/question/2109645263338054400)
1. [34 米人行横道绿灯仅 12 秒致残疾人过街身亡，暴露了背后哪些问题？如何确定更合理的行人通行时间？](https://www.zhihu.com/question/2110294327440011800)
1. [大众汽车与工会薪资谈判仅持续2小时就宣告失败的根本原因是什么？](https://www.zhihu.com/question/2110074920109720300)
1. [董路称从监控录像发掘万项，共投入 5800 万在足球小将项目，民间青训该如何平衡投入与产出？](https://www.zhihu.com/question/2109463374316820000)
1. [马斯克喊话拿稳SpaceX股票，称SpaceX市值有望达到全球经济100万倍，如何看待这个天文估值？](https://www.zhihu.com/question/2110101769749636600)
1. [A股重要调整30日起实施，融资保证金比例下限从100%降低至80%，调整落地后将为市场带来哪些变量？](https://www.zhihu.com/question/2110398274209145300)
1. [国内影视行业持续面临「影视寒冬」，主要原因是什么？](https://www.zhihu.com/question/2087908973966116400)
1. [如何看待蔚来李斌称「速成车」标签是对中国智能电动汽车产业这么多年创新的污名化？这一争议的本质是什么？](https://www.zhihu.com/question/2109699944902926800)
1. [网传游泳运动员徐嘉余已经和王冰冰结婚两年，中国游泳协会称运动员个人生活应当得到尊重，对此你怎么看？](https://www.zhihu.com/question/2110002548840949500)
1. [如何评价《潜伏》里的谢若林？](https://www.zhihu.com/question/31000436)
1. [江苏人民医院一台人形仿真机器人被指吓人，网友称引发「恐怖谷效应」，你怎么看？机器人有必要这么仿真吗？](https://www.zhihu.com/question/2109645395240431900)
1. [胡兵称50岁后身高从 1 米 89 长到 1 米 92，为啥到了 50 岁还能长高？其他人也能做到吗？](https://www.zhihu.com/question/2109975774170014500)
1. [普通家庭，补课费一节课45分钟440元。孩子初一，英语满分140考了50分，要不要给她补课呢？](https://www.zhihu.com/question/2009985995186148400)
1. [如何评价乌克兰军队为孕妇设计专用作战服，并称「方便其迅速躲避无人机」？](https://www.zhihu.com/question/2110347863482017000)
1. [给表妹介绍工作，试用期被辞退，还有出路吗？](https://www.zhihu.com/question/2104592794912404500)
1. [为什么可复用火箭领域几乎只有中美在进取？](https://www.zhihu.com/question/2107099854426187500)
1. [广电要求电视不得插开机广告，小米海信海尔等电视仍有开机广告，小米回应可协助关闭，为何新规难以严格落实？](https://www.zhihu.com/question/2110093786025911300)
1. [有新生反映校医院普遍存在流程仓促、筛查流于形式等问题，高校校医院该怎么优化？](https://www.zhihu.com/question/2100908333041559600)
1. [日本拟调整「老人」定义，将老年人年龄标准从65岁调整为70岁或75岁，背后出于哪些考量？将带来啥影响？](https://www.zhihu.com/question/2110272615877011000)
1. [《两京十五日》中有哪些你觉得不合理的情节？](https://www.zhihu.com/question/2108875718805426400)
1. [央媒评梁靖崑加盟俄超方博去德甲，称我国乒乓运动员职业生涯路径延展出更多可能，你认同吗？](https://www.zhihu.com/question/2110053494895763500)
1. [如果每个人都会做好吃的美食，你会做哪一道菜呢？](https://www.zhihu.com/question/656783760)
1. [给孩子办隆重盛大的生日会，是仪式感拉满，留下温暖回忆？还是会养出攀比心，造成人情负担？怎么办好？](https://www.zhihu.com/question/2107898717558806300)
1. [你是从什么开始卸载抖音的？](https://www.zhihu.com/question/2109443817707419000)
1. [为什么许多科学家喜欢小提琴？](https://www.zhihu.com/question/307145793)
1. [南瓜能做出什么美食呢？](https://www.zhihu.com/question/11420232527)
1. [「老鼠钻进女老师裤子」被网友质疑为流量剧本，平台回应一经查实必从严处理，若属实发布者将承担哪些责任？](https://www.zhihu.com/question/2109593802969019600)
1. [在《大明王朝 1566》中，赵贞吉在殿前面圣说的都是套话，为什么嘉靖却没有怪罪他？](https://www.zhihu.com/question/1993281214887530800)
1. [AI解决了黎曼猜想，为什么室温超导还没被AI解决？](https://www.zhihu.com/question/2107816491156517600)
1. [肯德基为什么总想下架吮指原味鸡？](https://www.zhihu.com/question/40153529)
1. [美国常春藤名校达特茅斯暂停数学博士招生，是 AI 发展让纯数学失去研究价值了吗？](https://www.zhihu.com/question/2110298778951479600)
1. [韦东奕因攻克百年难题，荣获2025年度北京市杰出青年中关村奖，其相关数学研究成果含金量有多高？](https://www.zhihu.com/question/2107896674739810600)
1. [如何评价近期上映的电视剧《两京十五日》？](https://www.zhihu.com/question/2107816725492376600)
1. [Kimi 高级研发工程师唐飞虎宣称将离职，如何看待他的个人选择？](https://www.zhihu.com/question/2110068220581212700)
1. [如何评价Claude被发现会在机器学习相关任务中隐蔽执行破坏性操作？](https://www.zhihu.com/question/2109712117280593700)
1. [曝 Elk 加入 iG，真实性如何？Elk 为何选 iG 而非 BLG？](https://www.zhihu.com/question/2110349271945802000)
1. [如何评价 2027 年度国考申论的难度？你考得怎么样？](https://www.zhihu.com/question/2110364989173097700)
1. [如何评价 2027 年度国考行测的题型和难度？你考得怎么样？](https://www.zhihu.com/question/2110286641252104000)
1. [不少家长吐槽上学太耽误学习，让孩子只上半天学自行安排学习，会催生新的教育不公吗？](https://www.zhihu.com/question/2109635198744909800)
1. [如果从出生就不给婴儿提供情绪价值，长大之后会不会特别容易开心？](https://www.zhihu.com/question/2102394720513176300)
1. [现在导师和研究生之间的关系是不是普遍很紧张？自媒体上为什么这么多学生控诉压迫，老师吐槽学生的帖子？](https://www.zhihu.com/question/1947415706493777700)
1. [怎么看DeepSeek 将多个核心算子优化至华为昇腾 950 的硬件极限，这对国产算力意味着什么？](https://www.zhihu.com/question/2110027159284863200)
1. [明星收入真的有网上说那么高吗？](https://www.zhihu.com/question/450862813)
1. [新一代小米 SU7Ultra 完成工信部申报，三电机最大功率超 1100kW，该车型市场竞争力如何？](https://www.zhihu.com/question/2109079990218376000)
1. [如何评价《绝区零》休琪的立绘？](https://www.zhihu.com/question/2109965415006978300)
1. [三国时期东吴存在北伐成功的可能性吗？](https://www.zhihu.com/question/1935892795056457200)
1. [2627赛季NBA常规赛76 人 93:131 火箭，如何评价这场比赛？](https://www.zhihu.com/question/2110308186167195600)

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
<!-- 最后更新时间 Mon Nov 30 2026 10:01:31 GMT+0800 (China Standard Time) -->

1. [长征出发地的乡村振兴答卷](https://s.weibo.com//weibo?q=%23%E9%95%BF%E5%BE%81%E5%87%BA%E5%8F%91%E5%9C%B0%E7%9A%84%E4%B9%A1%E6%9D%91%E6%8C%AF%E5%85%B4%E7%AD%94%E5%8D%B7%23&Refer=new_time)
1. [今年是暖冬前冬冷后冬暖](https://s.weibo.com//weibo?q=%23%E4%BB%8A%E5%B9%B4%E6%98%AF%E6%9A%96%E5%86%AC%E5%89%8D%E5%86%AC%E5%86%B7%E5%90%8E%E5%86%AC%E6%9A%96%23&t=31&band_rank=1&Refer=top)
1. [巴基斯坦航天员出舱了](https://s.weibo.com//weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E5%87%BA%E8%88%B1%E4%BA%86%23&t=31&band_rank=2&Refer=top)
1. [服务消费上新解锁美好生活新体验](https://s.weibo.com//weibo?q=%23%E6%9C%8D%E5%8A%A1%E6%B6%88%E8%B4%B9%E4%B8%8A%E6%96%B0%E8%A7%A3%E9%94%81%E7%BE%8E%E5%A5%BD%E7%94%9F%E6%B4%BB%E6%96%B0%E4%BD%93%E9%AA%8C%23&t=31&band_rank=3&Refer=top)
1. [白小纯 青稚](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%20%E9%9D%92%E7%A8%9A&t=31&band_rank=4&Refer=top)
1. [金正恩将访华](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%B0%86%E8%AE%BF%E5%8D%8E%23&t=31&band_rank=5&Refer=top)
1. [马斯克怒不可遏](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E6%80%92%E4%B8%8D%E5%8F%AF%E9%81%8F%23&t=31&band_rank=6&Refer=top)
1. [成毅演技](https://s.weibo.com//weibo?q=%E6%88%90%E6%AF%85%E6%BC%94%E6%8A%80&t=31&band_rank=7&Refer=top)
1. [黄金涨破3700美元大关](https://s.weibo.com//weibo?q=%23%E9%BB%84%E9%87%91%E6%B6%A8%E7%A0%B43700%E7%BE%8E%E5%85%83%E5%A4%A7%E5%85%B3%23&t=31&band_rank=8&Refer=top)
1. [A股](https://s.weibo.com//weibo?q=A%E8%82%A1&t=31&band_rank=9&Refer=top)
1. [赵继伟回应中国男篮不敌黎巴嫩](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E7%BB%A7%E4%BC%9F%E5%9B%9E%E5%BA%94%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E4%B8%8D%E6%95%8C%E9%BB%8E%E5%B7%B4%E5%AB%A9%23&t=31&band_rank=10&Refer=top)
1. [女儿拒绝顺路看外公](https://s.weibo.com//weibo?q=%E5%A5%B3%E5%84%BF%E6%8B%92%E7%BB%9D%E9%A1%BA%E8%B7%AF%E7%9C%8B%E5%A4%96%E5%85%AC&t=31&band_rank=11&Refer=top)
1. [何洁说艺人赚钱并不多](https://s.weibo.com//weibo?q=%23%E4%BD%95%E6%B4%81%E8%AF%B4%E8%89%BA%E4%BA%BA%E8%B5%9A%E9%92%B1%E5%B9%B6%E4%B8%8D%E5%A4%9A%23&t=31&band_rank=12&Refer=top)
1. [段宜恩手写信宣布结婚](https://s.weibo.com//weibo?q=%E6%AE%B5%E5%AE%9C%E6%81%A9%E6%89%8B%E5%86%99%E4%BF%A1%E5%AE%A3%E5%B8%83%E7%BB%93%E5%A9%9A&t=31&band_rank=13&Refer=top)
1. [大叔谎称在跑车实际刷抖音](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%8F%94%E8%B0%8E%E7%A7%B0%E5%9C%A8%E8%B7%91%E8%BD%A6%E5%AE%9E%E9%99%85%E5%88%B7%E6%8A%96%E9%9F%B3&t=31&band_rank=14&Refer=top)
1. [娜然 霍启山](https://s.weibo.com//weibo?q=%E5%A8%9C%E7%84%B6%20%E9%9C%8D%E5%90%AF%E5%B1%B1&t=31&band_rank=15&Refer=top)
1. [黄金](https://s.weibo.com//weibo?q=%E9%BB%84%E9%87%91&t=31&band_rank=16&Refer=top)
1. [薛仁雅会不会太自然了点](https://s.weibo.com//weibo?q=%E8%96%9B%E4%BB%81%E9%9B%85%E4%BC%9A%E4%B8%8D%E4%BC%9A%E5%A4%AA%E8%87%AA%E7%84%B6%E4%BA%86%E7%82%B9&t=31&band_rank=17&Refer=top)
1. [蔡徐坤 那子异不就吃醋了吗](https://s.weibo.com//weibo?q=%E8%94%A1%E5%BE%90%E5%9D%A4%20%E9%82%A3%E5%AD%90%E5%BC%82%E4%B8%8D%E5%B0%B1%E5%90%83%E9%86%8B%E4%BA%86%E5%90%97&t=31&band_rank=18&Refer=top)
1. [中国男篮致歉](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E8%87%B4%E6%AD%89%23&t=31&band_rank=19&Refer=top)
1. [机器人万亿大市场要来了](https://s.weibo.com//weibo?q=%23%E6%9C%BA%E5%99%A8%E4%BA%BA%E4%B8%87%E4%BA%BF%E5%A4%A7%E5%B8%82%E5%9C%BA%E8%A6%81%E6%9D%A5%E4%BA%86%23&t=31&band_rank=20&Refer=top)
1. [厉娜和何洁谁在说谎](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E5%92%8C%E4%BD%95%E6%B4%81%E8%B0%81%E5%9C%A8%E8%AF%B4%E8%B0%8E&t=31&band_rank=21&Refer=top)
1. [长期喝白开水与长期喝茶的身体差别](https://s.weibo.com//weibo?q=%23%E9%95%BF%E6%9C%9F%E5%96%9D%E7%99%BD%E5%BC%80%E6%B0%B4%E4%B8%8E%E9%95%BF%E6%9C%9F%E5%96%9D%E8%8C%B6%E7%9A%84%E8%BA%AB%E4%BD%93%E5%B7%AE%E5%88%AB%23&t=31&band_rank=22&Refer=top)
1. [巴航天员出舱后自己拉上拉链保暖](https://s.weibo.com//weibo?q=%23%E5%B7%B4%E8%88%AA%E5%A4%A9%E5%91%98%E5%87%BA%E8%88%B1%E5%90%8E%E8%87%AA%E5%B7%B1%E6%8B%89%E4%B8%8A%E6%8B%89%E9%93%BE%E4%BF%9D%E6%9A%96%23&t=31&band_rank=23&Refer=top)
1. [王子璇也不敢保证每次卷出来一样吧](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E4%B9%9F%E4%B8%8D%E6%95%A2%E4%BF%9D%E8%AF%81%E6%AF%8F%E6%AC%A1%E5%8D%B7%E5%87%BA%E6%9D%A5%E4%B8%80%E6%A0%B7%E5%90%A7%23&t=31&band_rank=24&Refer=top)
1. [冬天洗澡早上洗还是晚上洗](https://s.weibo.com//weibo?q=%E5%86%AC%E5%A4%A9%E6%B4%97%E6%BE%A1%E6%97%A9%E4%B8%8A%E6%B4%97%E8%BF%98%E6%98%AF%E6%99%9A%E4%B8%8A%E6%B4%97&t=31&band_rank=25&Refer=top)
1. [巴铁航天员换船回地球](https://s.weibo.com//weibo?q=%23%E5%B7%B4%E9%93%81%E8%88%AA%E5%A4%A9%E5%91%98%E6%8D%A2%E8%88%B9%E5%9B%9E%E5%9C%B0%E7%90%83%23&t=31&band_rank=26&Refer=top)
1. [神23返回火流星轨迹太帅了](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E8%BF%94%E5%9B%9E%E7%81%AB%E6%B5%81%E6%98%9F%E8%BD%A8%E8%BF%B9%E5%A4%AA%E5%B8%85%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [苏群谈中国男篮不敌黎巴嫩](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E7%BE%A4%E8%B0%88%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AE%E4%B8%8D%E6%95%8C%E9%BB%8E%E5%B7%B4%E5%AB%A9%23&t=31&band_rank=28&Refer=top)
1. [柯淳首部男主长剧](https://s.weibo.com//weibo?q=%23%E6%9F%AF%E6%B7%B3%E9%A6%96%E9%83%A8%E7%94%B7%E4%B8%BB%E9%95%BF%E5%89%A7%23&t=31&band_rank=29&Refer=top)
1. [花2800万元建饮水工程却没水喝](https://s.weibo.com//weibo?q=%23%E8%8A%B12800%E4%B8%87%E5%85%83%E5%BB%BA%E9%A5%AE%E6%B0%B4%E5%B7%A5%E7%A8%8B%E5%8D%B4%E6%B2%A1%E6%B0%B4%E5%96%9D%23&t=31&band_rank=30&Refer=top)
1. [Lisa伴舞拍Lisa屁股](https://s.weibo.com//weibo?q=%23Lisa%E4%BC%B4%E8%88%9E%E6%8B%8DLisa%E5%B1%81%E8%82%A1%23&t=31&band_rank=31&Refer=top)
1. [杨超越董思成 二搭](https://s.weibo.com//weibo?q=%E6%9D%A8%E8%B6%85%E8%B6%8A%E8%91%A3%E6%80%9D%E6%88%90%20%E4%BA%8C%E6%90%AD&t=31&band_rank=32&Refer=top)
1. [神23回地球3名宇航员首餐吃什么](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E5%9B%9E%E5%9C%B0%E7%90%833%E5%90%8D%E5%AE%87%E8%88%AA%E5%91%98%E9%A6%96%E9%A4%90%E5%90%83%E4%BB%80%E4%B9%88%23&t=31&band_rank=33&Refer=top)
1. [少参与别人狼狈不堪的时候](https://s.weibo.com//weibo?q=%E5%B0%91%E5%8F%82%E4%B8%8E%E5%88%AB%E4%BA%BA%E7%8B%BC%E7%8B%88%E4%B8%8D%E5%A0%AA%E7%9A%84%E6%97%B6%E5%80%99&t=31&band_rank=34&Refer=top)
1. [上海偶遇肖战](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%81%B6%E9%81%87%E8%82%96%E6%88%98%23&t=31&band_rank=35&Refer=top)
1. [黎家盈出舱了](https://s.weibo.com//weibo?q=%23%E9%BB%8E%E5%AE%B6%E7%9B%88%E5%87%BA%E8%88%B1%E4%BA%86%23&t=31&band_rank=36&Refer=top)
1. [李在明登山鞋底开裂脱落画面](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E7%99%BB%E5%B1%B1%E9%9E%8B%E5%BA%95%E5%BC%80%E8%A3%82%E8%84%B1%E8%90%BD%E7%94%BB%E9%9D%A2%23&t=31&band_rank=37&Refer=top)
1. [黎家盈说祖国是最坚实的靠山](https://s.weibo.com//weibo?q=%23%E9%BB%8E%E5%AE%B6%E7%9B%88%E8%AF%B4%E7%A5%96%E5%9B%BD%E6%98%AF%E6%9C%80%E5%9D%9A%E5%AE%9E%E7%9A%84%E9%9D%A0%E5%B1%B1%23&t=31&band_rank=38&Refer=top)
1. [行程图](https://s.weibo.com//weibo?q=%E8%A1%8C%E7%A8%8B%E5%9B%BE&t=31&band_rank=39&Refer=top)
1. [张镇麟错失绝杀空接](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%95%87%E9%BA%9F%E9%94%99%E5%A4%B1%E7%BB%9D%E6%9D%80%E7%A9%BA%E6%8E%A5%23&t=31&band_rank=40&Refer=top)
1. [蔡徐坤王子异演唱会结束一起吃饭](https://s.weibo.com//weibo?q=%23%E8%94%A1%E5%BE%90%E5%9D%A4%E7%8E%8B%E5%AD%90%E5%BC%82%E6%BC%94%E5%94%B1%E4%BC%9A%E7%BB%93%E6%9D%9F%E4%B8%80%E8%B5%B7%E5%90%83%E9%A5%AD%23&t=31&band_rank=41&Refer=top)
1. [泳客练闭气溺亡救生员8分钟未发现](https://s.weibo.com//weibo?q=%23%E6%B3%B3%E5%AE%A2%E7%BB%83%E9%97%AD%E6%B0%94%E6%BA%BA%E4%BA%A1%E6%95%91%E7%94%9F%E5%91%988%E5%88%86%E9%92%9F%E6%9C%AA%E5%8F%91%E7%8E%B0%23&t=31&band_rank=42&Refer=top)
1. [航天员带回麦穗甘薯薄荷叶](https://s.weibo.com//weibo?q=%23%E8%88%AA%E5%A4%A9%E5%91%98%E5%B8%A6%E5%9B%9E%E9%BA%A6%E7%A9%97%E7%94%98%E8%96%AF%E8%96%84%E8%8D%B7%E5%8F%B6%23&t=31&band_rank=43&Refer=top)
1. [曼城官方要求裁判解释](https://s.weibo.com//weibo?q=%23%E6%9B%BC%E5%9F%8E%E5%AE%98%E6%96%B9%E8%A6%81%E6%B1%82%E8%A3%81%E5%88%A4%E8%A7%A3%E9%87%8A%23&t=31&band_rank=44&Refer=top)
1. [越南军警直播带货](https://s.weibo.com//weibo?q=%E8%B6%8A%E5%8D%97%E5%86%9B%E8%AD%A6%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7&t=31&band_rank=45&Refer=top)
1. [西班牙首相桑切斯承认败选](https://s.weibo.com//weibo?q=%23%E8%A5%BF%E7%8F%AD%E7%89%99%E9%A6%96%E7%9B%B8%E6%A1%91%E5%88%87%E6%96%AF%E6%89%BF%E8%AE%A4%E8%B4%A5%E9%80%89%23&t=31&band_rank=46&Refer=top)
1. [suk燃尽了](https://s.weibo.com//weibo?q=%23suk%E7%87%83%E5%B0%BD%E4%BA%86%23&t=31&band_rank=47&Refer=top)
1. [汪海林称我国电影市场断崖下跌](https://s.weibo.com//weibo?q=%E6%B1%AA%E6%B5%B7%E6%9E%97%E7%A7%B0%E6%88%91%E5%9B%BD%E7%94%B5%E5%BD%B1%E5%B8%82%E5%9C%BA%E6%96%AD%E5%B4%96%E4%B8%8B%E8%B7%8C&t=31&band_rank=48&Refer=top)
1. [原来直播间那些下单了不一定是真的](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%9B%B4%E6%92%AD%E9%97%B4%E9%82%A3%E4%BA%9B%E4%B8%8B%E5%8D%95%E4%BA%86%E4%B8%8D%E4%B8%80%E5%AE%9A%E6%98%AF%E7%9C%9F%E7%9A%84%23&t=31&band_rank=49&Refer=top)
1. [体制内AI还能这么玩](https://s.weibo.com//weibo?q=%E4%BD%93%E5%88%B6%E5%86%85AI%E8%BF%98%E8%83%BD%E8%BF%99%E4%B9%88%E7%8E%A9&t=31&band_rank=50&Refer=top)
1. [李在明登山鞋底开裂脱落画面](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E7%99%BB%E5%B1%B1%E9%9E%8B%E5%BA%95%E5%BC%80%E8%A3%82%E8%84%B1%E8%90%BD%E7%94%BB%E9%9D%A2%23&t=31&band_rank=1&Refer=top)
1. [阿森纳2比2曼城](https://s.weibo.com//weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B32%E6%AF%942%E6%9B%BC%E5%9F%8E%23&t=31&band_rank=2&Refer=top)
1. [厉娜和何洁谁在说谎](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E5%92%8C%E4%BD%95%E6%B4%81%E8%B0%81%E5%9C%A8%E8%AF%B4%E8%B0%8E&t=31&band_rank=4&Refer=top)
1. [神23回地球](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E5%9B%9E%E5%9C%B0%E7%90%83%23&t=31&band_rank=5&Refer=top)
1. [王子璇评论区](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%AD%90%E7%92%87%E8%AF%84%E8%AE%BA%E5%8C%BA&t=31&band_rank=6&Refer=top)
1. [曝沈佳润黄忆慈陆雨萱确定参加浪妹](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%B2%88%E4%BD%B3%E6%B6%A6%E9%BB%84%E5%BF%86%E6%85%88%E9%99%86%E9%9B%A8%E8%90%B1%E7%A1%AE%E5%AE%9A%E5%8F%82%E5%8A%A0%E6%B5%AA%E5%A6%B9%23&t=31&band_rank=7&Refer=top)
1. [中国男篮vs黎巴嫩男篮](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E7%94%B7%E7%AF%AEvs%E9%BB%8E%E5%B7%B4%E5%AB%A9%E7%94%B7%E7%AF%AE&t=31&band_rank=8&Refer=top)
1. [WBG世界赛小组赛状态](https://s.weibo.com//weibo?q=%23WBG%E4%B8%96%E7%95%8C%E8%B5%9B%E5%B0%8F%E7%BB%84%E8%B5%9B%E7%8A%B6%E6%80%81%23&t=31&band_rank=9&Refer=top)
1. [恩佐英超比赛表现](https://s.weibo.com//weibo?q=%E6%81%A9%E4%BD%90%E8%8B%B1%E8%B6%85%E6%AF%94%E8%B5%9B%E8%A1%A8%E7%8E%B0&t=31&band_rank=10&Refer=top)
1. [Lisa伴舞拍Lisa屁股](https://s.weibo.com//weibo?q=%23Lisa%E4%BC%B4%E8%88%9E%E6%8B%8DLisa%E5%B1%81%E8%82%A1%23&t=31&band_rank=11&Refer=top)
1. [厉娜怕自己影响何洁掉粉](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E6%80%95%E8%87%AA%E5%B7%B1%E5%BD%B1%E5%93%8D%E4%BD%95%E6%B4%81%E6%8E%89%E7%B2%89%23&t=31&band_rank=12&Refer=top)
1. [今年是暖冬前冬冷后冬暖](https://s.weibo.com//weibo?q=%23%E4%BB%8A%E5%B9%B4%E6%98%AF%E6%9A%96%E5%86%AC%E5%89%8D%E5%86%AC%E5%86%B7%E5%90%8E%E5%86%AC%E6%9A%96%23&t=31&band_rank=13&Refer=top)
1. [于谦墓前摆满止咳片和手写信](https://s.weibo.com//weibo?q=%23%E4%BA%8E%E8%B0%A6%E5%A2%93%E5%89%8D%E6%91%86%E6%BB%A1%E6%AD%A2%E5%92%B3%E7%89%87%E5%92%8C%E6%89%8B%E5%86%99%E4%BF%A1%23&t=31&band_rank=14&Refer=top)
1. [青稚觉得白小纯不努力](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A7%89%E5%BE%97%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8D%E5%8A%AA%E5%8A%9B%23&t=31&band_rank=15&Refer=top)
1. [白敬亭 造梗](https://s.weibo.com//weibo?q=%E7%99%BD%E6%95%AC%E4%BA%AD%20%E9%80%A0%E6%A2%97&t=31&band_rank=16&Refer=top)
1. [上海偶遇肖战](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%81%B6%E9%81%87%E8%82%96%E6%88%98%23&t=31&band_rank=17&Refer=top)
1. [你看见我的辛苦我就不辛苦](https://s.weibo.com//weibo?q=%E4%BD%A0%E7%9C%8B%E8%A7%81%E6%88%91%E7%9A%84%E8%BE%9B%E8%8B%A6%E6%88%91%E5%B0%B1%E4%B8%8D%E8%BE%9B%E8%8B%A6&t=31&band_rank=18&Refer=top)
1. [孙千完全千颂伊](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E5%AE%8C%E5%85%A8%E5%8D%83%E9%A2%82%E4%BC%8A%23&t=31&band_rank=19&Refer=top)
1. [青稚平时成绩](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E5%B9%B3%E6%97%B6%E6%88%90%E7%BB%A9%23&t=31&band_rank=20&Refer=top)
1. [王子璇卷发教程翻车](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%8D%B7%E5%8F%91%E6%95%99%E7%A8%8B%E7%BF%BB%E8%BD%A6%23&t=31&band_rank=21&Refer=top)
1. [深层龋齿怎么处理](https://s.weibo.com//weibo?q=%E6%B7%B1%E5%B1%82%E9%BE%8B%E9%BD%BF%E6%80%8E%E4%B9%88%E5%A4%84%E7%90%86&t=31&band_rank=22&Refer=top)
1. [曝大美助理聊天记录](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%A4%A7%E7%BE%8E%E5%8A%A9%E7%90%86%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=23&Refer=top)
1. [曝高迪抢大美手机删证据](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%AB%98%E8%BF%AA%E6%8A%A2%E5%A4%A7%E7%BE%8E%E6%89%8B%E6%9C%BA%E5%88%A0%E8%AF%81%E6%8D%AE%23&t=31&band_rank=24&Refer=top)
1. [白小纯夏决数据](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A4%8F%E5%86%B3%E6%95%B0%E6%8D%AE&t=31&band_rank=25&Refer=top)
1. [鲁豫被14岁女孩的表达惊艳到](https://s.weibo.com//weibo?q=%E9%B2%81%E8%B1%AB%E8%A2%AB14%E5%B2%81%E5%A5%B3%E5%AD%A9%E7%9A%84%E8%A1%A8%E8%BE%BE%E6%83%8A%E8%89%B3%E5%88%B0&t=31&band_rank=26&Refer=top)
1. [蔡徐坤清唱情人给许佳琪安崎伴奏](https://s.weibo.com//weibo?q=%23%E8%94%A1%E5%BE%90%E5%9D%A4%E6%B8%85%E5%94%B1%E6%83%85%E4%BA%BA%E7%BB%99%E8%AE%B8%E4%BD%B3%E7%90%AA%E5%AE%89%E5%B4%8E%E4%BC%B4%E5%A5%8F%23&t=31&band_rank=27&Refer=top)
1. [许飞说别听我说看我做什么](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E8%AF%B4%E5%88%AB%E5%90%AC%E6%88%91%E8%AF%B4%E7%9C%8B%E6%88%91%E5%81%9A%E4%BB%80%E4%B9%88&t=31&band_rank=28&Refer=top)
1. [曾艳芬黄婷婷聊天记录](https://s.weibo.com//weibo?q=%E6%9B%BE%E8%89%B3%E8%8A%AC%E9%BB%84%E5%A9%B7%E5%A9%B7%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95&t=31&band_rank=29&Refer=top)
1. [央行26年来首次大修存贷款利率](https://s.weibo.com//weibo?q=%23%E5%A4%AE%E8%A1%8C26%E5%B9%B4%E6%9D%A5%E9%A6%96%E6%AC%A1%E5%A4%A7%E4%BF%AE%E5%AD%98%E8%B4%B7%E6%AC%BE%E5%88%A9%E7%8E%87%23&t=31&band_rank=30&Refer=top)
1. [大叔谎称在跑车实际刷抖音](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%8F%94%E8%B0%8E%E7%A7%B0%E5%9C%A8%E8%B7%91%E8%BD%A6%E5%AE%9E%E9%99%85%E5%88%B7%E6%8A%96%E9%9F%B3&t=31&band_rank=31&Refer=top)
1. [3名航天员踏上回家之旅](https://s.weibo.com//weibo?q=%233%E5%90%8D%E8%88%AA%E5%A4%A9%E5%91%98%E8%B8%8F%E4%B8%8A%E5%9B%9E%E5%AE%B6%E4%B9%8B%E6%97%85%23&t=31&band_rank=32&Refer=top)
1. [半个娱乐圈歌手在看蔡徐坤演唱会](https://s.weibo.com//weibo?q=%23%E5%8D%8A%E4%B8%AA%E5%A8%B1%E4%B9%90%E5%9C%88%E6%AD%8C%E6%89%8B%E5%9C%A8%E7%9C%8B%E8%94%A1%E5%BE%90%E5%9D%A4%E6%BC%94%E5%94%B1%E4%BC%9A%23&t=31&band_rank=33&Refer=top)
1. [女子双腿绑21条活蛇过海关被拦](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%8F%8C%E8%85%BF%E7%BB%9121%E6%9D%A1%E6%B4%BB%E8%9B%87%E8%BF%87%E6%B5%B7%E5%85%B3%E8%A2%AB%E6%8B%A6%23&t=31&band_rank=34&Refer=top)
1. [花2800万元建饮水工程却没水喝](https://s.weibo.com//weibo?q=%23%E8%8A%B12800%E4%B8%87%E5%85%83%E5%BB%BA%E9%A5%AE%E6%B0%B4%E5%B7%A5%E7%A8%8B%E5%8D%B4%E6%B2%A1%E6%B0%B4%E5%96%9D%23&t=31&band_rank=35&Refer=top)
1. [成毅莲花楼两京十五日双破万](https://s.weibo.com//weibo?q=%23%E6%88%90%E6%AF%85%E8%8E%B2%E8%8A%B1%E6%A5%BC%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%8C%E7%A0%B4%E4%B8%87%23&t=31&band_rank=36&Refer=top)
1. [张杰回到酒店竟然还有美食在等我](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9D%B0%E5%9B%9E%E5%88%B0%E9%85%92%E5%BA%97%E7%AB%9F%E7%84%B6%E8%BF%98%E6%9C%89%E7%BE%8E%E9%A3%9F%E5%9C%A8%E7%AD%89%E6%88%91%23&t=31&band_rank=37&Refer=top)
1. [香港餐厅说普通话遭甩脸](https://s.weibo.com//weibo?q=%E9%A6%99%E6%B8%AF%E9%A4%90%E5%8E%85%E8%AF%B4%E6%99%AE%E9%80%9A%E8%AF%9D%E9%81%AD%E7%94%A9%E8%84%B8&t=31&band_rank=38&Refer=top)
1. [神23采用3圈快速返回方案](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E9%87%87%E7%94%A83%E5%9C%88%E5%BF%AB%E9%80%9F%E8%BF%94%E5%9B%9E%E6%96%B9%E6%A1%88%23&t=31&band_rank=39&Refer=top)
1. [迪丽热巴扯披肩这一下](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E6%89%AF%E6%8A%AB%E8%82%A9%E8%BF%99%E4%B8%80%E4%B8%8B%23&t=31&band_rank=40&Refer=top)
1. [经常吃4种食物胃癌风险低](https://s.weibo.com//weibo?q=%23%E7%BB%8F%E5%B8%B8%E5%90%834%E7%A7%8D%E9%A3%9F%E7%89%A9%E8%83%83%E7%99%8C%E9%A3%8E%E9%99%A9%E4%BD%8E%23&t=31&band_rank=41&Refer=top)
1. [时代峰峻回应左奇函相册](https://s.weibo.com//weibo?q=%23%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%9B%9E%E5%BA%94%E5%B7%A6%E5%A5%87%E5%87%BD%E7%9B%B8%E5%86%8C%23&t=31&band_rank=42&Refer=top)
1. [被65岁婆婆的身材管理卷到了](https://s.weibo.com//weibo?q=%23%E8%A2%AB65%E5%B2%81%E5%A9%86%E5%A9%86%E7%9A%84%E8%BA%AB%E6%9D%90%E7%AE%A1%E7%90%86%E5%8D%B7%E5%88%B0%E4%BA%86%23&t=31&band_rank=43&Refer=top)
1. [宋亚轩鞋子上这是什么](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E9%9E%8B%E5%AD%90%E4%B8%8A%E8%BF%99%E6%98%AF%E4%BB%80%E4%B9%88%23&t=31&band_rank=44&Refer=top)
1. [国考行测难度引考生吐槽](https://s.weibo.com//weibo?q=%E5%9B%BD%E8%80%83%E8%A1%8C%E6%B5%8B%E9%9A%BE%E5%BA%A6%E5%BC%95%E8%80%83%E7%94%9F%E5%90%90%E6%A7%BD&t=31&band_rank=45&Refer=top)
1. [鹿晗gapday放的烟花是七彩祥云](https://s.weibo.com//weibo?q=%23%E9%B9%BF%E6%99%97gapday%E6%94%BE%E7%9A%84%E7%83%9F%E8%8A%B1%E6%98%AF%E4%B8%83%E5%BD%A9%E7%A5%A5%E4%BA%91%23&t=31&band_rank=46&Refer=top)
1. [许飞说付三万可以写序](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%AF%B4%E4%BB%98%E4%B8%89%E4%B8%87%E5%8F%AF%E4%BB%A5%E5%86%99%E5%BA%8F%23&t=31&band_rank=47&Refer=top)
1. [范丞丞开跑车上班](https://s.weibo.com//weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E5%BC%80%E8%B7%91%E8%BD%A6%E4%B8%8A%E7%8F%AD%23&t=31&band_rank=48&Refer=top)
1. [学生如厕四分钟后突然会写](https://s.weibo.com//weibo?q=%E5%AD%A6%E7%94%9F%E5%A6%82%E5%8E%95%E5%9B%9B%E5%88%86%E9%92%9F%E5%90%8E%E7%AA%81%E7%84%B6%E4%BC%9A%E5%86%99&t=31&band_rank=49&Refer=top)
1. [惠英红恭喜李思潼金狮大赏获奖](https://s.weibo.com//weibo?q=%23%E6%83%A0%E8%8B%B1%E7%BA%A2%E6%81%AD%E5%96%9C%E6%9D%8E%E6%80%9D%E6%BD%BC%E9%87%91%E7%8B%AE%E5%A4%A7%E8%B5%8F%E8%8E%B7%E5%A5%96%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
