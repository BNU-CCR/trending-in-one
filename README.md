# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-11-29 16:52:53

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
<!-- 最后更新时间 Sun Nov 29 2026 11:12:45 GMT+0800 (China Standard Time) -->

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
1. [新教材错字连篇？官方辟谣](https://so.toutiao.com/search?keyword=新教材错字连篇？官方辟谣)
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
<!-- 最后更新时间 Sun Nov 29 2026 18:15:36 GMT+0800 (China Standard Time) -->

1. [台湾地区九合一选举](https://www.zhihu.com/search?q=%E5%8F%B0%E6%B9%BE%E5%9C%B0%E5%8C%BA%E4%B9%9D%E5%90%88%E4%B8%80%E9%80%89%E4%B8%BE)
1. [曝徐嘉余王冰冰已结婚两年](https://www.zhihu.com/search?q=%E6%9B%9D%E5%BE%90%E5%98%89%E4%BD%99%E7%8E%8B%E5%86%B0%E5%86%B0%E5%B7%B2%E7%BB%93%E5%A9%9A%E4%B8%A4%E5%B9%B4)
1. [2027国考申论](https://www.zhihu.com/search?q=2027%E5%9B%BD%E8%80%83%E7%94%B3%E8%AE%BA)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [商务部称机关单位带头过紧日子](https://www.zhihu.com/search?q=%E5%95%86%E5%8A%A1%E9%83%A8%E7%A7%B0%E6%9C%BA%E5%85%B3%E5%8D%95%E4%BD%8D%E5%B8%A6%E5%A4%B4%E8%BF%87%E7%B4%A7%E6%97%A5%E5%AD%90)
1. [2027国考](https://www.zhihu.com/search?q=2027%E5%9B%BD%E8%80%83)
1. [Deepseek被曝隐私安全问题](https://www.zhihu.com/search?q=Deepseek%E8%A2%AB%E6%9B%9D%E9%9A%90%E7%A7%81%E5%AE%89%E5%85%A8%E9%97%AE%E9%A2%98)
1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [央行取消贷款罚息利率上下限](https://www.zhihu.com/search?q=%E5%A4%AE%E8%A1%8C%E5%8F%96%E6%B6%88%E8%B4%B7%E6%AC%BE%E7%BD%9A%E6%81%AF%E5%88%A9%E7%8E%87%E4%B8%8A%E4%B8%8B%E9%99%90)
1. [唐飞虎](https://www.zhihu.com/search?q=%E5%94%90%E9%A3%9E%E8%99%8E)
1. [34米人行道绿灯仅12秒致残疾人被撞身亡](https://www.zhihu.com/search?q=34%E7%B1%B3%E4%BA%BA%E8%A1%8C%E9%81%93%E7%BB%BF%E7%81%AF%E4%BB%8512%E7%A7%92%E8%87%B4%E6%AE%8B%E7%96%BE%E4%BA%BA%E8%A2%AB%E6%92%9E%E8%BA%AB%E4%BA%A1)
1. [黄仁勋恢复英伟达总裁CEO职务](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E6%81%A2%E5%A4%8D%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%80%BB%E8%A3%81CEO%E8%81%8C%E5%8A%A1)
1. [腾讯元宝被曝大裁员](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E5%85%83%E5%AE%9D%E8%A2%AB%E6%9B%9D%E5%A4%A7%E8%A3%81%E5%91%98)
1. [DeepSeek调整API定价](https://www.zhihu.com/search?q=DeepSeek%E8%B0%83%E6%95%B4API%E5%AE%9A%E4%BB%B7)
1. [梁靖崑将赴俄超打球](https://www.zhihu.com/search?q=%E6%A2%81%E9%9D%96%E5%B4%91%E5%B0%86%E8%B5%B4%E4%BF%84%E8%B6%85%E6%89%93%E7%90%83)
1. [三星堆金面具正在变脆](https://www.zhihu.com/search?q=%E4%B8%89%E6%98%9F%E5%A0%86%E9%87%91%E9%9D%A2%E5%85%B7%E6%AD%A3%E5%9C%A8%E5%8F%98%E8%84%86)
1. [知乎与DeepSeek开展合作](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E%E4%B8%8EDeepSeek%E5%BC%80%E5%B1%95%E5%90%88%E4%BD%9C)
1. [模特七海脸被AI成恶角](https://www.zhihu.com/search?q=%E6%A8%A1%E7%89%B9%E4%B8%83%E6%B5%B7%E8%84%B8%E8%A2%ABAI%E6%88%90%E6%81%B6%E8%A7%92)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Nov 29 2026 16:52:53 GMT+0800 (China Standard Time) -->

1. [成都 34 米人行横道绿灯仅 12 秒，4 级残疾男子加速通过被撞亡，法院判双方同责依据是什么？](https://www.zhihu.com/question/2108257345096659200)
1. [如何看待长城汽车魏建军称销量排名下滑原因是内卷、资本裹挟、财务造假，排第九内心坦然，他们都睡不着觉？](https://www.zhihu.com/question/2110111503013646800)
1. [肯德基为什么总想下架吮指原味鸡？](https://www.zhihu.com/question/40153529)
1. [江苏人民医院一台人形仿真机器人被指吓人，网友称引发「恐怖谷效应」，你怎么看？机器人有必要这么仿真吗？](https://www.zhihu.com/question/2109645395240431900)
1. [网约车司机跨37公里送还乘客遗落手机索要100元，收费行为符合法律规定吗？归还遗失物的费用该如何界定？](https://www.zhihu.com/question/2110161846539907800)
1. [50 多人摘走果农数百斤蜜桔仅留 10 元，武汉警方已提级介入调查，这种行为要承担哪些责任？](https://www.zhihu.com/question/2109434725152707300)
1. [如果没有牛顿，人类真的得等到2687年甚至是11687年才会发现万有引力吗？](https://www.zhihu.com/question/2109932790330418000)
1. [胡兵称50岁后身高从 1 米 89 长到 1 米 92，为啥到了 50 岁还能长高？其他人也能做到吗？](https://www.zhihu.com/question/2109975774170014500)
1. [为什么中国人没有使用牙线的习惯？](https://www.zhihu.com/question/23932999)
1. [如何评价 2027 年度国考行测的题型和难度？你考得怎么样？](https://www.zhihu.com/question/2110286641252104000)
1. [如何评价Claude被发现会在机器学习相关任务中隐蔽执行破坏性操作？](https://www.zhihu.com/question/2109712117280593700)
1. [韦东奕因攻克百年难题，荣获2025年度北京市杰出青年中关村奖，其相关数学研究成果含金量有多高？](https://www.zhihu.com/question/2107896674739810600)
1. [Kimi 高级研发工程师唐飞虎宣称将离职，如何看待他的个人选择？](https://www.zhihu.com/question/2110068220581212700)
1. [AI解决了黎曼猜想，为什么室温超导还没被AI解决？](https://www.zhihu.com/question/2107816491156517600)
1. [大众汽车与工会薪资谈判仅持续2小时就宣告失败的根本原因是什么？](https://www.zhihu.com/question/2110074920109720300)
1. [网传游泳运动员徐嘉余已经和王冰冰结婚两年，对此你怎么看？](https://www.zhihu.com/question/2110002548840949500)
1. [成都七中停课 4 天邀请 12 个行业从业者进校园分享，这类生涯教育模式实际帮助有多大？](https://www.zhihu.com/question/2110148288406201300)
1. [如何评价湖南初二少年刺伤霸凌者被羁押336天，最终获无罪并获国家赔偿、检察院进村贴公告恢复名誉？](https://www.zhihu.com/question/2109260610127009800)
1. [日本拟调整「老人」定义，将老年人年龄标准从65岁调整为70岁或75岁，背后出于哪些考量？将带来啥影响？](https://www.zhihu.com/question/2110272615877011000)
1. [明星收入真的有网上说那么高吗？](https://www.zhihu.com/question/450862813)
1. [现在导师和研究生之间的关系是不是普遍很紧张？自媒体上为什么这么多学生控诉压迫，老师吐槽学生的帖子？](https://www.zhihu.com/question/1947415706493777700)
1. [「歼-35A」真机降落珠海进驻航展现场，亲眼见到「歼-35A」是一种怎样的感受？](https://www.zhihu.com/question/2109971136511473400)
1. [央行发布人民币存贷款利率管理新规，取消贷款罚息利率上下限，这一调整会带来哪些影响？](https://www.zhihu.com/question/2109916269076018700)
1. [如何看待 TheShy 被曝将于 2027 年入选英雄联盟名人堂，作为首位入选的上单选手？](https://www.zhihu.com/question/2108170849987709000)
1. [新一代小米 SU7Ultra 完成工信部申报，三电机最大功率超 1100kW，该车型市场竞争力如何？](https://www.zhihu.com/question/2109079990218376000)
1. [广电要求电视不得插开机广告，小米海信海尔等电视仍有开机广告，小米回应可协助关闭，为何新规难以严格落实？](https://www.zhihu.com/question/2110093786025911300)
1. [为什么第四次忍界大战后，就忍界和平了?](https://www.zhihu.com/question/1896881545643544800)
1. [如果从出生就不给婴儿提供情绪价值，长大之后会不会特别容易开心？](https://www.zhihu.com/question/2102394720513176300)
1. [价值投资、宏观对冲、趋势交易、量化交易等不同投资流派的底层逻辑究竟有何本质区别？](https://www.zhihu.com/question/2089341799676508000)
1. [如何评价美国一名16岁高中生使用GPT-Astra6.2推翻三位专业数学研究者提出的猜想？](https://www.zhihu.com/question/2109329591844206300)
1. [曝一大厂裁员谈判时用信号干扰器防员工录音，录音能通过技术手段恢复正常吗？碰到这种情况员工如何维权？](https://www.zhihu.com/question/2109732540470620400)
1. [销冠遭情绪疗愈师洗脑，听信「丈夫被恶灵附身」离婚，花 1400 万元买水晶，这种洗脑为何让人深信不疑？](https://www.zhihu.com/question/2109650280723780600)
1. [两个人随便吃点就是一百多，为什么现在的烧烤这么贵？](https://www.zhihu.com/question/625101958)
1. [起点现在算不算没落了?](https://www.zhihu.com/question/523725387)
1. [芒果台的《后会友期》第七期上播出后，为什么网友的观感和观察室嘉宾反差如此之大？](https://www.zhihu.com/question/2109608896067380200)
1. [厌蠢症这个词为啥让我生理不适？](https://www.zhihu.com/question/578797959)
1. [如何看待省文科状元石松称同窗年薪百万，自己月光，普通人参加文科高考的出路是什么?](https://www.zhihu.com/question/2109360222162764000)
1. [浙江一地被曝开始推行「1+5」模式，初中只读一年，就直接读高中课程，是真的吗？这种模式对学生真的好吗？](https://www.zhihu.com/question/2109991849590875100)
1. [行测平时刷题正确率不低，考试时为什么仍然做不完？](https://www.zhihu.com/question/2076988518157530600)
1. [美股三大指数收涨，纳指涨超 2%，Anthropic 涨近11%，如何解读这波行情？大家觉得能撑多久？](https://www.zhihu.com/question/2109781679367610600)
1. [你愿不愿意吃一碗过百的面条?](https://www.zhihu.com/question/11520594846)
1. [「老鼠钻进女老师裤子」被网友质疑为流量剧本，平台回应一经查实必从严处理，若属实发布者将承担哪些责任？](https://www.zhihu.com/question/2109593802969019600)
1. [董明珠直播中数次训斥员工，魏建军帮忙解围，怎样看待魏建军的处理和董明珠对员工的管理方式？](https://www.zhihu.com/question/2109929626264760600)
1. [媒体称美国将提高对中国、欧盟等经济体的关税，可能性有多大？关税战又来了吗？](https://www.zhihu.com/question/2108697670894331100)
1. [第 31 届联合国气候变化大会未能达成共识，背后的原因是什么？哪些信息值得关注？](https://www.zhihu.com/question/2108309783627261400)
1. [安徽、上海等地借助 AI 抓贪官，具体是怎么抓的？有哪些优点和局限性？该如何应对不断变化的作案手法？](https://www.zhihu.com/question/2109199188017635800)
1. [中国一旦解决EUV光刻机技术，高端芯片能实现白菜价吗？](https://www.zhihu.com/question/2020866489717139000)
1. [怎么看DeepSeek 将多个核心算子优化至华为昇腾 950 的硬件极限，这对国产算力意味着什么？](https://www.zhihu.com/question/2110027159284863200)
1. [老版《西游记》里车迟国一战，为什么孙悟空会不认得三清雕像？](https://www.zhihu.com/question/483257090)
1. [极客湾预估 PC 版《GTA6》2K60 帧整机预算约 1.4 万元，你会为玩这款游戏升级整机吗？](https://www.zhihu.com/question/2109080119901939000)
1. [模特七海发博表示 「我的脸已经成 AI 短剧里的赛博恶役」，AI 融脸为什么维权难？](https://www.zhihu.com/question/2109242936701478400)
1. [在《大明王朝 1566》中，赵贞吉在殿前面圣说的都是套话，为什么嘉靖却没有怪罪他？](https://www.zhihu.com/question/1993281214887530800)
1. [读过的书记不住内容，是不是书就白读了？读书还有何意义，如何改善？](https://www.zhihu.com/question/570289639)
1. [如何看待BBC援引据称俄统计局泄露数据估算俄军死亡超49万，克宫回应只有俄国防部有权公布损失数据？](https://www.zhihu.com/question/2109562275988255200)
1. [如何解决近未来太阳系内战太空设定里地球太过强大的问题？](https://www.zhihu.com/question/2107502101169492000)
1. [如何看待女子称因年龄超 40 岁被酒店拒绝入住？预订平台没有醒目提示，这种规定合法吗？](https://www.zhihu.com/question/2109585824480236000)
1. [你知道古代一些奇奇怪怪的冷知识吗？](https://www.zhihu.com/question/2035128981389846500)
1. [南开大学几代学者攒 80 年藏 120 万只「臭大姐」标本，研究这类昆虫有哪些实际价值？](https://www.zhihu.com/question/2108859777627448300)
1. [央行《大额存单管理办法》公布，个人投资人认购大额存单起点降为不低于10万元，如何解读？将带来哪些影响？](https://www.zhihu.com/question/2109719982065940000)
1. [被戏称为「北美大豆包」的谷歌杀回 AI 牌桌中央，这次逆袭的核心路径是什么？](https://www.zhihu.com/question/2106715996711142000)
1. [既然生孩子又费钱、又费力、又费时间，为什么还有人愿意生？有孩子的人真实感受里，幸福更多还是苦恼更多？](https://www.zhihu.com/question/2108881590663242500)
1. [商品房楼板国标普遍仅10-12cm，为什么不统一再加厚15cm？加厚楼板能否彻底解决楼层噪音困扰？](https://www.zhihu.com/question/2066353729507422700)
1. [女生如何练背以及肩膀？](https://www.zhihu.com/question/30209238)
1. [为什么计算机现在已经不如土木了？](https://www.zhihu.com/question/2101179129135642400)
1. [长鑫科技将回购金额上限从20亿元上调至50亿元，释放了什么信号？](https://www.zhihu.com/question/2106894072740894700)
1. [家常炒鸡怎么做才好吃？](https://www.zhihu.com/question/469852321)
1. [你吃过最奢侈的一道菜是什么？](https://www.zhihu.com/question/284676187)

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
<!-- 最后更新时间 Sun Nov 29 2026 18:39:38 GMT+0800 (China Standard Time) -->

1. [石椅羌寨生活越过越红火](https://s.weibo.com//weibo?q=%23%E7%9F%B3%E6%A4%85%E7%BE%8C%E5%AF%A8%E7%94%9F%E6%B4%BB%E8%B6%8A%E8%BF%87%E8%B6%8A%E7%BA%A2%E7%81%AB%23&Refer=new_time)
1. [申论大作文](https://s.weibo.com//weibo?q=%E7%94%B3%E8%AE%BA%E5%A4%A7%E4%BD%9C%E6%96%87&t=31&band_rank=1&Refer=top)
1. [人不能到了40岁还活在高考那年](https://s.weibo.com//weibo?q=%E4%BA%BA%E4%B8%8D%E8%83%BD%E5%88%B0%E4%BA%8640%E5%B2%81%E8%BF%98%E6%B4%BB%E5%9C%A8%E9%AB%98%E8%80%83%E9%82%A3%E5%B9%B4&t=31&band_rank=2&Refer=top)
1. [我国成功发射一箭四星](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E6%88%90%E5%8A%9F%E5%8F%91%E5%B0%84%E4%B8%80%E7%AE%AD%E5%9B%9B%E6%98%9F%23&t=31&band_rank=3&Refer=top)
1. [Lisa最新演出服装争议](https://s.weibo.com//weibo?q=%23Lisa%E6%9C%80%E6%96%B0%E6%BC%94%E5%87%BA%E6%9C%8D%E8%A3%85%E4%BA%89%E8%AE%AE%23&t=31&band_rank=4&Refer=top)
1. [申论](https://s.weibo.com//weibo?q=%E7%94%B3%E8%AE%BA&t=31&band_rank=5&Refer=top)
1. [申论题目](https://s.weibo.com//weibo?q=%E7%94%B3%E8%AE%BA%E9%A2%98%E7%9B%AE&t=31&band_rank=6&Refer=top)
1. [白小纯商务](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%95%86%E5%8A%A1&t=31&band_rank=7&Refer=top)
1. [JackeyLove被曝去BLG](https://s.weibo.com//weibo?q=%23JackeyLove%E8%A2%AB%E6%9B%9D%E5%8E%BBBLG%23&t=31&band_rank=8&Refer=top)
1. [王楚钦说自己思想上出现了问题](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%AF%B4%E8%87%AA%E5%B7%B1%E6%80%9D%E6%83%B3%E4%B8%8A%E5%87%BA%E7%8E%B0%E4%BA%86%E9%97%AE%E9%A2%98%23&t=31&band_rank=9&Refer=top)
1. [先出发再说首场慢直播](https://s.weibo.com//weibo?q=%23%E5%85%88%E5%87%BA%E5%8F%91%E5%86%8D%E8%AF%B4%E9%A6%96%E5%9C%BA%E6%85%A2%E7%9B%B4%E6%92%AD%23&t=31&band_rank=10&Refer=top)
1. [女生捡十四万戒指归还后酬谢纠纷](https://s.weibo.com//weibo?q=%E5%A5%B3%E7%94%9F%E6%8D%A1%E5%8D%81%E5%9B%9B%E4%B8%87%E6%88%92%E6%8C%87%E5%BD%92%E8%BF%98%E5%90%8E%E9%85%AC%E8%B0%A2%E7%BA%A0%E7%BA%B7&t=31&band_rank=11&Refer=top)
1. [香港餐饮现状让人唏嘘](https://s.weibo.com//weibo?q=%E9%A6%99%E6%B8%AF%E9%A4%90%E9%A5%AE%E7%8E%B0%E7%8A%B6%E8%AE%A9%E4%BA%BA%E5%94%8F%E5%98%98&t=31&band_rank=12&Refer=top)
1. [出发团挑战黄景瑜百万神图](https://s.weibo.com//weibo?q=%E5%87%BA%E5%8F%91%E5%9B%A2%E6%8C%91%E6%88%98%E9%BB%84%E6%99%AF%E7%91%9C%E7%99%BE%E4%B8%87%E7%A5%9E%E5%9B%BE&t=31&band_rank=13&Refer=top)
1. [芒果你搞砸了赖伟明的暗恋](https://s.weibo.com//weibo?q=%23%E8%8A%92%E6%9E%9C%E4%BD%A0%E6%90%9E%E7%A0%B8%E4%BA%86%E8%B5%96%E4%BC%9F%E6%98%8E%E7%9A%84%E6%9A%97%E6%81%8B%23&t=31&band_rank=14&Refer=top)
1. [国考多岗位无人报名](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D%23&t=31&band_rank=15&Refer=top)
1. [张晚意邀请马思纯上后会友期](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%99%9A%E6%84%8F%E9%82%80%E8%AF%B7%E9%A9%AC%E6%80%9D%E7%BA%AF%E4%B8%8A%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F&t=31&band_rank=16&Refer=top)
1. [公务员考试](https://s.weibo.com//weibo?q=%E5%85%AC%E5%8A%A1%E5%91%98%E8%80%83%E8%AF%95&t=31&band_rank=17&Refer=top)
1. [娜然走红后才和霍启山重新联系](https://s.weibo.com//weibo?q=%23%E5%A8%9C%E7%84%B6%E8%B5%B0%E7%BA%A2%E5%90%8E%E6%89%8D%E5%92%8C%E9%9C%8D%E5%90%AF%E5%B1%B1%E9%87%8D%E6%96%B0%E8%81%94%E7%B3%BB%23&t=31&band_rank=18&Refer=top)
1. [法国某机场野蛮卸行李画面曝光](https://s.weibo.com//weibo?q=%23%E6%B3%95%E5%9B%BD%E6%9F%90%E6%9C%BA%E5%9C%BA%E9%87%8E%E8%9B%AE%E5%8D%B8%E8%A1%8C%E6%9D%8E%E7%94%BB%E9%9D%A2%E6%9B%9D%E5%85%89%23&t=31&band_rank=19&Refer=top)
1. [女主播直播iPhoneDuo内屏漏液迅速扩大](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E4%B8%BB%E6%92%AD%E7%9B%B4%E6%92%ADiPhoneDuo%E5%86%85%E5%B1%8F%E6%BC%8F%E6%B6%B2%E8%BF%85%E9%80%9F%E6%89%A9%E5%A4%A7%23&t=31&band_rank=20&Refer=top)
1. [央视曝丹水河变黑水河](https://s.weibo.com//weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E4%B8%B9%E6%B0%B4%E6%B2%B3%E5%8F%98%E9%BB%91%E6%B0%B4%E6%B2%B3%23&t=31&band_rank=21&Refer=top)
1. [国考](https://s.weibo.com//weibo?q=%E5%9B%BD%E8%80%83&t=31&band_rank=22&Refer=top)
1. [国考年龄放宽到43岁](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E8%80%83%E5%B9%B4%E9%BE%84%E6%94%BE%E5%AE%BD%E5%88%B043%E5%B2%81%23&t=31&band_rank=23&Refer=top)
1. [中国泳协回应运动员婚讯传闻](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E6%B3%B3%E5%8D%8F%E5%9B%9E%E5%BA%94%E8%BF%90%E5%8A%A8%E5%91%98%E5%A9%9A%E8%AE%AF%E4%BC%A0%E9%97%BB%23&t=31&band_rank=24&Refer=top)
1. [翁虹自曝前夫婚礼净赚120万美元](https://s.weibo.com//weibo?q=%23%E7%BF%81%E8%99%B9%E8%87%AA%E6%9B%9D%E5%89%8D%E5%A4%AB%E5%A9%9A%E7%A4%BC%E5%87%80%E8%B5%9A120%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=25&Refer=top)
1. [伞兵杯](https://s.weibo.com//weibo?q=%E4%BC%9E%E5%85%B5%E6%9D%AF&t=31&band_rank=26&Refer=top)
1. [直20F首次公开亮相](https://s.weibo.com//weibo?q=%23%E7%9B%B420F%E9%A6%96%E6%AC%A1%E5%85%AC%E5%BC%80%E4%BA%AE%E7%9B%B8%23&t=31&band_rank=27&Refer=top)
1. [先出发再说综艺](https://s.weibo.com//weibo?q=%E5%85%88%E5%87%BA%E5%8F%91%E5%86%8D%E8%AF%B4%E7%BB%BC%E8%89%BA&t=31&band_rank=28&Refer=top)
1. [黄金价格最新预测](https://s.weibo.com//weibo?q=%23%E9%BB%84%E9%87%91%E4%BB%B7%E6%A0%BC%E6%9C%80%E6%96%B0%E9%A2%84%E6%B5%8B%23&t=31&band_rank=29&Refer=top)
1. [张朝阳庆幸搜狐没做大模型](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9C%9D%E9%98%B3%E5%BA%86%E5%B9%B8%E6%90%9C%E7%8B%90%E6%B2%A1%E5%81%9A%E5%A4%A7%E6%A8%A1%E5%9E%8B%23&t=31&band_rank=30&Refer=top)
1. [第一批00后电商受益者出现了](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E6%89%B900%E5%90%8E%E7%94%B5%E5%95%86%E5%8F%97%E7%9B%8A%E8%80%85%E5%87%BA%E7%8E%B0%E4%BA%86&t=31&band_rank=31&Refer=top)
1. [黄景瑜797万点赞神图](https://s.weibo.com//weibo?q=%E9%BB%84%E6%99%AF%E7%91%9C797%E4%B8%87%E7%82%B9%E8%B5%9E%E7%A5%9E%E5%9B%BE&t=31&band_rank=32&Refer=top)
1. [青稚 语音转文字无法选中之人](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%20%E8%AF%AD%E9%9F%B3%E8%BD%AC%E6%96%87%E5%AD%97%E6%97%A0%E6%B3%95%E9%80%89%E4%B8%AD%E4%B9%8B%E4%BA%BA&t=31&band_rank=33&Refer=top)
1. [iG老板疑似回应ELK加入iG](https://s.weibo.com//weibo?q=%23iG%E8%80%81%E6%9D%BF%E7%96%91%E4%BC%BC%E5%9B%9E%E5%BA%94ELK%E5%8A%A0%E5%85%A5iG%23&t=31&band_rank=34&Refer=top)
1. [厉娜商业转化登顶](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E5%95%86%E4%B8%9A%E8%BD%AC%E5%8C%96%E7%99%BB%E9%A1%B6%23&t=31&band_rank=35&Refer=top)
1. [胃癌癌前病变科普提醒](https://s.weibo.com//weibo?q=%E8%83%83%E7%99%8C%E7%99%8C%E5%89%8D%E7%97%85%E5%8F%98%E7%A7%91%E6%99%AE%E6%8F%90%E9%86%92&t=31&band_rank=36&Refer=top)
1. [乘风2027 文吉儿](https://s.weibo.com//weibo?q=%E4%B9%98%E9%A3%8E2027%20%E6%96%87%E5%90%89%E5%84%BF&t=31&band_rank=37&Refer=top)
1. [律师谈女生捡14万戒指酬谢争议](https://s.weibo.com//weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88%E5%A5%B3%E7%94%9F%E6%8D%A114%E4%B8%87%E6%88%92%E6%8C%87%E9%85%AC%E8%B0%A2%E4%BA%89%E8%AE%AE%23&t=31&band_rank=38&Refer=top)
1. [厄尔尼诺](https://s.weibo.com//weibo?q=%E5%8E%84%E5%B0%94%E5%B0%BC%E8%AF%BA&t=31&band_rank=39&Refer=top)
1. [朱瞻基进京那叫一个地道](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E7%9E%BB%E5%9F%BA%E8%BF%9B%E4%BA%AC%E9%82%A3%E5%8F%AB%E4%B8%80%E4%B8%AA%E5%9C%B0%E9%81%93%23&t=31&band_rank=40&Refer=top)
1. [青岛游客误入河南婚宴随礼300](https://s.weibo.com//weibo?q=%23%E9%9D%92%E5%B2%9B%E6%B8%B8%E5%AE%A2%E8%AF%AF%E5%85%A5%E6%B2%B3%E5%8D%97%E5%A9%9A%E5%AE%B4%E9%9A%8F%E7%A4%BC300%23&t=31&band_rank=41&Refer=top)
1. [国考行测考完考生集体吐槽](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E8%80%83%E8%A1%8C%E6%B5%8B%E8%80%83%E5%AE%8C%E8%80%83%E7%94%9F%E9%9B%86%E4%BD%93%E5%90%90%E6%A7%BD%23&t=31&band_rank=42&Refer=top)
1. [iPhoneDuo直播中爆屏](https://s.weibo.com//weibo?q=%23iPhoneDuo%E7%9B%B4%E6%92%AD%E4%B8%AD%E7%88%86%E5%B1%8F%23&t=31&band_rank=43&Refer=top)
1. [王一博新歌](https://s.weibo.com//weibo?q=%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%AD%8C&t=31&band_rank=44&Refer=top)
1. [许飞厉娜关系现状](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%85%B3%E7%B3%BB%E7%8E%B0%E7%8A%B6&t=31&band_rank=45&Refer=top)
1. [席瑞为白小纯发声](https://s.weibo.com//weibo?q=%23%E5%B8%AD%E7%91%9E%E4%B8%BA%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%91%E5%A3%B0%23&t=31&band_rank=46&Refer=top)
1. [王子璇文吉儿没和好](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E6%96%87%E5%90%89%E5%84%BF%E6%B2%A1%E5%92%8C%E5%A5%BD%23&t=31&band_rank=47&Refer=top)
1. [这些器官可能不在你以为的地方](https://s.weibo.com//weibo?q=%23%E8%BF%99%E4%BA%9B%E5%99%A8%E5%AE%98%E5%8F%AF%E8%83%BD%E4%B8%8D%E5%9C%A8%E4%BD%A0%E4%BB%A5%E4%B8%BA%E7%9A%84%E5%9C%B0%E6%96%B9%23&t=31&band_rank=48&Refer=top)
1. [SK海力士奖金](https://s.weibo.com//weibo?q=%23SK%E6%B5%B7%E5%8A%9B%E5%A3%AB%E5%A5%96%E9%87%91%23&t=31&band_rank=49&Refer=top)
1. [Anthropic否认训练Claude](https://s.weibo.com//weibo?q=Anthropic%E5%90%A6%E8%AE%A4%E8%AE%AD%E7%BB%83Claude&t=31&band_rank=50&Refer=top)
1. [从深圳时间到天宫迎客](https://s.weibo.com//weibo?q=%23%E4%BB%8E%E6%B7%B1%E5%9C%B3%E6%97%B6%E9%97%B4%E5%88%B0%E5%A4%A9%E5%AE%AB%E8%BF%8E%E5%AE%A2%23&Refer=new_time)
1. [户籍工作人员把刘招男改成刘照嫣](https://s.weibo.com//weibo?q=%E6%88%B7%E7%B1%8D%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E6%8A%8A%E5%88%98%E6%8B%9B%E7%94%B7%E6%94%B9%E6%88%90%E5%88%98%E7%85%A7%E5%AB%A3&t=31&band_rank=1&Refer=top)
1. [爷爷从来没有把刘星当成后孙](https://s.weibo.com//weibo?q=%23%E7%88%B7%E7%88%B7%E4%BB%8E%E6%9D%A5%E6%B2%A1%E6%9C%89%E6%8A%8A%E5%88%98%E6%98%9F%E5%BD%93%E6%88%90%E5%90%8E%E5%AD%99%23&t=31&band_rank=2&Refer=top)
1. [神23神24在轨交接](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E7%A5%9E24%E5%9C%A8%E8%BD%A8%E4%BA%A4%E6%8E%A5%23&t=31&band_rank=3&Refer=top)
1. [霍启山娜然宣布恋情](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%AE%A3%E5%B8%83%E6%81%8B%E6%83%85%23&t=31&band_rank=4&Refer=top)
1. [避风塘 炸味精](https://s.weibo.com//weibo?q=%E9%81%BF%E9%A3%8E%E5%A1%98%20%E7%82%B8%E5%91%B3%E7%B2%BE&t=31&band_rank=5&Refer=top)
1. [iPhoneDuo在人直播的时候坏了](https://s.weibo.com//weibo?q=%23iPhoneDuo%E5%9C%A8%E4%BA%BA%E7%9B%B4%E6%92%AD%E7%9A%84%E6%97%B6%E5%80%99%E5%9D%8F%E4%BA%86%23&t=31&band_rank=6&Refer=top)
1. [青稚打完比赛回来家变天了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E6%89%93%E5%AE%8C%E6%AF%94%E8%B5%9B%E5%9B%9E%E6%9D%A5%E5%AE%B6%E5%8F%98%E5%A4%A9%E4%BA%86%23&t=31&band_rank=7&Refer=top)
1. [国考](https://s.weibo.com//weibo?q=%E5%9B%BD%E8%80%83&t=31&band_rank=8&Refer=top)
1. [内塔尼亚胡妥协](https://s.weibo.com//weibo?q=%23%E5%86%85%E5%A1%94%E5%B0%BC%E4%BA%9A%E8%83%A1%E5%A6%A5%E5%8D%8F%23&t=31&band_rank=9&Refer=top)
1. [两京十五日史冠](https://s.weibo.com//weibo?q=%23%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%B2%E5%86%A0%23&t=31&band_rank=10&Refer=top)
1. [霍启刚称追求郭晶晶全靠死缠烂打](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%88%9A%E7%A7%B0%E8%BF%BD%E6%B1%82%E9%83%AD%E6%99%B6%E6%99%B6%E5%85%A8%E9%9D%A0%E6%AD%BB%E7%BC%A0%E7%83%82%E6%89%93%23&t=31&band_rank=11&Refer=top)
1. [厉娜许飞商业价值差距](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E8%AE%B8%E9%A3%9E%E5%95%86%E4%B8%9A%E4%BB%B7%E5%80%BC%E5%B7%AE%E8%B7%9D&t=31&band_rank=12&Refer=top)
1. [张凯丽删除92岁母亲肾摘除手术视频](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%AF%E4%B8%BD%E5%88%A0%E9%99%A492%E5%B2%81%E6%AF%8D%E4%BA%B2%E8%82%BE%E6%91%98%E9%99%A4%E6%89%8B%E6%9C%AF%E8%A7%86%E9%A2%91%23&t=31&band_rank=13&Refer=top)
1. [澳门何家和香港霍家罕见同框](https://s.weibo.com//weibo?q=%23%E6%BE%B3%E9%97%A8%E4%BD%95%E5%AE%B6%E5%92%8C%E9%A6%99%E6%B8%AF%E9%9C%8D%E5%AE%B6%E7%BD%95%E8%A7%81%E5%90%8C%E6%A1%86%23&t=31&band_rank=14&Refer=top)
1. [小红书药盒价差二十倍](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%BA%A2%E4%B9%A6%E8%8D%AF%E7%9B%92%E4%BB%B7%E5%B7%AE%E4%BA%8C%E5%8D%81%E5%80%8D&t=31&band_rank=15&Refer=top)
1. [霍启刚第一次公开追求郭晶晶全过程](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%88%9A%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%85%AC%E5%BC%80%E8%BF%BD%E6%B1%82%E9%83%AD%E6%99%B6%E6%99%B6%E5%85%A8%E8%BF%87%E7%A8%8B%23&t=31&band_rank=16&Refer=top)
1. [宇树机器人杀进美国达人秀总决赛](https://s.weibo.com//weibo?q=%23%E5%AE%87%E6%A0%91%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%9D%80%E8%BF%9B%E7%BE%8E%E5%9B%BD%E8%BE%BE%E4%BA%BA%E7%A7%80%E6%80%BB%E5%86%B3%E8%B5%9B%23&t=31&band_rank=17&Refer=top)
1. [许飞演唱会大屏剪影疑似厉娜](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%BC%94%E5%94%B1%E4%BC%9A%E5%A4%A7%E5%B1%8F%E5%89%AA%E5%BD%B1%E7%96%91%E4%BC%BC%E5%8E%89%E5%A8%9C%23&t=31&band_rank=18&Refer=top)
1. [女子回应儿子出生3天被送养](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%9B%9E%E5%BA%94%E5%84%BF%E5%AD%90%E5%87%BA%E7%94%9F3%E5%A4%A9%E8%A2%AB%E9%80%81%E5%85%BB%23&t=31&band_rank=19&Refer=top)
1. [皇马1比2阿拉维斯](https://s.weibo.com//weibo?q=%23%E7%9A%87%E9%A9%AC1%E6%AF%942%E9%98%BF%E6%8B%89%E7%BB%B4%E6%96%AF%23&t=31&band_rank=20&Refer=top)
1. [曝寡姐美队卷入私密录像风波](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%AF%A1%E5%A7%90%E7%BE%8E%E9%98%9F%E5%8D%B7%E5%85%A5%E7%A7%81%E5%AF%86%E5%BD%95%E5%83%8F%E9%A3%8E%E6%B3%A2%23&t=31&band_rank=21&Refer=top)
1. [白鹿向上社交](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E5%90%91%E4%B8%8A%E7%A4%BE%E4%BA%A4%23&t=31&band_rank=22&Refer=top)
1. [杨紫回复了刘涛](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%9B%9E%E5%A4%8D%E4%BA%86%E5%88%98%E6%B6%9B%23&t=31&band_rank=23&Refer=top)
1. [昌隆为徐若晗发声](https://s.weibo.com//weibo?q=%23%E6%98%8C%E9%9A%86%E4%B8%BA%E5%BE%90%E8%8B%A5%E6%99%97%E5%8F%91%E5%A3%B0%23&t=31&band_rank=24&Refer=top)
1. [证监会严肃查处南京路宝宝总](https://s.weibo.com//weibo?q=%23%E8%AF%81%E7%9B%91%E4%BC%9A%E4%B8%A5%E8%82%83%E6%9F%A5%E5%A4%84%E5%8D%97%E4%BA%AC%E8%B7%AF%E5%AE%9D%E5%AE%9D%E6%80%BB%23&t=31&band_rank=25&Refer=top)
1. [女子胆道引流后管里惊现蠕动活虫](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%83%86%E9%81%93%E5%BC%95%E6%B5%81%E5%90%8E%E7%AE%A1%E9%87%8C%E6%83%8A%E7%8E%B0%E8%A0%95%E5%8A%A8%E6%B4%BB%E8%99%AB%23&t=31&band_rank=26&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=27&Refer=top)
1. [霍家三个儿媳三种国籍](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%AE%B6%E4%B8%89%E4%B8%AA%E5%84%BF%E5%AA%B3%E4%B8%89%E7%A7%8D%E5%9B%BD%E7%B1%8D%23&t=31&band_rank=28&Refer=top)
1. [男孩出生3天被送养23年后回家认亲](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%A9%E5%87%BA%E7%94%9F3%E5%A4%A9%E8%A2%AB%E9%80%81%E5%85%BB23%E5%B9%B4%E5%90%8E%E5%9B%9E%E5%AE%B6%E8%AE%A4%E4%BA%B2%23&t=31&band_rank=29&Refer=top)
1. [妈妈上厕所用玩具把孩子铐围栏上](https://s.weibo.com//weibo?q=%23%E5%A6%88%E5%A6%88%E4%B8%8A%E5%8E%95%E6%89%80%E7%94%A8%E7%8E%A9%E5%85%B7%E6%8A%8A%E5%AD%A9%E5%AD%90%E9%93%90%E5%9B%B4%E6%A0%8F%E4%B8%8A%23&t=31&band_rank=30&Refer=top)
1. [雷军说给小米1签字时非常感动](https://s.weibo.com//weibo?q=%23%E9%9B%B7%E5%86%9B%E8%AF%B4%E7%BB%99%E5%B0%8F%E7%B1%B31%E7%AD%BE%E5%AD%97%E6%97%B6%E9%9D%9E%E5%B8%B8%E6%84%9F%E5%8A%A8%23&t=31&band_rank=31&Refer=top)
1. [我从未如此佩服豆包](https://s.weibo.com//weibo?q=%E6%88%91%E4%BB%8E%E6%9C%AA%E5%A6%82%E6%AD%A4%E4%BD%A9%E6%9C%8D%E8%B1%86%E5%8C%85&t=31&band_rank=32&Refer=top)
1. [王子璇的身高和关晓彤不相上下](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E7%9A%84%E8%BA%AB%E9%AB%98%E5%92%8C%E5%85%B3%E6%99%93%E5%BD%A4%E4%B8%8D%E7%9B%B8%E4%B8%8A%E4%B8%8B%23&t=31&band_rank=33&Refer=top)
1. [易烊千玺回复了王俊凯王源](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E5%9B%9E%E5%A4%8D%E4%BA%86%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%23&t=31&band_rank=34&Refer=top)
1. [科技新一晒小米1](https://s.weibo.com//weibo?q=%23%E7%A7%91%E6%8A%80%E6%96%B0%E4%B8%80%E6%99%92%E5%B0%8F%E7%B1%B31%23&t=31&band_rank=35&Refer=top)
1. [男子仅凭照片申请亲子鉴定被驳回](https://s.weibo.com//weibo?q=%E7%94%B7%E5%AD%90%E4%BB%85%E5%87%AD%E7%85%A7%E7%89%87%E7%94%B3%E8%AF%B7%E4%BA%B2%E5%AD%90%E9%89%B4%E5%AE%9A%E8%A2%AB%E9%A9%B3%E5%9B%9E&t=31&band_rank=36&Refer=top)
1. [大美回怼高迪粉丝](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E7%BE%8E%E5%9B%9E%E6%80%BC%E9%AB%98%E8%BF%AA%E7%B2%89%E4%B8%9D%23&t=31&band_rank=37&Refer=top)
1. [刘涛晒和张伟丽白鹿杨紫合照](https://s.weibo.com//weibo?q=%23%E5%88%98%E6%B6%9B%E6%99%92%E5%92%8C%E5%BC%A0%E4%BC%9F%E4%B8%BD%E7%99%BD%E9%B9%BF%E6%9D%A8%E7%B4%AB%E5%90%88%E7%85%A7%23&t=31&band_rank=38&Refer=top)
1. [林依晨谈当年周冬雨马思纯双黄蛋获奖](https://s.weibo.com//weibo?q=%E6%9E%97%E4%BE%9D%E6%99%A8%E8%B0%88%E5%BD%93%E5%B9%B4%E5%91%A8%E5%86%AC%E9%9B%A8%E9%A9%AC%E6%80%9D%E7%BA%AF%E5%8F%8C%E9%BB%84%E8%9B%8B%E8%8E%B7%E5%A5%96&t=31&band_rank=39&Refer=top)
1. [范丞丞说现发路透像男团](https://s.weibo.com//weibo?q=%23%E8%8C%83%E4%B8%9E%E4%B8%9E%E8%AF%B4%E7%8E%B0%E5%8F%91%E8%B7%AF%E9%80%8F%E5%83%8F%E7%94%B7%E5%9B%A2%23&t=31&band_rank=40&Refer=top)
1. [难怪都说霍家三兄弟三段婚事](https://s.weibo.com//weibo?q=%23%E9%9A%BE%E6%80%AA%E9%83%BD%E8%AF%B4%E9%9C%8D%E5%AE%B6%E4%B8%89%E5%85%84%E5%BC%9F%E4%B8%89%E6%AE%B5%E5%A9%9A%E4%BA%8B%23&t=31&band_rank=41&Refer=top)
1. [蔡徐坤介绍王子异是最好的兄弟](https://s.weibo.com//weibo?q=%23%E8%94%A1%E5%BE%90%E5%9D%A4%E4%BB%8B%E7%BB%8D%E7%8E%8B%E5%AD%90%E5%BC%82%E6%98%AF%E6%9C%80%E5%A5%BD%E7%9A%84%E5%85%84%E5%BC%9F%23&t=31&band_rank=42&Refer=top)
1. [最强厄尔尼诺将影响我国今冬明春](https://s.weibo.com//weibo?q=%23%E6%9C%80%E5%BC%BA%E5%8E%84%E5%B0%94%E5%B0%BC%E8%AF%BA%E5%B0%86%E5%BD%B1%E5%93%8D%E6%88%91%E5%9B%BD%E4%BB%8A%E5%86%AC%E6%98%8E%E6%98%A5%23&t=31&band_rank=43&Refer=top)
1. [你好星期六下期好友局](https://s.weibo.com//weibo?q=%E4%BD%A0%E5%A5%BD%E6%98%9F%E6%9C%9F%E5%85%AD%E4%B8%8B%E6%9C%9F%E5%A5%BD%E5%8F%8B%E5%B1%80&t=31&band_rank=44&Refer=top)
1. [iPhoneDuo内屏开裂不再直接换新](https://s.weibo.com//weibo?q=%23iPhoneDuo%E5%86%85%E5%B1%8F%E5%BC%80%E8%A3%82%E4%B8%8D%E5%86%8D%E7%9B%B4%E6%8E%A5%E6%8D%A2%E6%96%B0%23&t=31&band_rank=45&Refer=top)
1. [曼联主帅回应0比4布伦特福德](https://s.weibo.com//weibo?q=%23%E6%9B%BC%E8%81%94%E4%B8%BB%E5%B8%85%E5%9B%9E%E5%BA%940%E6%AF%944%E5%B8%83%E4%BC%A6%E7%89%B9%E7%A6%8F%E5%BE%B7%23&t=31&band_rank=46&Refer=top)
1. [血压升高到130意味着什么](https://s.weibo.com//weibo?q=%E8%A1%80%E5%8E%8B%E5%8D%87%E9%AB%98%E5%88%B0130%E6%84%8F%E5%91%B3%E7%9D%80%E4%BB%80%E4%B9%88&t=31&band_rank=47&Refer=top)
1. [两京十五日对比大明王朝1566](https://s.weibo.com//weibo?q=%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%AF%B9%E6%AF%94%E5%A4%A7%E6%98%8E%E7%8E%8B%E6%9C%9D1566&t=31&band_rank=48&Refer=top)
1. [Bin谈BLG新AD](https://s.weibo.com//weibo?q=Bin%E8%B0%88BLG%E6%96%B0AD&t=31&band_rank=49&Refer=top)
1. [巴基斯坦总理天地通话秀中文](https://s.weibo.com//weibo?q=%23%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E6%80%BB%E7%90%86%E5%A4%A9%E5%9C%B0%E9%80%9A%E8%AF%9D%E7%A7%80%E4%B8%AD%E6%96%87%23&t=31&band_rank=50&Refer=top)
1. [司机送还遗失手机收100元乘客报警](https://s.weibo.com//weibo?q=%23%E5%8F%B8%E6%9C%BA%E9%80%81%E8%BF%98%E9%81%97%E5%A4%B1%E6%89%8B%E6%9C%BA%E6%94%B6100%E5%85%83%E4%B9%98%E5%AE%A2%E6%8A%A5%E8%AD%A6%23&t=31&band_rank=2&Refer=top)
1. [冰雪旅游全域升温燃动冬日文旅](https://s.weibo.com//weibo?q=%23%E5%86%B0%E9%9B%AA%E6%97%85%E6%B8%B8%E5%85%A8%E5%9F%9F%E5%8D%87%E6%B8%A9%E7%87%83%E5%8A%A8%E5%86%AC%E6%97%A5%E6%96%87%E6%97%85%23&t=31&band_rank=3&Refer=top)
1. [厉娜察觉被点煤气灯](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E5%AF%9F%E8%A7%89%E8%A2%AB%E7%82%B9%E7%85%A4%E6%B0%94%E7%81%AF&t=31&band_rank=5&Refer=top)
1. [曝寡姐美队卷入私密录像风波](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%AF%A1%E5%A7%90%E7%BE%8E%E9%98%9F%E5%8D%B7%E5%85%A5%E7%A7%81%E5%AF%86%E5%BD%95%E5%83%8F%E9%A3%8E%E6%B3%A2%23&t=31&band_rank=6&Refer=top)
1. [女生回应酒吧蹦迪偶遇于东来](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%94%9F%E5%9B%9E%E5%BA%94%E9%85%92%E5%90%A7%E8%B9%A6%E8%BF%AA%E5%81%B6%E9%81%87%E4%BA%8E%E4%B8%9C%E6%9D%A5%23&t=31&band_rank=7&Refer=top)
1. [曼联0比4布伦特福德](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%940%E6%AF%944%E5%B8%83%E4%BC%A6%E7%89%B9%E7%A6%8F%E5%BE%B7&t=31&band_rank=8&Refer=top)
1. [难怪都说霍家三兄弟三段婚事](https://s.weibo.com//weibo?q=%23%E9%9A%BE%E6%80%AA%E9%83%BD%E8%AF%B4%E9%9C%8D%E5%AE%B6%E4%B8%89%E5%85%84%E5%BC%9F%E4%B8%89%E6%AE%B5%E5%A9%9A%E4%BA%8B%23&t=31&band_rank=9&Refer=top)
1. [宇树机器人杀进美国达人秀总决赛](https://s.weibo.com//weibo?q=%23%E5%AE%87%E6%A0%91%E6%9C%BA%E5%99%A8%E4%BA%BA%E6%9D%80%E8%BF%9B%E7%BE%8E%E5%9B%BD%E8%BE%BE%E4%BA%BA%E7%A7%80%E6%80%BB%E5%86%B3%E8%B5%9B%23&t=31&band_rank=10&Refer=top)
1. [曝柳岩取关厉娜](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9F%B3%E5%B2%A9%E5%8F%96%E5%85%B3%E5%8E%89%E5%A8%9C%23&t=31&band_rank=11&Refer=top)
1. [易烊千玺回复了王俊凯王源](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E5%9B%9E%E5%A4%8D%E4%BA%86%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%8E%8B%E6%BA%90%23&t=31&band_rank=12&Refer=top)
1. [霍家三个儿媳三种国籍](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%AE%B6%E4%B8%89%E4%B8%AA%E5%84%BF%E5%AA%B3%E4%B8%89%E7%A7%8D%E5%9B%BD%E7%B1%8D%23&t=31&band_rank=13&Refer=top)
1. [证监会严肃查处南京路宝宝总](https://s.weibo.com//weibo?q=%23%E8%AF%81%E7%9B%91%E4%BC%9A%E4%B8%A5%E8%82%83%E6%9F%A5%E5%A4%84%E5%8D%97%E4%BA%AC%E8%B7%AF%E5%AE%9D%E5%AE%9D%E6%80%BB%23&t=31&band_rank=14&Refer=top)
1. [白小纯只记得沙特道歉的原因](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8F%AA%E8%AE%B0%E5%BE%97%E6%B2%99%E7%89%B9%E9%81%93%E6%AD%89%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=15&Refer=top)
1. [为什么很少看到青海IP](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BE%88%E5%B0%91%E7%9C%8B%E5%88%B0%E9%9D%92%E6%B5%B7IP&t=31&band_rank=16&Refer=top)
1. [王安宇王楚然抽象开团秒跟](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%8A%BD%E8%B1%A1%E5%BC%80%E5%9B%A2%E7%A7%92%E8%B7%9F%23&t=31&band_rank=17&Refer=top)
1. [张泉灵评论区被质问哭什么](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%B3%89%E7%81%B5%E8%AF%84%E8%AE%BA%E5%8C%BA%E8%A2%AB%E8%B4%A8%E9%97%AE%E5%93%AD%E4%BB%80%E4%B9%88&t=31&band_rank=18&Refer=top)
1. [女子将40万黄金放车顶开一路忘拿](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B0%8640%E4%B8%87%E9%BB%84%E9%87%91%E6%94%BE%E8%BD%A6%E9%A1%B6%E5%BC%80%E4%B8%80%E8%B7%AF%E5%BF%98%E6%8B%BF%23&t=31&band_rank=19&Refer=top)
1. [李思潼获金狮大赏影后](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E6%80%9D%E6%BD%BC%E8%8E%B7%E9%87%91%E7%8B%AE%E5%A4%A7%E8%B5%8F%E5%BD%B1%E5%90%8E%23&t=31&band_rank=20&Refer=top)
1. [我从未如此佩服豆包](https://s.weibo.com//weibo?q=%E6%88%91%E4%BB%8E%E6%9C%AA%E5%A6%82%E6%AD%A4%E4%BD%A9%E6%9C%8D%E8%B1%86%E5%8C%85&t=31&band_rank=21&Refer=top)
1. [真想和好不会让全网当判官](https://s.weibo.com//weibo?q=%E7%9C%9F%E6%83%B3%E5%92%8C%E5%A5%BD%E4%B8%8D%E4%BC%9A%E8%AE%A9%E5%85%A8%E7%BD%91%E5%BD%93%E5%88%A4%E5%AE%98&t=31&band_rank=22&Refer=top)
1. [建议低谷期的人多逛市中心的商场](https://s.weibo.com//weibo?q=%E5%BB%BA%E8%AE%AE%E4%BD%8E%E8%B0%B7%E6%9C%9F%E7%9A%84%E4%BA%BA%E5%A4%9A%E9%80%9B%E5%B8%82%E4%B8%AD%E5%BF%83%E7%9A%84%E5%95%86%E5%9C%BA&t=31&band_rank=23&Refer=top)
1. [律师解读司机送还乘客手机收100元](https://s.weibo.com//weibo?q=%23%E5%BE%8B%E5%B8%88%E8%A7%A3%E8%AF%BB%E5%8F%B8%E6%9C%BA%E9%80%81%E8%BF%98%E4%B9%98%E5%AE%A2%E6%89%8B%E6%9C%BA%E6%94%B6100%E5%85%83%23&t=31&band_rank=24&Refer=top)
1. [娜然合照中与霍母亲密牵手](https://s.weibo.com//weibo?q=%23%E5%A8%9C%E7%84%B6%E5%90%88%E7%85%A7%E4%B8%AD%E4%B8%8E%E9%9C%8D%E6%AF%8D%E4%BA%B2%E5%AF%86%E7%89%B5%E6%89%8B%23&t=31&band_rank=25&Refer=top)
1. [伞兵录完后会友期直播嗓子哑了](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E5%BD%95%E5%AE%8C%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E7%9B%B4%E6%92%AD%E5%97%93%E5%AD%90%E5%93%91%E4%BA%86%23&t=31&band_rank=26&Refer=top)
1. [曼联10轮不胜](https://s.weibo.com//weibo?q=%23%E6%9B%BC%E8%81%9410%E8%BD%AE%E4%B8%8D%E8%83%9C%23&t=31&band_rank=27&Refer=top)
1. [两京十五日热播带火南京文旅](https://s.weibo.com//weibo?q=%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E7%83%AD%E6%92%AD%E5%B8%A6%E7%81%AB%E5%8D%97%E4%BA%AC%E6%96%87%E6%97%85&t=31&band_rank=28&Refer=top)
1. [白小纯19岁经历引心疼](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF19%E5%B2%81%E7%BB%8F%E5%8E%86%E5%BC%95%E5%BF%83%E7%96%BC&t=31&band_rank=29&Refer=top)
1. [美媒卧底中国电子市场闹大笑话](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%AA%92%E5%8D%A7%E5%BA%95%E4%B8%AD%E5%9B%BD%E7%94%B5%E5%AD%90%E5%B8%82%E5%9C%BA%E9%97%B9%E5%A4%A7%E7%AC%91%E8%AF%9D%23&t=31&band_rank=30&Refer=top)
1. [青稚打完比赛回来家变天了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E6%89%93%E5%AE%8C%E6%AF%94%E8%B5%9B%E5%9B%9E%E6%9D%A5%E5%AE%B6%E5%8F%98%E5%A4%A9%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [韩网热议BLG新AD](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E7%BD%91%E7%83%AD%E8%AE%AEBLG%E6%96%B0AD%23&t=31&band_rank=32&Refer=top)
1. [詹俊谈曼联4球惨败](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E4%BF%8A%E8%B0%88%E6%9B%BC%E8%81%944%E7%90%83%E6%83%A8%E8%B4%A5%23&t=31&band_rank=33&Refer=top)
1. [上海高架3车碰撞肇事车撞飞](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E9%AB%98%E6%9E%B63%E8%BD%A6%E7%A2%B0%E6%92%9E%E8%82%87%E4%BA%8B%E8%BD%A6%E6%92%9E%E9%A3%9E%23&t=31&band_rank=34&Refer=top)
1. [两京十五日对比大明王朝1566](https://s.weibo.com//weibo?q=%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%AF%B9%E6%AF%94%E5%A4%A7%E6%98%8E%E7%8E%8B%E6%9C%9D1566&t=31&band_rank=35&Refer=top)
1. [家长熬夜刷手机孩子迟到](https://s.weibo.com//weibo?q=%E5%AE%B6%E9%95%BF%E7%86%AC%E5%A4%9C%E5%88%B7%E6%89%8B%E6%9C%BA%E5%AD%A9%E5%AD%90%E8%BF%9F%E5%88%B0&t=31&band_rank=36&Refer=top)
1. [两京十五日史冠](https://s.weibo.com//weibo?q=%23%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E5%8F%B2%E5%86%A0%23&t=31&band_rank=37&Refer=top)
1. [温瑞博世青赛4冠王](https://s.weibo.com//weibo?q=%23%E6%B8%A9%E7%91%9E%E5%8D%9A%E4%B8%96%E9%9D%92%E8%B5%9B4%E5%86%A0%E7%8E%8B%23&t=31&band_rank=38&Refer=top)
1. [最强厄尔尼诺将影响我国今冬明春](https://s.weibo.com//weibo?q=%23%E6%9C%80%E5%BC%BA%E5%8E%84%E5%B0%94%E5%B0%BC%E8%AF%BA%E5%B0%86%E5%BD%B1%E5%93%8D%E6%88%91%E5%9B%BD%E4%BB%8A%E5%86%AC%E6%98%8E%E6%98%A5%23&t=31&band_rank=39&Refer=top)
1. [微博国际文化交流之夜名场面](https://s.weibo.com//weibo?q=%23%E5%BE%AE%E5%8D%9A%E5%9B%BD%E9%99%85%E6%96%87%E5%8C%96%E4%BA%A4%E6%B5%81%E4%B9%8B%E5%A4%9C%E5%90%8D%E5%9C%BA%E9%9D%A2%23&t=31&band_rank=40&Refer=top)
1. [三亚选对地方不会被宰](https://s.weibo.com//weibo?q=%E4%B8%89%E4%BA%9A%E9%80%89%E5%AF%B9%E5%9C%B0%E6%96%B9%E4%B8%8D%E4%BC%9A%E8%A2%AB%E5%AE%B0&t=31&band_rank=41&Refer=top)
1. [妈妈上厕所用玩具把孩子铐围栏上](https://s.weibo.com//weibo?q=%23%E5%A6%88%E5%A6%88%E4%B8%8A%E5%8E%95%E6%89%80%E7%94%A8%E7%8E%A9%E5%85%B7%E6%8A%8A%E5%AD%A9%E5%AD%90%E9%93%90%E5%9B%B4%E6%A0%8F%E4%B8%8A%23&t=31&band_rank=42&Refer=top)
1. [结婚千万不能找同村的](https://s.weibo.com//weibo?q=%E7%BB%93%E5%A9%9A%E5%8D%83%E4%B8%87%E4%B8%8D%E8%83%BD%E6%89%BE%E5%90%8C%E6%9D%91%E7%9A%84&t=31&band_rank=43&Refer=top)
1. [金狮大赏获奖名单](https://s.weibo.com//weibo?q=%23%E9%87%91%E7%8B%AE%E5%A4%A7%E8%B5%8F%E8%8E%B7%E5%A5%96%E5%90%8D%E5%8D%95%23&t=31&band_rank=44&Refer=top)
1. [董明珠称骂人并无恶意](https://s.weibo.com//weibo?q=%23%E8%91%A3%E6%98%8E%E7%8F%A0%E7%A7%B0%E9%AA%82%E4%BA%BA%E5%B9%B6%E6%97%A0%E6%81%B6%E6%84%8F%23&t=31&band_rank=45&Refer=top)
1. [曼联vs布伦特福德](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%94vs%E5%B8%83%E4%BC%A6%E7%89%B9%E7%A6%8F%E5%BE%B7&t=31&band_rank=46&Refer=top)
1. [蔡徐坤唱了张国荣的我](https://s.weibo.com//weibo?q=%E8%94%A1%E5%BE%90%E5%9D%A4%E5%94%B1%E4%BA%86%E5%BC%A0%E5%9B%BD%E8%8D%A3%E7%9A%84%E6%88%91&t=31&band_rank=47&Refer=top)
1. [许飞20周年演唱会](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E20%E5%91%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A&t=31&band_rank=48&Refer=top)
1. [歌手鹿晗](https://s.weibo.com//weibo?q=%E6%AD%8C%E6%89%8B%E9%B9%BF%E6%99%97&t=31&band_rank=49&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
