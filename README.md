# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-16 09:15:09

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
<!-- 最后更新时间 Tue Dec 15 2026 22:22:06 GMT+0800 (China Standard Time) -->

1. [G20“合照热”](https://so.toutiao.com/search?keyword=G20“合照热”)
1. [普京：俄罗斯已准备好实现和平](https://so.toutiao.com/search?keyword=普京：俄罗斯已准备好实现和平)
1. [回顾展望G20贸易投资](https://so.toutiao.com/search?keyword=回顾展望G20贸易投资)
1. [男子肝功能正常却查出肝癌晚期](https://so.toutiao.com/search?keyword=男子肝功能正常却查出肝癌晚期)
1. [明年稳楼市方向明确](https://so.toutiao.com/search?keyword=明年稳楼市方向明确)
1. [中央财办：努力稳住房地产市场](https://so.toutiao.com/search?keyword=中央财办：努力稳住房地产市场)
1. [沙特留学生在武汉第一次看到雪](https://so.toutiao.com/search?keyword=沙特留学生在武汉第一次看到雪)
1. [特朗普亲自安排G20晚宴座次](https://so.toutiao.com/search?keyword=特朗普亲自安排G20晚宴座次)
1. [“十五五”开局动能向新 结构向优](https://so.toutiao.com/search?keyword=“十五五”开局动能向新%20结构向优)
1. [居民部门“多存少贷”持续](https://so.toutiao.com/search?keyword=居民部门“多存少贷”持续)
1. [曾毅曾是李玉刚领导](https://so.toutiao.com/search?keyword=曾毅曾是李玉刚领导)
1. [高市早苗出席晚宴努力凹造型](https://so.toutiao.com/search?keyword=高市早苗出席晚宴努力凹造型)
1. [这些降雪天气相关信息都是假的](https://so.toutiao.com/search?keyword=这些降雪天气相关信息都是假的)
1. [短剧演员赵早儿离世 年仅26岁](https://so.toutiao.com/search?keyword=短剧演员赵早儿离世%20年仅26岁)
1. [豪车品牌溢价权是如何消失的](https://so.toutiao.com/search?keyword=豪车品牌溢价权是如何消失的)
1. [男子自费4万买两头牛赴震区做烩肉](https://so.toutiao.com/search?keyword=男子自费4万买两头牛赴震区做烩肉)
1. [山姆“抗炎三件套”是智商税吗](https://so.toutiao.com/search?keyword=山姆“抗炎三件套”是智商税吗)
1. [武汉骑手把冬天煮热了](https://so.toutiao.com/search?keyword=武汉骑手把冬天煮热了)
1. [G20晚宴为何选在这里](https://so.toutiao.com/search?keyword=G20晚宴为何选在这里)
1. [邵永灵：日本修改核政策突然踩刹车](https://so.toutiao.com/search?keyword=邵永灵：日本修改核政策突然踩刹车)
1. [女子丈夫去世卡内153万被取空](https://so.toutiao.com/search?keyword=女子丈夫去世卡内153万被取空)
1. [亚美尼亚总理与特朗普拍短视频](https://so.toutiao.com/search?keyword=亚美尼亚总理与特朗普拍短视频)
1. [男子自制空调房放羊一觉睡丢107只羊](https://so.toutiao.com/search?keyword=男子自制空调房放羊一觉睡丢107只羊)
1. [于东来称胖东来保洁月薪达到八九千](https://so.toutiao.com/search?keyword=于东来称胖东来保洁月薪达到八九千)
1. [国行iPhone地震预警来了](https://so.toutiao.com/search?keyword=国行iPhone地震预警来了)
1. [武汉积雪深度已达12-15厘米](https://so.toutiao.com/search?keyword=武汉积雪深度已达12-15厘米)
1. [坦博尔上市即破发](https://so.toutiao.com/search?keyword=坦博尔上市即破发)
1. [90岁航母专家辅导重孙作业直言崩溃](https://so.toutiao.com/search?keyword=90岁航母专家辅导重孙作业直言崩溃)
1. [新疆塔克拉玛干沙漠下雪了](https://so.toutiao.com/search?keyword=新疆塔克拉玛干沙漠下雪了)
1. [电动自行车一车一池一充一码代表什么](https://so.toutiao.com/search?keyword=电动自行车一车一池一充一码代表什么)
1. [现在还有人买油车吗](https://so.toutiao.com/search?keyword=现在还有人买油车吗)
1. [赛力斯A股涨停](https://so.toutiao.com/search?keyword=赛力斯A股涨停)
1. [在东北连湿巾也变板砖了](https://so.toutiao.com/search?keyword=在东北连湿巾也变板砖了)
1. [甘肃会宁地震救援进展](https://so.toutiao.com/search?keyword=甘肃会宁地震救援进展)
1. [全网最爱发钱老板又请员工吃火锅了](https://so.toutiao.com/search?keyword=全网最爱发钱老板又请员工吃火锅了)
1. [56岁大叔长江逆水冬泳25分钟游900米](https://so.toutiao.com/search?keyword=56岁大叔长江逆水冬泳25分钟游900米)
1. [A股地量成交反映了哪些信号](https://so.toutiao.com/search?keyword=A股地量成交反映了哪些信号)
1. [日媒为何惊呼男单前十日本占三席](https://so.toutiao.com/search?keyword=日媒为何惊呼男单前十日本占三席)
1. [王菲发新专辑了](https://so.toutiao.com/search?keyword=王菲发新专辑了)
1. [公交车冒雪接送120余司机吃热饭](https://so.toutiao.com/search?keyword=公交车冒雪接送120余司机吃热饭)
1. [邵芸：谢禾樱是我的人生角色之一](https://so.toutiao.com/search?keyword=邵芸：谢禾樱是我的人生角色之一)
1. [从定价到配置：重新理解黄金](https://so.toutiao.com/search?keyword=从定价到配置：重新理解黄金)
1. [《此刻的生活》好看吗](https://so.toutiao.com/search?keyword=《此刻的生活》好看吗)
1. [上海台北互相赠礼](https://so.toutiao.com/search?keyword=上海台北互相赠礼)
1. [国防部：日本公然撕下和平假面](https://so.toutiao.com/search?keyword=国防部：日本公然撕下和平假面)
1. [俄装甲车连续开火射击曳光弹连成线](https://so.toutiao.com/search?keyword=俄装甲车连续开火射击曳光弹连成线)
1. [蒋万安：双城好、两岸好](https://so.toutiao.com/search?keyword=蒋万安：双城好、两岸好)
1. [养老“钱袋子”多了哪些新实惠](https://so.toutiao.com/search?keyword=养老“钱袋子”多了哪些新实惠)
1. [新一代全国产超节点发布有何影响](https://so.toutiao.com/search?keyword=新一代全国产超节点发布有何影响)
1. [外围大跌国产链集体狂飙](https://so.toutiao.com/search?keyword=外围大跌国产链集体狂飙)
1. [金价大跌 有人3万多买金饰](https://so.toutiao.com/search?keyword=金价大跌%20有人3万多买金饰)
1. [美方称特朗普没时间与高市早苗会谈](https://so.toutiao.com/search?keyword=美方称特朗普没时间与高市早苗会谈)
1. [迈阿密迎来G20峰会时刻](https://so.toutiao.com/search?keyword=迈阿密迎来G20峰会时刻)
1. [G20峰会两只中国媒体包同框](https://so.toutiao.com/search?keyword=G20峰会两只中国媒体包同框)
1. [财政部：明年适当提高养老金](https://so.toutiao.com/search?keyword=财政部：明年适当提高养老金)
1. [震前政府已为甘肃会宁40.16万人投保](https://so.toutiao.com/search?keyword=震前政府已为甘肃会宁40.16万人投保)
1. [抛妻弃子30年老人失能后起诉子女](https://so.toutiao.com/search?keyword=抛妻弃子30年老人失能后起诉子女)
1. [《大事件》：刑侦剧又出黑马](https://so.toutiao.com/search?keyword=《大事件》：刑侦剧又出黑马)
1. [多方救援力量抵达甘肃会宁震中](https://so.toutiao.com/search?keyword=多方救援力量抵达甘肃会宁震中)
1. [甘肃发布会为地震遇难者默哀](https://so.toutiao.com/search?keyword=甘肃发布会为地震遇难者默哀)
1. [铁路畅行积分31日统一清零？不实](https://so.toutiao.com/search?keyword=铁路畅行积分31日统一清零？不实)
1. [男子便秘5年猛吃香蕉西瓜反而加重](https://so.toutiao.com/search?keyword=男子便秘5年猛吃香蕉西瓜反而加重)
1. [GPT6.3复原圆明园](https://so.toutiao.com/search?keyword=GPT6.3复原圆明园)
1. [黑龙江省省长梁惠玲进京履新](https://so.toutiao.com/search?keyword=黑龙江省省长梁惠玲进京履新)
1. [于立军任全国工商联党组书记](https://so.toutiao.com/search?keyword=于立军任全国工商联党组书记)
1. [海天集团创始人张静章逝世](https://so.toutiao.com/search?keyword=海天集团创始人张静章逝世)
1. [南京4人被查](https://so.toutiao.com/search?keyword=南京4人被查)
1. [救援人员怕村民吃不饱让多拿几个](https://so.toutiao.com/search?keyword=救援人员怕村民吃不饱让多拿几个)
1. [有银行要求员工每天打25通营销电话](https://so.toutiao.com/search?keyword=有银行要求员工每天打25通营销电话)
1. [莫迪为何急着打开欧美市场](https://so.toutiao.com/search?keyword=莫迪为何急着打开欧美市场)
1. [消费税改革和你的钱包有多大关系](https://so.toutiao.com/search?keyword=消费税改革和你的钱包有多大关系)
1. [比亚迪全员缴纳五险一金意味着什么](https://so.toutiao.com/search?keyword=比亚迪全员缴纳五险一金意味着什么)
1. [李维嘉谈王菲不开演唱会原因](https://so.toutiao.com/search?keyword=李维嘉谈王菲不开演唱会原因)
1. [会宁震区救援车驶过 孩子停步敬礼](https://so.toutiao.com/search?keyword=会宁震区救援车驶过%20孩子停步敬礼)
1. [梁建章建议每养一孩给妈妈月发2000](https://so.toutiao.com/search?keyword=梁建章建议每养一孩给妈妈月发2000)
1. [外交部：中国已成全球“超级买家”](https://so.toutiao.com/search?keyword=外交部：中国已成全球“超级买家”)
1. [甘肃会宁地震已致62人遇难](https://so.toutiao.com/search?keyword=甘肃会宁地震已致62人遇难)
1. [徐杰出战11分54秒0出手](https://so.toutiao.com/search?keyword=徐杰出战11分54秒0出手)
1. [充电宝标准3年3改消费者无所适从](https://so.toutiao.com/search?keyword=充电宝标准3年3改消费者无所适从)
1. [美军准将为何在歼-35A前挪不开步](https://so.toutiao.com/search?keyword=美军准将为何在歼-35A前挪不开步)
1. [地震瞬间他们紧急扣停列车](https://so.toutiao.com/search?keyword=地震瞬间他们紧急扣停列车)
1. [周玉琴看完航展叹台买武器是买垃圾](https://so.toutiao.com/search?keyword=周玉琴看完航展叹台买武器是买垃圾)
1. [洪秀柱郑丽文蒋万安出席武之璋追思会](https://so.toutiao.com/search?keyword=洪秀柱郑丽文蒋万安出席武之璋追思会)
1. [如何补充优质蛋白](https://so.toutiao.com/search?keyword=如何补充优质蛋白)
1. [甘肃会宁受灾村民：救护车跑在我前头](https://so.toutiao.com/search?keyword=甘肃会宁受灾村民：救护车跑在我前头)
1. [金饰价格为何不降](https://so.toutiao.com/search?keyword=金饰价格为何不降)
1. [冬季建议多吃这10种时令食物](https://so.toutiao.com/search?keyword=冬季建议多吃这10种时令食物)
1. [中国驻日使馆账号遭日本右翼围攻](https://so.toutiao.com/search?keyword=中国驻日使馆账号遭日本右翼围攻)
1. [稳市工具陆续就位普通人能感觉到什么](https://so.toutiao.com/search?keyword=稳市工具陆续就位普通人能感觉到什么)
1. [冬天出门一定戴好帽子](https://so.toutiao.com/search?keyword=冬天出门一定戴好帽子)
1. [迈阿密迎接队伍中台胞激动表心声](https://so.toutiao.com/search?keyword=迈阿密迎接队伍中台胞激动表心声)
1. [内塔尼亚胡会卷土重来吗](https://so.toutiao.com/search?keyword=内塔尼亚胡会卷土重来吗)
1. [会宁震区近几日仍可能发生4-5级地震](https://so.toutiao.com/search?keyword=会宁震区近几日仍可能发生4-5级地震)
1. [俄锆石高超音速导弹再度试射有何意味](https://so.toutiao.com/search?keyword=俄锆石高超音速导弹再度试射有何意味)
1. [小汽车摩托车消费税征收移至零售环节](https://so.toutiao.com/search?keyword=小汽车摩托车消费税征收移至零售环节)
1. [无限畅聊的DeepSeek又回来了吗](https://so.toutiao.com/search?keyword=无限畅聊的DeepSeek又回来了吗)
1. [3岁女童奔跑求援救脑出血奶奶](https://so.toutiao.com/search?keyword=3岁女童奔跑求援救脑出血奶奶)
1. [澳门特区行政长官致函慰问甘肃震区](https://so.toutiao.com/search?keyword=澳门特区行政长官致函慰问甘肃震区)
1. [乌克兰经济到底发生了什么](https://so.toutiao.com/search?keyword=乌克兰经济到底发生了什么)
1. [沪渝高速上的抗冰黑科技](https://so.toutiao.com/search?keyword=沪渝高速上的抗冰黑科技)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 15 2026 20:37:59 GMT+0800 (China Standard Time) -->

1. [DeepSeek V4.1 Flash 更新](https://www.zhihu.com/search?q=DeepSeek%20V4.1%20Flash%20%E6%9B%B4%E6%96%B0)
1. [家长群接龙驱逐9岁骨折学生](https://www.zhihu.com/search?q=%E5%AE%B6%E9%95%BF%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E9%AA%A8%E6%8A%98%E5%AD%A6%E7%94%9F)
1. [山东三家肉企被曝病猪进场](https://www.zhihu.com/search?q=%E5%B1%B1%E4%B8%9C%E4%B8%89%E5%AE%B6%E8%82%89%E4%BC%81%E8%A2%AB%E6%9B%9D%E7%97%85%E7%8C%AA%E8%BF%9B%E5%9C%BA)
1. [中科院官网撤下陈学思等两名院士简历](https://www.zhihu.com/search?q=%E4%B8%AD%E7%A7%91%E9%99%A2%E5%AE%98%E7%BD%91%E6%92%A4%E4%B8%8B%E9%99%88%E5%AD%A6%E6%80%9D%E7%AD%89%E4%B8%A4%E5%90%8D%E9%99%A2%E5%A3%AB%E7%AE%80%E5%8E%86)
1. [英伟达抹去黄仁勋回归以来涨幅](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8A%B9%E5%8E%BB%E9%BB%84%E4%BB%81%E5%8B%8B%E5%9B%9E%E5%BD%92%E4%BB%A5%E6%9D%A5%E6%B6%A8%E5%B9%85)
1. [2026 重新认识一下](https://www.zhihu.com/search?q=2026%20%E9%87%8D%E6%96%B0%E8%AE%A4%E8%AF%86%E4%B8%80%E4%B8%8B)
1. [冯骥称GPT6.3强到惨绝人寰](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E7%A7%B0GPT6.3%E5%BC%BA%E5%88%B0%E6%83%A8%E7%BB%9D%E4%BA%BA%E5%AF%B0)
1. [漳州要求办白事提前5天报备](https://www.zhihu.com/search?q=%E6%BC%B3%E5%B7%9E%E8%A6%81%E6%B1%82%E5%8A%9E%E7%99%BD%E4%BA%8B%E6%8F%90%E5%89%8D5%E5%A4%A9%E6%8A%A5%E5%A4%87)
1. [女子摆摊炒饭不要彩礼摊位被举报](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E6%91%86%E6%91%8A%E7%82%92%E9%A5%AD%E4%B8%8D%E8%A6%81%E5%BD%A9%E7%A4%BC%E6%91%8A%E4%BD%8D%E8%A2%AB%E4%B8%BE%E6%8A%A5)
1. [偷骑同学电动车身亡车主被判赔](https://www.zhihu.com/search?q=%E5%81%B7%E9%AA%91%E5%90%8C%E5%AD%A6%E7%94%B5%E5%8A%A8%E8%BD%A6%E8%BA%AB%E4%BA%A1%E8%BD%A6%E4%B8%BB%E8%A2%AB%E5%88%A4%E8%B5%94)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [OpenAI发布GPT-6.3 Astra](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-6.3%20Astra)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Wed Dec 16 2026 09:15:09 GMT+0800 (China Standard Time) -->

1. [G20 峰会于 12 月 14 日至 15 日在美国佛罗里达州迈阿密举行，此次G20峰会的看点有哪些？](https://www.zhihu.com/question/2115872306731947000)
1. [家委会计划从班费支出 4716 元给老师买礼物，已被校方叫停，家委会有权动用这么大一笔钱给老师送礼吗？](https://www.zhihu.com/question/2116136901677692700)
1. [贤合庄关联公司被列为失信被执行人，门店从高峰期约800家缩至十几家，曾经的网红餐饮品牌为何走到这一步？](https://www.zhihu.com/question/2112241975160263000)
1. [媒体四问「濒死病猪宰销」事件，为何能获得合格证，早就有人曝光为什么没有彻查，暴露出了背后哪些问题？](https://www.zhihu.com/question/2116212930073191400)
1. [5090 显卡从 4 万多跌至 2 万 8，中端显卡普遍降价 2000 元，现在适合入手显卡吗？](https://www.zhihu.com/question/2108245176665760500)
1. [追光动画电影《林冲：风雪山神庙》定档 12 月 31 日上映，看完预告你有哪些期待？](https://www.zhihu.com/question/2115750307623986000)
1. [如何看待反霸凌被羁押336天无罪释放的当事人，拒绝检察院「先表态接受」的迟到道歉？](https://www.zhihu.com/question/2116082185757316600)
1. [11 月社会消费品零售总额同比增长 0.5%，整体消费回升的动力未来主要会来自哪些领域？](https://www.zhihu.com/question/2116111696221824300)
1. [女儿高一物化学得很吃力，政史地靠听课分却挺高，我让女儿学文，老公坚决反对让学理，女儿没主意，怎么办？](https://www.zhihu.com/question/2113292158740572200)
1. [重庆铜梁龙投资人称欧洲十七八岁已踢顶级联赛，中超为何不敢重用年轻球员？](https://www.zhihu.com/question/2109068086691227100)
1. [GPT-6.3称毁掉一个年轻人就让其对「成为更好的自己」上瘾，有道理吗？如何判断自己的努力是否真有效？](https://www.zhihu.com/question/2115833257485001500)
1. [如何看待 OpenAI 又发布了四项数学成果，包括百万美元悬赏的 Beal 猜想？](https://www.zhihu.com/question/2116220119554716700)
1. [爱优腾芒上线「剧好看」专区，将支持AI短剧付费分账，能拼得过红果吗？将给短剧行业带来什么？](https://www.zhihu.com/question/2115158072494781400)
1. [意大利乒乓球教练撰文分析国乒，里面提到中国队的技术落后，和无法享受比赛背后的心理问题，对此你怎么看？](https://www.zhihu.com/question/2116134059453837800)
1. [记者爆哈兰德计划跳船转会，离开曼城，你认为他最可能的下家会是谁，曼城未来会如何？](https://www.zhihu.com/question/2116209543348876500)
1. [美国黑人男子种族歧视亚裔老兵，遭其现场回击回旋踢赶走，在美国遇种族歧视，当场反击是最好的自卫方式吗？](https://www.zhihu.com/question/2116127913791844900)
1. [宇树科技公告拟用 35 亿闲置资金理财，怎样解读这一操作？](https://www.zhihu.com/question/2116298525655033300)
1. [喜人 3 玩梗防弹少年团引发争议，被指消解其名字承载的反歧视内核，这种行为合适吗？](https://www.zhihu.com/question/2115183337597937200)
1. [如何看 OpenAI 宣布不追求完全 RSI，同一天 DeepSeek 高调宣布迈向国产 RSI？](https://www.zhihu.com/question/2116136372243273000)
1. [论文选题被说「太大」，老师天天让找「小切口」，到底什么是「小切口」？怎么找？](https://www.zhihu.com/question/2104853847952865000)
1. [如何看待乐元素透露旗下二次元开放世界动作游戏《白银之城》全球PC端收入占比超过70%？](https://www.zhihu.com/question/2116261818108732400)
1. [大众在印度年利润仅 1 亿元却被追税 80 亿且申诉遭驳回，这一判罚的依据是什么？](https://www.zhihu.com/question/2115900596557440000)
1. [丘成桐称数学不会死掉，这一观点有哪些支撑依据？](https://www.zhihu.com/question/2108154625874575600)
1. [为什么中国电影至今没能打造出「漫威电影宇宙」那样的系列电影？](https://www.zhihu.com/question/2114993406007166000)
1. [中央财办称「充分发挥中央汇金公司类『平准基金』功能，关键时刻该出手时就出手」，国家队会如何救市？](https://www.zhihu.com/question/2115867225559262000)
1. [《仙剑奇侠传四：重制》制作人被问会加新结局吗，他从菱纱的角度回答，这意味着什么？](https://www.zhihu.com/question/2113947091630286300)
1. [博主发布腾势 N9 极寒闪充实测视频遭蔚来投诉，这类汽车实测内容合规边界在哪？](https://www.zhihu.com/question/2114430947269546500)
1. [《星布谷地》家园星球的地形改造有上限，改造规划如何兼顾美观和生产实用性？](https://www.zhihu.com/question/2115231290840687400)
1. [纠结要不要让孩子读国际学校，它的优势真那么大吗？](https://www.zhihu.com/question/2070828124875519000)
1. [其实我是真的想知道，家长们是怎么想的？你到底希望孩子在未来获得什么？还是考个好大学么？](https://www.zhihu.com/question/2114335065589274400)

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
<!-- 最后更新时间 Wed Dec 16 2026 12:25:20 GMT+0800 (China Standard Time) -->

1. [习主席迈阿密之行](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E4%B8%BB%E5%B8%AD%E8%BF%88%E9%98%BF%E5%AF%86%E4%B9%8B%E8%A1%8C%23&Refer=new_time)
1. [钢铁侠 复活](https://s.weibo.com//weibo?q=%E9%92%A2%E9%93%81%E4%BE%A0%20%E5%A4%8D%E6%B4%BB&t=31&band_rank=1&Refer=top)
1. [特朗普称英伟达损害了经济](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8D%9F%E5%AE%B3%E4%BA%86%E7%BB%8F%E6%B5%8E%23&t=31&band_rank=2&Refer=top)
1. [2026大国重器名场面](https://s.weibo.com//weibo?q=%232026%E5%A4%A7%E5%9B%BD%E9%87%8D%E5%99%A8%E5%90%8D%E5%9C%BA%E9%9D%A2%23&t=31&band_rank=3&Refer=top)
1. [中国人把毛乌素沙漠种没了](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E4%BA%BA%E6%8A%8A%E6%AF%9B%E4%B9%8C%E7%B4%A0%E6%B2%99%E6%BC%A0%E7%A7%8D%E6%B2%A1%E4%BA%86&t=31&band_rank=4&Refer=top)
1. [武汉暴雪非必要不外出](https://s.weibo.com//weibo?q=%23%E6%AD%A6%E6%B1%89%E6%9A%B4%E9%9B%AA%E9%9D%9E%E5%BF%85%E8%A6%81%E4%B8%8D%E5%A4%96%E5%87%BA%23&t=31&band_rank=5&Refer=top)
1. [黄景瑜隔着金晨给王楚然夹菜](https://s.weibo.com//weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E9%9A%94%E7%9D%80%E9%87%91%E6%99%A8%E7%BB%99%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%A4%B9%E8%8F%9C%23&t=31&band_rank=6&Refer=top)
1. [龙餐馆进入奥斯卡国际影片短名单](https://s.weibo.com//weibo?q=%23%E9%BE%99%E9%A4%90%E9%A6%86%E8%BF%9B%E5%85%A5%E5%A5%A5%E6%96%AF%E5%8D%A1%E5%9B%BD%E9%99%85%E5%BD%B1%E7%89%87%E7%9F%AD%E5%90%8D%E5%8D%95%23&t=31&band_rank=7&Refer=top)
1. [中美元首迈阿密会晤](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E7%BE%8E%E5%85%83%E9%A6%96%E8%BF%88%E9%98%BF%E5%AF%86%E4%BC%9A%E6%99%A4%23&t=31&band_rank=8&Refer=top)
1. [救援物资陆续抵达会宁地震灾区](https://s.weibo.com//weibo?q=%23%E6%95%91%E6%8F%B4%E7%89%A9%E8%B5%84%E9%99%86%E7%BB%AD%E6%8A%B5%E8%BE%BE%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E7%81%BE%E5%8C%BA%23&t=31&band_rank=9&Refer=top)
1. [复仇者联盟5](https://s.weibo.com//weibo?q=%23%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%23&t=31&band_rank=10&Refer=top)
1. [金晨和王楚然同上节目黄景瑜的态度](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%99%A8%E5%92%8C%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%90%8C%E4%B8%8A%E8%8A%82%E7%9B%AE%E9%BB%84%E6%99%AF%E7%91%9C%E7%9A%84%E6%80%81%E5%BA%A6%23&t=31&band_rank=11&Refer=top)
1. [全红婵滑雪天赋有多炸裂](https://s.weibo.com//weibo?q=%23%E5%85%A8%E7%BA%A2%E5%A9%B5%E6%BB%91%E9%9B%AA%E5%A4%A9%E8%B5%8B%E6%9C%89%E5%A4%9A%E7%82%B8%E8%A3%82%23&t=31&band_rank=12&Refer=top)
1. [60万的保时捷卖13万都没人要](https://s.weibo.com//weibo?q=%2360%E4%B8%87%E7%9A%84%E4%BF%9D%E6%97%B6%E6%8D%B7%E5%8D%9613%E4%B8%87%E9%83%BD%E6%B2%A1%E4%BA%BA%E8%A6%81%23&t=31&band_rank=13&Refer=top)
1. [娜然不和宾客握手霍启山头都大了](https://s.weibo.com//weibo?q=%23%E5%A8%9C%E7%84%B6%E4%B8%8D%E5%92%8C%E5%AE%BE%E5%AE%A2%E6%8F%A1%E6%89%8B%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A4%B4%E9%83%BD%E5%A4%A7%E4%BA%86%23&t=31&band_rank=14&Refer=top)
1. [粉丝要求体坛放走白小纯](https://s.weibo.com//weibo?q=%E7%B2%89%E4%B8%9D%E8%A6%81%E6%B1%82%E4%BD%93%E5%9D%9B%E6%94%BE%E8%B5%B0%E7%99%BD%E5%B0%8F%E7%BA%AF&t=31&band_rank=15&Refer=top)
1. [江西抚州车祸致6人死亡](https://s.weibo.com//weibo?q=%23%E6%B1%9F%E8%A5%BF%E6%8A%9A%E5%B7%9E%E8%BD%A6%E7%A5%B8%E8%87%B46%E4%BA%BA%E6%AD%BB%E4%BA%A1%23&t=31&band_rank=16&Refer=top)
1. [迪丽热巴商业价值断层](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E5%95%86%E4%B8%9A%E4%BB%B7%E5%80%BC%E6%96%AD%E5%B1%82%23&t=31&band_rank=17&Refer=top)
1. [A股](https://s.weibo.com//weibo?q=A%E8%82%A1&t=31&band_rank=18&Refer=top)
1. [花2万矫正儿子跳河两月父母才知情](https://s.weibo.com//weibo?q=%23%E8%8A%B12%E4%B8%87%E7%9F%AB%E6%AD%A3%E5%84%BF%E5%AD%90%E8%B7%B3%E6%B2%B3%E4%B8%A4%E6%9C%88%E7%88%B6%E6%AF%8D%E6%89%8D%E7%9F%A5%E6%83%85%23&t=31&band_rank=19&Refer=top)
1. [豆包回应换头像被戏称整容](https://s.weibo.com//weibo?q=%23%E8%B1%86%E5%8C%85%E5%9B%9E%E5%BA%94%E6%8D%A2%E5%A4%B4%E5%83%8F%E8%A2%AB%E6%88%8F%E7%A7%B0%E6%95%B4%E5%AE%B9%23&t=31&band_rank=20&Refer=top)
1. [复联5彩蛋](https://s.weibo.com//weibo?q=%E5%A4%8D%E8%81%945%E5%BD%A9%E8%9B%8B&t=31&band_rank=21&Refer=top)
1. [特朗普称美国重获尊重](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E7%BE%8E%E5%9B%BD%E9%87%8D%E8%8E%B7%E5%B0%8A%E9%87%8D%23&t=31&band_rank=22&Refer=top)
1. [复联5烂番茄创系列最低](https://s.weibo.com//weibo?q=%E5%A4%8D%E8%81%945%E7%83%82%E7%95%AA%E8%8C%84%E5%88%9B%E7%B3%BB%E5%88%97%E6%9C%80%E4%BD%8E&t=31&band_rank=23&Refer=top)
1. [白小纯怎么感觉我变菜了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%80%8E%E4%B9%88%E6%84%9F%E8%A7%89%E6%88%91%E5%8F%98%E8%8F%9C%E4%BA%86%23&t=31&band_rank=24&Refer=top)
1. [主持人好几次忍不住盯着刘亦菲的脸看](https://s.weibo.com//weibo?q=%23%E4%B8%BB%E6%8C%81%E4%BA%BA%E5%A5%BD%E5%87%A0%E6%AC%A1%E5%BF%8D%E4%B8%8D%E4%BD%8F%E7%9B%AF%E7%9D%80%E5%88%98%E4%BA%A6%E8%8F%B2%E7%9A%84%E8%84%B8%E7%9C%8B%23&t=31&band_rank=25&Refer=top)
1. [复联5口碑](https://s.weibo.com//weibo?q=%E5%A4%8D%E8%81%945%E5%8F%A3%E7%A2%91&t=31&band_rank=26&Refer=top)
1. [女子拒绝同事表白被霸凌5年新进展](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%8B%92%E7%BB%9D%E5%90%8C%E4%BA%8B%E8%A1%A8%E7%99%BD%E8%A2%AB%E9%9C%B8%E5%87%8C5%E5%B9%B4%E6%96%B0%E8%BF%9B%E5%B1%95%23&t=31&band_rank=27&Refer=top)
1. [老人帮继子还债80万后立遗嘱给亲生女](https://s.weibo.com//weibo?q=%23%E8%80%81%E4%BA%BA%E5%B8%AE%E7%BB%A7%E5%AD%90%E8%BF%98%E5%80%BA80%E4%B8%87%E5%90%8E%E7%AB%8B%E9%81%97%E5%98%B1%E7%BB%99%E4%BA%B2%E7%94%9F%E5%A5%B3%23&t=31&band_rank=28&Refer=top)
1. [井柏然没有否认有老婆](https://s.weibo.com//weibo?q=%23%E4%BA%95%E6%9F%8F%E7%84%B6%E6%B2%A1%E6%9C%89%E5%90%A6%E8%AE%A4%E6%9C%89%E8%80%81%E5%A9%86%23&t=31&band_rank=29&Refer=top)
1. [Bank承诺带Copter走正路](https://s.weibo.com//weibo?q=%23Bank%E6%89%BF%E8%AF%BA%E5%B8%A6Copter%E8%B5%B0%E6%AD%A3%E8%B7%AF%23&t=31&band_rank=30&Refer=top)
1. [突然觉得大家送礼物好实用](https://s.weibo.com//weibo?q=%23%E7%AA%81%E7%84%B6%E8%A7%89%E5%BE%97%E5%A4%A7%E5%AE%B6%E9%80%81%E7%A4%BC%E7%89%A9%E5%A5%BD%E5%AE%9E%E7%94%A8%23&t=31&band_rank=31&Refer=top)
1. [美国一公司宣布复活了灭绝万年的恐狼](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E4%B8%80%E5%85%AC%E5%8F%B8%E5%AE%A3%E5%B8%83%E5%A4%8D%E6%B4%BB%E4%BA%86%E7%81%AD%E7%BB%9D%E4%B8%87%E5%B9%B4%E7%9A%84%E6%81%90%E7%8B%BC%23&t=31&band_rank=32&Refer=top)
1. [冬日的青岛有一百种待客之道](https://s.weibo.com//weibo?q=%23%E5%86%AC%E6%97%A5%E7%9A%84%E9%9D%92%E5%B2%9B%E6%9C%89%E4%B8%80%E7%99%BE%E7%A7%8D%E5%BE%85%E5%AE%A2%E4%B9%8B%E9%81%93%23&t=31&band_rank=33&Refer=top)
1. [男子肝功能检查正常却查出肝癌晚期](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E8%82%9D%E5%8A%9F%E8%83%BD%E6%A3%80%E6%9F%A5%E6%AD%A3%E5%B8%B8%E5%8D%B4%E6%9F%A5%E5%87%BA%E8%82%9D%E7%99%8C%E6%99%9A%E6%9C%9F%23&t=31&band_rank=34&Refer=top)
1. [美国家犬代孕生下灭绝1万多年恐狼](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E5%AE%B6%E7%8A%AC%E4%BB%A3%E5%AD%95%E7%94%9F%E4%B8%8B%E7%81%AD%E7%BB%9D1%E4%B8%87%E5%A4%9A%E5%B9%B4%E6%81%90%E7%8B%BC%23&t=31&band_rank=35&Refer=top)
1. [妻子曝水谷隼股票暴跌就打游戏](https://s.weibo.com//weibo?q=%23%E5%A6%BB%E5%AD%90%E6%9B%9D%E6%B0%B4%E8%B0%B7%E9%9A%BC%E8%82%A1%E7%A5%A8%E6%9A%B4%E8%B7%8C%E5%B0%B1%E6%89%93%E6%B8%B8%E6%88%8F%23&t=31&band_rank=36&Refer=top)
1. [马天宇的栅栏为王子璇打开了](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%A4%A9%E5%AE%87%E7%9A%84%E6%A0%85%E6%A0%8F%E4%B8%BA%E7%8E%8B%E5%AD%90%E7%92%87%E6%89%93%E5%BC%80%E4%BA%86%23&t=31&band_rank=37&Refer=top)
1. [刘雯井柏然婚戒一直戴在手上](https://s.weibo.com//weibo?q=%23%E5%88%98%E9%9B%AF%E4%BA%95%E6%9F%8F%E7%84%B6%E5%A9%9A%E6%88%92%E4%B8%80%E7%9B%B4%E6%88%B4%E5%9C%A8%E6%89%8B%E4%B8%8A%23&t=31&band_rank=38&Refer=top)
1. [南昌通报残疾人无薪做苦力30年](https://s.weibo.com//weibo?q=%23%E5%8D%97%E6%98%8C%E9%80%9A%E6%8A%A5%E6%AE%8B%E7%96%BE%E4%BA%BA%E6%97%A0%E8%96%AA%E5%81%9A%E8%8B%A6%E5%8A%9B30%E5%B9%B4%23&t=31&band_rank=39&Refer=top)
1. [毁灭博士](https://s.weibo.com//weibo?q=%E6%AF%81%E7%81%AD%E5%8D%9A%E5%A3%AB&t=31&band_rank=40&Refer=top)
1. [虞书欣云初cos猪猪侠](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%BA%91%E5%88%9Dcos%E7%8C%AA%E7%8C%AA%E4%BE%A0%23&t=31&band_rank=41&Refer=top)
1. [王子璇是不是喝大了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E6%98%AF%E4%B8%8D%E6%98%AF%E5%96%9D%E5%A4%A7%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [一觉睡醒被TVB群星祝福](https://s.weibo.com//weibo?q=%E4%B8%80%E8%A7%89%E7%9D%A1%E9%86%92%E8%A2%ABTVB%E7%BE%A4%E6%98%9F%E7%A5%9D%E7%A6%8F&t=31&band_rank=43&Refer=top)
1. [泽连斯基称愿辞职以推动冲突结束](https://s.weibo.com//weibo?q=%23%E6%B3%BD%E8%BF%9E%E6%96%AF%E5%9F%BA%E7%A7%B0%E6%84%BF%E8%BE%9E%E8%81%8C%E4%BB%A5%E6%8E%A8%E5%8A%A8%E5%86%B2%E7%AA%81%E7%BB%93%E6%9D%9F%23&t=31&band_rank=44&Refer=top)
1. [现在就出发5](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915&t=31&band_rank=45&Refer=top)
1. [TEC训练赛五局零杀](https://s.weibo.com//weibo?q=%23TEC%E8%AE%AD%E7%BB%83%E8%B5%9B%E4%BA%94%E5%B1%80%E9%9B%B6%E6%9D%80%23&t=31&band_rank=46&Refer=top)
1. [2027KPL春季赛大名单](https://s.weibo.com//weibo?q=2027KPL%E6%98%A5%E5%AD%A3%E8%B5%9B%E5%A4%A7%E5%90%8D%E5%8D%95&t=31&band_rank=47&Refer=top)
1. [湖北下一轮大雪暴雪马上到](https://s.weibo.com//weibo?q=%23%E6%B9%96%E5%8C%97%E4%B8%8B%E4%B8%80%E8%BD%AE%E5%A4%A7%E9%9B%AA%E6%9A%B4%E9%9B%AA%E9%A9%AC%E4%B8%8A%E5%88%B0%23&t=31&band_rank=48&Refer=top)
1. [文班亚马单手吸篮板](https://s.weibo.com//weibo?q=%E6%96%87%E7%8F%AD%E4%BA%9A%E9%A9%AC%E5%8D%95%E6%89%8B%E5%90%B8%E7%AF%AE%E6%9D%BF&t=31&band_rank=49&Refer=top)
1. [迪丽热巴维权进展公开](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E7%BB%B4%E6%9D%83%E8%BF%9B%E5%B1%95%E5%85%AC%E5%BC%80%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
