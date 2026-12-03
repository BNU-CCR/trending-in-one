# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-04 00:36:54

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
<!-- 最后更新时间 Thu Dec 03 2026 05:59:01 GMT+0800 (China Standard Time) -->

1. [DeepSeek交出国产芯片最需要的命脉](https://so.toutiao.com/search?keyword=DeepSeek交出国产芯片最需要的命脉)
1. [湖南省委原书记沈晓明被查](https://so.toutiao.com/search?keyword=湖南省委原书记沈晓明被查)
1. [文明交通 共启新程](https://so.toutiao.com/search?keyword=文明交通%20共启新程)
1. [小马科斯为何着急抱中国大腿](https://so.toutiao.com/search?keyword=小马科斯为何着急抱中国大腿)
1. [两办：全面实行中小学每天一节体育课](https://so.toutiao.com/search?keyword=两办：全面实行中小学每天一节体育课)
1. [多所高校宣布调整外语学院](https://so.toutiao.com/search?keyword=多所高校宣布调整外语学院)
1. [韩国和日本在人口增长上开始分化](https://so.toutiao.com/search?keyword=韩国和日本在人口增长上开始分化)
1. [HIV感染者赤膊拍照被健身房退卡](https://so.toutiao.com/search?keyword=HIV感染者赤膊拍照被健身房退卡)
1. [泰国总理时隔12天又来中国](https://so.toutiao.com/search?keyword=泰国总理时隔12天又来中国)
1. [方程豹鲨鱼21.68万](https://so.toutiao.com/search?keyword=方程豹鲨鱼21.68万)
1. [“金沙江畔有人偷拆成昆铁路”不实](https://so.toutiao.com/search?keyword=“金沙江畔有人偷拆成昆铁路”不实)
1. [王力宏称李靓蕾威胁结婚时拳打脚踢](https://so.toutiao.com/search?keyword=王力宏称李靓蕾威胁结婚时拳打脚踢)
1. [国台办回应陈玉珍当选金门县长后赴京](https://so.toutiao.com/search?keyword=国台办回应陈玉珍当选金门县长后赴京)
1. [女正部王莉霞贪1.44亿被判无期](https://so.toutiao.com/search?keyword=女正部王莉霞贪1.44亿被判无期)
1. [王楚钦把小勒布伦打摔拍了](https://so.toutiao.com/search?keyword=王楚钦把小勒布伦打摔拍了)
1. [警方打掉一新型租房诈骗恶势力团伙](https://so.toutiao.com/search?keyword=警方打掉一新型租房诈骗恶势力团伙)
1. [王力宏子女近况惹人担忧](https://so.toutiao.com/search?keyword=王力宏子女近况惹人担忧)
1. [小伙血压200没感觉 医生开3克盐处方](https://so.toutiao.com/search?keyword=小伙血压200没感觉%20医生开3克盐处方)
1. [华为给鸿蒙6.2万员工加工资](https://so.toutiao.com/search?keyword=华为给鸿蒙6.2万员工加工资)
1. [谢娜被曝盗图 摄影师致歉](https://so.toutiao.com/search?keyword=谢娜被曝盗图%20摄影师致歉)
1. [研究：心梗脑梗发病前30年身体已报警](https://so.toutiao.com/search?keyword=研究：心梗脑梗发病前30年身体已报警)
1. [“股神”巴菲特去世](https://so.toutiao.com/search?keyword=“股神”巴菲特去世)
1. [女儿在郑大门口和张雪峰同款手势拍照](https://so.toutiao.com/search?keyword=女儿在郑大门口和张雪峰同款手势拍照)
1. [张本智和早田希娜闹矛盾后再度搭档](https://so.toutiao.com/search?keyword=张本智和早田希娜闹矛盾后再度搭档)
1. [巴菲特曾说中国是彻底的经济奇迹](https://so.toutiao.com/search?keyword=巴菲特曾说中国是彻底的经济奇迹)
1. [男子嚼槟榔20年导致割脸](https://so.toutiao.com/search?keyword=男子嚼槟榔20年导致割脸)
1. [中国机器狼群亮相珠海航展](https://so.toutiao.com/search?keyword=中国机器狼群亮相珠海航展)
1. [车主称车辆智驾途中突然自动换挡](https://so.toutiao.com/search?keyword=车主称车辆智驾途中突然自动换挡)
1. [中国特种化工集团组建有何意义](https://so.toutiao.com/search?keyword=中国特种化工集团组建有何意义)
1. [小米多款产品涨价](https://so.toutiao.com/search?keyword=小米多款产品涨价)
1. [官方：有序推进中考改革](https://so.toutiao.com/search?keyword=官方：有序推进中考改革)
1. [巴菲特的10条投资箴言](https://so.toutiao.com/search?keyword=巴菲特的10条投资箴言)
1. [金正恩高规格访华团人员名单公布](https://so.toutiao.com/search?keyword=金正恩高规格访华团人员名单公布)
1. [我驻英大使批驳英方无理要求](https://so.toutiao.com/search?keyword=我驻英大使批驳英方无理要求)
1. [比尔盖茨称巴菲特如父亲般存在](https://so.toutiao.com/search?keyword=比尔盖茨称巴菲特如父亲般存在)
1. [唐钱婷打破世界纪录](https://so.toutiao.com/search?keyword=唐钱婷打破世界纪录)
1. [千亿槟榔生意要凉了吗](https://so.toutiao.com/search?keyword=千亿槟榔生意要凉了吗)
1. [巴菲特留下3774亿美元现金](https://so.toutiao.com/search?keyword=巴菲特留下3774亿美元现金)
1. [篮协辟谣男篮某球员是教练干儿子](https://so.toutiao.com/search?keyword=篮协辟谣男篮某球员是教练干儿子)
1. [余承东：鸿蒙破局感谢国家战略引领](https://so.toutiao.com/search?keyword=余承东：鸿蒙破局感谢国家战略引领)
1. [特朗普高调宣示太空领先有何算计](https://so.toutiao.com/search?keyword=特朗普高调宣示太空领先有何算计)
1. [鲁比奥说俄乌冲突可能进一步外溢](https://so.toutiao.com/search?keyword=鲁比奥说俄乌冲突可能进一步外溢)
1. [山东艺考生撞脸宋威龙张凌赫](https://so.toutiao.com/search?keyword=山东艺考生撞脸宋威龙张凌赫)
1. [巴菲特60年创造6.1万倍回报](https://so.toutiao.com/search?keyword=巴菲特60年创造6.1万倍回报)
1. [馄饨店用抹布擦狗屁股 品牌解除授权](https://so.toutiao.com/search?keyword=馄饨店用抹布擦狗屁股%20品牌解除授权)
1. [中国特种化工集团正式组建](https://so.toutiao.com/search?keyword=中国特种化工集团正式组建)
1. [美出口管制会拖慢中国AI发展速度吗](https://so.toutiao.com/search?keyword=美出口管制会拖慢中国AI发展速度吗)
1. [肺癌治疗的这20年改写了什么](https://so.toutiao.com/search?keyword=肺癌治疗的这20年改写了什么)
1. [长期照料老人至离世能否继承遗产](https://so.toutiao.com/search?keyword=长期照料老人至离世能否继承遗产)
1. [英国为何现在给10万老兵发函](https://so.toutiao.com/search?keyword=英国为何现在给10万老兵发函)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Wed Dec 02 2026 23:38:25 GMT+0800 (China Standard Time) -->

1. [王兴称外卖行业已走到拐点](https://www.zhihu.com/search?q=%E7%8E%8B%E5%85%B4%E7%A7%B0%E5%A4%96%E5%8D%96%E8%A1%8C%E4%B8%9A%E5%B7%B2%E8%B5%B0%E5%88%B0%E6%8B%90%E7%82%B9)
1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [多地要求校园周边禁售槟榔](https://www.zhihu.com/search?q=%E5%A4%9A%E5%9C%B0%E8%A6%81%E6%B1%82%E6%A0%A1%E5%9B%AD%E5%91%A8%E8%BE%B9%E7%A6%81%E5%94%AE%E6%A7%9F%E6%A6%94)
1. [奈雪创始人夫妇被传资不抵税](https://www.zhihu.com/search?q=%E5%A5%88%E9%9B%AA%E5%88%9B%E5%A7%8B%E4%BA%BA%E5%A4%AB%E5%A6%87%E8%A2%AB%E4%BC%A0%E8%B5%84%E4%B8%8D%E6%8A%B5%E7%A8%8E)
1. [巴菲特每天喝5罐可乐](https://www.zhihu.com/search?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%E6%AF%8F%E5%A4%A9%E5%96%9D5%E7%BD%90%E5%8F%AF%E4%B9%90)
1. [杨毅硬刚篮协](https://www.zhihu.com/search?q=%E6%9D%A8%E6%AF%85%E7%A1%AC%E5%88%9A%E7%AF%AE%E5%8D%8F)
1. [曝红果短剧被约谈整改](https://www.zhihu.com/search?q=%E6%9B%9D%E7%BA%A2%E6%9E%9C%E7%9F%AD%E5%89%A7%E8%A2%AB%E7%BA%A6%E8%B0%88%E6%95%B4%E6%94%B9)
1. [曝追觅业务停摆近两月](https://www.zhihu.com/search?q=%E6%9B%9D%E8%BF%BD%E8%A7%85%E4%B8%9A%E5%8A%A1%E5%81%9C%E6%91%86%E8%BF%91%E4%B8%A4%E6%9C%88)
1. [DeepSeek开源昇腾推理代码](https://www.zhihu.com/search?q=DeepSeek%E5%BC%80%E6%BA%90%E6%98%87%E8%85%BE%E6%8E%A8%E7%90%86%E4%BB%A3%E7%A0%81)
1. [贵州四川多地不雅地名改名](https://www.zhihu.com/search?q=%E8%B4%B5%E5%B7%9E%E5%9B%9B%E5%B7%9D%E5%A4%9A%E5%9C%B0%E4%B8%8D%E9%9B%85%E5%9C%B0%E5%90%8D%E6%94%B9%E5%90%8D)
1. [大幅降低微短剧霸总重生等内容](https://www.zhihu.com/search?q=%E5%A4%A7%E5%B9%85%E9%99%8D%E4%BD%8E%E5%BE%AE%E7%9F%AD%E5%89%A7%E9%9C%B8%E6%80%BB%E9%87%8D%E7%94%9F%E7%AD%89%E5%86%85%E5%AE%B9)
1. [王力宏与前妻李靓蕾再度闹上法院](https://www.zhihu.com/search?q=%E7%8E%8B%E5%8A%9B%E5%AE%8F%E4%B8%8E%E5%89%8D%E5%A6%BB%E6%9D%8E%E9%9D%93%E8%95%BE%E5%86%8D%E5%BA%A6%E9%97%B9%E4%B8%8A%E6%B3%95%E9%99%A2)
1. [女子救命药被跑腿放电梯遭男子偷走](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E6%95%91%E5%91%BD%E8%8D%AF%E8%A2%AB%E8%B7%91%E8%85%BF%E6%94%BE%E7%94%B5%E6%A2%AF%E9%81%AD%E7%94%B7%E5%AD%90%E5%81%B7%E8%B5%B0)
1. [U17中国男足2-4塞尔维亚](https://www.zhihu.com/search?q=U17%E4%B8%AD%E5%9B%BD%E7%94%B7%E8%B6%B32-4%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A)
1. [2026年十大流行语发布](https://www.zhihu.com/search?q=2026%E5%B9%B4%E5%8D%81%E5%A4%A7%E6%B5%81%E8%A1%8C%E8%AF%AD%E5%8F%91%E5%B8%83)
1. [金正恩访华](https://www.zhihu.com/search?q=%E9%87%91%E6%AD%A3%E6%81%A9%E8%AE%BF%E5%8D%8E)
1. [网红「梭哈哥」周文强被刑拘](https://www.zhihu.com/search?q=%E7%BD%91%E7%BA%A2%E3%80%8C%E6%A2%AD%E5%93%88%E5%93%A5%E3%80%8D%E5%91%A8%E6%96%87%E5%BC%BA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [巴基斯坦航天员天宫驻留5天](https://www.zhihu.com/search?q=%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E5%A4%A9%E5%AE%AB%E9%A9%BB%E7%95%995%E5%A4%A9)
1. [U17中国男足vs塞尔维亚](https://www.zhihu.com/search?q=U17%E4%B8%AD%E5%9B%BD%E7%94%B7%E8%B6%B3vs%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Fri Dec 04 2026 00:36:54 GMT+0800 (China Standard Time) -->

1. [张水华破个人纪录夺冠后辞职专心跑步，一个多月奖金超 26 万，普通人效仿可行吗？](https://www.zhihu.com/question/2107849582583601000)
1. [怎么看亚马逊、Anthropic、苹果、谷歌、微软、OpenAI 呼吁迁移到NIST后量子密码标准？](https://www.zhihu.com/question/2111808670300364800)
1. [男子称因拒二房东年租从两千暴涨至两万，遭其泼粪围车，这种涨租幅度合理吗？二房东会面临哪些法律处罚？](https://www.zhihu.com/question/2111509353458917400)
1. [如何评价Minimax 发布的模型 M4？](https://www.zhihu.com/question/2111840738552047400)
1. [巴菲特身家千亿却几十年住在奥马哈的老房子里，他为什么对消费毫无兴趣？](https://www.zhihu.com/question/2111377648815548400)
1. [存在「唱功好，但难听」的人吗？](https://www.zhihu.com/question/2101721417427563500)
1. [如何看待两支华人社区队伍通过AI和公众协作尝试证明哥德巴赫猜想，几乎同时攻克了全体偶数「1+2」?](https://www.zhihu.com/question/2111218798225254000)
1. [AI打破了教授的知识垄断，让大学教授丧失了大部分价值，大学教授这个职业会不会没落？](https://www.zhihu.com/question/2072279665423673000)
1. [RTX5070Ti 跌破万元大关，这个价位是否值得入手？](https://www.zhihu.com/question/2111252385414882300)
1. [学生吐槽知网AI检测将含破折号句子全判为AI，网文作者称不敢用破折号，你觉得AI算是毁了破折号吗？](https://www.zhihu.com/question/2111538088149087700)
1. [魏建军呼吁汽车保持「4 年一换代」节奏避免车型过快贬值，落地有哪些现实难点？](https://www.zhihu.com/question/2111031354259460000)
1. [怎么看 iPhone Duo 内屏持续开裂，维修零件出现短缺，甚至需要同时更换铰链和两块电池？](https://www.zhihu.com/question/2111761501463892200)
1. [莎士比亚为什么能凭一己之力创造众多英文词汇？](https://www.zhihu.com/question/26289502)
1. [12306 新增「请不要为我分配静音车厢」选项，此举能减少乘客因乘车环境不同产生的矛盾吗？](https://www.zhihu.com/question/2111750607044474600)
1. [宇宙里有没有可能存在既不自转也不公转的星球？](https://www.zhihu.com/question/2111149249610175200)
1. [Anthropic IPO最大输家被指为OpenAI，为何OpenAI营收过千亿却融不到200亿美元？](https://www.zhihu.com/question/2111121250416326400)
1. [2627赛季NBA常规赛湖人 129:123 鹈鹕，如何评价这场比赛？](https://www.zhihu.com/question/2111750139534693000)
1. [太空中只能用铅笔，是真的吗？对此你有何了解？](https://www.zhihu.com/question/536253091)
1. [高铁上43元哈根达斯、10元矿泉水成常见选择，2元水却要主动询问才能买到，这合理吗？平价商品为何难买？](https://www.zhihu.com/question/2111781748023620900)
1. [孩子把所有钱都充游戏了，中午在学校吃9.9的拼好饭，家长该多给孩子钱吃好点还是不闻不问？](https://www.zhihu.com/question/2100598387557123300)
1. [如何看待DeepSeek划分开源AI门槛，设三道防线？此举有哪些考量？](https://www.zhihu.com/question/2111927121010620200)
1. [广电部署微短剧专项治理，2026年内近50万部微短剧下架，为何着重强调降低重生、甜宠、穿越短剧比例？](https://www.zhihu.com/question/2111237642453112000)
1. [张学良退兵关内是“怕死”还是什么原因？](https://www.zhihu.com/question/2108522709856547300)
1. [《功夫女足》在周星驰的作品中可以排到什么梯队？](https://www.zhihu.com/question/2059228082540697300)
1. [如何看待或评价某些家长说的“孩子学不学无所谓，只要健康快乐就行”这句话？](https://www.zhihu.com/question/2111256423682397000)
1. [特种兵每天训练那么严重，会给身体留下后遗症吗？](https://www.zhihu.com/question/2010024709601894400)
1. [除了辅导孩子作业外，你觉得亲子关係中最困难的是什么？](https://www.zhihu.com/question/2109920633719101000)
1. [在外吃饭遇到现任领导你会帮忙结账吗？](https://www.zhihu.com/question/1906369930967900700)
1. [GTA6 为什么要翻译成侠盗猎车手6，不觉得奇怪吗？](https://www.zhihu.com/question/2106459781527618000)
1. [中国古代有哪些著名隐士？](https://www.zhihu.com/question/6188580284)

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
<!-- 最后更新时间 Thu Dec 03 2026 01:36:28 GMT+0800 (China Standard Time) -->

1. [中朝交往史上具有特殊意义的年份](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E6%9C%9D%E4%BA%A4%E5%BE%80%E5%8F%B2%E4%B8%8A%E5%85%B7%E6%9C%89%E7%89%B9%E6%AE%8A%E6%84%8F%E4%B9%89%E7%9A%84%E5%B9%B4%E4%BB%BD%23&Refer=new_time)
1. [华为6万员工工资升一等](https://s.weibo.com//weibo?q=%E5%8D%8E%E4%B8%BA6%E4%B8%87%E5%91%98%E5%B7%A5%E5%B7%A5%E8%B5%84%E5%8D%87%E4%B8%80%E7%AD%89&t=31&band_rank=1&Refer=top)
1. [张雪峰公司现状曝光](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%85%AC%E5%8F%B8%E7%8E%B0%E7%8A%B6%E6%9B%9D%E5%85%89%23&t=31&band_rank=2&Refer=top)
1. [从世界范围和历史纵深看中国经济](https://s.weibo.com//weibo?q=%23%E4%BB%8E%E4%B8%96%E7%95%8C%E8%8C%83%E5%9B%B4%E5%92%8C%E5%8E%86%E5%8F%B2%E7%BA%B5%E6%B7%B1%E7%9C%8B%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%23&t=31&band_rank=3&Refer=top)
1. [无痕](https://s.weibo.com//weibo?q=%E6%97%A0%E7%97%95&t=31&band_rank=4&Refer=top)
1. [巩俐张艺谋被指忘了初心](https://s.weibo.com//weibo?q=%23%E5%B7%A9%E4%BF%90%E5%BC%A0%E8%89%BA%E8%B0%8B%E8%A2%AB%E6%8C%87%E5%BF%98%E4%BA%86%E5%88%9D%E5%BF%83%23&t=31&band_rank=5&Refer=top)
1. [谢娜全平台删除争议AI图](https://s.weibo.com//weibo?q=%23%E8%B0%A2%E5%A8%9C%E5%85%A8%E5%B9%B3%E5%8F%B0%E5%88%A0%E9%99%A4%E4%BA%89%E8%AE%AEAI%E5%9B%BE%23&t=31&band_rank=6&Refer=top)
1. [任正非 特朗普](https://s.weibo.com//weibo?q=%E4%BB%BB%E6%AD%A3%E9%9D%9E%20%E7%89%B9%E6%9C%97%E6%99%AE&t=31&band_rank=7&Refer=top)
1. [杨超越直播唱歌掉在线人数](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E8%B6%85%E8%B6%8A%E7%9B%B4%E6%92%AD%E5%94%B1%E6%AD%8C%E6%8E%89%E5%9C%A8%E7%BA%BF%E4%BA%BA%E6%95%B0%23&t=31&band_rank=8&Refer=top)
1. [吃席遇到的帅哥不是正缘](https://s.weibo.com//weibo?q=%23%E5%90%83%E5%B8%AD%E9%81%87%E5%88%B0%E7%9A%84%E5%B8%85%E5%93%A5%E4%B8%8D%E6%98%AF%E6%AD%A3%E7%BC%98%23&t=31&band_rank=9&Refer=top)
1. [曝后会友期回门宴变动](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%9B%9E%E9%97%A8%E5%AE%B4%E5%8F%98%E5%8A%A8%23&t=31&band_rank=10&Refer=top)
1. [青稚知道自己叫肥波了](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%9F%A5%E9%81%93%E8%87%AA%E5%B7%B1%E5%8F%AB%E8%82%A5%E6%B3%A2%E4%BA%86%23&t=31&band_rank=11&Refer=top)
1. [谁选郭士强当男篮主帅](https://s.weibo.com//weibo?q=%E8%B0%81%E9%80%89%E9%83%AD%E5%A3%AB%E5%BC%BA%E5%BD%93%E7%94%B7%E7%AF%AE%E4%B8%BB%E5%B8%85&t=31&band_rank=12&Refer=top)
1. [白小纯被粉丝催直播的反应](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%A2%AB%E7%B2%89%E4%B8%9D%E5%82%AC%E7%9B%B4%E6%92%AD%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=13&Refer=top)
1. [Faker回应退役影响](https://s.weibo.com//weibo?q=%23Faker%E5%9B%9E%E5%BA%94%E9%80%80%E5%BD%B9%E5%BD%B1%E5%93%8D%23&t=31&band_rank=14&Refer=top)
1. [王一博新歌歌词是否越界](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E6%96%B0%E6%AD%8C%E6%AD%8C%E8%AF%8D%E6%98%AF%E5%90%A6%E8%B6%8A%E7%95%8C%23&t=31&band_rank=15&Refer=top)
1. [篮协被质疑选择性发声](https://s.weibo.com//weibo?q=%E7%AF%AE%E5%8D%8F%E8%A2%AB%E8%B4%A8%E7%96%91%E9%80%89%E6%8B%A9%E6%80%A7%E5%8F%91%E5%A3%B0&t=31&band_rank=16&Refer=top)
1. [青稚念完QZZ的刀锋下颌线就下播](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E5%BF%B5%E5%AE%8CQZZ%E7%9A%84%E5%88%80%E9%94%8B%E4%B8%8B%E9%A2%8C%E7%BA%BF%E5%B0%B1%E4%B8%8B%E6%92%AD&t=31&band_rank=17&Refer=top)
1. [谢娜摄影师道歉](https://s.weibo.com//weibo?q=%E8%B0%A2%E5%A8%9C%E6%91%84%E5%BD%B1%E5%B8%88%E9%81%93%E6%AD%89&t=31&band_rank=18&Refer=top)
1. [沈晓明被查](https://s.weibo.com//weibo?q=%23%E6%B2%88%E6%99%93%E6%98%8E%E8%A2%AB%E6%9F%A5%23&t=31&band_rank=19&Refer=top)
1. [WB老板回应一笙回KSG](https://s.weibo.com//weibo?q=%23WB%E8%80%81%E6%9D%BF%E5%9B%9E%E5%BA%94%E4%B8%80%E7%AC%99%E5%9B%9EKSG%23&t=31&band_rank=20&Refer=top)
1. [22岁和27岁差距真的很大](https://s.weibo.com//weibo?q=22%E5%B2%81%E5%92%8C27%E5%B2%81%E5%B7%AE%E8%B7%9D%E7%9C%9F%E7%9A%84%E5%BE%88%E5%A4%A7&t=31&band_rank=21&Refer=top)
1. [熊猫哥 2000万全给小落就放走](https://s.weibo.com//weibo?q=%E7%86%8A%E7%8C%AB%E5%93%A5%202000%E4%B8%87%E5%85%A8%E7%BB%99%E5%B0%8F%E8%90%BD%E5%B0%B1%E6%94%BE%E8%B5%B0&t=31&band_rank=22&Refer=top)
1. [郭晶晶名牌冠夫姓](https://s.weibo.com//weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E5%90%8D%E7%89%8C%E5%86%A0%E5%A4%AB%E5%A7%93%23&t=31&band_rank=23&Refer=top)
1. [PUBG](https://s.weibo.com//weibo?q=PUBG&t=31&band_rank=24&Refer=top)
1. [iPhone20Pro外观再曝](https://s.weibo.com//weibo?q=%23iPhone20Pro%E5%A4%96%E8%A7%82%E5%86%8D%E6%9B%9D%23&t=31&band_rank=25&Refer=top)
1. [曝jayjay和yuha爱情长跑](https://s.weibo.com//weibo?q=%E6%9B%9Djayjay%E5%92%8Cyuha%E7%88%B1%E6%83%85%E9%95%BF%E8%B7%91&t=31&band_rank=26&Refer=top)
1. [李靓蕾每月21万花哪了](https://s.weibo.com//weibo?q=%E6%9D%8E%E9%9D%93%E8%95%BE%E6%AF%8F%E6%9C%8821%E4%B8%87%E8%8A%B1%E5%93%AA%E4%BA%86&t=31&band_rank=27&Refer=top)
1. [Knight调侃BLG一天换一个AD](https://s.weibo.com//weibo?q=%23Knight%E8%B0%83%E4%BE%83BLG%E4%B8%80%E5%A4%A9%E6%8D%A2%E4%B8%80%E4%B8%AAAD%23&t=31&band_rank=28&Refer=top)
1. [智力1岁长相甜美女孩母亲担心以后](https://s.weibo.com//weibo?q=%23%E6%99%BA%E5%8A%9B1%E5%B2%81%E9%95%BF%E7%9B%B8%E7%94%9C%E7%BE%8E%E5%A5%B3%E5%AD%A9%E6%AF%8D%E4%BA%B2%E6%8B%85%E5%BF%83%E4%BB%A5%E5%90%8E%23&t=31&band_rank=29&Refer=top)
1. [悉尼华人全家离世邻居曾听到尖叫声](https://s.weibo.com//weibo?q=%23%E6%82%89%E5%B0%BC%E5%8D%8E%E4%BA%BA%E5%85%A8%E5%AE%B6%E7%A6%BB%E4%B8%96%E9%82%BB%E5%B1%85%E6%9B%BE%E5%90%AC%E5%88%B0%E5%B0%96%E5%8F%AB%E5%A3%B0%23&t=31&band_rank=30&Refer=top)
1. [杭州LGD世界赛拿下首鸡](https://s.weibo.com//weibo?q=%23%E6%9D%AD%E5%B7%9ELGD%E4%B8%96%E7%95%8C%E8%B5%9B%E6%8B%BF%E4%B8%8B%E9%A6%96%E9%B8%A1%23&t=31&band_rank=31&Refer=top)
1. [Lisa与男美甲师尺度](https://s.weibo.com//weibo?q=%23Lisa%E4%B8%8E%E7%94%B7%E7%BE%8E%E7%94%B2%E5%B8%88%E5%B0%BA%E5%BA%A6%23&t=31&band_rank=32&Refer=top)
1. [亲密戏一般会吃掉对手演员的粉底](https://s.weibo.com//weibo?q=%23%E4%BA%B2%E5%AF%86%E6%88%8F%E4%B8%80%E8%88%AC%E4%BC%9A%E5%90%83%E6%8E%89%E5%AF%B9%E6%89%8B%E6%BC%94%E5%91%98%E7%9A%84%E7%B2%89%E5%BA%95%23&t=31&band_rank=33&Refer=top)
1. [飞学](https://s.weibo.com//weibo?q=%E9%A3%9E%E5%AD%A6&t=31&band_rank=34&Refer=top)
1. [北电老师对杨幂的评价](https://s.weibo.com//weibo?q=%E5%8C%97%E7%94%B5%E8%80%81%E5%B8%88%E5%AF%B9%E6%9D%A8%E5%B9%82%E7%9A%84%E8%AF%84%E4%BB%B7&t=31&band_rank=35&Refer=top)
1. [赵本山潘长江打视频张嘴就是段子](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E6%9C%AC%E5%B1%B1%E6%BD%98%E9%95%BF%E6%B1%9F%E6%89%93%E8%A7%86%E9%A2%91%E5%BC%A0%E5%98%B4%E5%B0%B1%E6%98%AF%E6%AE%B5%E5%AD%90%23&t=31&band_rank=36&Refer=top)
1. [伊能静不知道如何介绍庾澄庆的侄女](https://s.weibo.com//weibo?q=%23%E4%BC%8A%E8%83%BD%E9%9D%99%E4%B8%8D%E7%9F%A5%E9%81%93%E5%A6%82%E4%BD%95%E4%BB%8B%E7%BB%8D%E5%BA%BE%E6%BE%84%E5%BA%86%E7%9A%84%E4%BE%84%E5%A5%B3%23&t=31&band_rank=37&Refer=top)
1. [曝腾讯阿里字节转国产芯片](https://s.weibo.com//weibo?q=%E6%9B%9D%E8%85%BE%E8%AE%AF%E9%98%BF%E9%87%8C%E5%AD%97%E8%8A%82%E8%BD%AC%E5%9B%BD%E4%BA%A7%E8%8A%AF%E7%89%87&t=31&band_rank=38&Refer=top)
1. [厉娜新歌战报](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E6%96%B0%E6%AD%8C%E6%88%98%E6%8A%A5&t=31&band_rank=39&Refer=top)
1. [杨毅说咱们确实就这水平](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E6%AF%85%E8%AF%B4%E5%92%B1%E4%BB%AC%E7%A1%AE%E5%AE%9E%E5%B0%B1%E8%BF%99%E6%B0%B4%E5%B9%B3%23&t=31&band_rank=40&Refer=top)
1. [YG艺人曾曝SM公司内部鼓励社内恋爱](https://s.weibo.com//weibo?q=%23YG%E8%89%BA%E4%BA%BA%E6%9B%BE%E6%9B%9DSM%E5%85%AC%E5%8F%B8%E5%86%85%E9%83%A8%E9%BC%93%E5%8A%B1%E7%A4%BE%E5%86%85%E6%81%8B%E7%88%B1%23&t=31&band_rank=41&Refer=top)
1. [李靓蕾当年写的文字](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9D%93%E8%95%BE%E5%BD%93%E5%B9%B4%E5%86%99%E7%9A%84%E6%96%87%E5%AD%97%23&t=31&band_rank=42&Refer=top)
1. [白小纯侧脸](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%BE%A7%E8%84%B8%23&t=31&band_rank=43&Refer=top)
1. [苏醒自曝录前给许飞厉娜发微信](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E9%86%92%E8%87%AA%E6%9B%9D%E5%BD%95%E5%89%8D%E7%BB%99%E8%AE%B8%E9%A3%9E%E5%8E%89%E5%A8%9C%E5%8F%91%E5%BE%AE%E4%BF%A1%23&t=31&band_rank=44&Refer=top)
1. [巴菲特 避税](https://s.weibo.com//weibo?q=%E5%B7%B4%E8%8F%B2%E7%89%B9%20%E9%81%BF%E7%A8%8E&t=31&band_rank=45&Refer=top)
1. [男子自诊糖尿病买胰岛素注射进ICU](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E8%87%AA%E8%AF%8A%E7%B3%96%E5%B0%BF%E7%97%85%E4%B9%B0%E8%83%B0%E5%B2%9B%E7%B4%A0%E6%B3%A8%E5%B0%84%E8%BF%9BICU%23&t=31&band_rank=46&Refer=top)
1. [孙颖莎回应发球违例](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E5%9B%9E%E5%BA%94%E5%8F%91%E7%90%83%E8%BF%9D%E4%BE%8B%23&t=31&band_rank=47&Refer=top)
1. [杨幂张小斐一起回北电了](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E5%B9%82%E5%BC%A0%E5%B0%8F%E6%96%90%E4%B8%80%E8%B5%B7%E5%9B%9E%E5%8C%97%E7%94%B5%E4%BA%86%23&t=31&band_rank=48&Refer=top)
1. [王曼昱单打发球回抛四次被罚](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%9B%BC%E6%98%B1%E5%8D%95%E6%89%93%E5%8F%91%E7%90%83%E5%9B%9E%E6%8A%9B%E5%9B%9B%E6%AC%A1%E8%A2%AB%E7%BD%9A&t=31&band_rank=49&Refer=top)
1. [王楚钦把小勒布伦打得摔拍了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%8A%8A%E5%B0%8F%E5%8B%92%E5%B8%83%E4%BC%A6%E6%89%93%E5%BE%97%E6%91%94%E6%8B%8D%E4%BA%86%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
