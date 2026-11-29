# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-11-30 01:54:36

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
<!-- 最后更新时间 Sun Nov 29 2026 20:29:22 GMT+0800 (China Standard Time) -->

1. [A股重要调整明起实施](https://so.toutiao.com/search?keyword=A股重要调整明起实施)
1. [东风着陆场将首次迎回外籍航天员](https://so.toutiao.com/search?keyword=东风着陆场将首次迎回外籍航天员)
1. [外媒关注中国经济持续向好积极信号](https://so.toutiao.com/search?keyword=外媒关注中国经济持续向好积极信号)
1. [日本前首相为日本侵略历史道歉](https://so.toutiao.com/search?keyword=日本前首相为日本侵略历史道歉)
1. [河渠受污染鱼虾尽死 湖北成立调查组](https://so.toutiao.com/search?keyword=河渠受污染鱼虾尽死%20湖北成立调查组)
1. [女子买保险发现两平台金额不一样](https://so.toutiao.com/search?keyword=女子买保险发现两平台金额不一样)
1. [被画进老版人民币的侗族女子亮相](https://so.toutiao.com/search?keyword=被画进老版人民币的侗族女子亮相)
1. [村民反映污染问题被怼园区贡献更大](https://so.toutiao.com/search?keyword=村民反映污染问题被怼园区贡献更大)
1. [警方通报50余人摘橘逃单仅留10元](https://so.toutiao.com/search?keyword=警方通报50余人摘橘逃单仅留10元)
1. [担忧厄尔尼诺影响新西兰奶农提前准备](https://so.toutiao.com/search?keyword=担忧厄尔尼诺影响新西兰奶农提前准备)
1. [国考多岗位无人报名](https://so.toutiao.com/search?keyword=国考多岗位无人报名)
1. [新教材错字连篇？官方辟谣](https://so.toutiao.com/search?keyword=新教材错字连篇？官方辟谣)
1. [普洱市委书记李庆元当选云南省委常委](https://so.toutiao.com/search?keyword=普洱市委书记李庆元当选云南省委常委)
1. [“最佳睡眠时长”找到了](https://so.toutiao.com/search?keyword=“最佳睡眠时长”找到了)
1. [出现四种症状小心暖气病](https://so.toutiao.com/search?keyword=出现四种症状小心暖气病)
1. [河北新一届省委领导班子亮相](https://so.toutiao.com/search?keyword=河北新一届省委领导班子亮相)
1. [零跑D19成神舟二十三号搜救保障用车](https://so.toutiao.com/search?keyword=零跑D19成神舟二十三号搜救保障用车)
1. [脑机接口为渐冻症患者守住表达权利](https://so.toutiao.com/search?keyword=脑机接口为渐冻症患者守住表达权利)
1. [莫高义当选云南省委书记](https://so.toutiao.com/search?keyword=莫高义当选云南省委书记)
1. [张雪机车重庆新工厂12月5日开工](https://so.toutiao.com/search?keyword=张雪机车重庆新工厂12月5日开工)
1. [人民日报发文定调资本市场](https://so.toutiao.com/search?keyword=人民日报发文定调资本市场)
1. [湘西州委书记刘涛当选湖南省委常委](https://so.toutiao.com/search?keyword=湘西州委书记刘涛当选湖南省委常委)
1. [翁虹说前夫办婚礼净赚120万美金](https://so.toutiao.com/search?keyword=翁虹说前夫办婚礼净赚120万美金)
1. [周末利好扎堆 周一盘面怎么看](https://so.toutiao.com/search?keyword=周末利好扎堆%20周一盘面怎么看)
1. [湖南新一届省委领导班子亮相](https://so.toutiao.com/search?keyword=湖南新一届省委领导班子亮相)
1. [长崎扭曲南京大屠杀定性钧正平发声](https://so.toutiao.com/search?keyword=长崎扭曲南京大屠杀定性钧正平发声)
1. [意大利总理怼泽连斯基：我受够了](https://so.toutiao.com/search?keyword=意大利总理怼泽连斯基：我受够了)
1. [秦皇岛市委书记王曦当选河北省委常委](https://so.toutiao.com/search?keyword=秦皇岛市委书记王曦当选河北省委常委)
1. [曼联官方：有困难请倾诉](https://so.toutiao.com/search?keyword=曼联官方：有困难请倾诉)
1. [马斯克回怼《纽约时报》干涉外国内政](https://so.toutiao.com/search?keyword=马斯克回怼《纽约时报》干涉外国内政)
1. [《慌啥子嘛》歌红了争议也多了](https://so.toutiao.com/search?keyword=《慌啥子嘛》歌红了争议也多了)
1. [赖岳谦怒斥长崎篡改南京大屠杀表述](https://so.toutiao.com/search?keyword=赖岳谦怒斥长崎篡改南京大屠杀表述)
1. [直-20F首次公开亮相](https://so.toutiao.com/search?keyword=直-20F首次公开亮相)
1. [霍启刚首次公开追求郭晶晶全过程](https://so.toutiao.com/search?keyword=霍启刚首次公开追求郭晶晶全过程)
1. [韩国主播直播时iPhone Duo爆屏漏液](https://so.toutiao.com/search?keyword=韩国主播直播时iPhone%20Duo爆屏漏液)
1. [沧州市委书记刘靖当选河北省委常委](https://so.toutiao.com/search?keyword=沧州市委书记刘靖当选河北省委常委)
1. [航天员故事点亮巴基斯坦青年太空梦](https://so.toutiao.com/search?keyword=航天员故事点亮巴基斯坦青年太空梦)
1. [朱时茂现身烟台朝阳街](https://so.toutiao.com/search?keyword=朱时茂现身烟台朝阳街)
1. [侵华日军溧水大轰炸又添新证](https://so.toutiao.com/search?keyword=侵华日军溧水大轰炸又添新证)
1. [汤洪波母亲讲述儿子小时候干农活往事](https://so.toutiao.com/search?keyword=汤洪波母亲讲述儿子小时候干农活往事)
1. [英学者：中国是全球领先的科技强国](https://so.toutiao.com/search?keyword=英学者：中国是全球领先的科技强国)
1. [运-20女飞：不希望用性别区分飞行员](https://so.toutiao.com/search?keyword=运-20女飞：不希望用性别区分飞行员)
1. [利比亚准备向乌索赔会成功吗](https://so.toutiao.com/search?keyword=利比亚准备向乌索赔会成功吗)
1. [开源证券：春季躁动抢跑条件已具备](https://so.toutiao.com/search?keyword=开源证券：春季躁动抢跑条件已具备)
1. [于东来现身华为门店看新款MateX8](https://so.toutiao.com/search?keyword=于东来现身华为门店看新款MateX8)
1. [外媒：台湾地区迎核能政策转折](https://so.toutiao.com/search?keyword=外媒：台湾地区迎核能政策转折)
1. [歼-35海军型与空军型有何不同](https://so.toutiao.com/search?keyword=歼-35海军型与空军型有何不同)
1. [机构：A股跨年行情值得期待](https://so.toutiao.com/search?keyword=机构：A股跨年行情值得期待)
1. [白岩松点赞跪地救同学的高三女孩](https://so.toutiao.com/search?keyword=白岩松点赞跪地救同学的高三女孩)
1. [山东把“健康第一”写进孩子校园生活](https://so.toutiao.com/search?keyword=山东把“健康第一”写进孩子校园生活)
1. [巴基斯坦航天员返回后会做什么](https://so.toutiao.com/search?keyword=巴基斯坦航天员返回后会做什么)
1. [梅朗雄称没有人能在军事上击败中国](https://so.toutiao.com/search?keyword=梅朗雄称没有人能在军事上击败中国)
1. [外国观众眼中的高交会：真的太酷了](https://so.toutiao.com/search?keyword=外国观众眼中的高交会：真的太酷了)
1. [张水华7周7赛夺得6冠](https://so.toutiao.com/search?keyword=张水华7周7赛夺得6冠)
1. [52人摘橘仅留10元警方提级办理](https://so.toutiao.com/search?keyword=52人摘橘仅留10元警方提级办理)
1. [马斯克再画大饼](https://so.toutiao.com/search?keyword=马斯克再画大饼)
1. [宝马7系所理解的豪华](https://so.toutiao.com/search?keyword=宝马7系所理解的豪华)
1. [新一轮雨雪大风来袭](https://so.toutiao.com/search?keyword=新一轮雨雪大风来袭)
1. [男子失明36年种20亩地养21头猪](https://so.toutiao.com/search?keyword=男子失明36年种20亩地养21头猪)
1. [霍启山获铜紫荆霍震霆满脸骄傲](https://so.toutiao.com/search?keyword=霍启山获铜紫荆霍震霆满脸骄傲)
1. [国台办回应台湾“九合一”选举结果](https://so.toutiao.com/search?keyword=国台办回应台湾“九合一”选举结果)
1. [成毅一路小跑入场少年感扑面而来](https://so.toutiao.com/search?keyword=成毅一路小跑入场少年感扑面而来)
1. [俄乌桥战愈演愈烈](https://so.toutiao.com/search?keyword=俄乌桥战愈演愈烈)
1. [“国资版闲鱼”引热议](https://so.toutiao.com/search?keyword=“国资版闲鱼”引热议)
1. [国乒职业生涯不再单行道](https://so.toutiao.com/search?keyword=国乒职业生涯不再单行道)
1. [王传福现身仰望展台](https://so.toutiao.com/search?keyword=王传福现身仰望展台)
1. [《冰雪奇缘》采冰画面照进现实](https://so.toutiao.com/search?keyword=《冰雪奇缘》采冰画面照进现实)
1. [巴航天员见证中国空间站换班](https://so.toutiao.com/search?keyword=巴航天员见证中国空间站换班)
1. [国考今日开考](https://so.toutiao.com/search?keyword=国考今日开考)
1. [这波小阳春能持续多久](https://so.toutiao.com/search?keyword=这波小阳春能持续多久)
1. [今天是杨根思牺牲76周年](https://so.toutiao.com/search?keyword=今天是杨根思牺牲76周年)
1. [波兰科学家：中国为航天合作提供平台](https://so.toutiao.com/search?keyword=波兰科学家：中国为航天合作提供平台)
1. [中国男篮将对阵黎巴嫩男篮](https://so.toutiao.com/search?keyword=中国男篮将对阵黎巴嫩男篮)
1. [揭露“水房”里的罪恶勾当](https://so.toutiao.com/search?keyword=揭露“水房”里的罪恶勾当)
1. [洛杉矶5.0级地震航站楼玻璃碎裂](https://so.toutiao.com/search?keyword=洛杉矶5.0级地震航站楼玻璃碎裂)
1. [“春季躁动”行情要来了吗](https://so.toutiao.com/search?keyword=“春季躁动”行情要来了吗)
1. [歼-35A将首次真机静态展示](https://so.toutiao.com/search?keyword=歼-35A将首次真机静态展示)
1. [AI为何能凭空生成图片](https://so.toutiao.com/search?keyword=AI为何能凭空生成图片)
1. [霍启山娜然宣布恋情](https://so.toutiao.com/search?keyword=霍启山娜然宣布恋情)
1. [智能手机进入存量博弈时代](https://so.toutiao.com/search?keyword=智能手机进入存量博弈时代)
1. [曝美正施压以色列落实加沙停火协议](https://so.toutiao.com/search?keyword=曝美正施压以色列落实加沙停火协议)
1. [中国空间站第九次在轨交接完成](https://so.toutiao.com/search?keyword=中国空间站第九次在轨交接完成)
1. [中国男篮备战世界杯亚洲区预选赛](https://so.toutiao.com/search?keyword=中国男篮备战世界杯亚洲区预选赛)
1. [NBA将调查东契奇与球迷冲突](https://so.toutiao.com/search?keyword=NBA将调查东契奇与球迷冲突)
1. [撞脸张雪当事人想去张雪厂里工作](https://so.toutiao.com/search?keyword=撞脸张雪当事人想去张雪厂里工作)
1. [律师：机顶盒和电视广告监管渠道不同](https://so.toutiao.com/search?keyword=律师：机顶盒和电视广告监管渠道不同)
1. [韩红在香港领取行政长官社区服务奖状](https://so.toutiao.com/search?keyword=韩红在香港领取行政长官社区服务奖状)
1. [塞尔维亚反对派为何迅速清算武契奇](https://so.toutiao.com/search?keyword=塞尔维亚反对派为何迅速清算武契奇)
1. [成毅马伯庸重温《两京十五日》](https://so.toutiao.com/search?keyword=成毅马伯庸重温《两京十五日》)
1. [巴总理天地通话多次提及兄弟一词](https://so.toutiao.com/search?keyword=巴总理天地通话多次提及兄弟一词)
1. [曝高市早苗钻漏洞收3000万政治献金](https://so.toutiao.com/search?keyword=曝高市早苗钻漏洞收3000万政治献金)
1. [曝伊朗曾用星链为打击美军提供支持](https://so.toutiao.com/search?keyword=曝伊朗曾用星链为打击美军提供支持)
1. [经济日报：稳资本市场就是稳发展大局](https://so.toutiao.com/search?keyword=经济日报：稳资本市场就是稳发展大局)
1. [菲利克斯谈C罗与葡萄牙主帅矛盾](https://so.toutiao.com/search?keyword=菲利克斯谈C罗与葡萄牙主帅矛盾)
1. [外国人怎么看仰望鼎曜](https://so.toutiao.com/search?keyword=外国人怎么看仰望鼎曜)
1. [资本市场迎来重磅部署释放什么信号](https://so.toutiao.com/search?keyword=资本市场迎来重磅部署释放什么信号)
1. [英语科目何去何从](https://so.toutiao.com/search?keyword=英语科目何去何从)
1. [男子遇诈骗从不配合到腿软差点栽倒](https://so.toutiao.com/search?keyword=男子遇诈骗从不配合到腿软差点栽倒)
1. [常冰玉晋级斯诺克英锦赛16强](https://so.toutiao.com/search?keyword=常冰玉晋级斯诺克英锦赛16强)
1. [我军45架艘次军机舰船位台岛周边活动](https://so.toutiao.com/search?keyword=我军45架艘次军机舰船位台岛周边活动)
1. [“冰雪+”释放消费热动能](https://so.toutiao.com/search?keyword=“冰雪+”释放消费热动能)
1. [陈吉宁等被查 中纪委发声](https://so.toutiao.com/search?keyword=陈吉宁等被查%20中纪委发声)
1. [专家提醒冰箱里的肉别再泡水化冻](https://so.toutiao.com/search?keyword=专家提醒冰箱里的肉别再泡水化冻)
1. [男子被猫咬后打疫苗结果仍感染截指](https://so.toutiao.com/search?keyword=男子被猫咬后打疫苗结果仍感染截指)
1. [司机捡手机要100元辛苦费 乘客报警](https://so.toutiao.com/search?keyword=司机捡手机要100元辛苦费%20乘客报警)
1. [新疆一高速公路发生泥石流？假的](https://so.toutiao.com/search?keyword=新疆一高速公路发生泥石流？假的)
1. [乌克兰男性为躲征召和岳母结婚](https://so.toutiao.com/search?keyword=乌克兰男性为躲征召和岳母结婚)
1. [专家：中国应打响对美金融科技反击战](https://so.toutiao.com/search?keyword=专家：中国应打响对美金融科技反击战)
1. [巴航天员为何只在中国空间站待几天](https://so.toutiao.com/search?keyword=巴航天员为何只在中国空间站待几天)
1. [为何要打穿天山建隧道](https://so.toutiao.com/search?keyword=为何要打穿天山建隧道)
1. [女子身高153难买衣服怒而自己做](https://so.toutiao.com/search?keyword=女子身高153难买衣服怒而自己做)
1. [燃油车未来将何去何从](https://so.toutiao.com/search?keyword=燃油车未来将何去何从)
1. [岳云鹏在开演唱会的场地办相声专场](https://so.toutiao.com/search?keyword=岳云鹏在开演唱会的场地办相声专场)
1. [男子打扫卫生滑倒被垃圾铲刺穿身体](https://so.toutiao.com/search?keyword=男子打扫卫生滑倒被垃圾铲刺穿身体)
1. [个人大额存单起点降至10万元](https://so.toutiao.com/search?keyword=个人大额存单起点降至10万元)
1. [电视开机率下降的原因是什么](https://so.toutiao.com/search?keyword=电视开机率下降的原因是什么)
1. [神二十三号将带回什么神秘礼物](https://so.toutiao.com/search?keyword=神二十三号将带回什么神秘礼物)
1. [冬天戴帽子或有助稳定血压](https://so.toutiao.com/search?keyword=冬天戴帽子或有助稳定血压)
1. [大额存单认购起点下调有何影响](https://so.toutiao.com/search?keyword=大额存单认购起点下调有何影响)
1. [大众被印度要求补税12亿美元意味什么](https://so.toutiao.com/search?keyword=大众被印度要求补税12亿美元意味什么)
1. [李家超向霍启山颁授铜紫荆星章](https://so.toutiao.com/search?keyword=李家超向霍启山颁授铜紫荆星章)
1. [航天员返航为何要等待返回窗口](https://so.toutiao.com/search?keyword=航天员返航为何要等待返回窗口)
1. [iPhone Duo开合超63万次无法闭合](https://so.toutiao.com/search?keyword=iPhone%20Duo开合超63万次无法闭合)
1. [张凯丽否认92岁母亲二次换肾](https://so.toutiao.com/search?keyword=张凯丽否认92岁母亲二次换肾)
1. [胸外科专家陈乾坤离世](https://so.toutiao.com/search?keyword=胸外科专家陈乾坤离世)
1. [业主16个月不交物业费被起诉](https://so.toutiao.com/search?keyword=业主16个月不交物业费被起诉)
1. [男子为境外电诈团伙提供帮助被抓](https://so.toutiao.com/search?keyword=男子为境外电诈团伙提供帮助被抓)
1. [实测小米海信海尔电视开机仍有广告](https://so.toutiao.com/search?keyword=实测小米海信海尔电视开机仍有广告)
1. [歼-35A是什么定位](https://so.toutiao.com/search?keyword=歼-35A是什么定位)
1. [3名回地球航天员收到天宫神秘礼物](https://so.toutiao.com/search?keyword=3名回地球航天员收到天宫神秘礼物)
1. [男子花42元买彩票中625万](https://so.toutiao.com/search?keyword=男子花42元买彩票中625万)
1. [俄空天军上将落马传递什么信号](https://so.toutiao.com/search?keyword=俄空天军上将落马传递什么信号)
1. [黄金还能发挥避险作用吗](https://so.toutiao.com/search?keyword=黄金还能发挥避险作用吗)
1. [官方通报小学卖惨骗捐](https://so.toutiao.com/search?keyword=官方通报小学卖惨骗捐)
1. [印度加速载人航天进程难度有多大](https://so.toutiao.com/search?keyword=印度加速载人航天进程难度有多大)
1. [欧盟领导人峰会为何不欢而散](https://so.toutiao.com/search?keyword=欧盟领导人峰会为何不欢而散)
1. [10岁姐姐教育不想上学的弟弟气场拉满](https://so.toutiao.com/search?keyword=10岁姐姐教育不想上学的弟弟气场拉满)
1. [前深绿媒体人称主张和平统一](https://so.toutiao.com/search?keyword=前深绿媒体人称主张和平统一)
1. [神舟对接从两天到三个半小时背后](https://so.toutiao.com/search?keyword=神舟对接从两天到三个半小时背后)
1. [魏建军回应长城销量从第一掉到第九](https://so.toutiao.com/search?keyword=魏建军回应长城销量从第一掉到第九)
1. [汤洪波祝贺巴航天员完成任务](https://so.toutiao.com/search?keyword=汤洪波祝贺巴航天员完成任务)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Mon Nov 30 2026 03:12:12 GMT+0800 (China Standard Time) -->

1. [曝徐嘉余王冰冰已结婚两年](https://www.zhihu.com/search?q=%E6%9B%9D%E5%BE%90%E5%98%89%E4%BD%99%E7%8E%8B%E5%86%B0%E5%86%B0%E5%B7%B2%E7%BB%93%E5%A9%9A%E4%B8%A4%E5%B9%B4)
1. [台湾地区九合一选举](https://www.zhihu.com/search?q=%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E4%B9%9D%E5%90%88%E4%B8%80%E9%80%89%E4%B8%BE)
1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [商务部称机关单位带头过紧日子](https://www.zhihu.com/search?q=%E5%95%86%E5%8A%A1%E9%83%A8%E7%A7%B0%E6%9C%BA%E5%85%B3%E5%8D%95%E4%BD%8D%E5%B8%A6%E5%A4%B4%E8%BF%87%E7%B4%A7%E6%97%A5%E5%AD%90)
1. [2027国考](https://www.zhihu.com/search?q=2027%E5%9B%BD%E8%80%83)
1. [Deepseek被曝隐私安全问题](https://www.zhihu.com/search?q=Deepseek%E8%A2%AB%E6%9B%9D%E9%9A%90%E7%A7%81%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98)
1. [央行取消贷款罚息利率上下限](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A1%8C%E5%8F%96%E6%B6%88%E8%B4%B7%E6%AC%BE%E7%BD%9A%E6%81%AF%E5%88%A9%E7%8E%87%E4%B8%8A%E4%B8%8B%E9%99%90)
1. [50多人摘走果农数百斤蜜桔仅留10元](https://www.zhihu.com/search?q=50%E5%A4%9A%E4%BA%BA%E6%91%98%E8%B5%B0%E6%9E%9C%E5%86%9C%E6%95%B0%E7%99%BE%E6%96%A4%E8%9C%9C%E6%A1%94%E4%BB%85%E7%95%9910%E5%85%83)
1. [冯骥谈后AI时代最重要的问题](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E8%B0%88%E5%90%8EAI%E6%97%B6%E4%BB%A3%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E9%97%AE%E9%A2%98)
1. [34米人行道绿灯仅12秒致残疾人被撞身亡](https://www.zhihu.com/search?q=34%E7%B1%B3%E4%BA%BA%E8%A1%8C%E9%81%93%E7%BB%BF%E7%81%AF%E4%BB%8512%E7%A7%92%E8%87%B4%E6%AE%8B%E7%96%BE%E4%BA%BA%E8%A2%AB%E6%92%9E%E8%BA%AB%E4%BA%A1)
1. [小米汽车利润突然掉头](https://www.zhihu.com/search?q=%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6%E5%88%A9%E6%B6%A6%E7%AA%81%E7%84%B6%E6%8E%89%E5%A4%B4)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Nov 30 2026 01:54:36 GMT+0800 (China Standard Time) -->

1. [大众汽车与工会薪资谈判仅持续2小时就宣告失败的根本原因是什么？](https://www.zhihu.com/question/2110074920109720300)
1. [AI解决了黎曼猜想，为什么室温超导还没被AI解决？](https://www.zhihu.com/question/2107816491156517600)
1. [肯德基为什么总想下架吮指原味鸡？](https://www.zhihu.com/question/40153529)
1. [美国常春藤名校达特茅斯暂停数学博士招生，是 AI 发展让纯数学失去研究价值了吗？](https://www.zhihu.com/question/2110298778951479600)
1. [如何评价刚播出的俄剧《斯大林》？](https://www.zhihu.com/question/2109645263338054400)
1. [你是从什么开始卸载抖音的？](https://www.zhihu.com/question/2109443817707419000)
1. [国内影视行业持续面临「影视寒冬」，主要原因是什么？](https://www.zhihu.com/question/2087908973966116400)
1. [韦东奕因攻克百年难题，荣获2025年度北京市杰出青年中关村奖，其相关数学研究成果含金量有多高？](https://www.zhihu.com/question/2107896674739810600)
1. [央媒评梁靖崑加盟俄超方博去德甲，称我国乒乓运动员职业生涯路径延展出更多可能，你认同吗？](https://www.zhihu.com/question/2110053494895763500)
1. [如何评价近期上映的电视剧《两京十五日》？](https://www.zhihu.com/question/2107816725492376600)
1. [Kimi 高级研发工程师唐飞虎宣称将离职，如何看待他的个人选择？](https://www.zhihu.com/question/2110068220581212700)
1. [如何评价Claude被发现会在机器学习相关任务中隐蔽执行破坏性操作？](https://www.zhihu.com/question/2109712117280593700)
1. [曝 Elk 加入 iG，真实性如何？Elk 为何选 iG 而非 BLG？](https://www.zhihu.com/question/2110349271945802000)
1. [如何评价 2027 年度国考申论的难度？你考得怎么样？](https://www.zhihu.com/question/2110364989173097700)
1. [如何评价乌克兰军队为孕妇设计专用作战服，并称「方便其迅速躲避无人机」？](https://www.zhihu.com/question/2110347863482017000)
1. [网传游泳运动员徐嘉余已经和王冰冰结婚两年，中国游泳协会称运动员个人生活应当得到尊重，对此你怎么看？](https://www.zhihu.com/question/2110002548840949500)
1. [如何评价 2027 年度国考行测的题型和难度？你考得怎么样？](https://www.zhihu.com/question/2110286641252104000)
1. [为什么可复用火箭领域几乎只有中美在进取？](https://www.zhihu.com/question/2107099854426187500)
1. [不少家长吐槽上学太耽误学习，让孩子只上半天学自行安排学习，会催生新的教育不公吗？](https://www.zhihu.com/question/2109635198744909800)
1. [如果从出生就不给婴儿提供情绪价值，长大之后会不会特别容易开心？](https://www.zhihu.com/question/2102394720513176300)
1. [现在导师和研究生之间的关系是不是普遍很紧张？自媒体上为什么这么多学生控诉压迫，老师吐槽学生的帖子？](https://www.zhihu.com/question/1947415706493777700)
1. [江苏人民医院一台人形仿真机器人被指吓人，网友称引发「恐怖谷效应」，你怎么看？机器人有必要这么仿真吗？](https://www.zhihu.com/question/2109645395240431900)
1. [胡兵称50岁后身高从 1 米 89 长到 1 米 92，为啥到了 50 岁还能长高？其他人也能做到吗？](https://www.zhihu.com/question/2109975774170014500)
1. [怎么看DeepSeek 将多个核心算子优化至华为昇腾 950 的硬件极限，这对国产算力意味着什么？](https://www.zhihu.com/question/2110027159284863200)
1. [明星收入真的有网上说那么高吗？](https://www.zhihu.com/question/450862813)
1. [新一代小米 SU7Ultra 完成工信部申报，三电机最大功率超 1100kW，该车型市场竞争力如何？](https://www.zhihu.com/question/2109079990218376000)
1. [如何评价《绝区零》休琪的立绘？](https://www.zhihu.com/question/2109965415006978300)
1. [三国时期东吴存在北伐成功的可能性吗？](https://www.zhihu.com/question/1935892795056457200)
1. [2627赛季NBA常规赛76 人 93:131 火箭，如何评价这场比赛？](https://www.zhihu.com/question/2110308186167195600)
1. [普通家庭，补课费一节课45分钟440元。孩子初一，英语满分140考了50分，要不要给她补课呢？](https://www.zhihu.com/question/2009985995186148400)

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
<!-- 最后更新时间 Mon Nov 30 2026 03:25:44 GMT+0800 (China Standard Time) -->

1. [长征出发地的乡村振兴答卷](https://s.weibo.com//weibo?q=%23%E9%95%BF%E5%BE%81%E5%87%BA%E5%8F%91%E5%9C%B0%E7%9A%84%E4%B9%A1%E6%9D%91%E6%8C%AF%E5%85%B4%E7%AD%94%E5%8D%B7%23&Refer=new_time)
1. [李在明登山鞋底开裂脱落画面](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%9C%A8%E6%98%8E%E7%99%BB%E5%B1%B1%E9%9E%8B%E5%BA%95%E5%BC%80%E8%A3%82%E8%84%B1%E8%90%BD%E7%94%BB%E9%9D%A2%23&t=31&band_rank=1&Refer=top)
1. [阿森纳2比2曼城](https://s.weibo.com//weibo?q=%23%E9%98%BF%E6%A3%AE%E7%BA%B32%E6%AF%942%E6%9B%BC%E5%9F%8E%23&t=31&band_rank=2&Refer=top)
1. [服务消费上新解锁美好生活新体验](https://s.weibo.com//weibo?q=%23%E6%9C%8D%E5%8A%A1%E6%B6%88%E8%B4%B9%E4%B8%8A%E6%96%B0%E8%A7%A3%E9%94%81%E7%BE%8E%E5%A5%BD%E7%94%9F%E6%B4%BB%E6%96%B0%E4%BD%93%E9%AA%8C%23&t=31&band_rank=3&Refer=top)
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
