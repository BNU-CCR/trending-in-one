# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-23 10:23:26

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
<!-- 最后更新时间 Wed Dec 23 2026 10:51:26 GMT+0800 (China Standard Time) -->

1. [追觅部分产品在京东近半价清仓](https://so.toutiao.com/search?keyword=追觅部分产品在京东近半价清仓)
1. [女子蹭邻居地暖过冬家里17度](https://so.toutiao.com/search?keyword=女子蹭邻居地暖过冬家里17度)
1. [这组数据太提气](https://so.toutiao.com/search?keyword=这组数据太提气)
1. [刘强东为何救俞浩于水火](https://so.toutiao.com/search?keyword=刘强东为何救俞浩于水火)
1. [特朗普称打伊朗是一次完美攻击](https://so.toutiao.com/search?keyword=特朗普称打伊朗是一次完美攻击)
1. [孟晚舟夫妇现身刘德华演唱会](https://so.toutiao.com/search?keyword=孟晚舟夫妇现身刘德华演唱会)
1. [台南安倍铜像放山上区 刺客也姓山上](https://so.toutiao.com/search?keyword=台南安倍铜像放山上区%20刺客也姓山上)
1. [内塔尼亚胡上特朗普最爱节目批以新总理](https://so.toutiao.com/search?keyword=内塔尼亚胡上特朗普最爱节目批以新总理)
1. [明年养老金上调多少怎么调](https://so.toutiao.com/search?keyword=明年养老金上调多少怎么调)
1. [央媒：中日关系不存在什么政经分离](https://so.toutiao.com/search?keyword=央媒：中日关系不存在什么政经分离)
1. [新疆霍尔果斯“运费暴跌”不实](https://so.toutiao.com/search?keyword=新疆霍尔果斯“运费暴跌”不实)
1. [吴京妻子谢楠发文后秒删](https://so.toutiao.com/search?keyword=吴京妻子谢楠发文后秒删)
1. [特朗普：以色列不再需要美国援助](https://so.toutiao.com/search?keyword=特朗普：以色列不再需要美国援助)
1. [朝鲜：日本再次暴露危险侵略意图](https://so.toutiao.com/search?keyword=朝鲜：日本再次暴露危险侵略意图)
1. [男子路遇百余斤大蟒蛇连人带车摔倒](https://so.toutiao.com/search?keyword=男子路遇百余斤大蟒蛇连人带车摔倒)
1. [特朗普与以色列新总理“握手角力”](https://so.toutiao.com/search?keyword=特朗普与以色列新总理“握手角力”)
1. [评论员：印度跟中国比越比越心酸](https://so.toutiao.com/search?keyword=评论员：印度跟中国比越比越心酸)
1. [马拉多纳死亡案6人被判过失杀人](https://so.toutiao.com/search?keyword=马拉多纳死亡案6人被判过失杀人)
1. [以色列新总理将送特朗普特殊礼物](https://so.toutiao.com/search?keyword=以色列新总理将送特朗普特殊礼物)
1. [大学体育老师郭芮辰成乒乓全锦赛黑马](https://so.toutiao.com/search?keyword=大学体育老师郭芮辰成乒乓全锦赛黑马)
1. [上海出租汽车新规落地 平台去哪了](https://so.toutiao.com/search?keyword=上海出租汽车新规落地%20平台去哪了)
1. [特朗普：尚无对伊朗立即采取行动计划](https://so.toutiao.com/search?keyword=特朗普：尚无对伊朗立即采取行动计划)
1. [研究发现脑溢血患者多半爱干这8事](https://so.toutiao.com/search?keyword=研究发现脑溢血患者多半爱干这8事)
1. [京东决定注资后追觅安全了吗](https://so.toutiao.com/search?keyword=京东决定注资后追觅安全了吗)
1. [杨幂晒山西大同游客照](https://so.toutiao.com/search?keyword=杨幂晒山西大同游客照)
1. [王鸥新造型惊艳出圈](https://so.toutiao.com/search?keyword=王鸥新造型惊艳出圈)
1. [寒潮蓝色预警：局地降温超14℃](https://so.toutiao.com/search?keyword=寒潮蓝色预警：局地降温超14℃)
1. [SpaceX首次接住第三代超重型助推器](https://so.toutiao.com/search?keyword=SpaceX首次接住第三代超重型助推器)
1. [曝詹姆斯在耐克年入4000-5000万美元](https://so.toutiao.com/search?keyword=曝詹姆斯在耐克年入4000-5000万美元)
1. [学者：欧印联手改变经济格局](https://so.toutiao.com/search?keyword=学者：欧印联手改变经济格局)
1. [认识9天就订婚的新娘已婚欠债](https://so.toutiao.com/search?keyword=认识9天就订婚的新娘已婚欠债)
1. [特朗普对芯片出口管制法案转趋谨慎](https://so.toutiao.com/search?keyword=特朗普对芯片出口管制法案转趋谨慎)
1. [上海出租车新规出台为何还会打车难](https://so.toutiao.com/search?keyword=上海出租车新规出台为何还会打车难)
1. [气血不足可能是主食没吃够](https://so.toutiao.com/search?keyword=气血不足可能是主食没吃够)
1. [专家：抓再多稻草也救不了“台独”](https://so.toutiao.com/search?keyword=专家：抓再多稻草也救不了“台独”)
1. [火箭能自己飞回来太空就人人可去了吗](https://so.toutiao.com/search?keyword=火箭能自己飞回来太空就人人可去了吗)
1. [美加强半导体出口管制日本先被卡脖子](https://so.toutiao.com/search?keyword=美加强半导体出口管制日本先被卡脖子)
1. [养母拉扯纸箱女婴30年 临终前告知身世](https://so.toutiao.com/search?keyword=养母拉扯纸箱女婴30年%20临终前告知身世)
1. [联合国秘书长难产 11轮投票卡在哪](https://so.toutiao.com/search?keyword=联合国秘书长难产%2011轮投票卡在哪)
1. [又一老牌房企面临退市风险](https://so.toutiao.com/search?keyword=又一老牌房企面临退市风险)
1. [油价将于12月24日24时调整](https://so.toutiao.com/search?keyword=油价将于12月24日24时调整)
1. [年轻人要不要提前做养老规划](https://so.toutiao.com/search?keyword=年轻人要不要提前做养老规划)
1. [稳股市暖风频吹场外资金为何不愿入市](https://so.toutiao.com/search?keyword=稳股市暖风频吹场外资金为何不愿入市)
1. [泽连斯基：已与特朗普通话](https://so.toutiao.com/search?keyword=泽连斯基：已与特朗普通话)
1. [78年前的今天7名日本战犯被处绞刑](https://so.toutiao.com/search?keyword=78年前的今天7名日本战犯被处绞刑)
1. [普京强调拓展克里米亚通道](https://so.toutiao.com/search?keyword=普京强调拓展克里米亚通道)
1. [“数九”体现了古人怎样的智慧](https://so.toutiao.com/search?keyword=“数九”体现了古人怎样的智慧)
1. [马斯克称特斯拉年产量增至200万辆](https://so.toutiao.com/search?keyword=马斯克称特斯拉年产量增至200万辆)
1. [恒大海花岛即将易主](https://so.toutiao.com/search?keyword=恒大海花岛即将易主)
1. [上海出租车公司的失意十年与转机](https://so.toutiao.com/search?keyword=上海出租车公司的失意十年与转机)
1. [浏阳烟花厂爆炸 73名公职人员被问责](https://so.toutiao.com/search?keyword=浏阳烟花厂爆炸%2073名公职人员被问责)
1. [今年我国交通固定资产投资保持高位](https://so.toutiao.com/search?keyword=今年我国交通固定资产投资保持高位)
1. [浏阳烟花厂爆炸致38死调查报告公布](https://so.toutiao.com/search?keyword=浏阳烟花厂爆炸致38死调查报告公布)
1. [知情人：京东注资追觅约20亿](https://so.toutiao.com/search?keyword=知情人：京东注资追觅约20亿)
1. [泰国一荒岛被曝超200人遭拘禁](https://so.toutiao.com/search?keyword=泰国一荒岛被曝超200人遭拘禁)
1. [男子25年前买的摩托车现在还能开](https://so.toutiao.com/search?keyword=男子25年前买的摩托车现在还能开)
1. [谁能吃到最大的“追觅红利”](https://so.toutiao.com/search?keyword=谁能吃到最大的“追觅红利”)
1. [医生：三层穿衣比穿厚更管用](https://so.toutiao.com/search?keyword=医生：三层穿衣比穿厚更管用)
1. [经常洗澡的老年人或有这7大好处](https://so.toutiao.com/search?keyword=经常洗澡的老年人或有这7大好处)
1. [对适当提高养老金该有怎样预期](https://so.toutiao.com/search?keyword=对适当提高养老金该有怎样预期)
1. [研究：患老年痴呆离不开这4点](https://so.toutiao.com/search?keyword=研究：患老年痴呆离不开这4点)
1. [媒体：别把豪车降价当捡漏](https://so.toutiao.com/search?keyword=媒体：别把豪车降价当捡漏)
1. [患糖尿病的人大概有这9个习惯](https://so.toutiao.com/search?keyword=患糖尿病的人大概有这9个习惯)
1. [41名员工替公司背贷5000万](https://so.toutiao.com/search?keyword=41名员工替公司背贷5000万)
1. [一人涉嫌介绍卖淫被刑拘](https://so.toutiao.com/search?keyword=一人涉嫌介绍卖淫被刑拘)
1. [国产降脂药公布重磅进展](https://so.toutiao.com/search?keyword=国产降脂药公布重磅进展)
1. [明年个税减税信息确认今年年底截止](https://so.toutiao.com/search?keyword=明年个税减税信息确认今年年底截止)
1. [冬至四不做五不吃](https://so.toutiao.com/search?keyword=冬至四不做五不吃)
1. [俄罗斯已邀请泽连斯基赴莫斯科](https://so.toutiao.com/search?keyword=俄罗斯已邀请泽连斯基赴莫斯科)
1. [银行回应存12万点钞机震落1700元](https://so.toutiao.com/search?keyword=银行回应存12万点钞机震落1700元)
1. [央视起底社保挂靠代缴黑灰链条](https://so.toutiao.com/search?keyword=央视起底社保挂靠代缴黑灰链条)
1. [模特“超人冷”从垃圾场走到国际秀场](https://so.toutiao.com/search?keyword=模特“超人冷”从垃圾场走到国际秀场)
1. [男生5秒包一个饺子动作行云流水](https://so.toutiao.com/search?keyword=男生5秒包一个饺子动作行云流水)
1. [刘德华演唱会感谢所有“太太”](https://so.toutiao.com/search?keyword=刘德华演唱会感谢所有“太太”)
1. [网约车平台为啥屡罚不改](https://so.toutiao.com/search?keyword=网约车平台为啥屡罚不改)
1. [冬至日大同善化寺现“金光穿洞”奇观](https://so.toutiao.com/search?keyword=冬至日大同善化寺现“金光穿洞”奇观)
1. [冬至这一天成都人吃掉近2万只羊](https://so.toutiao.com/search?keyword=冬至这一天成都人吃掉近2万只羊)
1. [俞浩回应京东注资：感谢东哥 深刻反思](https://so.toutiao.com/search?keyword=俞浩回应京东注资：感谢东哥%20深刻反思)
1. [男子摔倒短暂失忆 马儿守护叫醒主人](https://so.toutiao.com/search?keyword=男子摔倒短暂失忆%20马儿守护叫醒主人)
1. [菲总统提名前喜剧演员接任副总统](https://so.toutiao.com/search?keyword=菲总统提名前喜剧演员接任副总统)
1. [中国半导体行业协会就美芯片法案发声](https://so.toutiao.com/search?keyword=中国半导体行业协会就美芯片法案发声)
1. [饺子是隐藏的“升糖大户”](https://so.toutiao.com/search?keyword=饺子是隐藏的“升糖大户”)
1. [网约车会比传统出租车更贵吗](https://so.toutiao.com/search?keyword=网约车会比传统出租车更贵吗)
1. [邵永灵：美国再升级对华芯片封锁](https://so.toutiao.com/search?keyword=邵永灵：美国再升级对华芯片封锁)
1. [小伙露宿广东街头扛不住严寒求助](https://so.toutiao.com/search?keyword=小伙露宿广东街头扛不住严寒求助)
1. [记者实测上海打车耗时 不同片区差别大](https://so.toutiao.com/search?keyword=记者实测上海打车耗时%20不同片区差别大)
1. [易炼红被双开 浙江省委表态](https://so.toutiao.com/search?keyword=易炼红被双开%20浙江省委表态)
1. [焦点访谈披露38死烟花厂爆炸事故细节](https://so.toutiao.com/search?keyword=焦点访谈披露38死烟花厂爆炸事故细节)
1. [欧洲企业界与政界对华判断为何不一致](https://so.toutiao.com/search?keyword=欧洲企业界与政界对华判断为何不一致)
1. [美国AI芯片禁令为何是把双刃剑](https://so.toutiao.com/search?keyword=美国AI芯片禁令为何是把双刃剑)
1. [3名中管干部因浏阳烟花厂爆炸被问责](https://so.toutiao.com/search?keyword=3名中管干部因浏阳烟花厂爆炸被问责)
1. [上海网约车治理进入深水区了吗](https://so.toutiao.com/search?keyword=上海网约车治理进入深水区了吗)
1. [博主：被低估的转折正在A股发生](https://so.toutiao.com/search?keyword=博主：被低估的转折正在A股发生)
1. [南方娃到哈尔滨上学称家里更冷](https://so.toutiao.com/search?keyword=南方娃到哈尔滨上学称家里更冷)
1. [38死爆炸事故多人被问责湖南省委表态](https://so.toutiao.com/search?keyword=38死爆炸事故多人被问责湖南省委表态)
1. [沈腾给粉丝送花送偏了](https://so.toutiao.com/search?keyword=沈腾给粉丝送花送偏了)
1. [游梓翔：美方动向让“台独”迷信破产](https://so.toutiao.com/search?keyword=游梓翔：美方动向让“台独”迷信破产)
1. [手机芯片出货量连降三季](https://so.toutiao.com/search?keyword=手机芯片出货量连降三季)
1. [《心诉》李晟客串底层角色演技获认可](https://so.toutiao.com/search?keyword=《心诉》李晟客串底层角色演技获认可)
1. [岁末小金饰走俏](https://so.toutiao.com/search?keyword=岁末小金饰走俏)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Wed Dec 23 2026 15:11:20 GMT+0800 (China Standard Time) -->

1. [美国国会通过《出口管制现代化法案》](https://www.zhihu.com/search?q=%E7%BE%8E%E5%9B%BD%E5%9B%BD%E4%BC%9A%E9%80%9A%E8%BF%87%E3%80%8A%E5%87%BA%E5%8F%A3%E7%AE%A1%E5%88%B6%E7%8E%B0%E4%BB%A3%E5%8C%96%E6%B3%95%E6%A1%88%E3%80%8B)
1. [日本东京房价大崩盘](https://www.zhihu.com/search?q=%E6%97%A5%E6%9C%AC%E4%B8%9C%E4%BA%AC%E6%88%BF%E4%BB%B7%E5%A4%A7%E5%B4%A9%E7%9B%98)
1. [宫百万饲主已弃虎回国](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E9%A5%B2%E4%B8%BB%E5%B7%B2%E5%BC%83%E8%99%8E%E5%9B%9E%E5%9B%BD)
1. [电影院为抓大臭脚暂停电影](https://www.zhihu.com/search?q=%E7%94%B5%E5%BD%B1%E9%99%A2%E4%B8%BA%E6%8A%93%E5%A4%A7%E8%87%AD%E8%84%9A%E6%9A%82%E5%81%9C%E7%94%B5%E5%BD%B1)
1. [上海交通委回应清退几万辆网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E4%BA%A4%E9%80%9A%E5%A7%94%E5%9B%9E%E5%BA%94%E6%B8%85%E9%80%80%E5%87%A0%E4%B8%87%E8%BE%86%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [导演克林特·伊斯特伍德去世](https://www.zhihu.com/search?q=%E5%AF%BC%E6%BC%94%E5%85%8B%E6%9E%97%E7%89%B9%C2%B7%E4%BC%8A%E6%96%AF%E7%89%B9%E4%BC%8D%E5%BE%B7%E5%8E%BB%E4%B8%96)
1. [知乎 2026 年度视频上线](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E%202026%20%E5%B9%B4%E5%BA%A6%E8%A7%86%E9%A2%91%E4%B8%8A%E7%BA%BF)
1. [马拉多纳死亡案6名医护获刑](https://www.zhihu.com/search?q=%E9%A9%AC%E6%8B%89%E5%A4%9A%E7%BA%B3%E6%AD%BB%E4%BA%A1%E6%A1%886%E5%90%8D%E5%8C%BB%E6%8A%A4%E8%8E%B7%E5%88%91)
1. [OpenAI发布GPT-Ada模型](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-Ada%E6%A8%A1%E5%9E%8B)
1. [曝宫百万一案已被乌警方刑事立案](https://www.zhihu.com/search?q=%E6%9B%9D%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%80%E6%A1%88%E5%B7%B2%E8%A2%AB%E4%B9%8C%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88)
1. [上海统一监管出租车网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E7%BB%9F%E4%B8%80%E7%9B%91%E7%AE%A1%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [男子因是试管婴儿被退婚](https://www.zhihu.com/search?q=%E7%94%B7%E5%AD%90%E5%9B%A0%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E8%A2%AB%E9%80%80%E5%A9%9A)
1. [美参议院通过新对华AI管制法案](https://www.zhihu.com/search?q=%E7%BE%8E%E5%8F%82%E8%AE%AE%E9%99%A2%E9%80%9A%E8%BF%87%E6%96%B0%E5%AF%B9%E5%8D%8EAI%E7%AE%A1%E5%88%B6%E6%B3%95%E6%A1%88)
1. [星舰成功实现双捕获完整回收](https://www.zhihu.com/search?q=%E6%98%9F%E8%88%B0%E6%88%90%E5%8A%9F%E5%AE%9E%E7%8E%B0%E5%8F%8C%E6%8D%95%E8%8E%B7%E5%AE%8C%E6%95%B4%E5%9B%9E%E6%94%B6)
1. [2026 个人年度报告](https://www.zhihu.com/search?q=2026%20%E4%B8%AA%E4%BA%BA%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A)
1. [DeepSeek将向普通用户开放付费](https://www.zhihu.com/search?q=DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E5%BC%80%E6%94%BE%E4%BB%98%E8%B4%B9)
1. [京东决定向追觅科技注资](https://www.zhihu.com/search?q=%E4%BA%AC%E4%B8%9C%E5%86%B3%E5%AE%9A%E5%90%91%E8%BF%BD%E8%A7%85%E7%A7%91%E6%8A%80%E6%B3%A8%E8%B5%84)
1. [广东女孩上岸鹤岗气象台](https://www.zhihu.com/search?q=%E5%B9%BF%E4%B8%9C%E5%A5%B3%E5%AD%A9%E4%B8%8A%E5%B2%B8%E9%B9%A4%E5%B2%97%E6%B0%94%E8%B1%A1%E5%8F%B0)
1. [中国大睡理论走红海外科技圈](https://www.zhihu.com/search?q=%E4%B8%AD%E5%9B%BD%E5%A4%A7%E7%9D%A1%E7%90%86%E8%AE%BA%E8%B5%B0%E7%BA%A2%E6%B5%B7%E5%A4%96%E7%A7%91%E6%8A%80%E5%9C%88)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Wed Dec 23 2026 10:23:26 GMT+0800 (China Standard Time) -->

1. [为什么中国人能占据着世界最好的一块土地？](https://www.zhihu.com/question/623567368)
1. [宫百万主人否认「畏罪潜逃」，称「回来只是为了更好的应诉，回国期间所有动物均有人照顾」，这说法可信吗？](https://www.zhihu.com/question/2118746932877252400)
1. [美国MATCH法案对中芯国际的国内市场与产线稳定运行会构成什么实际影响？](https://www.zhihu.com/question/2115228937928308000)
1. [如何看待人大高瓴「AI 天才」董冠t(卡比)多篇论文涉嫌造假？](https://www.zhihu.com/question/2118432967085265200)
1. [京东集团宣布向追觅科技注资，双方能从这笔交易中得到什么？](https://www.zhihu.com/question/2118758650030453500)
1. [美国国会通过《2026 年出口管制现代化法案》，意味着什么？](https://www.zhihu.com/question/2118996238175692000)
1. [为啥小孩会被叫做"吞金巨兽"，"行走的碎钞机"?](https://www.zhihu.com/question/495647821)
1. [一乘客乘坐绿皮火车时，发现车厢连接处有人吸烟，上前劝阻被列车长驳回「连接处允许吸烟」，大家有什么看法？](https://www.zhihu.com/question/2118015290172891400)
1. [如何评价莫言将其作品《檀香刑》更名为《甲乙丙丁》？](https://www.zhihu.com/question/2116654968073613600)
1. [可爱的兔子为什么没能成为阿猫和阿狗那样的大众宠物？](https://www.zhihu.com/question/266801958)
1. [一颗只有韩国大小的陨石以三十分之一c的速度撞击东京，会怎么样，人类该怎么拦，如果是半个印度大小的呢？](https://www.zhihu.com/question/2115585707481764600)
1. [沈阳一影院飘出史诗级脚臭味，电影一度中场暂停全场寻大臭脚，脚臭真能这么严重吗？有没有可能是其他异味？](https://www.zhihu.com/question/2118725537506125000)
1. [自然界是否存在捕食者被被捕食者反杀的案例？](https://www.zhihu.com/question/31439096)
1. [星舰第16次发射助推器与上面级全部回收成功，系人类首次完整回收轨道级火箭成功实现「双捕获」，意味着啥？](https://www.zhihu.com/question/2118918211919991600)
1. [刘德华的《恭喜发财》每年都能流行，本质原因是什么？](https://www.zhihu.com/question/2006875676368737800)
1. [‌SpaceX 股票现已交到 920 万美国儿童手中‌，会形成卖压吗？](https://www.zhihu.com/question/2118649329435141600)
1. [现在不少团队开会就是互丢 AI 生成的万字文档，这种「看起来很提效」的伪努力该怎么治？](https://www.zhihu.com/question/2113717825412113000)
1. [伊朗现在是什么情况，它要和美国耗到什么时候，是想放弃自己所有的盟友吗？](https://www.zhihu.com/question/2117770325261920000)
1. [《单机游戏开发宝典》已正式上架Steam，新增3000多道实战题且完全免费，你觉得它是噱头还是真有用？](https://www.zhihu.com/question/2116137980909839600)
1. [董路称中国足球所有难题中最容易解决的是赢球问题，这一观点有道理吗？](https://www.zhihu.com/question/2118432608208021000)
1. [如何看待比亚迪「西安号」4472台新车运抵西班牙港口，卸货6天后遭遇风暴海浪侵袭起火受损严重？](https://www.zhihu.com/question/2118424947232093700)
1. [初中生用AI两个月做了一款种田经营游戏上架Steam，玩的人很少，请教优化方向与后续学习路径？](https://www.zhihu.com/question/2104312421636634400)
1. [深圳一公立学校被曝要求教师统一着装、强制指定发型，不达标将通报，如何平衡校方管理与教师权益？](https://www.zhihu.com/question/2118637055458678000)
1. [为什么美国可以放弃乌克兰而欧洲不可以？](https://www.zhihu.com/question/13059257613)
1. [贾宝玉娶了完美的薛宝钗，为什么还是意难平？](https://www.zhihu.com/question/627262985)
1. [为什么印度小吃摊的卫生看起来那么糟，很多国人去吃了闹肚子，可是印度人却不受影响？](https://www.zhihu.com/question/2060535612919363300)
1. [装机确定要 32GB 内存，为以后升级到 64GB 留余地，该选单条 32GB 还是两条 16GB？](https://www.zhihu.com/question/2117783084733153500)
1. [AI 能秒答几乎所有显性知识的今天，职场里哪些「隐形知识」依然只能靠「进场」才能学到？](https://www.zhihu.com/question/2118765540500173300)
1. [年龄大了就不用锻炼了吗？](https://www.zhihu.com/question/2117240084118368500)
1. [中年人应该怎样保持身体健康？](https://www.zhihu.com/question/2020073980585879000)
1. [浏阳一烟花厂爆炸致38人死事故调查报告公布，事故直接原因系作业人员违章操作，哪些信息值得关注？](https://www.zhihu.com/question/2118754013613253600)
1. [中国「大睡理论」走红海外科技圈，从投资自己的角度看，这个理论靠谱吗？](https://www.zhihu.com/question/2118650321845219300)
1. [如何看待广东女孩黄嫒嫒上岸五线城市黑龙江鹤岗气象台工作？](https://www.zhihu.com/question/2118478785238648600)
1. [你为什么喜欢一代蜘蛛侠（托比马奎尔）?](https://www.zhihu.com/question/339405615)
1. [博客园因滥发 170 万篇 AI 生成 GEO 软文被罚 100 万，这类信息污染该如何治理？](https://www.zhihu.com/question/2117893601418125600)
1. [京东集团决定向追觅科技注资，如何看待双方的合作？京东入局能解决追觅面临的问题吗？](https://www.zhihu.com/question/2118691188056384000)
1. [如何看待许昕在直播中要找官方封网友号，并表示「被普通老百姓这么贬低」「上海队有几个成绩比我好的」？](https://www.zhihu.com/question/2118675376893456400)
1. [内塔尼亚胡呼吁推翻以色列新政府，特拉维夫再爆反政府示威活动，以色列政局可能如何变动？](https://www.zhihu.com/question/2118284675613587200)
1. [周雨在全锦赛中多次摔拍，被乒协以违反赛风赛纪处罚禁赛一年，对此你怎么看，量刑是否过于严厉？](https://www.zhihu.com/question/2118759437334795500)
1. [女子租房要求必须安静，入住第二天被鸟吵醒，起诉中介要求赔偿被法院驳回，如何从法律角度解读？](https://www.zhihu.com/question/2118403106509738500)
1. [曝一汽车品牌方向盘加热功能仅提供两次试用机会，永久使用需要额外付费，是真的吗？这合理吗？](https://www.zhihu.com/question/2118421792759079700)
1. [国宴为什么不能吃汤面？](https://www.zhihu.com/question/2039258144304583400)
1. [流感季又到了，家里有老人和孩子，应该如何制定不同人群的防护策略？](https://www.zhihu.com/question/2118465902039545600)
1. [苹果Vision Pro多个门店几个月卖不出一台，美国99%门店已无法到店取货，如何评价这一战略收缩？](https://www.zhihu.com/question/2116839731929665500)
1. [如何正确看待孩子的成绩？](https://www.zhihu.com/question/1989269294417208600)
1. [圆形的饺子皮除了包饺子还可以做什么？](https://www.zhihu.com/question/1935533341643367000)
1. [鸣潮4.0版本开启，如何评价本次更新？](https://www.zhihu.com/question/2118638205251670300)
1. [在 2026年 12 月底，选codex+ds flash 还是 dsh + ds flash？](https://www.zhihu.com/question/2117668594603578600)
1. [《复仇者联盟 5：毁灭之日》几乎看不到普通平民，超级英雄的行动逻辑该怎么自洽？](https://www.zhihu.com/question/2117934553373356000)
1. [为什么现在越来越少宣传老师这个职业是「园丁」「蜡烛」了？](https://www.zhihu.com/question/2082119602633553000)
1. [安卓厂商开始治理 App 内存占用，荣耀、OPPO「公平运存机制」获中国信通院认证，能解决内存痛点吗？](https://www.zhihu.com/question/2116896762359308300)
1. [考完试后，你最想做的第一件事是什么？](https://www.zhihu.com/question/2113317899406406000)
1. [如何评价广西柳州一小学被强拆11天后，执法部门又以「案情发生变化」撤销拆除决定，但拆除仍在继续？](https://www.zhihu.com/question/2116871806044857000)
1. [西安庞大乐欣集团41名员工替公司贷款5000万，公司负责人失联后，员工被银行追债，这些债务该如何处理？](https://www.zhihu.com/question/2118660103784158000)
1. [发现没，今年的车企越来越少提智驾问题了，是什么原因呢？](https://www.zhihu.com/question/2076444880646289200)
1. [天气不好，就不想上班，你会这样吗？](https://www.zhihu.com/question/2117181991166678000)
1. [历史上有哪些以才华闻名，实际上却是运动高手的人物？](https://www.zhihu.com/question/2118373915290624000)
1. [14 岁中国小将李昊炎在巴萨梯队 9 场 9 球替补 3 分钟双响，这一表现含金量有多高？](https://www.zhihu.com/question/2117935729041065700)
1. [如何看待微软前副总裁，沈向洋院士忠告：AI时代中国孩子们最该学语文与数学，而非英语与编程？](https://www.zhihu.com/question/2117536488628004400)
1. [战锤中的钢铁勇士怎么样？](https://www.zhihu.com/question/613786471)
1. [2026，你最讨厌哪个网络流行语？](https://www.zhihu.com/question/2115143228441884700)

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
<!-- 最后更新时间 Wed Dec 23 2026 10:36:15 GMT+0800 (China Standard Time) -->

1. [甘肃会宁抗震救灾取得阶段性成效](https://s.weibo.com//weibo?q=%23%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E6%8A%97%E9%9C%87%E6%95%91%E7%81%BE%E5%8F%96%E5%BE%97%E9%98%B6%E6%AE%B5%E6%80%A7%E6%88%90%E6%95%88%23&Refer=new_time)
1. [追觅年收入400亿怎么就崩了](https://s.weibo.com//weibo?q=%E8%BF%BD%E8%A7%85%E5%B9%B4%E6%94%B6%E5%85%A5400%E4%BA%BF%E6%80%8E%E4%B9%88%E5%B0%B1%E5%B4%A9%E4%BA%86&t=31&band_rank=1&Refer=top)
1. [詹姆斯退出未来联赛保耐克合约](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E9%80%80%E5%87%BA%E6%9C%AA%E6%9D%A5%E8%81%94%E8%B5%9B%E4%BF%9D%E8%80%90%E5%85%8B%E5%90%88%E7%BA%A6%23&t=31&band_rank=2&Refer=top)
1. [数说2026年身边新变化](https://s.weibo.com//weibo?q=%23%E6%95%B0%E8%AF%B42026%E5%B9%B4%E8%BA%AB%E8%BE%B9%E6%96%B0%E5%8F%98%E5%8C%96%23&t=31&band_rank=3&Refer=top)
1. [马拉多纳死亡案6名医护获刑](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%8B%89%E5%A4%9A%E7%BA%B3%E6%AD%BB%E4%BA%A1%E6%A1%886%E5%90%8D%E5%8C%BB%E6%8A%A4%E8%8E%B7%E5%88%91%23&t=31&band_rank=4&Refer=top)
1. [王楚然 出圈](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88&t=31&band_rank=5&Refer=top)
1. [女子靠邻居地暖过冬家里17度](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E9%9D%A0%E9%82%BB%E5%B1%85%E5%9C%B0%E6%9A%96%E8%BF%87%E5%86%AC%E5%AE%B6%E9%87%8C17%E5%BA%A6%23&t=31&band_rank=6&Refer=top)
1. [女子存款少1700元涉事行长已道歉](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E6%B6%89%E4%BA%8B%E8%A1%8C%E9%95%BF%E5%B7%B2%E9%81%93%E6%AD%89%23&t=31&band_rank=7&Refer=top)
1. [NBA第31支球队落户拉斯维加斯](https://s.weibo.com//weibo?q=%23NBA%E7%AC%AC31%E6%94%AF%E7%90%83%E9%98%9F%E8%90%BD%E6%88%B7%E6%8B%89%E6%96%AF%E7%BB%B4%E5%8A%A0%E6%96%AF%23&t=31&band_rank=8&Refer=top)
1. [孔刘宋慧乔梦响年代800亿扑了](https://s.weibo.com//weibo?q=%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E6%A2%A6%E5%93%8D%E5%B9%B4%E4%BB%A3800%E4%BA%BF%E6%89%91%E4%BA%86&t=31&band_rank=9&Refer=top)
1. [中国半导体行业协会呼吁反制](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%8F%8D%E5%88%B6&t=31&band_rank=10&Refer=top)
1. [厉娜20年老粉脱粉](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C20%E5%B9%B4%E8%80%81%E7%B2%89%E8%84%B1%E7%B2%89%23&t=31&band_rank=11&Refer=top)
1. [智力垄断](https://s.weibo.com//weibo?q=%E6%99%BA%E5%8A%9B%E5%9E%84%E6%96%AD&t=31&band_rank=12&Refer=top)
1. [老外月付2000美金请中国监工](https://s.weibo.com//weibo?q=%E8%80%81%E5%A4%96%E6%9C%88%E4%BB%982000%E7%BE%8E%E9%87%91%E8%AF%B7%E4%B8%AD%E5%9B%BD%E7%9B%91%E5%B7%A5&t=31&band_rank=13&Refer=top)
1. [多地医保缴费年限延至男30女25](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325&t=31&band_rank=14&Refer=top)
1. [李乃文在暗示谁](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23&t=31&band_rank=15&Refer=top)
1. [小店唯一员工刚交社保就说怀孕](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%BA%97%E5%94%AF%E4%B8%80%E5%91%98%E5%B7%A5%E5%88%9A%E4%BA%A4%E7%A4%BE%E4%BF%9D%E5%B0%B1%E8%AF%B4%E6%80%80%E5%AD%95&t=31&band_rank=16&Refer=top)
1. [张萌自曝得了10年激素依赖性皮炎](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E8%87%AA%E6%9B%9D%E5%BE%97%E4%BA%8610%E5%B9%B4%E6%BF%80%E7%B4%A0%E4%BE%9D%E8%B5%96%E6%80%A7%E7%9A%AE%E7%82%8E%23&t=31&band_rank=17&Refer=top)
1. [卢昱晓现在才43公斤](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E7%8E%B0%E5%9C%A8%E6%89%8D43%E5%85%AC%E6%96%A4%23&t=31&band_rank=18&Refer=top)
1. [妇科检查的鸭嘴钳](https://s.weibo.com//weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23&t=31&band_rank=19&Refer=top)
1. [离开耐克的十大体育明星](https://s.weibo.com//weibo?q=%23%E7%A6%BB%E5%BC%80%E8%80%90%E5%85%8B%E7%9A%84%E5%8D%81%E5%A4%A7%E4%BD%93%E8%82%B2%E6%98%8E%E6%98%9F%23&t=31&band_rank=20&Refer=top)
1. [旅游博主为啥集体消失了](https://s.weibo.com//weibo?q=%23%E6%97%85%E6%B8%B8%E5%8D%9A%E4%B8%BB%E4%B8%BA%E5%95%A5%E9%9B%86%E4%BD%93%E6%B6%88%E5%A4%B1%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [小孩最大的挫折可能来自父母](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E6%9C%80%E5%A4%A7%E7%9A%84%E6%8C%AB%E6%8A%98%E5%8F%AF%E8%83%BD%E6%9D%A5%E8%87%AA%E7%88%B6%E6%AF%8D&t=31&band_rank=22&Refer=top)
1. [多年不联系开口借一万](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%B9%B4%E4%B8%8D%E8%81%94%E7%B3%BB%E5%BC%80%E5%8F%A3%E5%80%9F%E4%B8%80%E4%B8%87&t=31&band_rank=23&Refer=top)
1. [青稚没发现白小纯好就喜欢他了](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E6%B2%A1%E5%8F%91%E7%8E%B0%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%A5%BD%E5%B0%B1%E5%96%9C%E6%AC%A2%E4%BB%96%E4%BA%86&t=31&band_rank=24&Refer=top)
1. [李乃文的下沉口碑](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E7%9A%84%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=25&Refer=top)
1. [京东上线追觅清仓专题页](https://s.weibo.com//weibo?q=%23%E4%BA%AC%E4%B8%9C%E4%B8%8A%E7%BA%BF%E8%BF%BD%E8%A7%85%E6%B8%85%E4%BB%93%E4%B8%93%E9%A2%98%E9%A1%B5%23&t=31&band_rank=26&Refer=top)
1. [苏梅岛](https://s.weibo.com//weibo?q=%E8%8B%8F%E6%A2%85%E5%B2%9B&t=31&band_rank=27&Refer=top)
1. [俄罗斯一地近零下60度被冻雾笼罩](https://s.weibo.com//weibo?q=%23%E4%BF%84%E7%BD%97%E6%96%AF%E4%B8%80%E5%9C%B0%E8%BF%91%E9%9B%B6%E4%B8%8B60%E5%BA%A6%E8%A2%AB%E5%86%BB%E9%9B%BE%E7%AC%BC%E7%BD%A9%23&t=31&band_rank=28&Refer=top)
1. [孔刘宋慧乔新剧3.8亿扑了](https://s.weibo.com//weibo?q=%23%E5%AD%94%E5%88%98%E5%AE%8B%E6%85%A7%E4%B9%94%E6%96%B0%E5%89%A73.8%E4%BA%BF%E6%89%91%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [养老金调整的重点方向明确了](https://s.weibo.com//weibo?q=%23%E5%85%BB%E8%80%81%E9%87%91%E8%B0%83%E6%95%B4%E7%9A%84%E9%87%8D%E7%82%B9%E6%96%B9%E5%90%91%E6%98%8E%E7%A1%AE%E4%BA%86%23&t=31&band_rank=30&Refer=top)
1. [红果果然是加强监管了](https://s.weibo.com//weibo?q=%23%E7%BA%A2%E6%9E%9C%E6%9E%9C%E7%84%B6%E6%98%AF%E5%8A%A0%E5%BC%BA%E7%9B%91%E7%AE%A1%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [现在就出发4季下沉口碑](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914%E5%AD%A3%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=32&Refer=top)
1. [张萌王楚然互关了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%BA%92%E5%85%B3%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [司马懿被禁播三年](https://s.weibo.com//weibo?q=%23%E5%8F%B8%E9%A9%AC%E6%87%BF%E8%A2%AB%E7%A6%81%E6%92%AD%E4%B8%89%E5%B9%B4%23&t=31&band_rank=34&Refer=top)
1. [原来断掉的腿是这样接回去的](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E6%96%AD%E6%8E%89%E7%9A%84%E8%85%BF%E6%98%AF%E8%BF%99%E6%A0%B7%E6%8E%A5%E5%9B%9E%E5%8E%BB%E7%9A%84%23&t=31&band_rank=35&Refer=top)
1. [杨瀚森说4分2板2助不算啥](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%80%9A%E6%A3%AE%E8%AF%B44%E5%88%862%E6%9D%BF2%E5%8A%A9%E4%B8%8D%E7%AE%97%E5%95%A5%23&t=31&band_rank=36&Refer=top)
1. [谢楠怎么了](https://s.weibo.com//weibo?q=%23%E8%B0%A2%E6%A5%A0%E6%80%8E%E4%B9%88%E4%BA%86%23&t=31&band_rank=37&Refer=top)
1. [传奇导演伊斯特伍德去世](https://s.weibo.com//weibo?q=%23%E4%BC%A0%E5%A5%87%E5%AF%BC%E6%BC%94%E4%BC%8A%E6%96%AF%E7%89%B9%E4%BC%8D%E5%BE%B7%E5%8E%BB%E4%B8%96%23&t=31&band_rank=38&Refer=top)
1. [宜家样板间被只拍不买人群挤占](https://s.weibo.com//weibo?q=%23%E5%AE%9C%E5%AE%B6%E6%A0%B7%E6%9D%BF%E9%97%B4%E8%A2%AB%E5%8F%AA%E6%8B%8D%E4%B8%8D%E4%B9%B0%E4%BA%BA%E7%BE%A4%E6%8C%A4%E5%8D%A0%23&t=31&band_rank=39&Refer=top)
1. [无业男子逼妻子生3胎父母发声](https://s.weibo.com//weibo?q=%23%E6%97%A0%E4%B8%9A%E7%94%B7%E5%AD%90%E9%80%BC%E5%A6%BB%E5%AD%90%E7%94%9F3%E8%83%8E%E7%88%B6%E6%AF%8D%E5%8F%91%E5%A3%B0%23&t=31&band_rank=40&Refer=top)
1. [花坛藏尸案被害人儿子黄平过得很苦](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E5%9D%9B%E8%97%8F%E5%B0%B8%E6%A1%88%E8%A2%AB%E5%AE%B3%E4%BA%BA%E5%84%BF%E5%AD%90%E9%BB%84%E5%B9%B3%E8%BF%87%E5%BE%97%E5%BE%88%E8%8B%A6%23&t=31&band_rank=41&Refer=top)
1. [单依纯工作室切错单依纯账号](https://s.weibo.com//weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E5%B7%A5%E4%BD%9C%E5%AE%A4%E5%88%87%E9%94%99%E5%8D%95%E4%BE%9D%E7%BA%AF%E8%B4%A6%E5%8F%B7%23&t=31&band_rank=42&Refer=top)
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91&t=31&band_rank=43&Refer=top)
1. [SpaceX星舰一塔双捕马斯克激动发文](https://s.weibo.com//weibo?q=%23SpaceX%E6%98%9F%E8%88%B0%E4%B8%80%E5%A1%94%E5%8F%8C%E6%8D%95%E9%A9%AC%E6%96%AF%E5%85%8B%E6%BF%80%E5%8A%A8%E5%8F%91%E6%96%87%23&t=31&band_rank=44&Refer=top)
1. [张凌赫完全就是等比例长大](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%AE%8C%E5%85%A8%E5%B0%B1%E6%98%AF%E7%AD%89%E6%AF%94%E4%BE%8B%E9%95%BF%E5%A4%A7%23&t=31&band_rank=45&Refer=top)
1. [孙千绝对是没少看卖包的直播](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E7%BB%9D%E5%AF%B9%E6%98%AF%E6%B2%A1%E5%B0%91%E7%9C%8B%E5%8D%96%E5%8C%85%E7%9A%84%E7%9B%B4%E6%92%AD%23&t=31&band_rank=46&Refer=top)
1. [30岁独生女创业失败考编也没进](https://s.weibo.com//weibo?q=30%E5%B2%81%E7%8B%AC%E7%94%9F%E5%A5%B3%E5%88%9B%E4%B8%9A%E5%A4%B1%E8%B4%A5%E8%80%83%E7%BC%96%E4%B9%9F%E6%B2%A1%E8%BF%9B&t=31&band_rank=47&Refer=top)
1. [奚梦瑶何猷君带四太看刘德华演唱会](https://s.weibo.com//weibo?q=%23%E5%A5%9A%E6%A2%A6%E7%91%B6%E4%BD%95%E7%8C%B7%E5%90%9B%E5%B8%A6%E5%9B%9B%E5%A4%AA%E7%9C%8B%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%23&t=31&band_rank=48&Refer=top)
1. [中国游客塞班岛酒店泳池溺亡两月](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E6%B8%B8%E5%AE%A2%E5%A1%9E%E7%8F%AD%E5%B2%9B%E9%85%92%E5%BA%97%E6%B3%B3%E6%B1%A0%E6%BA%BA%E4%BA%A1%E4%B8%A4%E6%9C%88%23&t=31&band_rank=49&Refer=top)
1. [曝字节阿里腾讯等预采购英特尔芯片](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%AD%97%E8%8A%82%E9%98%BF%E9%87%8C%E8%85%BE%E8%AE%AF%E7%AD%89%E9%A2%84%E9%87%87%E8%B4%AD%E8%8B%B1%E7%89%B9%E5%B0%94%E8%8A%AF%E7%89%87%23&t=31&band_rank=50&Refer=top)
1. [中国半导体行业协会呼吁反制](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%91%BC%E5%90%81%E5%8F%8D%E5%88%B6&t=31&band_rank=1&Refer=top)
1. [司马懿直播被封禁](https://s.weibo.com//weibo?q=%E5%8F%B8%E9%A9%AC%E6%87%BF%E7%9B%B4%E6%92%AD%E8%A2%AB%E5%B0%81%E7%A6%81&t=31&band_rank=2&Refer=top)
1. [我国邮政快递市场规模持续壮大](https://s.weibo.com//weibo?q=%23%E6%88%91%E5%9B%BD%E9%82%AE%E6%94%BF%E5%BF%AB%E9%80%92%E5%B8%82%E5%9C%BA%E8%A7%84%E6%A8%A1%E6%8C%81%E7%BB%AD%E5%A3%AE%E5%A4%A7%23&t=31&band_rank=3&Refer=top)
1. [美国芯片管制遭盟友抵制](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E8%8A%AF%E7%89%87%E7%AE%A1%E5%88%B6%E9%81%AD%E7%9B%9F%E5%8F%8B%E6%8A%B5%E5%88%B6%23&t=31&band_rank=4&Refer=top)
1. [谢娜缺席芒果跨年主持](https://s.weibo.com//weibo?q=%23%E8%B0%A2%E5%A8%9C%E7%BC%BA%E5%B8%AD%E8%8A%92%E6%9E%9C%E8%B7%A8%E5%B9%B4%E4%B8%BB%E6%8C%81%23&t=31&band_rank=5&Refer=top)
1. [肖战经纪人张晶与老公逛街](https://s.weibo.com//weibo?q=%E8%82%96%E6%88%98%E7%BB%8F%E7%BA%AA%E4%BA%BA%E5%BC%A0%E6%99%B6%E4%B8%8E%E8%80%81%E5%85%AC%E9%80%9B%E8%A1%97&t=31&band_rank=6&Refer=top)
1. [李乃文在暗示谁](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23&t=31&band_rank=7&Refer=top)
1. [苏梅岛](https://s.weibo.com//weibo?q=%E8%8B%8F%E6%A2%85%E5%B2%9B&t=31&band_rank=8&Refer=top)
1. [女子存款少1700元涉事行长已道歉](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E6%B6%89%E4%BA%8B%E8%A1%8C%E9%95%BF%E5%B7%B2%E9%81%93%E6%AD%89%23&t=31&band_rank=9&Refer=top)
1. [小孩最大的挫折可能来自父母](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E6%9C%80%E5%A4%A7%E7%9A%84%E6%8C%AB%E6%8A%98%E5%8F%AF%E8%83%BD%E6%9D%A5%E8%87%AA%E7%88%B6%E6%AF%8D&t=31&band_rank=10&Refer=top)
1. [多地医保缴费年限延至男30女25](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325&t=31&band_rank=11&Refer=top)
1. [妇科检查的鸭嘴钳](https://s.weibo.com//weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23&t=31&band_rank=12&Refer=top)
1. [王鸥变样了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B8%A5%E5%8F%98%E6%A0%B7%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [小店唯一员工刚交社保就说怀孕](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%BA%97%E5%94%AF%E4%B8%80%E5%91%98%E5%B7%A5%E5%88%9A%E4%BA%A4%E7%A4%BE%E4%BF%9D%E5%B0%B1%E8%AF%B4%E6%80%80%E5%AD%95&t=31&band_rank=14&Refer=top)
1. [宫百万主人火车上炫耀养虎](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E7%81%AB%E8%BD%A6%E4%B8%8A%E7%82%AB%E8%80%80%E5%85%BB%E8%99%8E&t=31&band_rank=15&Refer=top)
1. [王楚然 出圈](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88&t=31&band_rank=16&Refer=top)
1. [谢楠怎么了](https://s.weibo.com//weibo?q=%23%E8%B0%A2%E6%A5%A0%E6%80%8E%E4%B9%88%E4%BA%86%23&t=31&band_rank=17&Refer=top)
1. [文王](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B&t=31&band_rank=18&Refer=top)
1. [文王 一周涨粉600万](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B%20%E4%B8%80%E5%91%A8%E6%B6%A8%E7%B2%89600%E4%B8%87&t=31&band_rank=19&Refer=top)
1. [中国半导体行业协会发表最新声明](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%8F%91%E8%A1%A8%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23&t=31&band_rank=20&Refer=top)
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91&t=31&band_rank=21&Refer=top)
1. [30岁独生女创业失败考编也没进](https://s.weibo.com//weibo?q=30%E5%B2%81%E7%8B%AC%E7%94%9F%E5%A5%B3%E5%88%9B%E4%B8%9A%E5%A4%B1%E8%B4%A5%E8%80%83%E7%BC%96%E4%B9%9F%E6%B2%A1%E8%BF%9B&t=31&band_rank=22&Refer=top)
1. [张昊玥直播砍鳄鱼](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9B%B4%E6%92%AD%E7%A0%8D%E9%B3%84%E9%B1%BC%23&t=31&band_rank=23&Refer=top)
1. [麦当劳8年前卖大陆业务又买回](https://s.weibo.com//weibo?q=%E9%BA%A6%E5%BD%93%E5%8A%B38%E5%B9%B4%E5%89%8D%E5%8D%96%E5%A4%A7%E9%99%86%E4%B8%9A%E5%8A%A1%E5%8F%88%E4%B9%B0%E5%9B%9E&t=31&band_rank=24&Refer=top)
1. [PEL 青训](https://s.weibo.com//weibo?q=PEL%20%E9%9D%92%E8%AE%AD&t=31&band_rank=25&Refer=top)
1. [京东称追觅付出沉重代价](https://s.weibo.com//weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E4%BB%98%E5%87%BA%E6%B2%89%E9%87%8D%E4%BB%A3%E4%BB%B7%23&t=31&band_rank=26&Refer=top)
1. [李乃文成毅走戏两个人吵美了](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E6%88%90%E6%AF%85%E8%B5%B0%E6%88%8F%E4%B8%A4%E4%B8%AA%E4%BA%BA%E5%90%B5%E7%BE%8E%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [无业男子逼妻子生3胎父母发声](https://s.weibo.com//weibo?q=%23%E6%97%A0%E4%B8%9A%E7%94%B7%E5%AD%90%E9%80%BC%E5%A6%BB%E5%AD%90%E7%94%9F3%E8%83%8E%E7%88%B6%E6%AF%8D%E5%8F%91%E5%A3%B0%23&t=31&band_rank=28&Refer=top)
1. [小公司老板能抠门到什么地步](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%85%AC%E5%8F%B8%E8%80%81%E6%9D%BF%E8%83%BD%E6%8A%A0%E9%97%A8%E5%88%B0%E4%BB%80%E4%B9%88%E5%9C%B0%E6%AD%A5&t=31&band_rank=29&Refer=top)
1. [浏阳烟花厂爆炸73名公职人员被问责](https://s.weibo.com//weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B873%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E8%A2%AB%E9%97%AE%E8%B4%A3%23&t=31&band_rank=30&Refer=top)
1. [孙千绝对是没少看卖包的直播](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E7%BB%9D%E5%AF%B9%E6%98%AF%E6%B2%A1%E5%B0%91%E7%9C%8B%E5%8D%96%E5%8C%85%E7%9A%84%E7%9B%B4%E6%92%AD%23&t=31&band_rank=31&Refer=top)
1. [蒙淇淇力挺肖战](https://s.weibo.com//weibo?q=%23%E8%92%99%E6%B7%87%E6%B7%87%E5%8A%9B%E6%8C%BA%E8%82%96%E6%88%98%23&t=31&band_rank=32&Refer=top)
1. [逼生3胎男子称心疼妻子熬夜上班](https://s.weibo.com//weibo?q=%23%E9%80%BC%E7%94%9F3%E8%83%8E%E7%94%B7%E5%AD%90%E7%A7%B0%E5%BF%83%E7%96%BC%E5%A6%BB%E5%AD%90%E7%86%AC%E5%A4%9C%E4%B8%8A%E7%8F%AD%23&t=31&band_rank=33&Refer=top)
1. [单依纯工作室切错单依纯账号](https://s.weibo.com//weibo?q=%23%E5%8D%95%E4%BE%9D%E7%BA%AF%E5%B7%A5%E4%BD%9C%E5%AE%A4%E5%88%87%E9%94%99%E5%8D%95%E4%BE%9D%E7%BA%AF%E8%B4%A6%E5%8F%B7%23&t=31&band_rank=34&Refer=top)
1. [赵丽颖两个月创造两个最年轻记录](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E4%B8%A4%E4%B8%AA%E6%9C%88%E5%88%9B%E9%80%A0%E4%B8%A4%E4%B8%AA%E6%9C%80%E5%B9%B4%E8%BD%BB%E8%AE%B0%E5%BD%95%23&t=31&band_rank=35&Refer=top)
1. [卢昱晓现在才43公斤](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E7%8E%B0%E5%9C%A8%E6%89%8D43%E5%85%AC%E6%96%A4%23&t=31&band_rank=36&Refer=top)
1. [沈阳保洁大叔母亲像极了伯爵夫人](https://s.weibo.com//weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E6%AF%8D%E4%BA%B2%E5%83%8F%E6%9E%81%E4%BA%86%E4%BC%AF%E7%88%B5%E5%A4%AB%E4%BA%BA%23&t=31&band_rank=37&Refer=top)
1. [为什么很多女性抗拒妇科检查](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E5%BE%88%E5%A4%9A%E5%A5%B3%E6%80%A7%E6%8A%97%E6%8B%92%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5&t=31&band_rank=38&Refer=top)
1. [张凌赫外网断层](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%A4%96%E7%BD%91%E6%96%AD%E5%B1%82%23&t=31&band_rank=39&Refer=top)
1. [多项交通重点项目取得进展](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E9%A1%B9%E4%BA%A4%E9%80%9A%E9%87%8D%E7%82%B9%E9%A1%B9%E7%9B%AE%E5%8F%96%E5%BE%97%E8%BF%9B%E5%B1%95%23&t=31&band_rank=40&Refer=top)
1. [卢昱晓说拍完轧戏不减肥就会没工作](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E8%AF%B4%E6%8B%8D%E5%AE%8C%E8%BD%A7%E6%88%8F%E4%B8%8D%E5%87%8F%E8%82%A5%E5%B0%B1%E4%BC%9A%E6%B2%A1%E5%B7%A5%E4%BD%9C%23&t=31&band_rank=41&Refer=top)
1. [青稚淘汰后状态不佳](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E6%B7%98%E6%B1%B0%E5%90%8E%E7%8A%B6%E6%80%81%E4%B8%8D%E4%BD%B3%23&t=31&band_rank=42&Refer=top)
1. [周雨摔拍现场视频](https://s.weibo.com//weibo?q=%23%E5%91%A8%E9%9B%A8%E6%91%94%E6%8B%8D%E7%8E%B0%E5%9C%BA%E8%A7%86%E9%A2%91%23&t=31&band_rank=43&Refer=top)
1. [厉娜18号删三百多条微博](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C18%E5%8F%B7%E5%88%A0%E4%B8%89%E7%99%BE%E5%A4%9A%E6%9D%A1%E5%BE%AE%E5%8D%9A&t=31&band_rank=44&Refer=top)
1. [字节23.32亿上海拿地](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%8223.32%E4%BA%BF%E4%B8%8A%E6%B5%B7%E6%8B%BF%E5%9C%B0%23&t=31&band_rank=45&Refer=top)
1. [京东为什么救追觅](https://s.weibo.com//weibo?q=%E4%BA%AC%E4%B8%9C%E4%B8%BA%E4%BB%80%E4%B9%88%E6%95%91%E8%BF%BD%E8%A7%85&t=31&band_rank=46&Refer=top)
1. [高中生确诊白血病后冻精家人发声](https://s.weibo.com//weibo?q=%23%E9%AB%98%E4%B8%AD%E7%94%9F%E7%A1%AE%E8%AF%8A%E7%99%BD%E8%A1%80%E7%97%85%E5%90%8E%E5%86%BB%E7%B2%BE%E5%AE%B6%E4%BA%BA%E5%8F%91%E5%A3%B0%23&t=31&band_rank=47&Refer=top)
1. [塞尔达真人电影预告](https://s.weibo.com//weibo?q=%E5%A1%9E%E5%B0%94%E8%BE%BE%E7%9C%9F%E4%BA%BA%E7%94%B5%E5%BD%B1%E9%A2%84%E5%91%8A&t=31&band_rank=48&Refer=top)
1. [赵丽颖谭松韵同框](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%90%8C%E6%A1%86%23&t=31&band_rank=49&Refer=top)
1. [电竞选手不该是流量变现的耗材](https://s.weibo.com//weibo?q=%23%E7%94%B5%E7%AB%9E%E9%80%89%E6%89%8B%E4%B8%8D%E8%AF%A5%E6%98%AF%E6%B5%81%E9%87%8F%E5%8F%98%E7%8E%B0%E7%9A%84%E8%80%97%E6%9D%90%23&t=31&band_rank=50&Refer=top)
1. [中国半导体行业协会发表最新声明](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%8D%8A%E5%AF%BC%E4%BD%93%E8%A1%8C%E4%B8%9A%E5%8D%8F%E4%BC%9A%E5%8F%91%E8%A1%A8%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23&t=31&band_rank=1&Refer=top)
1. [剧集大盘跌破一亿](https://s.weibo.com//weibo?q=%E5%89%A7%E9%9B%86%E5%A4%A7%E7%9B%98%E8%B7%8C%E7%A0%B4%E4%B8%80%E4%BA%BF&t=31&band_rank=2&Refer=top)
1. [多项交通重点项目取得进展](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E9%A1%B9%E4%BA%A4%E9%80%9A%E9%87%8D%E7%82%B9%E9%A1%B9%E7%9B%AE%E5%8F%96%E5%BE%97%E8%BF%9B%E5%B1%95%23&t=31&band_rank=3&Refer=top)
1. [王楚然 出圈](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E7%84%B6%20%E5%87%BA%E5%9C%88&t=31&band_rank=4&Refer=top)
1. [字节23.32亿上海拿地](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%8223.32%E4%BA%BF%E4%B8%8A%E6%B5%B7%E6%8B%BF%E5%9C%B0%23&t=31&band_rank=5&Refer=top)
1. [高中生确诊白血病后冻精家人发声](https://s.weibo.com//weibo?q=%23%E9%AB%98%E4%B8%AD%E7%94%9F%E7%A1%AE%E8%AF%8A%E7%99%BD%E8%A1%80%E7%97%85%E5%90%8E%E5%86%BB%E7%B2%BE%E5%AE%B6%E4%BA%BA%E5%8F%91%E5%A3%B0%23&t=31&band_rank=6&Refer=top)
1. [星光大赏外网万转神图](https://s.weibo.com//weibo?q=%23%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%A4%96%E7%BD%91%E4%B8%87%E8%BD%AC%E7%A5%9E%E5%9B%BE%23&t=31&band_rank=7&Refer=top)
1. [京东称追觅付出沉重代价](https://s.weibo.com//weibo?q=%23%E4%BA%AC%E4%B8%9C%E7%A7%B0%E8%BF%BD%E8%A7%85%E4%BB%98%E5%87%BA%E6%B2%89%E9%87%8D%E4%BB%A3%E4%BB%B7%23&t=31&band_rank=8&Refer=top)
1. [李乃文成毅走戏两个人吵美了](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E6%88%90%E6%AF%85%E8%B5%B0%E6%88%8F%E4%B8%A4%E4%B8%AA%E4%BA%BA%E5%90%B5%E7%BE%8E%E4%BA%86%23&t=31&band_rank=9&Refer=top)
1. [冰岛警方射杀一大一小两头北极熊](https://s.weibo.com//weibo?q=%23%E5%86%B0%E5%B2%9B%E8%AD%A6%E6%96%B9%E5%B0%84%E6%9D%80%E4%B8%80%E5%A4%A7%E4%B8%80%E5%B0%8F%E4%B8%A4%E5%A4%B4%E5%8C%97%E6%9E%81%E7%86%8A%23&t=31&band_rank=10&Refer=top)
1. [苏梅岛](https://s.weibo.com//weibo?q=%E8%8B%8F%E6%A2%85%E5%B2%9B&t=31&band_rank=11&Refer=top)
1. [王鸥变样了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B8%A5%E5%8F%98%E6%A0%B7%E4%BA%86%23&t=31&band_rank=12&Refer=top)
1. [司马懿直播被封禁](https://s.weibo.com//weibo?q=%E5%8F%B8%E9%A9%AC%E6%87%BF%E7%9B%B4%E6%92%AD%E8%A2%AB%E5%B0%81%E7%A6%81&t=31&band_rank=13&Refer=top)
1. [妇科检查的鸭嘴钳](https://s.weibo.com//weibo?q=%23%E5%A6%87%E7%A7%91%E6%A3%80%E6%9F%A5%E7%9A%84%E9%B8%AD%E5%98%B4%E9%92%B3%23&t=31&band_rank=14&Refer=top)
1. [多地医保缴费年限延至男30女25](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325&t=31&band_rank=16&Refer=top)
1. [张昊玥辟谣活杀鳄鱼](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%98%8A%E7%8E%A5%E8%BE%9F%E8%B0%A3%E6%B4%BB%E6%9D%80%E9%B3%84%E9%B1%BC&t=31&band_rank=17&Refer=top)
1. [卢昱晓说拍完轧戏不减肥就会没工作](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E8%AF%B4%E6%8B%8D%E5%AE%8C%E8%BD%A7%E6%88%8F%E4%B8%8D%E5%87%8F%E8%82%A5%E5%B0%B1%E4%BC%9A%E6%B2%A1%E5%B7%A5%E4%BD%9C%23&t=31&band_rank=18&Refer=top)
1. [需要多少出租车由市场说了算](https://s.weibo.com//weibo?q=%23%E9%9C%80%E8%A6%81%E5%A4%9A%E5%B0%91%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%94%B1%E5%B8%82%E5%9C%BA%E8%AF%B4%E4%BA%86%E7%AE%97%23&t=31&band_rank=19&Refer=top)
1. [你的工作被AI烤到几分熟了](https://s.weibo.com//weibo?q=%E4%BD%A0%E7%9A%84%E5%B7%A5%E4%BD%9C%E8%A2%ABAI%E7%83%A4%E5%88%B0%E5%87%A0%E5%88%86%E7%86%9F%E4%BA%86&t=31&band_rank=20&Refer=top)
1. [张凌赫外网断层](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%A4%96%E7%BD%91%E6%96%AD%E5%B1%82%23&t=31&band_rank=21&Refer=top)
1. [张昊玥直播砍鳄鱼](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9B%B4%E6%92%AD%E7%A0%8D%E9%B3%84%E9%B1%BC%23&t=31&band_rank=22&Refer=top)
1. [文王](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B&t=31&band_rank=23&Refer=top)
1. [张萌青稚王子璇初次见面合照](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E9%9D%92%E7%A8%9A%E7%8E%8B%E5%AD%90%E7%92%87%E5%88%9D%E6%AC%A1%E8%A7%81%E9%9D%A2%E5%90%88%E7%85%A7%23&t=31&band_rank=25&Refer=top)
1. [赵丽颖谭松韵同框](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%90%8C%E6%A1%86%23&t=31&band_rank=26&Refer=top)
1. [小公司老板能抠门到什么地步](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%85%AC%E5%8F%B8%E8%80%81%E6%9D%BF%E8%83%BD%E6%8A%A0%E9%97%A8%E5%88%B0%E4%BB%80%E4%B9%88%E5%9C%B0%E6%AD%A5&t=31&band_rank=27&Refer=top)
1. [许飞看厉娜的眼神都变了](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%9C%8B%E5%8E%89%E5%A8%9C%E7%9A%84%E7%9C%BC%E7%A5%9E%E9%83%BD%E5%8F%98%E4%BA%86%23&t=31&band_rank=28&Refer=top)
1. [羊年纪念币](https://s.weibo.com//weibo?q=%E7%BE%8A%E5%B9%B4%E7%BA%AA%E5%BF%B5%E5%B8%81&t=31&band_rank=29&Refer=top)
1. [拉宏戴假发模仿青稚](https://s.weibo.com//weibo?q=%E6%8B%89%E5%AE%8F%E6%88%B4%E5%81%87%E5%8F%91%E6%A8%A1%E4%BB%BF%E9%9D%92%E7%A8%9A&t=31&band_rank=31&Refer=top)
1. [电竞选手不该是流量变现的耗材](https://s.weibo.com//weibo?q=%23%E7%94%B5%E7%AB%9E%E9%80%89%E6%89%8B%E4%B8%8D%E8%AF%A5%E6%98%AF%E6%B5%81%E9%87%8F%E5%8F%98%E7%8E%B0%E7%9A%84%E8%80%97%E6%9D%90%23&t=31&band_rank=32&Refer=top)
1. [肖战 拉夫劳伦](https://s.weibo.com//weibo?q=%E8%82%96%E6%88%98%20%E6%8B%89%E5%A4%AB%E5%8A%B3%E4%BC%A6&t=31&band_rank=33&Refer=top)
1. [羊年纪念钞](https://s.weibo.com//weibo?q=%E7%BE%8A%E5%B9%B4%E7%BA%AA%E5%BF%B5%E9%92%9E&t=31&band_rank=34&Refer=top)
1. [文王 一周涨粉600万](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B%20%E4%B8%80%E5%91%A8%E6%B6%A8%E7%B2%89600%E4%B8%87&t=31&band_rank=35&Refer=top)
1. [ally自曝39岁恋综资料24岁](https://s.weibo.com//weibo?q=ally%E8%87%AA%E6%9B%9D39%E5%B2%81%E6%81%8B%E7%BB%BC%E8%B5%84%E6%96%9924%E5%B2%81&t=31&band_rank=36&Refer=top)
1. [妈妈翻看自闭症女儿小时候的视频](https://s.weibo.com//weibo?q=%E5%A6%88%E5%A6%88%E7%BF%BB%E7%9C%8B%E8%87%AA%E9%97%AD%E7%97%87%E5%A5%B3%E5%84%BF%E5%B0%8F%E6%97%B6%E5%80%99%E7%9A%84%E8%A7%86%E9%A2%91&t=31&band_rank=37&Refer=top)
1. [曝肖战17号已经回北京了](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%82%96%E6%88%9817%E5%8F%B7%E5%B7%B2%E7%BB%8F%E5%9B%9E%E5%8C%97%E4%BA%AC%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [京东为什么救追觅](https://s.weibo.com//weibo?q=%E4%BA%AC%E4%B8%9C%E4%B8%BA%E4%BB%80%E4%B9%88%E6%95%91%E8%BF%BD%E8%A7%85&t=31&band_rank=39&Refer=top)
1. [BLG官宣多位选手加入](https://s.weibo.com//weibo?q=%23BLG%E5%AE%98%E5%AE%A3%E5%A4%9A%E4%BD%8D%E9%80%89%E6%89%8B%E5%8A%A0%E5%85%A5%23&t=31&band_rank=40&Refer=top)
1. [Angelababy问小海绵在家乖不乖](https://s.weibo.com//weibo?q=Angelababy%E9%97%AE%E5%B0%8F%E6%B5%B7%E7%BB%B5%E5%9C%A8%E5%AE%B6%E4%B9%96%E4%B8%8D%E4%B9%96&t=31&band_rank=41&Refer=top)
1. [沈阳保洁大叔母亲像极了伯爵夫人](https://s.weibo.com//weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E6%AF%8D%E4%BA%B2%E5%83%8F%E6%9E%81%E4%BA%86%E4%BC%AF%E7%88%B5%E5%A4%AB%E4%BA%BA%23&t=31&band_rank=42&Refer=top)
1. [终于知道为什么老师要有单独的食堂](https://s.weibo.com//weibo?q=%E7%BB%88%E4%BA%8E%E7%9F%A5%E9%81%93%E4%B8%BA%E4%BB%80%E4%B9%88%E8%80%81%E5%B8%88%E8%A6%81%E6%9C%89%E5%8D%95%E7%8B%AC%E7%9A%84%E9%A3%9F%E5%A0%82&t=31&band_rank=43&Refer=top)
1. [塞尔达真人电影预告](https://s.weibo.com//weibo?q=%E5%A1%9E%E5%B0%94%E8%BE%BE%E7%9C%9F%E4%BA%BA%E7%94%B5%E5%BD%B1%E9%A2%84%E5%91%8A&t=31&band_rank=44&Refer=top)
1. [小孩最大的挫折可能来自父母](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E6%9C%80%E5%A4%A7%E7%9A%84%E6%8C%AB%E6%8A%98%E5%8F%AF%E8%83%BD%E6%9D%A5%E8%87%AA%E7%88%B6%E6%AF%8D&t=31&band_rank=45&Refer=top)
1. [新王牌家族](https://s.weibo.com//weibo?q=%23%E6%96%B0%E7%8E%8B%E7%89%8C%E5%AE%B6%E6%97%8F%23&t=31&band_rank=46&Refer=top)
1. [星光大赏 鼻子](https://s.weibo.com//weibo?q=%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%20%E9%BC%BB%E5%AD%90&t=31&band_rank=47&Refer=top)
1. [女子存款少1700元点钞机后找回](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%AD%98%E6%AC%BE%E5%B0%911700%E5%85%83%E7%82%B9%E9%92%9E%E6%9C%BA%E5%90%8E%E6%89%BE%E5%9B%9E%23&t=31&band_rank=48&Refer=top)
1. [严浩翔大侦探](https://s.weibo.com//weibo?q=%E4%B8%A5%E6%B5%A9%E7%BF%94%E5%A4%A7%E4%BE%A6%E6%8E%A2&t=31&band_rank=49&Refer=top)
1. [AI助章莹颖父母圆梦](https://s.weibo.com//weibo?q=%23AI%E5%8A%A9%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E6%AF%8D%E5%9C%86%E6%A2%A6%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
