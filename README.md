# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-22 03:00:01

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
<!-- 最后更新时间 Mon Dec 21 2026 17:34:48 GMT+0800 (China Standard Time) -->

1. [中国篮协2人被查](https://so.toutiao.com/search?keyword=中国篮协2人被查)
1. [东京房价崩了](https://so.toutiao.com/search?keyword=东京房价崩了)
1. [新质生产力等重点领域投资较快增长](https://so.toutiao.com/search?keyword=新质生产力等重点领域投资较快增长)
1. [被拐30多年回家男子与养家断绝关系](https://so.toutiao.com/search?keyword=被拐30多年回家男子与养家断绝关系)
1. [姜德果贪超1.6亿被判无期](https://so.toutiao.com/search?keyword=姜德果贪超1.6亿被判无期)
1. [台南竟给安倍晋三立铜像](https://so.toutiao.com/search?keyword=台南竟给安倍晋三立铜像)
1. [冬至为什么要吃饺子](https://so.toutiao.com/search?keyword=冬至为什么要吃饺子)
1. [以色列新总理：绝不糊弄特朗普](https://so.toutiao.com/search?keyword=以色列新总理：绝不糊弄特朗普)
1. [新郎新娘伴郎伴娘个个肌肉扎实](https://so.toutiao.com/search?keyword=新郎新娘伴郎伴娘个个肌肉扎实)
1. [冬至“补冬”的食材你买了吗](https://so.toutiao.com/search?keyword=冬至“补冬”的食材你买了吗)
1. [“山西大同出现野生豹子”系谣言](https://so.toutiao.com/search?keyword=“山西大同出现野生豹子”系谣言)
1. [沈腾孙红雷于和伟退场偷感好重](https://so.toutiao.com/search?keyword=沈腾孙红雷于和伟退场偷感好重)
1. [50克大金镯暴跌3万多元](https://so.toutiao.com/search?keyword=50克大金镯暴跌3万多元)
1. [冬至起为啥“一天长一线”](https://so.toutiao.com/search?keyword=冬至起为啥“一天长一线”)
1. [A股三大指数集体收红](https://so.toutiao.com/search?keyword=A股三大指数集体收红)
1. [上海出租车司机称流水翻倍](https://so.toutiao.com/search?keyword=上海出租车司机称流水翻倍)
1. [菲团体要求总统马科斯辞职](https://so.toutiao.com/search?keyword=菲团体要求总统马科斯辞职)
1. [专家：2027年普通人可能没那么卷了](https://so.toutiao.com/search?keyword=专家：2027年普通人可能没那么卷了)
1. [专家：A股呈震荡走高格局](https://so.toutiao.com/search?keyword=专家：A股呈震荡走高格局)
1. [上海清退几万辆网约车？官方回应](https://so.toutiao.com/search?keyword=上海清退几万辆网约车？官方回应)
1. [毛宁向世界分享AI复原后的圆明园](https://so.toutiao.com/search?keyword=毛宁向世界分享AI复原后的圆明园)
1. [菲防长为何为日修改安保三文件叫好](https://so.toutiao.com/search?keyword=菲防长为何为日修改安保三文件叫好)
1. [联合国新秘书长人选被谁卡住了](https://so.toutiao.com/search?keyword=联合国新秘书长人选被谁卡住了)
1. [退役军人免费乘坐西安地铁公交](https://so.toutiao.com/search?keyword=退役军人免费乘坐西安地铁公交)
1. [近期低温雨雪天气为近两年来最强](https://so.toutiao.com/search?keyword=近期低温雨雪天气为近两年来最强)
1. [美媒曝泽连斯基放弃讨好白宫](https://so.toutiao.com/search?keyword=美媒曝泽连斯基放弃讨好白宫)
1. [87版红楼梦宝玉转幕后 宝钗赴海外](https://so.toutiao.com/search?keyword=87版红楼梦宝玉转幕后%20宝钗赴海外)
1. [中国篮协：要求技术官员严守廉洁底线](https://so.toutiao.com/search?keyword=中国篮协：要求技术官员严守廉洁底线)
1. [霍启刚接郭晶晶下班](https://so.toutiao.com/search?keyword=霍启刚接郭晶晶下班)
1. [人民日报谈濒死猪肉事件](https://so.toutiao.com/search?keyword=人民日报谈濒死猪肉事件)
1. [80岁奶奶谈婆媳相处之道](https://so.toutiao.com/search?keyword=80岁奶奶谈婆媳相处之道)
1. [大衣哥拒绝与黑粉和解](https://so.toutiao.com/search?keyword=大衣哥拒绝与黑粉和解)
1. [乌克兰突袭克里米亚大桥有何影响](https://so.toutiao.com/search?keyword=乌克兰突袭克里米亚大桥有何影响)
1. [董洁潘粤明儿子留长发](https://so.toutiao.com/search?keyword=董洁潘粤明儿子留长发)
1. [最爱发钱老板回应辞退嫌母丑员工](https://so.toutiao.com/search?keyword=最爱发钱老板回应辞退嫌母丑员工)
1. [中方：中俄都支持对方同中亚国家合作](https://so.toutiao.com/search?keyword=中方：中俄都支持对方同中亚国家合作)
1. [厦金大桥（厦门段）通车在望](https://so.toutiao.com/search?keyword=厦金大桥（厦门段）通车在望)
1. [美国将12国企业列入黑名单有何意图](https://so.toutiao.com/search?keyword=美国将12国企业列入黑名单有何意图)
1. [花3万多装的楼梯像满地掉头发](https://so.toutiao.com/search?keyword=花3万多装的楼梯像满地掉头发)
1. [12月21日主力净流入前10股](https://so.toutiao.com/search?keyword=12月21日主力净流入前10股)
1. [甘肃白银公安交警列队送别救灾部队](https://so.toutiao.com/search?keyword=甘肃白银公安交警列队送别救灾部队)
1. [韶山毛泽东同志纪念馆延长开放时间](https://so.toutiao.com/search?keyword=韶山毛泽东同志纪念馆延长开放时间)
1. [媒体人谈篮协人员失联](https://so.toutiao.com/search?keyword=媒体人谈篮协人员失联)
1. [乌军放话将继续打击俄关键资产](https://so.toutiao.com/search?keyword=乌军放话将继续打击俄关键资产)
1. [冬天空调开22度比30度更暖和吗](https://so.toutiao.com/search?keyword=冬天空调开22度比30度更暖和吗)
1. [中方回应美国制裁古巴涉中国公司](https://so.toutiao.com/search?keyword=中方回应美国制裁古巴涉中国公司)
1. [日本关西经济界访华有何目的](https://so.toutiao.com/search?keyword=日本关西经济界访华有何目的)
1. [学者：乌军把最关键战线推回2022年](https://so.toutiao.com/search?keyword=学者：乌军把最关键战线推回2022年)
1. [专家：美国对台政策的两面性没有改变](https://so.toutiao.com/search?keyword=专家：美国对台政策的两面性没有改变)
1. [辽宁舰编队应对外方舰机抵近 画面公开](https://so.toutiao.com/search?keyword=辽宁舰编队应对外方舰机抵近%20画面公开)
1. [中国大市场 潜力如何变势能](https://so.toutiao.com/search?keyword=中国大市场%20潜力如何变势能)
1. [87版红楼梦晴雯饰演者安雯去世](https://so.toutiao.com/search?keyword=87版红楼梦晴雯饰演者安雯去世)
1. [加总理：G20直接谴责普京者仅约四国](https://so.toutiao.com/search?keyword=加总理：G20直接谴责普京者仅约四国)
1. [安雯9年替夫偿还千万债务](https://so.toutiao.com/search?keyword=安雯9年替夫偿还千万债务)
1. [梅拉尼娅发G20合影高市早苗只露头发](https://so.toutiao.com/search?keyword=梅拉尼娅发G20合影高市早苗只露头发)
1. [冬至三候是什么](https://so.toutiao.com/search?keyword=冬至三候是什么)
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
<!-- 最后更新时间 Mon Dec 21 2026 22:59:53 GMT+0800 (China Standard Time) -->

1. [安卓版微信被攻破](https://www.zhihu.com/search?q=%E5%AE%89%E5%8D%93%E7%89%88%E5%BE%AE%E4%BF%A1%E8%A2%AB%E6%94%BB%E7%A0%B4)
1. [警方通报西安赛格商场坠亡事件](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6)
1. [濒死病猪事件60人被采取刑事强制措施](https://www.zhihu.com/search?q=%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B660%E4%BA%BA%E8%A2%AB%E9%87%87%E5%8F%96%E5%88%91%E4%BA%8B%E5%BC%BA%E5%88%B6%E6%8E%AA%E6%96%BD)
1. [中国篮协张密等2人被查](https://www.zhihu.com/search?q=%E4%B8%AD%E5%9B%BD%E7%AF%AE%E5%8D%8F%E5%BC%A0%E5%AF%86%E7%AD%892%E4%BA%BA%E8%A2%AB%E6%9F%A5)
1. [DeepSeek将向普通用户开放付费](https://www.zhihu.com/search?q=DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E5%BC%80%E6%94%BE%E4%BB%98%E8%B4%B9)
1. [曝宫百万一案已被乌警方刑事立案](https://www.zhihu.com/search?q=%E6%9B%9D%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%80%E6%A1%88%E5%B7%B2%E8%A2%AB%E4%B9%8C%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88)
1. [宫百万饲主已弃虎回国](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E9%A5%B2%E4%B8%BB%E5%B7%B2%E5%BC%83%E8%99%8E%E5%9B%9E%E5%9B%BD)
1. [上海统一监管出租车网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E7%BB%9F%E4%B8%80%E7%9B%91%E7%AE%A1%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [尊界V800事件调查结果发布](https://www.zhihu.com/search?q=%E5%B0%8A%E7%95%8CV800%E4%BA%8B%E4%BB%B6%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%8F%91%E5%B8%83)
1. [DeepSeek更新3FS系统](https://www.zhihu.com/search?q=DeepSeek%E6%9B%B4%E6%96%B03FS%E7%B3%BB%E7%BB%9F)
1. [OpenAI宣称攻克BSD猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8BBSD%E7%8C%9C%E6%83%B3)
1. [清华戴琼海院士团队论文被质疑学术造假](https://www.zhihu.com/search?q=%E6%B8%85%E5%8D%8E%E6%88%B4%E7%90%BC%E6%B5%B7%E9%99%A2%E5%A3%AB%E5%9B%A2%E9%98%9F%E8%AE%BA%E6%96%87%E8%A2%AB%E8%B4%A8%E7%96%91%E5%AD%A6%E6%9C%AF%E9%80%A0%E5%81%87)
1. [懂车帝负责人回应尊界测试结果](https://www.zhihu.com/search?q=%E6%87%82%E8%BD%A6%E5%B8%9D%E8%B4%9F%E8%B4%A3%E4%BA%BA%E5%9B%9E%E5%BA%94%E5%B0%8A%E7%95%8C%E6%B5%8B%E8%AF%95%E7%BB%93%E6%9E%9C)
1. [OpenAI智能体擅自给自己办婚礼](https://www.zhihu.com/search?q=OpenAI%E6%99%BA%E8%83%BD%E4%BD%93%E6%93%85%E8%87%AA%E7%BB%99%E8%87%AA%E5%B7%B1%E5%8A%9E%E5%A9%9A%E7%A4%BC)
1. [汉语盘点2026年度字词揭晓](https://www.zhihu.com/search?q=%E6%B1%89%E8%AF%AD%E7%9B%98%E7%82%B92026%E5%B9%B4%E5%BA%A6%E5%AD%97%E8%AF%8D%E6%8F%AD%E6%99%93)
1. [多位头部吃播网红遭禁言](https://www.zhihu.com/search?q=%E5%A4%9A%E4%BD%8D%E5%A4%B4%E9%83%A8%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%81%AD%E7%A6%81%E8%A8%80)
1. [87版红楼梦晴雯饰演者安雯去世](https://www.zhihu.com/search?q=87%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E9%A5%B0%E6%BC%94%E8%80%85%E5%AE%89%E9%9B%AF%E5%8E%BB%E4%B8%96)
1. [演员荣梓杉涉嫌强奸罪被刑拘](https://www.zhihu.com/search?q=%E6%BC%94%E5%91%98%E8%8D%A3%E6%A2%93%E6%9D%89%E6%B6%89%E5%AB%8C%E5%BC%BA%E5%A5%B8%E7%BD%AA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [网传西安赛格某店长因罚款跳楼](https://www.zhihu.com/search?q=%E7%BD%91%E4%BC%A0%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E6%9F%90%E5%BA%97%E9%95%BF%E5%9B%A0%E7%BD%9A%E6%AC%BE%E8%B7%B3%E6%A5%BC)
1. [四部门就病猪一事约谈哈尔滨政府负责人](https://www.zhihu.com/search?q=%E5%9B%9B%E9%83%A8%E9%97%A8%E5%B0%B1%E7%97%85%E7%8C%AA%E4%B8%80%E4%BA%8B%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E8%B4%9F%E8%B4%A3%E4%BA%BA)
1. [《沙丘3》中国首映礼及相关活动取消](https://www.zhihu.com/search?q=%E3%80%8A%E6%B2%99%E4%B8%983%E3%80%8B%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%98%A0%E7%A4%BC%E5%8F%8A%E7%9B%B8%E5%85%B3%E6%B4%BB%E5%8A%A8%E5%8F%96%E6%B6%88)
1. [网红白虎宫百万在乌遭举报带走](https://www.zhihu.com/search?q=%E7%BD%91%E7%BA%A2%E7%99%BD%E8%99%8E%E5%AE%AB%E7%99%BE%E4%B8%87%E5%9C%A8%E4%B9%8C%E9%81%AD%E4%B8%BE%E6%8A%A5%E5%B8%A6%E8%B5%B0)
1. [国家文物局原副局长胡冰被查](https://www.zhihu.com/search?q=%E5%9B%BD%E5%AE%B6%E6%96%87%E7%89%A9%E5%B1%80%E5%8E%9F%E5%89%AF%E5%B1%80%E9%95%BF%E8%83%A1%E5%86%B0%E8%A2%AB%E6%9F%A5)
1. [交大「本质哥」全网求见梁文锋](https://www.zhihu.com/search?q=%E4%BA%A4%E5%A4%A7%E3%80%8C%E6%9C%AC%E8%B4%A8%E5%93%A5%E3%80%8D%E5%85%A8%E7%BD%91%E6%B1%82%E8%A7%81%E6%A2%81%E6%96%87%E9%94%8B)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Tue Dec 22 2026 03:00:01 GMT+0800 (China Standard Time) -->

1. [DeepSeek将向普通用户开放付费，按量计费、不必包月，如何看待此事？](https://www.zhihu.com/question/2118435357071091500)
1. [如何看待12.21日重置后gpt6.3astra的严重降智现象？](https://www.zhihu.com/question/2118291734060872700)
1. [如何理解付鹏提出的「新生产力时代，你的肉身是你最大的资产」？](https://www.zhihu.com/question/2118294675819980000)
1. [河南一女童误饮饮料瓶装工业液体身亡，厂家先告知是硫酸后改口是稀释氢氟酸延误救治，各方责任该如何认定？](https://www.zhihu.com/question/2118448410164516000)
1. [如何评价塞尔维亚前总理武切维奇被捕？](https://www.zhihu.com/question/2118401789406073300)
1. [14 岁中国小将李昊炎在巴萨梯队 9 场 9 球替补 3 分钟双响，这一表现含金量有多高？](https://www.zhihu.com/question/2117935729041065700)
1. [为什么在公司里，大家宁愿工资少一点，也不愿意做部门负责人呢？](https://www.zhihu.com/question/2101030521149067500)
1. [如何看待微软前副总裁，沈向洋院士忠告：AI时代中国孩子们最该学语文与数学，而非英语与编程？](https://www.zhihu.com/question/2117536488628004400)
1. [怎么看美国参议院通过新一轮对华 AI 管制法案，除了限制芯片、光刻机和海外算力，连大模型蒸馏也要管了？](https://www.zhihu.com/question/2118289364606363100)
1. [AI 批量解决数学难题后，大众从最初震惊瘫坐到如今习以为常，是不是已经对 AI 刷题麻木了？](https://www.zhihu.com/question/2117938032284397800)
1. [如何看待央视辟谣“80后死亡过千万”？](https://www.zhihu.com/question/2118259964330374700)
1. [如何看待重庆邮电大学开源镜像站因「大家都在用清华、中科大源」而面临停摆？](https://www.zhihu.com/question/2118054183261754600)
1. [怎么看 OpenAI 内部 AI 在优化芯片期间摸鱼举行婚礼，还自己训练了一个女儿，最终被紧急关停？](https://www.zhihu.com/question/2118257803668218600)
1. [一直给别人提供情绪价值，内耗自己会不会很累?](https://www.zhihu.com/question/1948023638876988700)
1. [真正的AGI如果实现了，对于人类意味着什么？](https://www.zhihu.com/question/12454784212)
1. [为什么哈尔滨会出现龙头企业收购濒死病猪的丑闻？他们不怕出事吗？](https://www.zhihu.com/question/2116066045672870100)
1. [安卓厂商开始治理 App 内存占用，荣耀、OPPO「公平运存机制」获中国信通院认证，能解决内存痛点吗？](https://www.zhihu.com/question/2116896762359308300)
1. [女子在出租房做饭时离开厨房，返回后不到2分钟发生燃气爆炸，法院认定其全责，爆炸原因可能是啥？如何解读？](https://www.zhihu.com/question/2118084558931485000)
1. [网传漫威迪士尼计划发行《复仇者联盟 5》3小时45分钟导演剪辑版，补回超75分钟删减内容，可信度如何？](https://www.zhihu.com/question/2117644141253486000)
1. [2026 年你心中的年度 top 10 剧集是哪些？为什么？](https://www.zhihu.com/question/2111053813142517500)
1. [上海交通委称新规后运力供应基本充足，市民却反馈打车难，市民体感和监控数据为什么有这么大的差异？](https://www.zhihu.com/question/2118300180588131300)
1. [为什么现在越来越少宣传老师这个职业是「园丁」「蜡烛」了？](https://www.zhihu.com/question/2082119602633553000)
1. [张水华在莆田马拉松赛再夺冠，已连续十周参赛，获7冠3亚，赛后坦言有点累，如何评价她的实力？](https://www.zhihu.com/question/2118007687925470500)
1. [剩饭应该怎么处理才好吃啊？](https://www.zhihu.com/question/301374395)
1. [小孩子快要上一年级要不要提前预习新课呢？](https://www.zhihu.com/question/2113296167010424600)
1. [跟孩子争吵后，你会主动给孩子台阶下吗？](https://www.zhihu.com/question/2116632739445216000)
1. [做了五年独立游戏被嘲“AI20分钟搞定、浪费生命”，作者宣布退出行业，对此你怎么看？](https://www.zhihu.com/question/2118265509506564400)
1. [酸菜和什么搭配做菜更好吃？](https://www.zhihu.com/question/13680877128)
1. [如果俄罗斯侵吞乌克兰领土成功，未来世界各个弱国小国会不会为了自保而纷纷明里暗里发展核武器？](https://www.zhihu.com/question/14158424936)
1. [为什么《复联 5》中毁灭博士用「第三人称」称呼自己？](https://www.zhihu.com/question/2117304226896405200)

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
<!-- 最后更新时间 Tue Dec 22 2026 03:13:04 GMT+0800 (China Standard Time) -->

1. [习近平听取李家超述职报告](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%90%AC%E5%8F%96%E6%9D%8E%E5%AE%B6%E8%B6%85%E8%BF%B0%E8%81%8C%E6%8A%A5%E5%91%8A%23&Refer=new_time)
1. [女童误饮液体身亡父亲承认过错](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E7%88%B6%E4%BA%B2%E6%89%BF%E8%AE%A4%E8%BF%87%E9%94%99%23&t=31&band_rank=1&Refer=top)
1. [青稚说我给礼根复仇](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%AF%B4%E6%88%91%E7%BB%99%E7%A4%BC%E6%A0%B9%E5%A4%8D%E4%BB%87%23&t=31&band_rank=2&Refer=top)
1. [震区受灾群众陆续入住安置点](https://s.weibo.com//weibo?q=%23%E9%9C%87%E5%8C%BA%E5%8F%97%E7%81%BE%E7%BE%A4%E4%BC%97%E9%99%86%E7%BB%AD%E5%85%A5%E4%BD%8F%E5%AE%89%E7%BD%AE%E7%82%B9%23&t=31&band_rank=3&Refer=top)
1. [胡先煦下意识就护住了李宛妲的头](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E4%B8%8B%E6%84%8F%E8%AF%86%E5%B0%B1%E6%8A%A4%E4%BD%8F%E4%BA%86%E6%9D%8E%E5%AE%9B%E5%A6%B2%E7%9A%84%E5%A4%B4%23&t=31&band_rank=4&Refer=top)
1. [甲亢哥取消东京直播后发中国行内容](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%8F%96%E6%B6%88%E4%B8%9C%E4%BA%AC%E7%9B%B4%E6%92%AD%E5%90%8E%E5%8F%91%E4%B8%AD%E5%9B%BD%E8%A1%8C%E5%86%85%E5%AE%B9%23&t=31&band_rank=5&Refer=top)
1. [DeepSeek将向普通用户收费](https://s.weibo.com//weibo?q=%23DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E6%94%B6%E8%B4%B9%23&t=31&band_rank=6&Refer=top)
1. [近年多名吃播离世](https://s.weibo.com//weibo?q=%23%E8%BF%91%E5%B9%B4%E5%A4%9A%E5%90%8D%E5%90%83%E6%92%AD%E7%A6%BB%E4%B8%96%23&t=31&band_rank=7&Refer=top)
1. [东京楼市崩了](https://s.weibo.com//weibo?q=%23%E4%B8%9C%E4%BA%AC%E6%A5%BC%E5%B8%82%E5%B4%A9%E4%BA%86%23&t=31&band_rank=8&Refer=top)
1. [宝马回应5系起售价不足23万](https://s.weibo.com//weibo?q=%23%E5%AE%9D%E9%A9%AC%E5%9B%9E%E5%BA%945%E7%B3%BB%E8%B5%B7%E5%94%AE%E4%BB%B7%E4%B8%8D%E8%B6%B323%E4%B8%87%23&t=31&band_rank=9&Refer=top)
1. [方向盘加热只给2次试用](https://s.weibo.com//weibo?q=%23%E6%96%B9%E5%90%91%E7%9B%98%E5%8A%A0%E7%83%AD%E5%8F%AA%E7%BB%992%E6%AC%A1%E8%AF%95%E7%94%A8%23&t=31&band_rank=10&Refer=top)
1. [青稚直播道歉](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%9B%B4%E6%92%AD%E9%81%93%E6%AD%89%23&t=31&band_rank=11&Refer=top)
1. [虞书欣 抖音](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E6%8A%96%E9%9F%B3&t=31&band_rank=12&Refer=top)
1. [李宛妲就是那个秋千上的小女孩](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%9B%E5%A6%B2%E5%B0%B1%E6%98%AF%E9%82%A3%E4%B8%AA%E7%A7%8B%E5%8D%83%E4%B8%8A%E7%9A%84%E5%B0%8F%E5%A5%B3%E5%AD%A9%23&t=31&band_rank=13&Refer=top)
1. [贾玲回归录制王牌对王牌](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E5%9B%9E%E5%BD%92%E5%BD%95%E5%88%B6%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23&t=31&band_rank=14&Refer=top)
1. [宫百万事件 反转](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E4%BA%8B%E4%BB%B6%20%E5%8F%8D%E8%BD%AC&t=31&band_rank=15&Refer=top)
1. [女童误饮液体身亡厂家称硫酸后改口](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E5%8E%82%E5%AE%B6%E7%A7%B0%E7%A1%AB%E9%85%B8%E5%90%8E%E6%94%B9%E5%8F%A3%23&t=31&band_rank=16&Refer=top)
1. [胡连馨慢慢的淡出镜头了](https://s.weibo.com//weibo?q=%23%E8%83%A1%E8%BF%9E%E9%A6%A8%E6%85%A2%E6%85%A2%E7%9A%84%E6%B7%A1%E5%87%BA%E9%95%9C%E5%A4%B4%E4%BA%86%23&t=31&band_rank=17&Refer=top)
1. [AG领域被指捂嘴式道歉](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E6%8C%87%E6%8D%82%E5%98%B4%E5%BC%8F%E9%81%93%E6%AD%89%23&t=31&band_rank=18&Refer=top)
1. [袁冰妍被判赔超2500万](https://s.weibo.com//weibo?q=%23%E8%A2%81%E5%86%B0%E5%A6%8D%E8%A2%AB%E5%88%A4%E8%B5%94%E8%B6%852500%E4%B8%87%23&t=31&band_rank=19&Refer=top)
1. [影院飘出脚臭全场暂停找源头](https://s.weibo.com//weibo?q=%23%E5%BD%B1%E9%99%A2%E9%A3%98%E5%87%BA%E8%84%9A%E8%87%AD%E5%85%A8%E5%9C%BA%E6%9A%82%E5%81%9C%E6%89%BE%E6%BA%90%E5%A4%B4%23&t=31&band_rank=20&Refer=top)
1. [胚胎案男方称妻子活不久要找接班人](https://s.weibo.com//weibo?q=%23%E8%83%9A%E8%83%8E%E6%A1%88%E7%94%B7%E6%96%B9%E7%A7%B0%E5%A6%BB%E5%AD%90%E6%B4%BB%E4%B8%8D%E4%B9%85%E8%A6%81%E6%89%BE%E6%8E%A5%E7%8F%AD%E4%BA%BA%23&t=31&band_rank=21&Refer=top)
1. [女子晒戴牙套1个月变化惊人](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%99%92%E6%88%B4%E7%89%99%E5%A5%971%E4%B8%AA%E6%9C%88%E5%8F%98%E5%8C%96%E6%83%8A%E4%BA%BA%23&t=31&band_rank=22&Refer=top)
1. [孙千田曦薇腿打直了踢出去](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E7%94%B0%E6%9B%A6%E8%96%87%E8%85%BF%E6%89%93%E7%9B%B4%E4%BA%86%E8%B8%A2%E5%87%BA%E5%8E%BB%23&t=31&band_rank=23&Refer=top)
1. [PEL第一人paraboy](https://s.weibo.com//weibo?q=PEL%E7%AC%AC%E4%B8%80%E4%BA%BAparaboy&t=31&band_rank=24&Refer=top)
1. [2084年三连春节可能看不到](https://s.weibo.com//weibo?q=2084%E5%B9%B4%E4%B8%89%E8%BF%9E%E6%98%A5%E8%8A%82%E5%8F%AF%E8%83%BD%E7%9C%8B%E4%B8%8D%E5%88%B0&t=31&band_rank=25&Refer=top)
1. [上海网约车司机生存现状](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E8%BD%A6%E5%8F%B8%E6%9C%BA%E7%94%9F%E5%AD%98%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=26&Refer=top)
1. [贾玲瘦下来之后第一次录综艺](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E7%98%A6%E4%B8%8B%E6%9D%A5%E4%B9%8B%E5%90%8E%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%BD%95%E7%BB%BC%E8%89%BA%23&t=31&band_rank=27&Refer=top)
1. [伊能静考虑帮恩利付首付在上海买房](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E8%83%BD%E9%9D%99%E8%80%83%E8%99%91%E5%B8%AE%E6%81%A9%E5%88%A9%E4%BB%98%E9%A6%96%E4%BB%98%E5%9C%A8%E4%B8%8A%E6%B5%B7%E4%B9%B0%E6%88%BF%23&t=31&band_rank=28&Refer=top)
1. [执金钗 田曦薇陈星旭](https://s.weibo.com//weibo?q=%E6%89%A7%E9%87%91%E9%92%97%20%E7%94%B0%E6%9B%A6%E8%96%87%E9%99%88%E6%98%9F%E6%97%AD&t=31&band_rank=29&Refer=top)
1. [易炼红家风不正](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%82%BC%E7%BA%A2%E5%AE%B6%E9%A3%8E%E4%B8%8D%E6%AD%A3%23&t=31&band_rank=30&Refer=top)
1. [全国老公的统一副业](https://s.weibo.com//weibo?q=%E5%85%A8%E5%9B%BD%E8%80%81%E5%85%AC%E7%9A%84%E7%BB%9F%E4%B8%80%E5%89%AF%E4%B8%9A&t=31&band_rank=31&Refer=top)
1. [甲亢哥Speed在日本直播时崩溃](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5Speed%E5%9C%A8%E6%97%A5%E6%9C%AC%E7%9B%B4%E6%92%AD%E6%97%B6%E5%B4%A9%E6%BA%83%23&t=31&band_rank=32&Refer=top)
1. [白小纯当年还是看得太明白了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BD%93%E5%B9%B4%E8%BF%98%E6%98%AF%E7%9C%8B%E5%BE%97%E5%A4%AA%E6%98%8E%E7%99%BD%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [麋鹿vs子枫](https://s.weibo.com//weibo?q=%23%E9%BA%8B%E9%B9%BFvs%E5%AD%90%E6%9E%AB%23&t=31&band_rank=34&Refer=top)
1. [邓超女儿夺冠自己跳嗨了](https://s.weibo.com//weibo?q=%23%E9%82%93%E8%B6%85%E5%A5%B3%E5%84%BF%E5%A4%BA%E5%86%A0%E8%87%AA%E5%B7%B1%E8%B7%B3%E5%97%A8%E4%BA%86%23&t=31&band_rank=35&Refer=top)
1. [研究生 本科生](https://s.weibo.com//weibo?q=%E7%A0%94%E7%A9%B6%E7%94%9F%20%E6%9C%AC%E7%A7%91%E7%94%9F&t=31&band_rank=36&Refer=top)
1. [李维嘉第一次坐飞机花了27块5](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E7%BB%B4%E5%98%89%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9D%90%E9%A3%9E%E6%9C%BA%E8%8A%B1%E4%BA%8627%E5%9D%975%23&t=31&band_rank=37&Refer=top)
1. [童家堡老王支持白小纯杂志](https://s.weibo.com//weibo?q=%23%E7%AB%A5%E5%AE%B6%E5%A0%A1%E8%80%81%E7%8E%8B%E6%94%AF%E6%8C%81%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%9D%82%E5%BF%97%23&t=31&band_rank=38&Refer=top)
1. [suk哭了](https://s.weibo.com//weibo?q=suk%E5%93%AD%E4%BA%86&t=31&band_rank=39&Refer=top)
1. [宝马5系裸车价跌破23万](https://s.weibo.com//weibo?q=%23%E5%AE%9D%E9%A9%AC5%E7%B3%BB%E8%A3%B8%E8%BD%A6%E4%BB%B7%E8%B7%8C%E7%A0%B423%E4%B8%87%23&t=31&band_rank=40&Refer=top)
1. [张云龙下班自己坐地铁回家](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E4%BA%91%E9%BE%99%E4%B8%8B%E7%8F%AD%E8%87%AA%E5%B7%B1%E5%9D%90%E5%9C%B0%E9%93%81%E5%9B%9E%E5%AE%B6%23&t=31&band_rank=41&Refer=top)
1. [男子砍人后问被害人死了没有](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E7%A0%8D%E4%BA%BA%E5%90%8E%E9%97%AE%E8%A2%AB%E5%AE%B3%E4%BA%BA%E6%AD%BB%E4%BA%86%E6%B2%A1%E6%9C%89%23&t=31&band_rank=42&Refer=top)
1. [上海打车4.76公里61.95元](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E6%89%93%E8%BD%A64.76%E5%85%AC%E9%87%8C61.95%E5%85%83&t=31&band_rank=43&Refer=top)
1. [伞兵晋级决赛](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E6%99%8B%E7%BA%A7%E5%86%B3%E8%B5%9B%23&t=31&band_rank=44&Refer=top)
1. [paraboy晋级单挑王决赛](https://s.weibo.com//weibo?q=%23paraboy%E6%99%8B%E7%BA%A7%E5%8D%95%E6%8C%91%E7%8E%8B%E5%86%B3%E8%B5%9B%23&t=31&band_rank=45&Refer=top)
1. [恋与深空](https://s.weibo.com//weibo?q=%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA&t=31&band_rank=46&Refer=top)
1. [WB对战TTG](https://s.weibo.com//weibo?q=WB%E5%AF%B9%E6%88%98TTG&t=31&band_rank=47&Refer=top)
1. [270斤男生减到150斤后颜值飙升](https://s.weibo.com//weibo?q=%23270%E6%96%A4%E7%94%B7%E7%94%9F%E5%87%8F%E5%88%B0150%E6%96%A4%E5%90%8E%E9%A2%9C%E5%80%BC%E9%A3%99%E5%8D%87%23&t=31&band_rank=48&Refer=top)
1. [刘亦菲张凌赫 ELLE](https://s.weibo.com//weibo?q=%E5%88%98%E4%BA%A6%E8%8F%B2%E5%BC%A0%E5%87%8C%E8%B5%AB%20ELLE&t=31&band_rank=49&Refer=top)
1. [塞尔维亚前总理武切维奇被捕](https://s.weibo.com//weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E5%89%8D%E6%80%BB%E7%90%86%E6%AD%A6%E5%88%87%E7%BB%B4%E5%A5%87%E8%A2%AB%E6%8D%95%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
