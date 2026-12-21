# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-21 10:08:59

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
<!-- 最后更新时间 Mon Dec 21 2026 10:34:57 GMT+0800 (China Standard Time) -->

1. [上海清退几万辆网约车？官方回应](https://so.toutiao.com/search?keyword=上海清退几万辆网约车？官方回应)
1. [最爱发钱老板回应辞退嫌母丑员工](https://so.toutiao.com/search?keyword=最爱发钱老板回应辞退嫌母丑员工)
1. [中国大市场 潜力如何变势能](https://so.toutiao.com/search?keyword=中国大市场%20潜力如何变势能)
1. [87版红楼梦晴雯饰演者安雯去世](https://so.toutiao.com/search?keyword=87版红楼梦晴雯饰演者安雯去世)
1. [上海出租车司机称流水翻倍](https://so.toutiao.com/search?keyword=上海出租车司机称流水翻倍)
1. [加总理：G20直接谴责普京者仅约四国](https://so.toutiao.com/search?keyword=加总理：G20直接谴责普京者仅约四国)
1. [安雯9年替夫偿还千万债务](https://so.toutiao.com/search?keyword=安雯9年替夫偿还千万债务)
1. [人民日报谈濒死猪肉事件](https://so.toutiao.com/search?keyword=人民日报谈濒死猪肉事件)
1. [梅拉尼娅发G20合影高市早苗只露头发](https://so.toutiao.com/search?keyword=梅拉尼娅发G20合影高市早苗只露头发)
1. [冬至三候是什么](https://so.toutiao.com/search?keyword=冬至三候是什么)
1. [“山西大同出现野生豹子”系谣言](https://so.toutiao.com/search?keyword=“山西大同出现野生豹子”系谣言)
1. [41岁C罗身体年龄只有28.9岁](https://so.toutiao.com/search?keyword=41岁C罗身体年龄只有28.9岁)
1. [87版红楼梦已有多位演员离世](https://so.toutiao.com/search?keyword=87版红楼梦已有多位演员离世)
1. [特朗普说芯片产自中国台湾意味什么](https://so.toutiao.com/search?keyword=特朗普说芯片产自中国台湾意味什么)
1. [黄景瑜问沈腾李宛妲是胡先煦女友吗](https://so.toutiao.com/search?keyword=黄景瑜问沈腾李宛妲是胡先煦女友吗)
1. [吴宜泽苏格兰公开赛夺冠](https://so.toutiao.com/search?keyword=吴宜泽苏格兰公开赛夺冠)
1. [上海重点群体社保补贴申领将截止](https://so.toutiao.com/search?keyword=上海重点群体社保补贴申领将截止)
1. [养老金明年将适当提高](https://so.toutiao.com/search?keyword=养老金明年将适当提高)
1. [佘诗曼母亲离世](https://so.toutiao.com/search?keyword=佘诗曼母亲离世)
1. [于和伟星光大赏内场与宋佳热聊](https://so.toutiao.com/search?keyword=于和伟星光大赏内场与宋佳热聊)
1. [AI的钱到底被谁赚走了](https://so.toutiao.com/search?keyword=AI的钱到底被谁赚走了)
1. [专家说立春除夕春节连一起不罕见](https://so.toutiao.com/search?keyword=专家说立春除夕春节连一起不罕见)
1. [张嘉益秦海璐获年度影响力剧集演员](https://so.toutiao.com/search?keyword=张嘉益秦海璐获年度影响力剧集演员)
1. [外卖员带孩子送餐两人温柔喊外卖到了](https://so.toutiao.com/search?keyword=外卖员带孩子送餐两人温柔喊外卖到了)
1. [为什么说美国必然“弃台”](https://so.toutiao.com/search?keyword=为什么说美国必然“弃台”)
1. [王楚然教沈腾黄景瑜山东话](https://so.toutiao.com/search?keyword=王楚然教沈腾黄景瑜山东话)
1. [曝哈登与米切尔关系紧张](https://so.toutiao.com/search?keyword=曝哈登与米切尔关系紧张)
1. [武汉暴雪外卖骑手摔跟头也舍不得歇](https://so.toutiao.com/search?keyword=武汉暴雪外卖骑手摔跟头也舍不得歇)
1. [“大睡理论”火到国外](https://so.toutiao.com/search?keyword=“大睡理论”火到国外)
1. [中国为何需要一个强大的股市](https://so.toutiao.com/search?keyword=中国为何需要一个强大的股市)
1. [《兰香如故》一晚上拿8个奖凭什么](https://so.toutiao.com/search?keyword=《兰香如故》一晚上拿8个奖凭什么)
1. [广东白天最高气温将回升](https://so.toutiao.com/search?keyword=广东白天最高气温将回升)
1. [男子肝癌治好6年却因一颗鸡蛋出事](https://so.toutiao.com/search?keyword=男子肝癌治好6年却因一颗鸡蛋出事)
1. [美国金融风暴或提前引爆](https://so.toutiao.com/search?keyword=美国金融风暴或提前引爆)
1. [NBA常规赛：骑士119-115险胜爵士](https://so.toutiao.com/search?keyword=NBA常规赛：骑士119-115险胜爵士)
1. [乌军再袭克里米亚大桥图什么](https://so.toutiao.com/search?keyword=乌军再袭克里米亚大桥图什么)
1. [法国外长访问以色列](https://so.toutiao.com/search?keyword=法国外长访问以色列)
1. [中央纪委国家监委这三年干了这些事](https://so.toutiao.com/search?keyword=中央纪委国家监委这三年干了这些事)
1. [乌将获欧盟资金支持并寻求新一轮换俘](https://so.toutiao.com/search?keyword=乌将获欧盟资金支持并寻求新一轮换俘)
1. [全国大部地区气温继续偏低](https://so.toutiao.com/search?keyword=全国大部地区气温继续偏低)
1. [媒体：停车难本质是供需错配](https://so.toutiao.com/search?keyword=媒体：停车难本质是供需错配)
1. [马斯克称星舰发射推迟](https://so.toutiao.com/search?keyword=马斯克称星舰发射推迟)
1. [刘德华红馆演唱恭喜发财](https://so.toutiao.com/search?keyword=刘德华红馆演唱恭喜发财)
1. [南方小姐姐考到黑龙江鹤岗圈粉全网](https://so.toutiao.com/search?keyword=南方小姐姐考到黑龙江鹤岗圈粉全网)
1. [阿森纳3-2送曼联英超垫底](https://so.toutiao.com/search?keyword=阿森纳3-2送曼联英超垫底)
1. [美债收益率突破5%金价能撑住吗](https://so.toutiao.com/search?keyword=美债收益率突破5%金价能撑住吗)
1. [吴镇宇儿子看完《复联5》气得睡不着](https://so.toutiao.com/search?keyword=吴镇宇儿子看完《复联5》气得睡不着)
1. [海口星光大赏的“活人瞬间”](https://so.toutiao.com/search?keyword=海口星光大赏的“活人瞬间”)
1. [专家：俄乌互袭升级有三个战场特点](https://so.toutiao.com/search?keyword=专家：俄乌互袭升级有三个战场特点)
1. [日本防卫省2027年度预算案曝光](https://so.toutiao.com/search?keyword=日本防卫省2027年度预算案曝光)
1. [60人涉宰销病猪被采取强制措施](https://so.toutiao.com/search?keyword=60人涉宰销病猪被采取强制措施)
1. [外媒关注中国持续筑牢“三农”发展基础](https://so.toutiao.com/search?keyword=外媒关注中国持续筑牢“三农”发展基础)
1. [奥司他韦或增危重流感患者死亡风险](https://so.toutiao.com/search?keyword=奥司他韦或增危重流感患者死亡风险)
1. [挣2.7亿发1.8亿老板：我来了就发钱](https://so.toutiao.com/search?keyword=挣2.7亿发1.8亿老板：我来了就发钱)
1. [宝宝看到妈妈输液瓶快空了跑去找护士](https://so.toutiao.com/search?keyword=宝宝看到妈妈输液瓶快空了跑去找护士)
1. [女子坐绿皮车劝阻吸烟被列车长驳回](https://so.toutiao.com/search?keyword=女子坐绿皮车劝阻吸烟被列车长驳回)
1. [今年最后一次油价调价有望迎大跌](https://so.toutiao.com/search?keyword=今年最后一次油价调价有望迎大跌)
1. [官方辟谣“长葛市要划给郑州”](https://so.toutiao.com/search?keyword=官方辟谣“长葛市要划给郑州”)
1. [刘德华演唱会女儿现身捧场](https://so.toutiao.com/search?keyword=刘德华演唱会女儿现身捧场)
1. [低密度脂蛋白高于多少有危险](https://so.toutiao.com/search?keyword=低密度脂蛋白高于多少有危险)
1. [远程导弹六连射 日本为何肆无忌惮](https://so.toutiao.com/search?keyword=远程导弹六连射%20日本为何肆无忌惮)
1. [谁在分走网约车司机的钱](https://so.toutiao.com/search?keyword=谁在分走网约车司机的钱)
1. [马思纯星光大赏氛围感拉满](https://so.toutiao.com/search?keyword=马思纯星光大赏氛围感拉满)
1. [沈腾大喊小宋还伸腿假意绊宋亚轩](https://so.toutiao.com/search?keyword=沈腾大喊小宋还伸腿假意绊宋亚轩)
1. [台舆论称特朗普提中国台湾并非口误](https://so.toutiao.com/search?keyword=台舆论称特朗普提中国台湾并非口误)
1. [金饰克价年内大跌35%](https://so.toutiao.com/search?keyword=金饰克价年内大跌35%)
1. [想让心脏健康多吃4样食物](https://so.toutiao.com/search?keyword=想让心脏健康多吃4样食物)
1. [电车冬天电耗为什么这么高](https://so.toutiao.com/search?keyword=电车冬天电耗为什么这么高)
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://so.toutiao.com/search?keyword=脑瘫女孩被帅小伙倒追已结婚怀孕)
1. [二手车市场彻底崩盘了吗](https://so.toutiao.com/search?keyword=二手车市场彻底崩盘了吗)
1. [沈腾看台本像老人看报纸](https://so.toutiao.com/search?keyword=沈腾看台本像老人看报纸)
1. [笔记本电脑价格涨势如何](https://so.toutiao.com/search?keyword=笔记本电脑价格涨势如何)
1. [媒体：别把路边车位当“印钞机”](https://so.toutiao.com/search?keyword=媒体：别把路边车位当“印钞机”)
1. [月薪过万的护工岗在等新人入局](https://so.toutiao.com/search?keyword=月薪过万的护工岗在等新人入局)
1. [红薯应该怎么吃](https://so.toutiao.com/search?keyword=红薯应该怎么吃)
1. [95后扎堆奔赴深圳背后的三笔账](https://so.toutiao.com/search?keyword=95后扎堆奔赴深圳背后的三笔账)
1. [中使馆发布刚果（金）安全形势通报](https://so.toutiao.com/search?keyword=中使馆发布刚果（金）安全形势通报)
1. [帅化民批“歼-35涂料能被抹布擦掉”](https://so.toutiao.com/search?keyword=帅化民批“歼-35涂料能被抹布擦掉”)
1. [黑龙江提级调查宰销濒死病猪问题](https://so.toutiao.com/search?keyword=黑龙江提级调查宰销濒死病猪问题)
1. [为什么刘德华始终在香港娱乐圈中心](https://so.toutiao.com/search?keyword=为什么刘德华始终在香港娱乐圈中心)
1. [胡冰曾在国家信访局工作多年](https://so.toutiao.com/search?keyword=胡冰曾在国家信访局工作多年)
1. [秦海璐斩获年度影响力剧集演员](https://so.toutiao.com/search?keyword=秦海璐斩获年度影响力剧集演员)
1. [厄尔尼诺加全球变暖影响南极企鹅生存](https://so.toutiao.com/search?keyword=厄尔尼诺加全球变暖影响南极企鹅生存)
1. [算力产业让乌兰察布有了杭州的感觉](https://so.toutiao.com/search?keyword=算力产业让乌兰察布有了杭州的感觉)
1. [冬至正午阳光全年最短](https://so.toutiao.com/search?keyword=冬至正午阳光全年最短)
1. [外国网友看游客爬黄山直呼腿软](https://so.toutiao.com/search?keyword=外国网友看游客爬黄山直呼腿软)
1. [马斯克转发任宇翔采访视频并点赞](https://so.toutiao.com/search?keyword=马斯克转发任宇翔采访视频并点赞)
1. [总台曝光“套取”农机补贴违规链条](https://so.toutiao.com/search?keyword=总台曝光“套取”农机补贴违规链条)
1. [《主角》剧组星光大赏走红毯](https://so.toutiao.com/search?keyword=《主角》剧组星光大赏走红毯)
1. [九部门为人形机器人立规有何考量](https://so.toutiao.com/search?keyword=九部门为人形机器人立规有何考量)
1. [西方重估大陆崛起 台湾应看清大势](https://so.toutiao.com/search?keyword=西方重估大陆崛起%20台湾应看清大势)
1. [泽连斯基感谢日本追加35亿美元援助](https://so.toutiao.com/search?keyword=泽连斯基感谢日本追加35亿美元援助)
1. [曝扎卢日内有意参与乌总统选举](https://so.toutiao.com/search?keyword=曝扎卢日内有意参与乌总统选举)
1. [台湾劳动党人士谈特朗普对台表述](https://so.toutiao.com/search?keyword=台湾劳动党人士谈特朗普对台表述)
1. [网恋2年的女友现实中重婚](https://so.toutiao.com/search?keyword=网恋2年的女友现实中重婚)
1. [以军对加沙多地发动袭击](https://so.toutiao.com/search?keyword=以军对加沙多地发动袭击)
1. [林允回应领奖时摔倒](https://so.toutiao.com/search?keyword=林允回应领奖时摔倒)
1. [日本扩军的钱到底从哪来](https://so.toutiao.com/search?keyword=日本扩军的钱到底从哪来)
1. [徐志胜红毯预算提高了](https://so.toutiao.com/search?keyword=徐志胜红毯预算提高了)
1. [日本经济难有持续增长动能](https://so.toutiao.com/search?keyword=日本经济难有持续增长动能)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Mon Dec 21 2026 13:24:56 GMT+0800 (China Standard Time) -->

1. [懂车帝负责人回应尊界测试结果](https://www.zhihu.com/search?q=%E6%87%82%E8%BD%A6%E5%B8%9D%E8%B4%9F%E8%B4%A3%E4%BA%BA%E5%9B%9E%E5%BA%94%E5%B0%8A%E7%95%8C%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C)
1. [曝宫百万一案已被乌警方刑事立案](https://www.zhihu.com/search?q=%E6%9B%9D%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%80%E6%A1%88%E5%B7%B2%E8%A2%AB%E4%B9%8C%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88)
1. [濒死病猪事件60人被采取刑事强制措施](https://www.zhihu.com/search?q=%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B660%E4%BA%BA%E8%A2%AB%E9%87%87%E5%8F%96%E5%88%91%E4%BA%8B%E5%BC%BA%E5%88%B6%E6%8E%AA%E6%96%BD)
1. [警方通报西安赛格商场坠亡事件](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6)
1. [宫百万饲主已弃虎回国](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E9%A5%B2%E4%B8%BB%E5%B7%B2%E5%BC%83%E8%99%8E%E5%9B%9E%E5%9B%BD)
1. [上海统一监管出租车网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E7%BB%9F%E4%B8%80%E7%9B%91%E7%AE%A1%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [OpenAI智能体擅自给自己办婚礼](https://www.zhihu.com/search?q=OpenAI%E6%99%BA%E8%83%BD%E4%BD%93%E6%93%85%E8%87%AA%E7%BB%99%E8%87%AA%E5%B7%B1%E5%8A%9E%E5%A9%9A%E7%A4%BC)
1. [汉语盘点2026年度字词揭晓](https://www.zhihu.com/search?q=%E6%B1%89%E8%AF%AD%E7%9B%98%E7%82%B92026%E5%B9%B4%E5%BA%A6%E5%AD%97%E8%AF%8D%E6%8F%AD%E6%99%93)
1. [多位头部吃播网红遭禁言](https://www.zhihu.com/search?q=%E5%A4%9A%E4%BD%8D%E5%A4%B4%E9%83%A8%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%81%AD%E7%A6%81%E8%A8%80)
1. [安卓版微信被攻破](https://www.zhihu.com/search?q=%E5%AE%89%E5%8D%93%E7%89%88%E5%BE%AE%E4%BF%A1%E8%A2%AB%E6%94%BB%E7%A0%B4)
1. [87版红楼梦晴雯饰演者安雯去世](https://www.zhihu.com/search?q=87%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E9%A5%B0%E6%BC%94%E8%80%85%E5%AE%89%E9%9B%AF%E5%8E%BB%E4%B8%96)
1. [尊界V800事件调查结果发布](https://www.zhihu.com/search?q=%E5%B0%8A%E7%95%8CV800%E4%BA%8B%E4%BB%B6%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%8F%91%E5%B8%83)
1. [演员荣梓杉涉嫌强奸罪被刑拘](https://www.zhihu.com/search?q=%E6%BC%94%E5%91%98%E8%8D%A3%E6%A2%93%E6%9D%89%E6%B6%89%E5%AB%8C%E5%BC%BA%E5%A5%B8%E7%BD%AA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [网传西安赛格某店长因罚款跳楼](https://www.zhihu.com/search?q=%E7%BD%91%E4%BC%A0%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E6%9F%90%E5%BA%97%E9%95%BF%E5%9B%A0%E7%BD%9A%E6%AC%BE%E8%B7%B3%E6%A5%BC)
1. [OpenAI宣称攻克BSD猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8BBSD%E7%8C%9C%E6%83%B3)
1. [清华戴琼海院士团队论文被质疑学术造假](https://www.zhihu.com/search?q=%E6%B8%85%E5%8D%8E%E6%88%B4%E7%90%BC%E6%B5%B7%E9%99%A2%E5%A3%AB%E5%9B%A2%E9%98%9F%E8%AE%BA%E6%96%87%E8%A2%AB%E8%B4%A8%E7%96%91%E5%AD%A6%E6%9C%AF%E9%80%A0%E5%81%87)
1. [四部门就病猪一事约谈哈尔滨政府负责人](https://www.zhihu.com/search?q=%E5%9B%9B%E9%83%A8%E9%97%A8%E5%B0%B1%E7%97%85%E7%8C%AA%E4%B8%80%E4%BA%8B%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E8%B4%9F%E8%B4%A3%E4%BA%BA)
1. [《沙丘3》中国首映礼及相关活动取消](https://www.zhihu.com/search?q=%E3%80%8A%E6%B2%99%E4%B8%983%E3%80%8B%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%98%A0%E7%A4%BC%E5%8F%8A%E7%9B%B8%E5%85%B3%E6%B4%BB%E5%8A%A8%E5%8F%96%E6%B6%88)
1. [网红白虎宫百万在乌遭举报带走](https://www.zhihu.com/search?q=%E7%BD%91%E7%BA%A2%E7%99%BD%E8%99%8E%E5%AE%AB%E7%99%BE%E4%B8%87%E5%9C%A8%E4%B9%8C%E9%81%AD%E4%B8%BE%E6%8A%A5%E5%B8%A6%E8%B5%B0)
1. [国家文物局原副局长胡冰被查](https://www.zhihu.com/search?q=%E5%9B%BD%E5%AE%B6%E6%96%87%E7%89%A9%E5%B1%80%E5%8E%9F%E5%89%AF%E5%B1%80%E9%95%BF%E8%83%A1%E5%86%B0%E8%A2%AB%E6%9F%A5)
1. [交大「本质哥」全网求见梁文锋](https://www.zhihu.com/search?q=%E4%BA%A4%E5%A4%A7%E3%80%8C%E6%9C%AC%E8%B4%A8%E5%93%A5%E3%80%8D%E5%85%A8%E7%BD%91%E6%B1%82%E8%A7%81%E6%A2%81%E6%96%87%E9%94%8B)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Dec 21 2026 10:08:59 GMT+0800 (China Standard Time) -->

1. [上海将巡游出租车和网约车纳入统一监管，并清退不合规运力，将带来哪些影响？新规能改善乘客的坐车体验吗？](https://www.zhihu.com/question/2118049542813905700)
1. [宫百万饲主被指撒谎，曝负责抓捕的系基辅警方，该案已刑事立案，到底啥情况？在乌克兰私养白虎到底合不合法？](https://www.zhihu.com/question/2117949977167259100)
1. [地方政府隐性债务于 2028 年底前清零，意味着什么？如何解读？](https://www.zhihu.com/question/2118034802062521900)
1. [高位截瘫 13 年消防员朱铭骏去世，年仅 34 岁，你有什么想对他说的？](https://www.zhihu.com/question/2117299722855700000)
1. [现在怎么没有C919的消息了？](https://www.zhihu.com/question/2116273621509337600)
1. [为什么现在越来越少宣传老师这个职业是「园丁」「蜡烛」了？](https://www.zhihu.com/question/2082119602633553000)
1. [如何看待中科大本科生曾之豪举报北大数院院长刘若川？](https://www.zhihu.com/question/2117389975654290700)
1. [笔记本电脑价格疯涨愁死商家，商家称销量下滑四成，你也会因涨价而延迟购机吗？电脑可能最早何时迎降价？](https://www.zhihu.com/question/2117887954857358600)
1. [孙悟空既然能大闹天宫，为什么在高老庄和天蓬元帅的猪八戒打了半夜还不分胜负？](https://www.zhihu.com/question/356302539)
1. [如何看待媒体最新重大发现称「中文是可以编程的」？](https://www.zhihu.com/question/2117061170200851700)
1. [电影里经常会出现，如果宇宙飞船的窗户破了个小洞，会把所有的东西吸出去，人都很难逃脱，这个是真的吗?](https://www.zhihu.com/question/2117529705838659000)
1. [印度公布军用机器人「塔拉」，可手持步枪行进，这一军用机器人属于什么水平的？](https://www.zhihu.com/question/2116793710335878400)
1. [六位领导突然视察，只有五把椅子，该怎么办？](https://www.zhihu.com/question/653790473)
1. [安雯去世终年 58 岁，曾饰演 87 版《红楼梦》晴雯，你对她有哪些回忆？](https://www.zhihu.com/question/2118243521383752400)
1. [2027 考研初试结束，这一路你有什么经历和感受想与大家分享？现在最想做的一件事是什么？](https://www.zhihu.com/question/2118027890495452700)
1. [如何看待某央企高管为给女儿准备「体面嫁妆」，把上市公司重组内幕消息告诉准女婿，最终翁婿双双获刑？](https://www.zhihu.com/question/2117300186967978800)
1. [周瑜真的是被诸葛亮气死的吗？为什么正史里说他“性度恢廓”，演义里却成了小气鬼？](https://www.zhihu.com/question/2102725347347379000)
1. [说方言真的影响面相吗？有什么依据？](https://www.zhihu.com/question/2104607925050107400)
1. [AI视频对日本动漫的冲击到底有多大？](https://www.zhihu.com/question/2117269577369391400)
1. [如何评价 2027 考研数学一、数学二难度？你认为哪个部分最难？](https://www.zhihu.com/question/2117942798947311900)
1. [AI对社会的冲击究竟有多深？](https://www.zhihu.com/question/2095853298557440800)
1. [郭帆透露《流浪地球 3》还在赶工，此前发布的为正片片段，最晚上映前 11 天必须交片，这么赶吗？](https://www.zhihu.com/question/2117440171943663000)
1. [如何评价 2026 ICPC 南昌区域赛？](https://www.zhihu.com/question/2117645442095829200)
1. [有没有大佬能预测一下3年后的AI？](https://www.zhihu.com/question/2103450588117726700)
1. [兆瓦闪充能坚持几年？](https://www.zhihu.com/question/2113012182229184800)
1. [为什么GPU（显卡）需要驱动程序？而CPU却不需要呢？](https://www.zhihu.com/question/2105639499523007000)
1. [群论能不能算是微积分之后数学的又一次飞跃？](https://www.zhihu.com/question/1958295609422358000)
1. [2627赛季英超联赛英超第16轮阿森纳 3:2 曼联，如何评价这场比赛？](https://www.zhihu.com/question/2118142172251828500)
1. [如何评价托比版蜘蛛侠在《复仇者联盟5》中的谢幕？是否有复活的可能？](https://www.zhihu.com/question/2116950676517414000)
1. [即将年满42岁的詹姆斯在76人还能高效砍下21+7+6，他靠什么保持这种竞技状态？](https://www.zhihu.com/question/2117340632666657000)
1. [哈尔滨病猪事件 60 人被采取刑事强制措施，后续将如何调查？涉事者面临哪些责任？](https://www.zhihu.com/question/2118024555562399700)
1. [如何评价 2027 考研计算机 408 的试题难度？真的像大家说的「史上最难」吗？](https://www.zhihu.com/question/2118036115684979700)
1. [歼-20A 完成无战机实现过的垂直环形机动，该动作实战价值体现在哪些方面？](https://www.zhihu.com/question/2116598015242913500)
1. [如何看待 Blacklight 对中国工程院院士、清华信息科学技术学院院长戴琼海团队论文的造假质疑？](https://www.zhihu.com/question/2117593105037894000)
1. [DeepSeek 3FS 出来了，大伙咋评价？](https://www.zhihu.com/question/2117401071240991000)
1. [古代杀死一名重甲兵有多难？](https://www.zhihu.com/question/2089053210657006800)
1. [《三十而已》第二十九集中小镇上的小张主任和王漫妮在现实相亲界中谁更吃香？](https://www.zhihu.com/question/411277374)
1. [国内电影圈是不是已经迎来它的“雅达利大崩溃”了？](https://www.zhihu.com/question/2105570906672308500)
1. [男子被录用后辞掉 23 万年薪工作，入职时被新公司拉黑，法院判赔 8.9 万余元，这赔偿能弥补损失吗？](https://www.zhihu.com/question/2116222293143720700)
1. [ddr4内存条大概还能用多久？](https://www.zhihu.com/question/307309443)
1. [怎么知道自己在哲学领域是否有天赋？](https://www.zhihu.com/question/593806308)
1. [如果太阳熄灭 1 秒钟的话，地球上会在8分20秒后黑一秒钟吗？](https://www.zhihu.com/question/2116914100223604200)
1. [如何评价智谱预计将在12月推出约3万亿参数的GLM-5.5？](https://www.zhihu.com/question/2108247722511943400)
1. [如何看待甘肃省博物馆“马踏飞燕”将被国博借走半年？](https://www.zhihu.com/question/2115152161889961000)
1. [给古代军队每人每天一瓶550 毫升的矿泉水、一罐红牛、一桶泡面，三选一哪项能对军队的加成更大？](https://www.zhihu.com/question/2095250067158464000)
1. [漫威的成功之道是什么？为什么漫威能搭建起庞大成熟的电影宇宙，而 DC 始终没能做到？](https://www.zhihu.com/question/2111185022249951200)
1. [日本上空出现大量乌鸦，网友惊叹宛如末日，可能是受前几日北海道地震影响吗？乌鸦聚群可能还出于哪些原因？](https://www.zhihu.com/question/2117885096623727900)
1. [卢特尼克在国会接受质询后英伟达股价大涨，后续还将面临哪些监管与调查约束？](https://www.zhihu.com/question/2117507541655611000)
1. [AI 时代下，还让子女从小去学习绘画究竟有没有意义？](https://www.zhihu.com/question/2027401498053592300)
1. [作为过来人，你对高中生有什么忠告？](https://www.zhihu.com/question/2067607125015139300)
1. [为什么有些人存款已经有50万了，买一杯20元的奶茶还是要犹豫半天？](https://www.zhihu.com/question/2113663642373837300)
1. [为什么比起明确的拒绝，悬而未决的等待更容易让人焦虑？](https://www.zhihu.com/question/2064465999970281200)
1. [高校要求学生直播带货到晚 10 点，这种「教学改革」真能学到知识吗？会带来哪些问题？](https://www.zhihu.com/question/2117712232524014000)
1. [你觉得青稚和白小纯应该和好吗？](https://www.zhihu.com/question/2102546875958170600)
1. [为什么现在的人都没有好奇心和探索的欲望？](https://www.zhihu.com/question/57209112)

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
<!-- 最后更新时间 Mon Dec 21 2026 10:20:26 GMT+0800 (China Standard Time) -->

1. [习近平再次同这些领导人握手交流](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%86%8D%E6%AC%A1%E5%90%8C%E8%BF%99%E4%BA%9B%E9%A2%86%E5%AF%BC%E4%BA%BA%E6%8F%A1%E6%89%8B%E4%BA%A4%E6%B5%81%23&Refer=new_time)
1. [上海出租车司机称收入明显增加](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E5%87%BA%E7%A7%9F%E8%BD%A6%E5%8F%B8%E6%9C%BA%E7%A7%B0%E6%94%B6%E5%85%A5%E6%98%8E%E6%98%BE%E5%A2%9E%E5%8A%A0%23&t=31&band_rank=1&Refer=top)
1. [老虎踩塌冰面乱七八糟地跑了](https://s.weibo.com//weibo?q=%23%E8%80%81%E8%99%8E%E8%B8%A9%E5%A1%8C%E5%86%B0%E9%9D%A2%E4%B9%B1%E4%B8%83%E5%85%AB%E7%B3%9F%E5%9C%B0%E8%B7%91%E4%BA%86%23&t=31&band_rank=2&Refer=top)
1. [火鸟六号衔云归纪实影像](https://s.weibo.com//weibo?q=%23%E7%81%AB%E9%B8%9F%E5%85%AD%E5%8F%B7%E8%A1%94%E4%BA%91%E5%BD%92%E7%BA%AA%E5%AE%9E%E5%BD%B1%E5%83%8F%23&t=31&band_rank=3&Refer=top)
1. [张嘉益听到时代峰峻倒闭了人都不困了](https://s.weibo.com//weibo?q=%E5%BC%A0%E5%98%89%E7%9B%8A%E5%90%AC%E5%88%B0%E6%97%B6%E4%BB%A3%E5%B3%B0%E5%B3%BB%E5%80%92%E9%97%AD%E4%BA%86%E4%BA%BA%E9%83%BD%E4%B8%8D%E5%9B%B0%E4%BA%86&t=31&band_rank=4&Refer=top)
1. [PEL按闹分配处罚太傲慢](https://s.weibo.com//weibo?q=PEL%E6%8C%89%E9%97%B9%E5%88%86%E9%85%8D%E5%A4%84%E7%BD%9A%E5%A4%AA%E5%82%B2%E6%85%A2&t=31&band_rank=5&Refer=top)
1. [多位艺人没绷住](https://s.weibo.com//weibo?q=%E5%A4%9A%E4%BD%8D%E8%89%BA%E4%BA%BA%E6%B2%A1%E7%BB%B7%E4%BD%8F&t=31&band_rank=6&Refer=top)
1. [花3万多装的楼梯像满地掉头发](https://s.weibo.com//weibo?q=%E8%8A%B13%E4%B8%87%E5%A4%9A%E8%A3%85%E7%9A%84%E6%A5%BC%E6%A2%AF%E5%83%8F%E6%BB%A1%E5%9C%B0%E6%8E%89%E5%A4%B4%E5%8F%91&t=31&band_rank=7&Refer=top)
1. [清退网约车不合规人车没有妥协余地](https://s.weibo.com//weibo?q=%23%E6%B8%85%E9%80%80%E7%BD%91%E7%BA%A6%E8%BD%A6%E4%B8%8D%E5%90%88%E8%A7%84%E4%BA%BA%E8%BD%A6%E6%B2%A1%E6%9C%89%E5%A6%A5%E5%8D%8F%E4%BD%99%E5%9C%B0%23&t=31&band_rank=8&Refer=top)
1. [直接或推动返还财物3132.1亿元](https://s.weibo.com//weibo?q=%23%E7%9B%B4%E6%8E%A5%E6%88%96%E6%8E%A8%E5%8A%A8%E8%BF%94%E8%BF%98%E8%B4%A2%E7%89%A93132.1%E4%BA%BF%E5%85%83%23&t=31&band_rank=9&Refer=top)
1. [现在KTV已经不满足于给你放MV了](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8KTV%E5%B7%B2%E7%BB%8F%E4%B8%8D%E6%BB%A1%E8%B6%B3%E4%BA%8E%E7%BB%99%E4%BD%A0%E6%94%BEMV%E4%BA%86%23&t=31&band_rank=10&Refer=top)
1. [胡先煦李宛妲是圈内公开了吧](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E6%9D%8E%E5%AE%9B%E5%A6%B2%E6%98%AF%E5%9C%88%E5%86%85%E5%85%AC%E5%BC%80%E4%BA%86%E5%90%A7%23&t=31&band_rank=11&Refer=top)
1. [公务员等三类人员不得弹性延迟退休](https://s.weibo.com//weibo?q=%E5%85%AC%E5%8A%A1%E5%91%98%E7%AD%89%E4%B8%89%E7%B1%BB%E4%BA%BA%E5%91%98%E4%B8%8D%E5%BE%97%E5%BC%B9%E6%80%A7%E5%BB%B6%E8%BF%9F%E9%80%80%E4%BC%91&t=31&band_rank=12&Refer=top)
1. [张凌赫走秀把沈腾看兴奋了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E8%B5%B0%E7%A7%80%E6%8A%8A%E6%B2%88%E8%85%BE%E7%9C%8B%E5%85%B4%E5%A5%8B%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [白小纯粉丝](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%B2%89%E4%B8%9D&t=31&band_rank=14&Refer=top)
1. [佘诗曼母亲去世](https://s.weibo.com//weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%AF%8D%E4%BA%B2%E5%8E%BB%E4%B8%96%23&t=31&band_rank=15&Refer=top)
1. [胡先煦李宛妲恋爱时间线](https://s.weibo.com//weibo?q=%E8%83%A1%E5%85%88%E7%85%A6%E6%9D%8E%E5%AE%9B%E5%A6%B2%E6%81%8B%E7%88%B1%E6%97%B6%E9%97%B4%E7%BA%BF&t=31&band_rank=16&Refer=top)
1. [婴儿心脏手术被做肺组织剥离后病逝](https://s.weibo.com//weibo?q=%23%E5%A9%B4%E5%84%BF%E5%BF%83%E8%84%8F%E6%89%8B%E6%9C%AF%E8%A2%AB%E5%81%9A%E8%82%BA%E7%BB%84%E7%BB%87%E5%89%A5%E7%A6%BB%E5%90%8E%E7%97%85%E9%80%9D%23&t=31&band_rank=17&Refer=top)
1. [沈腾一上场台下众星笑得前仰后合](https://s.weibo.com//weibo?q=%23%E6%B2%88%E8%85%BE%E4%B8%80%E4%B8%8A%E5%9C%BA%E5%8F%B0%E4%B8%8B%E4%BC%97%E6%98%9F%E7%AC%91%E5%BE%97%E5%89%8D%E4%BB%B0%E5%90%8E%E5%90%88%23&t=31&band_rank=18&Refer=top)
1. [濒死病猪事件抓人只是第一步](https://s.weibo.com//weibo?q=%23%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B6%E6%8A%93%E4%BA%BA%E5%8F%AA%E6%98%AF%E7%AC%AC%E4%B8%80%E6%AD%A5%23&t=31&band_rank=19&Refer=top)
1. [金价有望涨至5000美元](https://s.weibo.com//weibo?q=%23%E9%87%91%E4%BB%B7%E6%9C%89%E6%9C%9B%E6%B6%A8%E8%87%B35000%E7%BE%8E%E5%85%83%23&t=31&band_rank=20&Refer=top)
1. [林允摔倒台下艺人的反应](https://s.weibo.com//weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E5%8F%B0%E4%B8%8B%E8%89%BA%E4%BA%BA%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=21&Refer=top)
1. [87版红楼梦晴雯扮演者去世](https://s.weibo.com//weibo?q=%2387%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E6%89%AE%E6%BC%94%E8%80%85%E5%8E%BB%E4%B8%96%23&t=31&band_rank=22&Refer=top)
1. [周深 给VIP之星们吓坏了](https://s.weibo.com//weibo?q=%E5%91%A8%E6%B7%B1%20%E7%BB%99VIP%E4%B9%8B%E6%98%9F%E4%BB%AC%E5%90%93%E5%9D%8F%E4%BA%86&t=31&band_rank=23&Refer=top)
1. [妻子连生两个孩子后决定考研](https://s.weibo.com//weibo?q=%23%E5%A6%BB%E5%AD%90%E8%BF%9E%E7%94%9F%E4%B8%A4%E4%B8%AA%E5%AD%A9%E5%AD%90%E5%90%8E%E5%86%B3%E5%AE%9A%E8%80%83%E7%A0%94%23&t=31&band_rank=24&Refer=top)
1. [知识到不了的地方病毒也到不了](https://s.weibo.com//weibo?q=%E7%9F%A5%E8%AF%86%E5%88%B0%E4%B8%8D%E4%BA%86%E7%9A%84%E5%9C%B0%E6%96%B9%E7%97%85%E6%AF%92%E4%B9%9F%E5%88%B0%E4%B8%8D%E4%BA%86&t=31&band_rank=25&Refer=top)
1. [猫去医院睁眼回家就眯眼](https://s.weibo.com//weibo?q=%E7%8C%AB%E5%8E%BB%E5%8C%BB%E9%99%A2%E7%9D%81%E7%9C%BC%E5%9B%9E%E5%AE%B6%E5%B0%B1%E7%9C%AF%E7%9C%BC&t=31&band_rank=26&Refer=top)
1. [林允把张凌赫合照放第一位](https://s.weibo.com//weibo?q=%23%E6%9E%97%E5%85%81%E6%8A%8A%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%90%88%E7%85%A7%E6%94%BE%E7%AC%AC%E4%B8%80%E4%BD%8D%23&t=31&band_rank=27&Refer=top)
1. [沙丘 2亿票房哭出200亿动静](https://s.weibo.com//weibo?q=%E6%B2%99%E4%B8%98%202%E4%BA%BF%E7%A5%A8%E6%88%BF%E5%93%AD%E5%87%BA200%E4%BA%BF%E5%8A%A8%E9%9D%99&t=31&band_rank=28&Refer=top)
1. [好事不发朋友圈算幸福者退让](https://s.weibo.com//weibo?q=%E5%A5%BD%E4%BA%8B%E4%B8%8D%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E7%AE%97%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9&t=31&band_rank=29&Refer=top)
1. [英伟达两大重磅消息](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E4%B8%A4%E5%A4%A7%E9%87%8D%E7%A3%85%E6%B6%88%E6%81%AF%23&t=31&band_rank=30&Refer=top)
1. [王楚然向孟子义展示掉了甲片的手指](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%90%91%E5%AD%9F%E5%AD%90%E4%B9%89%E5%B1%95%E7%A4%BA%E6%8E%89%E4%BA%86%E7%94%B2%E7%89%87%E7%9A%84%E6%89%8B%E6%8C%87%23&t=31&band_rank=31&Refer=top)
1. [PEL称对违规行为零容忍](https://s.weibo.com//weibo?q=%23PEL%E7%A7%B0%E5%AF%B9%E8%BF%9D%E8%A7%84%E8%A1%8C%E4%B8%BA%E9%9B%B6%E5%AE%B9%E5%BF%8D%23&t=31&band_rank=32&Refer=top)
1. [cp33](https://s.weibo.com//weibo?q=cp33&t=31&band_rank=33&Refer=top)
1. [经纪团队确认安雯去世](https://s.weibo.com//weibo?q=%23%E7%BB%8F%E7%BA%AA%E5%9B%A2%E9%98%9F%E7%A1%AE%E8%AE%A4%E5%AE%89%E9%9B%AF%E5%8E%BB%E4%B8%96%23&t=31&band_rank=34&Refer=top)
1. [白小纯回应进组](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%9B%9E%E5%BA%94%E8%BF%9B%E7%BB%84%23&t=31&band_rank=35&Refer=top)
1. [佘诗曼曾立遗嘱部分财产给母亲](https://s.weibo.com//weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%9B%BE%E7%AB%8B%E9%81%97%E5%98%B1%E9%83%A8%E5%88%86%E8%B4%A2%E4%BA%A7%E7%BB%99%E6%AF%8D%E4%BA%B2%23&t=31&band_rank=36&Refer=top)
1. [邻居开地暖我家跟着暖](https://s.weibo.com//weibo?q=%E9%82%BB%E5%B1%85%E5%BC%80%E5%9C%B0%E6%9A%96%E6%88%91%E5%AE%B6%E8%B7%9F%E7%9D%80%E6%9A%96&t=31&band_rank=37&Refer=top)
1. [AG粉丝怒喷综艺大于比赛](https://s.weibo.com//weibo?q=AG%E7%B2%89%E4%B8%9D%E6%80%92%E5%96%B7%E7%BB%BC%E8%89%BA%E5%A4%A7%E4%BA%8E%E6%AF%94%E8%B5%9B&t=31&band_rank=38&Refer=top)
1. [星涵cp上台发言镜头切孟子义](https://s.weibo.com//weibo?q=%23%E6%98%9F%E6%B6%B5cp%E4%B8%8A%E5%8F%B0%E5%8F%91%E8%A8%80%E9%95%9C%E5%A4%B4%E5%88%87%E5%AD%9F%E5%AD%90%E4%B9%89%23&t=31&band_rank=39&Refer=top)
1. [宫百万主人发言](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%8F%91%E8%A8%80%23&t=31&band_rank=40&Refer=top)
1. [过得好本身就得罪人](https://s.weibo.com//weibo?q=%E8%BF%87%E5%BE%97%E5%A5%BD%E6%9C%AC%E8%BA%AB%E5%B0%B1%E5%BE%97%E7%BD%AA%E4%BA%BA&t=31&band_rank=41&Refer=top)
1. [1元塑料凳背后是善款抽成团伙](https://s.weibo.com//weibo?q=%231%E5%85%83%E5%A1%91%E6%96%99%E5%87%B3%E8%83%8C%E5%90%8E%E6%98%AF%E5%96%84%E6%AC%BE%E6%8A%BD%E6%88%90%E5%9B%A2%E4%BC%99%23&t=31&band_rank=42&Refer=top)
1. [冬天空调开22度比30度更暖和](https://s.weibo.com//weibo?q=%23%E5%86%AC%E5%A4%A9%E7%A9%BA%E8%B0%83%E5%BC%8022%E5%BA%A6%E6%AF%9430%E5%BA%A6%E6%9B%B4%E6%9A%96%E5%92%8C%23&t=31&band_rank=43&Refer=top)
1. [微博之夜](https://s.weibo.com//weibo?q=%E5%BE%AE%E5%8D%9A%E4%B9%8B%E5%A4%9C&t=31&band_rank=44&Refer=top)
1. [一周4.5天工作制](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%91%A84.5%E5%A4%A9%E5%B7%A5%E4%BD%9C%E5%88%B6%23&t=31&band_rank=45&Refer=top)
1. [一地方医保局局长每次拨钱都受贿](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%9C%B0%E6%96%B9%E5%8C%BB%E4%BF%9D%E5%B1%80%E5%B1%80%E9%95%BF%E6%AF%8F%E6%AC%A1%E6%8B%A8%E9%92%B1%E9%83%BD%E5%8F%97%E8%B4%BF%23&t=31&band_rank=46&Refer=top)
1. [曼联11分垫底](https://s.weibo.com//weibo?q=%23%E6%9B%BC%E8%81%9411%E5%88%86%E5%9E%AB%E5%BA%95%23&t=31&band_rank=47&Refer=top)
1. [以色列又乱了](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E8%89%B2%E5%88%97%E5%8F%88%E4%B9%B1%E4%BA%86%23&t=31&band_rank=48&Refer=top)
1. [顾居居谈AG领域被处罚](https://s.weibo.com//weibo?q=%23%E9%A1%BE%E5%B1%85%E5%B1%85%E8%B0%88AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E5%A4%84%E7%BD%9A%23&t=31&band_rank=49&Refer=top)
1. [英伟达回应Anthropic限制AI研究](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%9B%9E%E5%BA%94Anthropic%E9%99%90%E5%88%B6AI%E7%A0%94%E7%A9%B6%23&t=31&band_rank=50&Refer=top)
1. [一个负责任大国自信站在世界舞台中央](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AA%E8%B4%9F%E8%B4%A3%E4%BB%BB%E5%A4%A7%E5%9B%BD%E8%87%AA%E4%BF%A1%E7%AB%99%E5%9C%A8%E4%B8%96%E7%95%8C%E8%88%9E%E5%8F%B0%E4%B8%AD%E5%A4%AE%23&Refer=new_time)
1. [佘诗曼母亲去世](https://s.weibo.com//weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%AF%8D%E4%BA%B2%E5%8E%BB%E4%B8%96%23&t=31&band_rank=1&Refer=top)
1. [PEL 领域](https://s.weibo.com//weibo?q=PEL%20%E9%A2%86%E5%9F%9F&t=31&band_rank=2&Refer=top)
1. [我国培育壮大高质量发展增长极](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E5%9F%B9%E8%82%B2%E5%A3%AE%E5%A4%A7%E9%AB%98%E8%B4%A8%E9%87%8F%E5%8F%91%E5%B1%95%E5%A2%9E%E9%95%BF%E6%9E%81%23&t=31&band_rank=3&Refer=top)
1. [沈腾黄景瑜知道自己闯祸了吗](https://s.weibo.com//weibo?q=%E6%B2%88%E8%85%BE%E9%BB%84%E6%99%AF%E7%91%9C%E7%9F%A5%E9%81%93%E8%87%AA%E5%B7%B1%E9%97%AF%E7%A5%B8%E4%BA%86%E5%90%97&t=31&band_rank=4&Refer=top)
1. [林允摔倒台下艺人的反应](https://s.weibo.com//weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E5%8F%B0%E4%B8%8B%E8%89%BA%E4%BA%BA%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=6&Refer=top)
1. [87版红楼梦晴雯扮演者去世](https://s.weibo.com//weibo?q=%2387%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E6%89%AE%E6%BC%94%E8%80%85%E5%8E%BB%E4%B8%96%23&t=31&band_rank=7&Refer=top)
1. [花3万多装的楼梯像满地掉头发](https://s.weibo.com//weibo?q=%E8%8A%B13%E4%B8%87%E5%A4%9A%E8%A3%85%E7%9A%84%E6%A5%BC%E6%A2%AF%E5%83%8F%E6%BB%A1%E5%9C%B0%E6%8E%89%E5%A4%B4%E5%8F%91&t=31&band_rank=8&Refer=top)
1. [2026星光大赏VIP之星](https://s.weibo.com//weibo?q=2026%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8FVIP%E4%B9%8B%E6%98%9F&t=31&band_rank=9&Refer=top)
1. [过得好本身就得罪人](https://s.weibo.com//weibo?q=%E8%BF%87%E5%BE%97%E5%A5%BD%E6%9C%AC%E8%BA%AB%E5%B0%B1%E5%BE%97%E7%BD%AA%E4%BA%BA&t=31&band_rank=10&Refer=top)
1. [孙千走得太好看了](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E8%B5%B0%E5%BE%97%E5%A4%AA%E5%A5%BD%E7%9C%8B%E4%BA%86%23&t=31&band_rank=11&Refer=top)
1. [自闭症儿子偷玩手机看做饭修驴蹄](https://s.weibo.com//weibo?q=%23%E8%87%AA%E9%97%AD%E7%97%87%E5%84%BF%E5%AD%90%E5%81%B7%E7%8E%A9%E6%89%8B%E6%9C%BA%E7%9C%8B%E5%81%9A%E9%A5%AD%E4%BF%AE%E9%A9%B4%E8%B9%84%23&t=31&band_rank=12&Refer=top)
1. [胡先煦截爆星光小赏](https://s.weibo.com//weibo?q=%E8%83%A1%E5%85%88%E7%85%A6%E6%88%AA%E7%88%86%E6%98%9F%E5%85%89%E5%B0%8F%E8%B5%8F&t=31&band_rank=13&Refer=top)
1. [张凌赫绷不住了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86%23&t=31&band_rank=14&Refer=top)
1. [十日终焉](https://s.weibo.com//weibo?q=%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89&t=31&band_rank=15&Refer=top)
1. [曼联](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%94&t=31&band_rank=16&Refer=top)
1. [许飞不是第一次因为不结尾款被告](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%8D%E6%98%AF%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9B%A0%E4%B8%BA%E4%B8%8D%E7%BB%93%E5%B0%BE%E6%AC%BE%E8%A2%AB%E5%91%8A%23&t=31&band_rank=18&Refer=top)
1. [AG领域强硬回应念ID](https://s.weibo.com//weibo?q=AG%E9%A2%86%E5%9F%9F%E5%BC%BA%E7%A1%AC%E5%9B%9E%E5%BA%94%E5%BF%B5ID&t=31&band_rank=19&Refer=top)
1. [考研](https://s.weibo.com//weibo?q=%E8%80%83%E7%A0%94&t=31&band_rank=20&Refer=top)
1. [邻居开地暖我家跟着暖](https://s.weibo.com//weibo?q=%E9%82%BB%E5%B1%85%E5%BC%80%E5%9C%B0%E6%9A%96%E6%88%91%E5%AE%B6%E8%B7%9F%E7%9D%80%E6%9A%96&t=31&band_rank=21&Refer=top)
1. [知识到不了的地方病毒也到不了](https://s.weibo.com//weibo?q=%E7%9F%A5%E8%AF%86%E5%88%B0%E4%B8%8D%E4%BA%86%E7%9A%84%E5%9C%B0%E6%96%B9%E7%97%85%E6%AF%92%E4%B9%9F%E5%88%B0%E4%B8%8D%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [穿袜子和不穿袜子哪种睡觉更香](https://s.weibo.com//weibo?q=%23%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%92%8C%E4%B8%8D%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%93%AA%E7%A7%8D%E7%9D%A1%E8%A7%89%E6%9B%B4%E9%A6%99%23&t=31&band_rank=23&Refer=top)
1. [明星们看王楚然黄景瑜的表情](https://s.weibo.com//weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%AC%E7%9C%8B%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%BB%84%E6%99%AF%E7%91%9C%E7%9A%84%E8%A1%A8%E6%83%85%23&t=31&band_rank=24&Refer=top)
1. [樊振东率队德甲11连胜](https://s.weibo.com//weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C%E7%8E%87%E9%98%9F%E5%BE%B7%E7%94%B211%E8%BF%9E%E8%83%9C%23&t=31&band_rank=25&Refer=top)
1. [黑龙江省纪委监委已对5人采取留置措施](https://s.weibo.com//weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E7%9C%81%E7%BA%AA%E5%A7%94%E7%9B%91%E5%A7%94%E5%B7%B2%E5%AF%B95%E4%BA%BA%E9%87%87%E5%8F%96%E7%95%99%E7%BD%AE%E6%8E%AA%E6%96%BD%23&t=31&band_rank=26&Refer=top)
1. [AG领域道歉](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%81%93%E6%AD%89%23&t=31&band_rank=27&Refer=top)
1. [冬天空调开22度比30度更暖和](https://s.weibo.com//weibo?q=%23%E5%86%AC%E5%A4%A9%E7%A9%BA%E8%B0%83%E5%BC%8022%E5%BA%A6%E6%AF%9430%E5%BA%A6%E6%9B%B4%E6%9A%96%E5%92%8C%23&t=31&band_rank=28&Refer=top)
1. [阿森纳vs曼联](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B3vs%E6%9B%BC%E8%81%94&t=31&band_rank=29&Refer=top)
1. [特朗普夫人发G20合影高市只露头发](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%A4%AB%E4%BA%BA%E5%8F%91G20%E5%90%88%E5%BD%B1%E9%AB%98%E5%B8%82%E5%8F%AA%E9%9C%B2%E5%A4%B4%E5%8F%91%23&t=31&band_rank=30&Refer=top)
1. [现在KTV已经不满足于给你放MV了](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8KTV%E5%B7%B2%E7%BB%8F%E4%B8%8D%E6%BB%A1%E8%B6%B3%E4%BA%8E%E7%BB%99%E4%BD%A0%E6%94%BEMV%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [Doran和Kanavi经纪公司发声](https://s.weibo.com//weibo?q=%23Doran%E5%92%8CKanavi%E7%BB%8F%E7%BA%AA%E5%85%AC%E5%8F%B8%E5%8F%91%E5%A3%B0%23&t=31&band_rank=32&Refer=top)
1. [约基奇怎么下滑成这样了](https://s.weibo.com//weibo?q=%23%E7%BA%A6%E5%9F%BA%E5%A5%87%E6%80%8E%E4%B9%88%E4%B8%8B%E6%BB%91%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [荣誉都是选手自己打出来的](https://s.weibo.com//weibo?q=%23%E8%8D%A3%E8%AA%89%E9%83%BD%E6%98%AF%E9%80%89%E6%89%8B%E8%87%AA%E5%B7%B1%E6%89%93%E5%87%BA%E6%9D%A5%E7%9A%84%23&t=31&band_rank=34&Refer=top)
1. [宫百万](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87&t=31&band_rank=35&Refer=top)
1. [关晓彤星光大赏坐第二排](https://s.weibo.com//weibo?q=%E5%85%B3%E6%99%93%E5%BD%A4%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%9D%90%E7%AC%AC%E4%BA%8C%E6%8E%92&t=31&band_rank=36&Refer=top)
1. [花稚](https://s.weibo.com//weibo?q=%E8%8A%B1%E7%A8%9A&t=31&band_rank=37&Refer=top)
1. [领域三冠王](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E4%B8%89%E5%86%A0%E7%8E%8B%23&t=31&band_rank=38&Refer=top)
1. [伞兵说青稚要毁了我啊](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E8%AF%B4%E9%9D%92%E7%A8%9A%E8%A6%81%E6%AF%81%E4%BA%86%E6%88%91%E5%95%8A%23&t=31&band_rank=39&Refer=top)
1. [田曦薇 星光演员](https://s.weibo.com//weibo?q=%E7%94%B0%E6%9B%A6%E8%96%87%20%E6%98%9F%E5%85%89%E6%BC%94%E5%91%98&t=31&band_rank=40&Refer=top)
1. [AG领域直播念不雅ID板子该打向谁](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5%E4%B8%8D%E9%9B%85ID%E6%9D%BF%E5%AD%90%E8%AF%A5%E6%89%93%E5%90%91%E8%B0%81%23&t=31&band_rank=41&Refer=top)
1. [专家称养老金提高将多重刺激消费](https://s.weibo.com//weibo?q=%23%E4%B8%93%E5%AE%B6%E7%A7%B0%E5%85%BB%E8%80%81%E9%87%91%E6%8F%90%E9%AB%98%E5%B0%86%E5%A4%9A%E9%87%8D%E5%88%BA%E6%BF%80%E6%B6%88%E8%B4%B9%23&t=31&band_rank=42&Refer=top)
1. [年轻人发朋友圈幸福者退让](https://s.weibo.com//weibo?q=%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9&t=31&band_rank=43&Refer=top)
1. [律师谈AG领域被禁赛](https://s.weibo.com//weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23&t=31&band_rank=44&Refer=top)
1. [阿森纳球迷担心曼联触底反弹](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B3%E7%90%83%E8%BF%B7%E6%8B%85%E5%BF%83%E6%9B%BC%E8%81%94%E8%A7%A6%E5%BA%95%E5%8F%8D%E5%BC%B9&t=31&band_rank=45&Refer=top)
1. [领域28岁了还能有多少年职业生涯](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F28%E5%B2%81%E4%BA%86%E8%BF%98%E8%83%BD%E6%9C%89%E5%A4%9A%E5%B0%91%E5%B9%B4%E8%81%8C%E4%B8%9A%E7%94%9F%E6%B6%AF%23&t=31&band_rank=46&Refer=top)
1. [张萌看了白小纯客串告别信](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%8B%E4%BA%86%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23&t=31&band_rank=47&Refer=top)
1. [曼联5保级之战](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%945%E4%BF%9D%E7%BA%A7%E4%B9%8B%E6%88%98&t=31&band_rank=48&Refer=top)
1. [伞稚](https://s.weibo.com//weibo?q=%E4%BC%9E%E7%A8%9A&t=31&band_rank=49&Refer=top)
1. [把试管婴儿当缺陷非蠢即坏](https://s.weibo.com//weibo?q=%23%E6%8A%8A%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E5%BD%93%E7%BC%BA%E9%99%B7%E9%9D%9E%E8%A0%A2%E5%8D%B3%E5%9D%8F%23&t=31&band_rank=50&Refer=top)
1. [PEL 领域](https://s.weibo.com//weibo?q=PEL%20%E9%A2%86%E5%9F%9F&t=31&band_rank=1&Refer=top)
1. [佘诗曼母亲去世](https://s.weibo.com//weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%AF%8D%E4%BA%B2%E5%8E%BB%E4%B8%96%23&t=31&band_rank=2&Refer=top)
1. [持续筑牢农业农村发展基础](https://s.weibo.com//weibo?q=%23%E6%8C%81%E7%BB%AD%E7%AD%91%E7%89%A2%E5%86%9C%E4%B8%9A%E5%86%9C%E6%9D%91%E5%8F%91%E5%B1%95%E5%9F%BA%E7%A1%80%23&t=31&band_rank=3&Refer=top)
1. [张凌赫绷不住了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86%23&t=31&band_rank=5&Refer=top)
1. [87版红楼梦晴雯扮演者去世](https://s.weibo.com//weibo?q=%2387%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E6%89%AE%E6%BC%94%E8%80%85%E5%8E%BB%E4%B8%96%23&t=31&band_rank=6&Refer=top)
1. [十日终焉](https://s.weibo.com//weibo?q=%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89&t=31&band_rank=7&Refer=top)
1. [过得好本身就得罪人](https://s.weibo.com//weibo?q=%E8%BF%87%E5%BE%97%E5%A5%BD%E6%9C%AC%E8%BA%AB%E5%B0%B1%E5%BE%97%E7%BD%AA%E4%BA%BA&t=31&band_rank=8&Refer=top)
1. [特朗普夫人发G20合影高市只露头发](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%A4%AB%E4%BA%BA%E5%8F%91G20%E5%90%88%E5%BD%B1%E9%AB%98%E5%B8%82%E5%8F%AA%E9%9C%B2%E5%A4%B4%E5%8F%91%23&t=31&band_rank=9&Refer=top)
1. [考研](https://s.weibo.com//weibo?q=%E8%80%83%E7%A0%94&t=31&band_rank=10&Refer=top)
1. [2026星光大赏VIP之星](https://s.weibo.com//weibo?q=2026%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8FVIP%E4%B9%8B%E6%98%9F&t=31&band_rank=11&Refer=top)
1. [林允摔倒台下艺人的反应](https://s.weibo.com//weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E5%8F%B0%E4%B8%8B%E8%89%BA%E4%BA%BA%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=12&Refer=top)
1. [PEL按闹分配处罚太傲慢](https://s.weibo.com//weibo?q=PEL%E6%8C%89%E9%97%B9%E5%88%86%E9%85%8D%E5%A4%84%E7%BD%9A%E5%A4%AA%E5%82%B2%E6%85%A2&t=31&band_rank=13&Refer=top)
1. [胡先煦截爆星光小赏](https://s.weibo.com//weibo?q=%E8%83%A1%E5%85%88%E7%85%A6%E6%88%AA%E7%88%86%E6%98%9F%E5%85%89%E5%B0%8F%E8%B5%8F&t=31&band_rank=14&Refer=top)
1. [曼联](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%94&t=31&band_rank=15&Refer=top)
1. [孙千走得太好看了](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E8%B5%B0%E5%BE%97%E5%A4%AA%E5%A5%BD%E7%9C%8B%E4%BA%86%23&t=31&band_rank=16&Refer=top)
1. [花3万多装的楼梯像满地掉头发](https://s.weibo.com//weibo?q=%E8%8A%B13%E4%B8%87%E5%A4%9A%E8%A3%85%E7%9A%84%E6%A5%BC%E6%A2%AF%E5%83%8F%E6%BB%A1%E5%9C%B0%E6%8E%89%E5%A4%B4%E5%8F%91&t=31&band_rank=17&Refer=top)
1. [自闭症儿子偷玩手机看做饭修驴蹄](https://s.weibo.com//weibo?q=%23%E8%87%AA%E9%97%AD%E7%97%87%E5%84%BF%E5%AD%90%E5%81%B7%E7%8E%A9%E6%89%8B%E6%9C%BA%E7%9C%8B%E5%81%9A%E9%A5%AD%E4%BF%AE%E9%A9%B4%E8%B9%84%23&t=31&band_rank=18&Refer=top)
1. [AG领域道歉](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%81%93%E6%AD%89%23&t=31&band_rank=19&Refer=top)
1. [把试管婴儿当缺陷非蠢即坏](https://s.weibo.com//weibo?q=%23%E6%8A%8A%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E5%BD%93%E7%BC%BA%E9%99%B7%E9%9D%9E%E8%A0%A2%E5%8D%B3%E5%9D%8F%23&t=31&band_rank=20&Refer=top)
1. [明星们看王楚然黄景瑜的表情](https://s.weibo.com//weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%AC%E7%9C%8B%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%BB%84%E6%99%AF%E7%91%9C%E7%9A%84%E8%A1%A8%E6%83%85%23&t=31&band_rank=21&Refer=top)
1. [田曦薇 星光演员](https://s.weibo.com//weibo?q=%E7%94%B0%E6%9B%A6%E8%96%87%20%E6%98%9F%E5%85%89%E6%BC%94%E5%91%98&t=31&band_rank=22&Refer=top)
1. [花稚](https://s.weibo.com//weibo?q=%E8%8A%B1%E7%A8%9A&t=31&band_rank=23&Refer=top)
1. [宫百万](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87&t=31&band_rank=24&Refer=top)
1. [青稚伞兵单挑](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BC%9E%E5%85%B5%E5%8D%95%E6%8C%91%23&t=31&band_rank=26&Refer=top)
1. [AG领域强硬回应念ID](https://s.weibo.com//weibo?q=AG%E9%A2%86%E5%9F%9F%E5%BC%BA%E7%A1%AC%E5%9B%9E%E5%BA%94%E5%BF%B5ID&t=31&band_rank=27&Refer=top)
1. [张萌看了白小纯客串告别信](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%8B%E4%BA%86%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23&t=31&band_rank=28&Refer=top)
1. [穿袜子和不穿袜子哪种睡觉更香](https://s.weibo.com//weibo?q=%23%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%92%8C%E4%B8%8D%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%93%AA%E7%A7%8D%E7%9D%A1%E8%A7%89%E6%9B%B4%E9%A6%99%23&t=31&band_rank=29&Refer=top)
1. [吴小姐韩代发文](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%B0%8F%E5%A7%90%E9%9F%A9%E4%BB%A3%E5%8F%91%E6%96%87%23&t=31&band_rank=30&Refer=top)
1. [AG领域被禁赛](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23&t=31&band_rank=32&Refer=top)
1. [领域28岁了还能有多少年职业生涯](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F28%E5%B2%81%E4%BA%86%E8%BF%98%E8%83%BD%E6%9C%89%E5%A4%9A%E5%B0%91%E5%B9%B4%E8%81%8C%E4%B8%9A%E7%94%9F%E6%B6%AF%23&t=31&band_rank=33&Refer=top)
1. [白小纯进组了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9B%E7%BB%84%E4%BA%86%23&t=31&band_rank=34&Refer=top)
1. [樊振东率队德甲11连胜](https://s.weibo.com//weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C%E7%8E%87%E9%98%9F%E5%BE%B7%E7%94%B211%E8%BF%9E%E8%83%9C%23&t=31&band_rank=35&Refer=top)
1. [谁让王楚然林一唱歌的](https://s.weibo.com//weibo?q=%23%E8%B0%81%E8%AE%A9%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%9E%97%E4%B8%80%E5%94%B1%E6%AD%8C%E7%9A%84%23&t=31&band_rank=37&Refer=top)
1. [婴儿心脏手术被做肺组织剥离后病逝](https://s.weibo.com//weibo?q=%23%E5%A9%B4%E5%84%BF%E5%BF%83%E8%84%8F%E6%89%8B%E6%9C%AF%E8%A2%AB%E5%81%9A%E8%82%BA%E7%BB%84%E7%BB%87%E5%89%A5%E7%A6%BB%E5%90%8E%E7%97%85%E9%80%9D%23&t=31&band_rank=38&Refer=top)
1. [领域粉丝群回应](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E7%B2%89%E4%B8%9D%E7%BE%A4%E5%9B%9E%E5%BA%94%23&t=31&band_rank=39&Refer=top)
1. [伞兵说青稚要毁了我啊](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E8%AF%B4%E9%9D%92%E7%A8%9A%E8%A6%81%E6%AF%81%E4%BA%86%E6%88%91%E5%95%8A%23&t=31&band_rank=40&Refer=top)
1. [秦牛正威回应冠夫姓](https://s.weibo.com//weibo?q=%23%E7%A7%A6%E7%89%9B%E6%AD%A3%E5%A8%81%E5%9B%9E%E5%BA%94%E5%86%A0%E5%A4%AB%E5%A7%93%23&t=31&band_rank=41&Refer=top)
1. [年轻人发朋友圈幸福者退让](https://s.weibo.com//weibo?q=%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9&t=31&band_rank=42&Refer=top)
1. [律师谈AG领域被禁赛](https://s.weibo.com//weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23&t=31&band_rank=43&Refer=top)
1. [王嘉尔直播晒1116万未读消息](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E7%9B%B4%E6%92%AD%E6%99%921116%E4%B8%87%E6%9C%AA%E8%AF%BB%E6%B6%88%E6%81%AF%23&t=31&band_rank=44&Refer=top)
1. [章莹颖案凶手女友冒死窃听](https://s.weibo.com//weibo?q=%E7%AB%A0%E8%8E%B9%E9%A2%96%E6%A1%88%E5%87%B6%E6%89%8B%E5%A5%B3%E5%8F%8B%E5%86%92%E6%AD%BB%E7%AA%83%E5%90%AC&t=31&band_rank=45&Refer=top)
1. [伞稚](https://s.weibo.com//weibo?q=%E4%BC%9E%E7%A8%9A&t=31&band_rank=46&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=47&Refer=top)
1. [北京人 黑色羽绒服](https://s.weibo.com//weibo?q=%E5%8C%97%E4%BA%AC%E4%BA%BA%20%E9%BB%91%E8%89%B2%E7%BE%BD%E7%BB%92%E6%9C%8D&t=31&band_rank=48&Refer=top)
1. [许飞不是第一次因为不结尾款被告](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%8D%E6%98%AF%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9B%A0%E4%B8%BA%E4%B8%8D%E7%BB%93%E5%B0%BE%E6%AC%BE%E8%A2%AB%E5%91%8A%23&t=31&band_rank=49&Refer=top)
1. [黑龙江省纪委监委已对5人采取留置措施](https://s.weibo.com//weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E7%9C%81%E7%BA%AA%E5%A7%94%E7%9B%91%E5%A7%94%E5%B7%B2%E5%AF%B95%E4%BA%BA%E9%87%87%E5%8F%96%E7%95%99%E7%BD%AE%E6%8E%AA%E6%96%BD%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
