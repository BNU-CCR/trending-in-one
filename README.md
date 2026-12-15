# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-14 15:56:47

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
<!-- 最后更新时间 Tue Dec 15 2026 01:56:56 GMT+0800 (China Standard Time) -->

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
<!-- 最后更新时间 Mon Dec 14 2026 23:33:57 GMT+0800 (China Standard Time) -->

1. [狂徒末路剧组伪造文件违规调用警力](https://www.zhihu.com/search?q=%E7%8B%82%E5%BE%92%E6%9C%AB%E8%B7%AF%E5%89%A7%E7%BB%84%E4%BC%AA%E9%80%A0%E6%96%87%E4%BB%B6%E8%BF%9D%E8%A7%84%E8%B0%83%E7%94%A8%E8%AD%A6%E5%8A%9B)
1. [Deepseek V4.1 Flash 更新](https://www.zhihu.com/search?q=Deepseek%20V4.1%20Flash%20%E6%9B%B4%E6%96%B0)
1. [AA大模型榜单前十已无中国模型](https://www.zhihu.com/search?q=AA%E5%A4%A7%E6%A8%A1%E5%9E%8B%E6%A6%9C%E5%8D%95%E5%89%8D%E5%8D%81%E5%B7%B2%E6%97%A0%E4%B8%AD%E5%9B%BD%E6%A8%A1%E5%9E%8B)
1. [OpenAI发布GPT-6.3 Astra](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-6.3%20Astra)
1. [冯骥称GPT6.3强到惨绝人寰](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E7%A7%B0GPT6.3%E5%BC%BA%E5%88%B0%E6%83%A8%E7%BB%9D%E4%BA%BA%E5%AF%B0)
1. [2026 重新认识一下](https://www.zhihu.com/search?q=2026%20%E9%87%8D%E6%96%B0%E8%AE%A4%E8%AF%86%E4%B8%80%E4%B8%8B)
1. [英伟达抹去黄仁勋回归以来涨幅](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E6%8A%B9%E5%8E%BB%E9%BB%84%E4%BB%81%E5%8B%8B%E5%9B%9E%E5%BD%92%E4%BB%A5%E6%9D%A5%E6%B6%A8%E5%B9%85)
1. [偷骑同学电动车身亡车主被判赔](https://www.zhihu.com/search?q=%E5%81%B7%E9%AA%91%E5%90%8C%E5%AD%A6%E7%94%B5%E5%8A%A8%E8%BD%A6%E8%BA%AB%E4%BA%A1%E8%BD%A6%E4%B8%BB%E8%A2%AB%E5%88%A4%E8%B5%94)
1. [家长群接龙驱逐9岁骨折学生](https://www.zhihu.com/search?q=%E5%AE%B6%E9%95%BF%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E9%AA%A8%E6%8A%98%E5%AD%A6%E7%94%9F)
1. [漳州要求办白事提前5天报备](https://www.zhihu.com/search?q=%E6%BC%B3%E5%B7%9E%E8%A6%81%E6%B1%82%E5%8A%9E%E7%99%BD%E4%BA%8B%E6%8F%90%E5%89%8D5%E5%A4%A9%E6%8A%A5%E5%A4%87)
1. [会宁5.8级地震已致61人遇难](https://www.zhihu.com/search?q=%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E5%B7%B2%E8%87%B461%E4%BA%BA%E9%81%87%E9%9A%BE)
1. [王楚钦不敌雨果无缘决赛](https://www.zhihu.com/search?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E4%B8%8D%E6%95%8C%E9%9B%A8%E6%9E%9C%E6%97%A0%E7%BC%98%E5%86%B3%E8%B5%9B)
1. [英伟达芯片改售为租](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%8A%AF%E7%89%87%E6%94%B9%E5%94%AE%E4%B8%BA%E7%A7%9F)
1. [OpenAI连发12篇重大数学猜想研究手稿](https://www.zhihu.com/search?q=OpenAI%E8%BF%9E%E5%8F%9112%E7%AF%87%E9%87%8D%E5%A4%A7%E6%95%B0%E5%AD%A6%E7%8C%9C%E6%83%B3%E7%A0%94%E7%A9%B6%E6%89%8B%E7%A8%BF)
1. [霍启山娜然大婚](https://www.zhihu.com/search?q=%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A4%A7%E5%A9%9A)
1. [雨果夺WTT总决赛男单冠军](https://www.zhihu.com/search?q=%E9%9B%A8%E6%9E%9C%E5%A4%BAWTT%E6%80%BB%E5%86%B3%E8%B5%9B%E7%94%B7%E5%8D%95%E5%86%A0%E5%86%9B)
1. [塞尔维亚爆炸已超1000人受伤](https://www.zhihu.com/search?q=%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E7%88%86%E7%82%B8%E5%B7%B2%E8%B6%851000%E4%BA%BA%E5%8F%97%E4%BC%A4)
1. [甘肃会宁县发生5.8级地震](https://www.zhihu.com/search?q=%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E5%8E%BF%E5%8F%91%E7%94%9F5.8%E7%BA%A7%E5%9C%B0%E9%9C%87)
1. [曝OpenAI解散数学团队](https://www.zhihu.com/search?q=%E6%9B%9DOpenAI%E8%A7%A3%E6%95%A3%E6%95%B0%E5%AD%A6%E5%9B%A2%E9%98%9F)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Dec 14 2026 15:56:47 GMT+0800 (China Standard Time) -->

1. [如何看待中科院官网撤下陈学思、徐红星两名院士的简历？](https://www.zhihu.com/question/2115526323699454000)
1. [如何看待比亚迪在丰田全球公开竞标中，正式获得丰田零部件订单？](https://www.zhihu.com/question/2115085628043948300)
1. [甘肃会宁 5.8 级地震已致 61 人遇难、百余人受伤，目前救援进展如何？还有哪些信息值得关注？](https://www.zhihu.com/question/2115708293750583300)
1. [西安一小学家长群接龙驱逐 9 岁转校生，校方被判存在过错，为何会演变至此？哪些环节本可避免矛盾升级？](https://www.zhihu.com/question/2115590852017928000)
1. [画家李晨切土豆插画被质疑用 AI 创作，写实画风遭误认，手绘创作者该如何自证？](https://www.zhihu.com/question/2113287899252892000)
1. [《狂徒末路》剧组伪造公章调用警力，第一出品方为假国企，成都公安已介入调查，涉事各方将承担哪些责任？](https://www.zhihu.com/question/2115392452337203000)
1. [母亲吐槽 178 厘米儿子不到 14 岁还得挂儿科，医生称儿科就诊看年龄不看身高，这背后有啥医学依据？](https://www.zhihu.com/question/2113961924429870000)
1. [李连江痛批「非升即走」是毁灭人才：为什么国内的预聘制变成了1个坑招20个人？](https://www.zhihu.com/question/2113225323785490700)
1. [那些便宜的自助餐到底是靠什么赚钱的？](https://www.zhihu.com/question/2044833091848496400)
1. [骆驼祥子早餐是油条豆浆，为什么很多老人说他们八十年代才第一次吃上豆浆油条？](https://www.zhihu.com/question/2063389711398450200)
1. [怎么看GPT-6.2在GitHub三家大客户同期支出暴跌 95%，OpenAI紧急推出GPT-6.3？](https://www.zhihu.com/question/2115017996183790300)
1. [深圳恒大首轮债权清偿率仅 0.027% ，欠 1 万还 2.7 元，对普通债权人意味着什么？](https://www.zhihu.com/question/2114668642109617400)
1. [WTT香港总决赛男单决赛，雨果4:3战胜户上隼辅夺冠，如何评价本场比赛？](https://www.zhihu.com/question/2115579256394757000)
1. [实测 GPT-6.3Astra 后不少用户称眩晕瘫坐，这款模型实际体验如何？](https://www.zhihu.com/question/2115078405897168100)
1. [如何看待福建漳州要求农村白事聚餐提前5个工作日报备，后因「无法预知死亡时间」引发争议并删除文章？](https://www.zhihu.com/question/2115371578422736600)
1. [2627赛季英超联赛第14轮曼联 1:2 水晶宫，如何评价这场比赛？](https://www.zhihu.com/question/2115675489633301200)
1. [古代没有自来水，百万人口的用水问题怎么解决？](https://www.zhihu.com/question/652922468)
1. [冯骥称GPT-6.3强到惨绝人寰，建议用AI节省的时间休息玩乐，未来将稀缺前沿模型，怎样看待他的观点？](https://www.zhihu.com/question/2115254797825851400)
1. [为什么三国后期人才凋零？](https://www.zhihu.com/question/20488335)
1. [为什么本科生明明没接受过论文写作训练，却被要求写论文？](https://www.zhihu.com/question/2105458643873293300)
1. [如果歼10 真的击落了阵风，为什么法国达索股价创新高，成飞反而跌回 57 之前？](https://www.zhihu.com/question/2115106897414116600)
1. [东北三省为何能成为低物价的天堂?](https://www.zhihu.com/question/2113058340708283000)
1. [如何看待崩坏：星穹铁道5.0即将上线的「星夜长廊」和「我见奇旅」？](https://www.zhihu.com/question/2115780947509507800)
1. [塞尔维亚爆炸已致11人死亡，涉事军工厂卷入俄乌战局，此事会与俄乌双方有关吗？](https://www.zhihu.com/question/2115400616134697700)
1. [《博人传》会不会被踢出火影正史？](https://www.zhihu.com/question/2095964536834737400)
1. [五岁小女孩在幼儿园被其他小朋友要求跪着当成猫咪训练，家长发现了该怎么教育引导呢？](https://www.zhihu.com/question/2112967711940792600)
1. [如何看待《原神》角色预告-「安娜丝塔夏：破晓」？](https://www.zhihu.com/question/2115780104395793000)
1. [《复联4》回归的一半人口如何安置？](https://www.zhihu.com/question/2108308915473625600)
1. [如何评价12月14日开启的原神瑞幸联动？](https://www.zhihu.com/question/2115715439607207200)
1. [为什么仨是三的意思，仁不是二的意思？](https://www.zhihu.com/question/2095244931484991500)
1. [如何评价OpenAI提出“算术张量几何”，解决了包括ABC、ERH、沙努尔猜想等一众难题？](https://www.zhihu.com/question/2115281658421298400)
1. [妈妈辅导儿子做作业双双崩溃，陪孩子写作业该如何避免情绪失控？](https://www.zhihu.com/question/2114007911869556500)
1. [如何看待高中生买“i9级处理器”电脑，发现问题并起诉到法院，法院判商家退一并赔偿六千元？](https://www.zhihu.com/question/2114981466127996000)
1. [徐直军表示华为终端明后年可能遇到困难，背后的原因是什么？将如何应对？](https://www.zhihu.com/question/2115366102150681900)
1. [中央定调2027年继续「国补」，专家建议将家政、养老、文旅纳入补贴范围，补贴范围和力度可能有哪些变化？](https://www.zhihu.com/question/2114450159992160300)
1. [专家称2027年或成史上最热一年，背后的成因是什么？影响大吗？](https://www.zhihu.com/question/2093812611951360000)
1. [‌怎样看待蔚来致歉「承认投诉比亚迪漠河充电测试视频属误判‌，系第三方信息分析人员错误预判所致」？](https://www.zhihu.com/question/2115418737289589200)
1. [如何看待自媒体称《流浪地球3》可能由上、下两部改为上、中、下三部上映？是真的吗？](https://www.zhihu.com/question/2114115688369604000)
1. [WTT 香港总决赛女单决赛，孙颖莎 4-3 王艺迪，赢得女单冠军，如何评价这场比赛？](https://www.zhihu.com/question/2115547109021837000)
1. [为什么品质不错的咖啡店容易撑不下去，靠营销的店却天天排队？](https://www.zhihu.com/question/2106440494200918300)
1. [为什么任天堂不把红帽子和绿帽子的IP授权给腾讯做手游？](https://www.zhihu.com/question/527379483)
1. [不看BBC也得交钱，不少英国民众取消电视牌照，怒斥BBC是「寄生虫」，能阻止电视牌照费扩大至流媒体吗？](https://www.zhihu.com/question/2115410830963635500)
1. [为什么AI没有帮助游戏像短剧一样爆发？](https://www.zhihu.com/question/2107863979511042800)
1. [你心目中凉拌菜的天花板是哪一道菜？](https://www.zhihu.com/question/8758415931)
1. [一个人劝另一个人大度、控制一下情绪，但相同性质的事情发生在自己身上，为什么他就情绪失控，也不大度了？](https://www.zhihu.com/question/2112323650980520400)
1. [OpenAI连发12篇重大数学猜想研究手稿，涉及Claude未公开证明的ABC猜想，怎样看待双方竞争？](https://www.zhihu.com/question/2115266573271422000)
1. [怎么评价 Blacklight 团队发现 500 篇论文用随机数生成器伪造数据？](https://www.zhihu.com/question/2115125423986295800)
1. [徐庶的能力到底如何，他为什么不回刘备身边？](https://www.zhihu.com/question/2093648436944019700)
1. [名侦探柯南结局是否会烂尾？](https://www.zhihu.com/question/2111276878350885600)
1. [车企在发布会上有些营销话术明显就是夸大事实，为什么还有消费者去相信呢？](https://www.zhihu.com/question/2111824028709172000)
1. [霍启山与娜然在香港举行婚礼，婚宴以私人方式举行，为何如此低调？如何看待这样的婚礼安排？](https://www.zhihu.com/question/2115112120237024000)
1. [为什么感觉《兰香如故》塑造的「女性互助」这么矛盾？](https://www.zhihu.com/question/2094020737128297000)
1. [打人不打脸，拳击为什么就喜欢打脸呢？](https://www.zhihu.com/question/2078577389785896000)
1. [成年了但心智一直不成熟，像永远长不大的孩子，是什么原因造成的？](https://www.zhihu.com/question/2114239115952706600)
1. [比亚迪在德国黑五把部分车型降价近 40%，靠低价能抢下欧洲最大汽车市场吗？](https://www.zhihu.com/question/2110830220714496500)
1. [尔朱荣一生英明神武，为什么却对自己手上的傀儡元子攸毫无防备，被元子攸成功杀害？](https://www.zhihu.com/question/2107771537461883400)
1. [同一个医院同一个医生，挂他的专家号要300，普通号只要30。二者有什么区别？](https://www.zhihu.com/question/2110488010412265700)
1. [为什么劫大招拥有高达55%的增伤，而盖伦大招仅有35%增伤。为什么还有人觉得盖伦大招厉害？](https://www.zhihu.com/question/2113567095480907800)
1. [你最喜欢吃哪一种蔬菜呢？](https://www.zhihu.com/question/10753461272)
1. [你认为中超联赛的整体竞技水平，在亚洲范围内处于一个怎样的位置？](https://www.zhihu.com/question/2034594449842553900)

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
<!-- 最后更新时间 Mon Dec 14 2026 18:51:30 GMT+0800 (China Standard Time) -->

1. [习近平迈阿密之行](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E8%BF%88%E9%98%BF%E5%AF%86%E4%B9%8B%E8%A1%8C%23&Refer=new_time)
1. [会宁5.8级地震已有62人遇难](https://s.weibo.com//weibo?q=%23%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E5%B7%B2%E6%9C%8962%E4%BA%BA%E9%81%87%E9%9A%BE%23&t=31&band_rank=1&Refer=top)
1. [明年起部分应税消费品征收环节后移](https://s.weibo.com//weibo?q=%23%E6%98%8E%E5%B9%B4%E8%B5%B7%E9%83%A8%E5%88%86%E5%BA%94%E7%A8%8E%E6%B6%88%E8%B4%B9%E5%93%81%E5%BE%81%E6%94%B6%E7%8E%AF%E8%8A%82%E5%90%8E%E7%A7%BB%23&t=31&band_rank=2&Refer=top)
1. [紧急拨付1.4亿元支持甘肃宁夏救灾](https://s.weibo.com//weibo?q=%23%E7%B4%A7%E6%80%A5%E6%8B%A8%E4%BB%981.4%E4%BA%BF%E5%85%83%E6%94%AF%E6%8C%81%E7%94%98%E8%82%83%E5%AE%81%E5%A4%8F%E6%95%91%E7%81%BE%23&t=31&band_rank=3&Refer=top)
1. [爱奇艺副总裁发文感恩两京十五日](https://s.weibo.com//weibo?q=%23%E7%88%B1%E5%A5%87%E8%89%BA%E5%89%AF%E6%80%BB%E8%A3%81%E5%8F%91%E6%96%87%E6%84%9F%E6%81%A9%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%23&t=31&band_rank=4&Refer=top)
1. [多家跨界车企退出造车](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E5%AE%B6%E8%B7%A8%E7%95%8C%E8%BD%A6%E4%BC%81%E9%80%80%E5%87%BA%E9%80%A0%E8%BD%A6%23&t=31&band_rank=5&Refer=top)
1. [男子假死了19年](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E5%81%87%E6%AD%BB%E4%BA%8619%E5%B9%B4%23&t=31&band_rank=6&Refer=top)
1. [孙颖莎王曼昱位列前二](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E6%9B%BC%E6%98%B1%E4%BD%8D%E5%88%97%E5%89%8D%E4%BA%8C%23&t=31&band_rank=7&Refer=top)
1. [李维嘉曝王菲不开演唱会原因](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E7%BB%B4%E5%98%89%E6%9B%9D%E7%8E%8B%E8%8F%B2%E4%B8%8D%E5%BC%80%E6%BC%94%E5%94%B1%E4%BC%9A%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=8&Refer=top)
1. [特朗普没时间与高市早苗正式会谈](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%B2%A1%E6%97%B6%E9%97%B4%E4%B8%8E%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E6%AD%A3%E5%BC%8F%E4%BC%9A%E8%B0%88%23&t=31&band_rank=9&Refer=top)
1. [A股千元股仅剩1只](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E5%8D%83%E5%85%83%E8%82%A1%E4%BB%85%E5%89%A91%E5%8F%AA%23&t=31&band_rank=10&Refer=top)
1. [范丞丞 你要哥哥死吗](https://s.weibo.com//weibo?q=%E8%8C%83%E4%B8%9E%E4%B8%9E%20%E4%BD%A0%E8%A6%81%E5%93%A5%E5%93%A5%E6%AD%BB%E5%90%97&t=31&band_rank=11&Refer=top)
1. [图书馆闹钟备注叫爷爷打胰岛素](https://s.weibo.com//weibo?q=%E5%9B%BE%E4%B9%A6%E9%A6%86%E9%97%B9%E9%92%9F%E5%A4%87%E6%B3%A8%E5%8F%AB%E7%88%B7%E7%88%B7%E6%89%93%E8%83%B0%E5%B2%9B%E7%B4%A0&t=31&band_rank=12&Refer=top)
1. [郭晶晶霍启刚把两个女儿养得好朴素](https://s.weibo.com//weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E9%9C%8D%E5%90%AF%E5%88%9A%E6%8A%8A%E4%B8%A4%E4%B8%AA%E5%A5%B3%E5%84%BF%E5%85%BB%E5%BE%97%E5%A5%BD%E6%9C%B4%E7%B4%A0%23&t=31&band_rank=13&Refer=top)
1. [体坛](https://s.weibo.com//weibo?q=%E4%BD%93%E5%9D%9B&t=31&band_rank=14&Refer=top)
1. [青稚PEL年度最受欢迎选手第一](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9APEL%E5%B9%B4%E5%BA%A6%E6%9C%80%E5%8F%97%E6%AC%A2%E8%BF%8E%E9%80%89%E6%89%8B%E7%AC%AC%E4%B8%80%23&t=31&band_rank=15&Refer=top)
1. [GPT6.3复原圆明园](https://s.weibo.com//weibo?q=GPT6.3%E5%A4%8D%E5%8E%9F%E5%9C%86%E6%98%8E%E5%9B%AD&t=31&band_rank=16&Refer=top)
1. [法院回应抛妻弃子30年男子获赡养费](https://s.weibo.com//weibo?q=%23%E6%B3%95%E9%99%A2%E5%9B%9E%E5%BA%94%E6%8A%9B%E5%A6%BB%E5%BC%83%E5%AD%9030%E5%B9%B4%E7%94%B7%E5%AD%90%E8%8E%B7%E8%B5%A1%E5%85%BB%E8%B4%B9%23&t=31&band_rank=17&Refer=top)
1. [哪有什么高精力全是资源托的](https://s.weibo.com//weibo?q=%E5%93%AA%E6%9C%89%E4%BB%80%E4%B9%88%E9%AB%98%E7%B2%BE%E5%8A%9B%E5%85%A8%E6%98%AF%E8%B5%84%E6%BA%90%E6%89%98%E7%9A%84&t=31&band_rank=18&Refer=top)
1. [范丞丞直播](https://s.weibo.com//weibo?q=%E8%8C%83%E4%B8%9E%E4%B8%9E%E7%9B%B4%E6%92%AD&t=31&band_rank=19&Refer=top)
1. [黄景瑜现发4发文告别](https://s.weibo.com//weibo?q=%23%E9%BB%84%E6%99%AF%E7%91%9C%E7%8E%B0%E5%8F%914%E5%8F%91%E6%96%87%E5%91%8A%E5%88%AB%23&t=31&band_rank=20&Refer=top)
1. [霍启刚三个孩子刚好应对了祖孙三代](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%88%9A%E4%B8%89%E4%B8%AA%E5%AD%A9%E5%AD%90%E5%88%9A%E5%A5%BD%E5%BA%94%E5%AF%B9%E4%BA%86%E7%A5%96%E5%AD%99%E4%B8%89%E4%BB%A3%23&t=31&band_rank=21&Refer=top)
1. [王嘉尔发长文道歉](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E5%8F%91%E9%95%BF%E6%96%87%E9%81%93%E6%AD%89%23&t=31&band_rank=22&Refer=top)
1. [小泡芙疑因月嫂呛奶离世](https://s.weibo.com//weibo?q=%E5%B0%8F%E6%B3%A1%E8%8A%99%E7%96%91%E5%9B%A0%E6%9C%88%E5%AB%82%E5%91%9B%E5%A5%B6%E7%A6%BB%E4%B8%96&t=31&band_rank=23&Refer=top)
1. [王楚然现发4发文告别](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E7%8E%B0%E5%8F%914%E5%8F%91%E6%96%87%E5%91%8A%E5%88%AB%23&t=31&band_rank=24&Refer=top)
1. [朱玲玲豪门人生智慧](https://s.weibo.com//weibo?q=%E6%9C%B1%E7%8E%B2%E7%8E%B2%E8%B1%AA%E9%97%A8%E4%BA%BA%E7%94%9F%E6%99%BA%E6%85%A7&t=31&band_rank=25&Refer=top)
1. [闲鱼买家砍到500卖家运费450](https://s.weibo.com//weibo?q=%E9%97%B2%E9%B1%BC%E4%B9%B0%E5%AE%B6%E7%A0%8D%E5%88%B0500%E5%8D%96%E5%AE%B6%E8%BF%90%E8%B4%B9450&t=31&band_rank=26&Refer=top)
1. [王嘉尔你要赔多少](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E4%BD%A0%E8%A6%81%E8%B5%94%E5%A4%9A%E5%B0%91%23&t=31&band_rank=27&Refer=top)
1. [抛妻弃子30年获每月2400元赡养费](https://s.weibo.com//weibo?q=%23%E6%8A%9B%E5%A6%BB%E5%BC%83%E5%AD%9030%E5%B9%B4%E8%8E%B7%E6%AF%8F%E6%9C%882400%E5%85%83%E8%B5%A1%E5%85%BB%E8%B4%B9%23&t=31&band_rank=28&Refer=top)
1. [奥迪A6L价格下探](https://s.weibo.com//weibo?q=%E5%A5%A5%E8%BF%AAA6L%E4%BB%B7%E6%A0%BC%E4%B8%8B%E6%8E%A2&t=31&band_rank=29&Refer=top)
1. [地震母子雪地避难儿子脱衣让母亲垫脚](https://s.weibo.com//weibo?q=%23%E5%9C%B0%E9%9C%87%E6%AF%8D%E5%AD%90%E9%9B%AA%E5%9C%B0%E9%81%BF%E9%9A%BE%E5%84%BF%E5%AD%90%E8%84%B1%E8%A1%A3%E8%AE%A9%E6%AF%8D%E4%BA%B2%E5%9E%AB%E8%84%9A%23&t=31&band_rank=30&Refer=top)
1. [王安宇在暗示什么](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E4%BB%80%E4%B9%88%23&t=31&band_rank=31&Refer=top)
1. [王安宇发了现发F4合照](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E5%8F%91%E4%BA%86%E7%8E%B0%E5%8F%91F4%E5%90%88%E7%85%A7%23&t=31&band_rank=32&Refer=top)
1. [29元套餐一通电话变129](https://s.weibo.com//weibo?q=29%E5%85%83%E5%A5%97%E9%A4%90%E4%B8%80%E9%80%9A%E7%94%B5%E8%AF%9D%E5%8F%98129&t=31&band_rank=33&Refer=top)
1. [男子捡边牧拍视频走红被原主人索赔](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E6%8D%A1%E8%BE%B9%E7%89%A7%E6%8B%8D%E8%A7%86%E9%A2%91%E8%B5%B0%E7%BA%A2%E8%A2%AB%E5%8E%9F%E4%B8%BB%E4%BA%BA%E7%B4%A2%E8%B5%94%23&t=31&band_rank=34&Refer=top)
1. [白鹿做了长指甲行动有些缓慢](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E5%81%9A%E4%BA%86%E9%95%BF%E6%8C%87%E7%94%B2%E8%A1%8C%E5%8A%A8%E6%9C%89%E4%BA%9B%E7%BC%93%E6%85%A2%23&t=31&band_rank=35&Refer=top)
1. [会宁5.8级地震救援进展](https://s.weibo.com//weibo?q=%23%E4%BC%9A%E5%AE%815.8%E7%BA%A7%E5%9C%B0%E9%9C%87%E6%95%91%E6%8F%B4%E8%BF%9B%E5%B1%95%23&t=31&band_rank=36&Refer=top)
1. [王安宇白敬亭黄景瑜王楚然合照](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E7%99%BD%E6%95%AC%E4%BA%AD%E9%BB%84%E6%99%AF%E7%91%9C%E7%8E%8B%E6%A5%9A%E7%84%B6%E5%90%88%E7%85%A7%23&t=31&band_rank=37&Refer=top)
1. [孙颖莎世排积分全是冠军](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E4%B8%96%E6%8E%92%E7%A7%AF%E5%88%86%E5%85%A8%E6%98%AF%E5%86%A0%E5%86%9B&t=31&band_rank=38&Refer=top)
1. [班级群接龙驱逐学生事件2名老师抑郁](https://s.weibo.com//weibo?q=%23%E7%8F%AD%E7%BA%A7%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%90%E5%AD%A6%E7%94%9F%E4%BA%8B%E4%BB%B62%E5%90%8D%E8%80%81%E5%B8%88%E6%8A%91%E9%83%81%23&t=31&band_rank=39&Refer=top)
1. [曝霍启山娜然伴手礼75块](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E4%BC%B4%E6%89%8B%E7%A4%BC75%E5%9D%97%23&t=31&band_rank=40&Refer=top)
1. [微博之夜](https://s.weibo.com//weibo?q=%E5%BE%AE%E5%8D%9A%E4%B9%8B%E5%A4%9C&t=31&band_rank=41&Refer=top)
1. [青稚刺激杯输了怎么办](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E5%88%BA%E6%BF%80%E6%9D%AF%E8%BE%93%E4%BA%86%E6%80%8E%E4%B9%88%E5%8A%9E&t=31&band_rank=42&Refer=top)
1. [曝艺人商务报价砍半](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%89%BA%E4%BA%BA%E5%95%86%E5%8A%A1%E6%8A%A5%E4%BB%B7%E7%A0%8D%E5%8D%8A%23&t=31&band_rank=43&Refer=top)
1. [贾跃亭造车12年烧40亿美元不造了](https://s.weibo.com//weibo?q=%E8%B4%BE%E8%B7%83%E4%BA%AD%E9%80%A0%E8%BD%A612%E5%B9%B4%E7%83%A740%E4%BA%BF%E7%BE%8E%E5%85%83%E4%B8%8D%E9%80%A0%E4%BA%86&t=31&band_rank=44&Refer=top)
1. [朱玲玲离婚净身出户](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E7%8E%B2%E7%8E%B2%E7%A6%BB%E5%A9%9A%E5%87%80%E8%BA%AB%E5%87%BA%E6%88%B7%23&t=31&band_rank=45&Refer=top)
1. [甘肃地震亲历者称下了一天一夜雪](https://s.weibo.com//weibo?q=%23%E7%94%98%E8%82%83%E5%9C%B0%E9%9C%87%E4%BA%B2%E5%8E%86%E8%80%85%E7%A7%B0%E4%B8%8B%E4%BA%86%E4%B8%80%E5%A4%A9%E4%B8%80%E5%A4%9C%E9%9B%AA%23&t=31&band_rank=46&Refer=top)
1. [铁路工作人员地震中拦停在途列车](https://s.weibo.com//weibo?q=%23%E9%93%81%E8%B7%AF%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E5%9C%B0%E9%9C%87%E4%B8%AD%E6%8B%A6%E5%81%9C%E5%9C%A8%E9%80%94%E5%88%97%E8%BD%A6%23&t=31&band_rank=47&Refer=top)
1. [特朗普海湖庄园设G20晚宴](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%B5%B7%E6%B9%96%E5%BA%84%E5%9B%AD%E8%AE%BEG20%E6%99%9A%E5%AE%B4%23&t=31&band_rank=48&Refer=top)
1. [王俊凯穿搭天才创意天才宣传天才](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E7%A9%BF%E6%90%AD%E5%A4%A9%E6%89%8D%E5%88%9B%E6%84%8F%E5%A4%A9%E6%89%8D%E5%AE%A3%E4%BC%A0%E5%A4%A9%E6%89%8D%23&t=31&band_rank=49&Refer=top)
1. [消费税](https://s.weibo.com//weibo?q=%E6%B6%88%E8%B4%B9%E7%A8%8E&t=31&band_rank=50&Refer=top)
1. [习近平抵达迈阿密](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E6%8A%B5%E8%BE%BE%E8%BF%88%E9%98%BF%E5%AF%86%23&Refer=new_time)
1. [央视曝光后苏州连夜核查处置](https://s.weibo.com//weibo?q=%23%E5%A4%AE%E8%A7%86%E6%9B%9D%E5%85%89%E5%90%8E%E8%8B%8F%E5%B7%9E%E8%BF%9E%E5%A4%9C%E6%A0%B8%E6%9F%A5%E5%A4%84%E7%BD%AE%23&t=31&band_rank=1&Refer=top)
1. [为什么睡眠不足反而建议锻炼](https://s.weibo.com//weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E7%9D%A1%E7%9C%A0%E4%B8%8D%E8%B6%B3%E5%8F%8D%E8%80%8C%E5%BB%BA%E8%AE%AE%E9%94%BB%E7%82%BC%23&t=31&band_rank=2&Refer=top)
1. [一起秒懂G20](https://s.weibo.com//weibo?q=%23%E4%B8%80%E8%B5%B7%E7%A7%92%E6%87%82G20%23&t=31&band_rank=3&Refer=top)
1. [山东地震](https://s.weibo.com//weibo?q=%23%E5%B1%B1%E4%B8%9C%E5%9C%B0%E9%9C%87%23&t=31&band_rank=4&Refer=top)
1. [雨果总决赛冠军](https://s.weibo.com//weibo?q=%23%E9%9B%A8%E6%9E%9C%E6%80%BB%E5%86%B3%E8%B5%9B%E5%86%A0%E5%86%9B%23&t=31&band_rank=5&Refer=top)
1. [2026最具幸福感城市发布](https://s.weibo.com//weibo?q=%232026%E6%9C%80%E5%85%B7%E5%B9%B8%E7%A6%8F%E6%84%9F%E5%9F%8E%E5%B8%82%E5%8F%91%E5%B8%83%23&t=31&band_rank=6&Refer=top)
1. [G20迈阿密峰会](https://s.weibo.com//weibo?q=%23G20%E8%BF%88%E9%98%BF%E5%AF%86%E5%B3%B0%E4%BC%9A%23&t=31&band_rank=7&Refer=top)
1. [张伦硕说王嘉尔病得比较严重](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E4%BC%A6%E7%A1%95%E8%AF%B4%E7%8E%8B%E5%98%89%E5%B0%94%E7%97%85%E5%BE%97%E6%AF%94%E8%BE%83%E4%B8%A5%E9%87%8D%23&t=31&band_rank=8&Refer=top)
1. [2027年中国经济这样干](https://s.weibo.com//weibo?q=%232027%E5%B9%B4%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E8%BF%99%E6%A0%B7%E5%B9%B2%23&t=31&band_rank=9&Refer=top)
1. [曝娜然婚纱价格一万多](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%BA%B1%E4%BB%B7%E6%A0%BC%E4%B8%80%E4%B8%87%E5%A4%9A%23&t=31&band_rank=10&Refer=top)
1. [人民日报评师生互扇耳光辞退教师](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%AF%84%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E8%80%B3%E5%85%89%E8%BE%9E%E9%80%80%E6%95%99%E5%B8%88%23&t=31&band_rank=11&Refer=top)
1. [王楚钦重返男单世界第二](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%87%8D%E8%BF%94%E7%94%B7%E5%8D%95%E4%B8%96%E7%95%8C%E7%AC%AC%E4%BA%8C%23&t=31&band_rank=12&Refer=top)
1. [女子机洗窗帘后天塌了](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E6%9C%BA%E6%B4%97%E7%AA%97%E5%B8%98%E5%90%8E%E5%A4%A9%E5%A1%8C%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [韩男团发半分钟接吻视频预热新歌](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E7%94%B7%E5%9B%A2%E5%8F%91%E5%8D%8A%E5%88%86%E9%92%9F%E6%8E%A5%E5%90%BB%E8%A7%86%E9%A2%91%E9%A2%84%E7%83%AD%E6%96%B0%E6%AD%8C%23&t=31&band_rank=14&Refer=top)
1. [花花FMVP候选上榜](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E8%8A%B1FMVP%E5%80%99%E9%80%89%E4%B8%8A%E6%A6%9C%23&t=31&band_rank=15&Refer=top)
1. [许飞解释为啥出事后没给厉娜打电话](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E8%A7%A3%E9%87%8A%E4%B8%BA%E5%95%A5%E5%87%BA%E4%BA%8B%E5%90%8E%E6%B2%A1%E7%BB%99%E5%8E%89%E5%A8%9C%E6%89%93%E7%94%B5%E8%AF%9D%23&t=31&band_rank=16&Refer=top)
1. [孙颖莎哽咽快哭了](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E5%93%BD%E5%92%BD%E5%BF%AB%E5%93%AD%E4%BA%86%23&t=31&band_rank=17&Refer=top)
1. [金晨综艺效果口碑](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%99%A8%E7%BB%BC%E8%89%BA%E6%95%88%E6%9E%9C%E5%8F%A3%E7%A2%91%23&t=31&band_rank=18&Refer=top)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=19&Refer=top)
1. [山东邹城发生3.3级地震](https://s.weibo.com//weibo?q=%23%E5%B1%B1%E4%B8%9C%E9%82%B9%E5%9F%8E%E5%8F%91%E7%94%9F3.3%E7%BA%A7%E5%9C%B0%E9%9C%87%23&t=31&band_rank=20&Refer=top)
1. [为什么婚后经济会更紧张](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E5%A9%9A%E5%90%8E%E7%BB%8F%E6%B5%8E%E4%BC%9A%E6%9B%B4%E7%B4%A7%E5%BC%A0&t=31&band_rank=21&Refer=top)
1. [第一个反对苹果糖的是天使吧](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E4%B8%AA%E5%8F%8D%E5%AF%B9%E8%8B%B9%E6%9E%9C%E7%B3%96%E7%9A%84%E6%98%AF%E5%A4%A9%E4%BD%BF%E5%90%A7&t=31&band_rank=22&Refer=top)
1. [肠癌来临时上厕所会有4个异常](https://s.weibo.com//weibo?q=%23%E8%82%A0%E7%99%8C%E6%9D%A5%E4%B8%B4%E6%97%B6%E4%B8%8A%E5%8E%95%E6%89%80%E4%BC%9A%E6%9C%894%E4%B8%AA%E5%BC%82%E5%B8%B8%23&t=31&band_rank=23&Refer=top)
1. [AG和平精英发文](https://s.weibo.com//weibo?q=%23AG%E5%92%8C%E5%B9%B3%E7%B2%BE%E8%8B%B1%E5%8F%91%E6%96%87%23&t=31&band_rank=24&Refer=top)
1. [煮荷包蛋千万不要水开直接放锅里](https://s.weibo.com//weibo?q=%23%E7%85%AE%E8%8D%B7%E5%8C%85%E8%9B%8B%E5%8D%83%E4%B8%87%E4%B8%8D%E8%A6%81%E6%B0%B4%E5%BC%80%E7%9B%B4%E6%8E%A5%E6%94%BE%E9%94%85%E9%87%8C%23&t=31&band_rank=25&Refer=top)
1. [劳力士绿金迪从120万跌到41万](https://s.weibo.com//weibo?q=%E5%8A%B3%E5%8A%9B%E5%A3%AB%E7%BB%BF%E9%87%91%E8%BF%AA%E4%BB%8E120%E4%B8%87%E8%B7%8C%E5%88%B041%E4%B8%87&t=31&band_rank=26&Refer=top)
1. [外媒评青稚世界第一](https://s.weibo.com//weibo?q=%E5%A4%96%E5%AA%92%E8%AF%84%E9%9D%92%E7%A8%9A%E4%B8%96%E7%95%8C%E7%AC%AC%E4%B8%80&t=31&band_rank=27&Refer=top)
1. [甘比回应参加霍启山娜然婚礼被拦路](https://s.weibo.com//weibo?q=%23%E7%94%98%E6%AF%94%E5%9B%9E%E5%BA%94%E5%8F%82%E5%8A%A0%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E8%A2%AB%E6%8B%A6%E8%B7%AF%23&t=31&band_rank=28&Refer=top)
1. [郭晶晶穿高跟鞋带女儿小跑](https://s.weibo.com//weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E7%A9%BF%E9%AB%98%E8%B7%9F%E9%9E%8B%E5%B8%A6%E5%A5%B3%E5%84%BF%E5%B0%8F%E8%B7%91%23&t=31&band_rank=29&Refer=top)
1. [孙颖莎WTT决赛胜率百分百](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8EWTT%E5%86%B3%E8%B5%9B%E8%83%9C%E7%8E%87%E7%99%BE%E5%88%86%E7%99%BE%23&t=31&band_rank=30&Refer=top)
1. [大便形状改变警惕肠道癌变](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E4%BE%BF%E5%BD%A2%E7%8A%B6%E6%94%B9%E5%8F%98%E8%AD%A6%E6%83%95%E8%82%A0%E9%81%93%E7%99%8C%E5%8F%98%23&t=31&band_rank=31&Refer=top)
1. [奥迪A6L降至26万](https://s.weibo.com//weibo?q=%23%E5%A5%A5%E8%BF%AAA6L%E9%99%8D%E8%87%B326%E4%B8%87%23&t=31&band_rank=32&Refer=top)
1. [青稚PEL第一且唯一二连FMVP](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9APEL%E7%AC%AC%E4%B8%80%E4%B8%94%E5%94%AF%E4%B8%80%E4%BA%8C%E8%BF%9EFMVP%23&t=31&band_rank=33&Refer=top)
1. [魏纪中讣告发布](https://s.weibo.com//weibo?q=%E9%AD%8F%E7%BA%AA%E4%B8%AD%E8%AE%A3%E5%91%8A%E5%8F%91%E5%B8%83&t=31&band_rank=34&Refer=top)
1. [邓亚萍回应孙颖莎4比3王艺迪](https://s.weibo.com//weibo?q=%23%E9%82%93%E4%BA%9A%E8%90%8D%E5%9B%9E%E5%BA%94%E5%AD%99%E9%A2%96%E8%8E%8E4%E6%AF%943%E7%8E%8B%E8%89%BA%E8%BF%AA%23&t=31&band_rank=35&Refer=top)
1. [网传乘风2027确认嘉宾](https://s.weibo.com//weibo?q=%23%E7%BD%91%E4%BC%A0%E4%B9%98%E9%A3%8E2027%E7%A1%AE%E8%AE%A4%E5%98%89%E5%AE%BE%23&t=31&band_rank=36&Refer=top)
1. [孙颖莎总决赛冠军](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%80%BB%E5%86%B3%E8%B5%9B%E5%86%A0%E5%86%9B%23&t=31&band_rank=37&Refer=top)
1. [王一博素颜穿人字拖](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E7%B4%A0%E9%A2%9C%E7%A9%BF%E4%BA%BA%E5%AD%97%E6%8B%96%23&t=31&band_rank=38&Refer=top)
1. [国家队祝贺孙颖莎王艺迪](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E5%AE%B6%E9%98%9F%E7%A5%9D%E8%B4%BA%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E8%89%BA%E8%BF%AA%23&t=31&band_rank=39&Refer=top)
1. [喜人3拿防弹少年团玩梗合适吗](https://s.weibo.com//weibo?q=%23%E5%96%9C%E4%BA%BA3%E6%8B%BF%E9%98%B2%E5%BC%B9%E5%B0%91%E5%B9%B4%E5%9B%A2%E7%8E%A9%E6%A2%97%E5%90%88%E9%80%82%E5%90%97%23&t=31&band_rank=40&Refer=top)
1. [孙颖莎重返女单世界第一](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E9%87%8D%E8%BF%94%E5%A5%B3%E5%8D%95%E4%B8%96%E7%95%8C%E7%AC%AC%E4%B8%80%23&t=31&band_rank=41&Refer=top)
1. [云初令主母把小三嫁了](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E4%B8%BB%E6%AF%8D%E6%8A%8A%E5%B0%8F%E4%B8%89%E5%AB%81%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [网传歌手2027嘉宾关键词](https://s.weibo.com//weibo?q=%23%E7%BD%91%E4%BC%A0%E6%AD%8C%E6%89%8B2027%E5%98%89%E5%AE%BE%E5%85%B3%E9%94%AE%E8%AF%8D%23&t=31&band_rank=43&Refer=top)
1. [24岁小伙存款400万立遗嘱留给母亲](https://s.weibo.com//weibo?q=%2324%E5%B2%81%E5%B0%8F%E4%BC%99%E5%AD%98%E6%AC%BE400%E4%B8%87%E7%AB%8B%E9%81%97%E5%98%B1%E7%95%99%E7%BB%99%E6%AF%8D%E4%BA%B2%23&t=31&band_rank=44&Refer=top)
1. [孙颖莎夺冠](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E5%A4%BA%E5%86%A0&t=31&band_rank=45&Refer=top)
1. [成都AG世界赛第七名收官](https://s.weibo.com//weibo?q=%23%E6%88%90%E9%83%BDAG%E4%B8%96%E7%95%8C%E8%B5%9B%E7%AC%AC%E4%B8%83%E5%90%8D%E6%94%B6%E5%AE%98%23&t=31&band_rank=46&Refer=top)
1. [孙颖莎晋级WTT女单决赛](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E6%99%8B%E7%BA%A7WTT%E5%A5%B3%E5%8D%95%E5%86%B3%E8%B5%9B&t=31&band_rank=47&Refer=top)
1. [女子回国发现鞋底藏寄居蟹上报海关](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%9B%9E%E5%9B%BD%E5%8F%91%E7%8E%B0%E9%9E%8B%E5%BA%95%E8%97%8F%E5%AF%84%E5%B1%85%E8%9F%B9%E4%B8%8A%E6%8A%A5%E6%B5%B7%E5%85%B3%23&t=31&band_rank=48&Refer=top)
1. [詹俊谈阿森纳4比1伯恩茅斯](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E4%BF%8A%E8%B0%88%E9%98%BF%E6%A3%AE%E7%BA%B34%E6%AF%941%E4%BC%AF%E6%81%A9%E8%8C%85%E6%96%AF%23&t=31&band_rank=49&Refer=top)
1. [王一博雪邦12小时赛高温跑29圈](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E9%9B%AA%E9%82%A612%E5%B0%8F%E6%97%B6%E8%B5%9B%E9%AB%98%E6%B8%A9%E8%B7%9129%E5%9C%88%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
