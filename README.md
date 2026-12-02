# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-02 21:55:32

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
<!-- 最后更新时间 Wed Dec 02 2026 08:15:10 GMT+0800 (China Standard Time) -->

1. [中国大使分享美国人用三蹦子接娃视频](https://so.toutiao.com/search?keyword=中国大使分享美国人用三蹦子接娃视频)
1. [巴菲特生前承诺捐出99%个人财富](https://so.toutiao.com/search?keyword=巴菲特生前承诺捐出99%个人财富)
1. [“中餐”申遗成功 带你解码中式生活](https://so.toutiao.com/search?keyword=“中餐”申遗成功%20带你解码中式生活)
1. [巴菲特曾被曝48年不喝白开水](https://so.toutiao.com/search?keyword=巴菲特曾被曝48年不喝白开水)
1. [U17国足2-4塞尔维亚止步32强](https://so.toutiao.com/search?keyword=U17国足2-4塞尔维亚止步32强)
1. [中央决定任职 省委书记为何还要选举](https://so.toutiao.com/search?keyword=中央决定任职%20省委书记为何还要选举)
1. [巴菲特11岁买入人生首只股票](https://so.toutiao.com/search?keyword=巴菲特11岁买入人生首只股票)
1. [美股三大指数集体收涨AI概念股走高](https://so.toutiao.com/search?keyword=美股三大指数集体收涨AI概念股走高)
1. [中方驳斥日方改称“南京事件”](https://so.toutiao.com/search?keyword=中方驳斥日方改称“南京事件”)
1. [U17世界杯改为一年一届](https://so.toutiao.com/search?keyword=U17世界杯改为一年一届)
1. [湖南石门桔子含致癌物？假的](https://so.toutiao.com/search?keyword=湖南石门桔子含致癌物？假的)
1. [金正恩：发展朝中关系作为最坚定战略](https://so.toutiao.com/search?keyword=金正恩：发展朝中关系作为最坚定战略)
1. [谢霆锋如何把卖烤肠做成十几亿的生意](https://so.toutiao.com/search?keyword=谢霆锋如何把卖烤肠做成十几亿的生意)
1. [日本被美国敲了一笔大竹杠](https://so.toutiao.com/search?keyword=日本被美国敲了一笔大竹杠)
1. [金正恩访华孩童演唱《北京欢迎你》](https://so.toutiao.com/search?keyword=金正恩访华孩童演唱《北京欢迎你》)
1. [美商务部长不再愿意出席英伟达听证会](https://so.toutiao.com/search?keyword=美商务部长不再愿意出席英伟达听证会)
1. [夫妻先后确诊肠癌 医生这样解释](https://so.toutiao.com/search?keyword=夫妻先后确诊肠癌%20医生这样解释)
1. [金正恩：坚定支持一个中国政策](https://so.toutiao.com/search?keyword=金正恩：坚定支持一个中国政策)
1. [河南99%以上艾滋感染为性传播](https://so.toutiao.com/search?keyword=河南99%以上艾滋感染为性传播)
1. [印度宇航员谈太空雄心](https://so.toutiao.com/search?keyword=印度宇航员谈太空雄心)
1. [业内：A股反弹行情已逐步展开](https://so.toutiao.com/search?keyword=业内：A股反弹行情已逐步展开)
1. [武警一级警士长过孝华深情告别军营](https://so.toutiao.com/search?keyword=武警一级警士长过孝华深情告别军营)
1. [12月的31℃不是“热闹”是信号](https://so.toutiao.com/search?keyword=12月的31℃不是“热闹”是信号)
1. [足坛名宿谈U17国足](https://so.toutiao.com/search?keyword=足坛名宿谈U17国足)
1. [叶寒冰贪2.43亿被判死缓](https://so.toutiao.com/search?keyword=叶寒冰贪2.43亿被判死缓)
1. [中国人能率先治好艾滋病吗](https://so.toutiao.com/search?keyword=中国人能率先治好艾滋病吗)
1. [一个眼神就够王楚钦秒懂孙颖莎](https://so.toutiao.com/search?keyword=一个眼神就够王楚钦秒懂孙颖莎)
1. [亚足联5队世少赛淘汰赛全灭](https://so.toutiao.com/search?keyword=亚足联5队世少赛淘汰赛全灭)
1. [天罡系统与北斗有何不同](https://so.toutiao.com/search?keyword=天罡系统与北斗有何不同)
1. [大量铜板被运往中国只为套利吗](https://so.toutiao.com/search?keyword=大量铜板被运往中国只为套利吗)
1. [电动自行车“远光刺客”成出行隐患](https://so.toutiao.com/search?keyword=电动自行车“远光刺客”成出行隐患)
1. [于东来余承东聚餐](https://so.toutiao.com/search?keyword=于东来余承东聚餐)
1. [詹俊评U17国足：拼劲值得肯定](https://so.toutiao.com/search?keyword=詹俊评U17国足：拼劲值得肯定)
1. [滴滴充电已成为更多车主的首选了吗](https://so.toutiao.com/search?keyword=滴滴充电已成为更多车主的首选了吗)
1. [9岁和16岁孩子相继患上肾衰竭](https://so.toutiao.com/search?keyword=9岁和16岁孩子相继患上肾衰竭)
1. [青年学生每年新发艾滋超3000例](https://so.toutiao.com/search?keyword=青年学生每年新发艾滋超3000例)
1. [中方敦促国际社会为巴以和平采取行动](https://so.toutiao.com/search?keyword=中方敦促国际社会为巴以和平采取行动)
1. [多家槟榔企业因政策不确定性暂停收果](https://so.toutiao.com/search?keyword=多家槟榔企业因政策不确定性暂停收果)
1. [评论员谈某男篮国手现状](https://so.toutiao.com/search?keyword=评论员谈某男篮国手现状)
1. [金店老板：一天300单销量超级无敌好](https://so.toutiao.com/search?keyword=金店老板：一天300单销量超级无敌好)
1. [U17世界杯16强对阵出炉](https://so.toutiao.com/search?keyword=U17世界杯16强对阵出炉)
1. [菲律宾防长叫板总统有何意图](https://so.toutiao.com/search?keyword=菲律宾防长叫板总统有何意图)
1. [男子恋爱被骗还被感染艾滋](https://so.toutiao.com/search?keyword=男子恋爱被骗还被感染艾滋)
1. [退役军人出站后第一时间拥抱妻子](https://so.toutiao.com/search?keyword=退役军人出站后第一时间拥抱妻子)
1. [华为首款鸿蒙台式机开卖](https://so.toutiao.com/search?keyword=华为首款鸿蒙台式机开卖)
1. [英伟达准备把整柜超算塞进火箭上天](https://so.toutiao.com/search?keyword=英伟达准备把整柜超算塞进火箭上天)
1. [评论员：男篮前景没那么暗淡](https://so.toutiao.com/search?keyword=评论员：男篮前景没那么暗淡)
1. [纽约股市三大股指1日显著上涨](https://so.toutiao.com/search?keyword=纽约股市三大股指1日显著上涨)
1. [本周新疆将迎两次降雪天气](https://so.toutiao.com/search?keyword=本周新疆将迎两次降雪天气)
1. [加油站作弊获利超百万仅罚1900元](https://so.toutiao.com/search?keyword=加油站作弊获利超百万仅罚1900元)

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
<!-- 最后更新时间 Wed Dec 02 2026 21:55:32 GMT+0800 (China Standard Time) -->

1. [广电总局部署微短剧专项治理，大幅降低「霸总」「重生」「逆袭」「甜宠」等内容占比，释放了什么信号？](https://www.zhihu.com/question/2111419011351237000)
1. [黄渤称几乎没戏可拍，横店影视剧组供给大幅收缩，内娱演员是否进入失业时代？](https://www.zhihu.com/question/2108890123911943000)
1. [怎么评价印度最穷邦比哈尔邦的议员阿南特.辛格给自己的女儿举办婚礼，超过40万人在婚礼上争夺免费食物?](https://www.zhihu.com/question/2110360942190110000)
1. [如何看待V2EX爆出阿里云官方CLI在服务端返回一段伪装成报错的提示词注入诱导AI上报用户隐私信息？](https://www.zhihu.com/question/2111292153834034000)
1. [DeepSeek 宣称开源生产级昇腾推理代码，官方放出对比图中的「某竞品」可能是谁？](https://www.zhihu.com/question/2111232289988244500)
1. [黄仁勋结束 12 小时闭门质询、否认泄密，特朗普说没问题就让他回去工作，这场调查本质是在争什么？](https://www.zhihu.com/question/2111444233164953600)
1. [西蒙斯走了、芒格走了、巴菲特也走了，这是否意味着一个投资时代的落幕？](https://www.zhihu.com/question/2111375914898385000)
1. [腾讯拟 2027 年起全员默认使用混元大模型，限制外部模型调用，落地有哪些难点？](https://www.zhihu.com/question/2111209674884256800)
1. [中方对法、英、德、意、日、韩等 49 国单方面免签政策，延长至 2028 年年底，如何看待此次延期？](https://www.zhihu.com/question/2111132826389181400)
1. [12月初罕见大回暖，专家却集体预警寒潮风险，该怎么理解这场「反常回暖」的危险信号？](https://www.zhihu.com/question/2111058666912757200)
1. [哈尔滨一初中 2026 级新生仅 3 人，家长不同意买校服，学校取消采购，这种情况以后会成为常态吗？](https://www.zhihu.com/question/2111389656331842300)
1. [如何看待雅迪CEO在武汉送一天外卖跑了15单，自称只是入门感受？评论区里骑手说的建议他真能带回吗？](https://www.zhihu.com/question/2111043884251887600)
1. [如何看待吴艳妮通过拉力学院考核，拿到拉力赛照跨界玩赛车？](https://www.zhihu.com/question/2111356949317022700)
1. [全国电视开机率已跌到 30%，为什么大家宁看手机也不开电视？开机广告该被全面取消吗？](https://www.zhihu.com/question/2110106275241538800)
1. [邓煜称很难再有「纯人」获菲尔兹奖，将全力阻止把一切问题都交给 AI，你怎么看他的观点？](https://www.zhihu.com/question/2111128912541520600)
1. [王力宏李靓蕾为离婚官司时隔3年再赴法院协商，两人不是早就离婚了吗，为什么还在打官司？双方还有哪些问题？](https://www.zhihu.com/question/2110784286467028700)
1. [比亚迪 11 月各品牌销量公布，合计共售出 500170 辆汽车，这是什么水平？](https://www.zhihu.com/question/2111204635960501200)
1. [新华社发文谈「如何更好激活消费主引擎」，释放了哪些信号？](https://www.zhihu.com/question/2111465639437259500)
1. [U17 国足世少赛止步 32 强却获国际足坛认可，这批球员该如何规划后续成长路径？](https://www.zhihu.com/question/2111380820577600300)
1. [篮协辟谣「某球员是教练干儿子」、「球员不愿为国出征」，杨毅回怼「对对对，咱纯粹是菜」，你怎么看？](https://www.zhihu.com/question/2111522769393250800)
1. [怎样看待厉娜口碑反转代言遭反噬，十几家合作品牌评论区被冲，网友称不换人就不买？品牌方该怎样应对？](https://www.zhihu.com/question/2110717644881884400)
1. [转转就「RTX5090 回收报价过低」一事道歉，承诺会全面整改回收业务，能挽回用户信任吗？](https://www.zhihu.com/question/2111126726415800000)
1. [如何评价电影《万箭穿心》里李现饰演的小宝，他为何要将自己的亲生母亲赶出家门，是不是绝情过分了？](https://www.zhihu.com/question/419646528)
1. [英国演员迈克尔·凯恩去世终年 93 岁，你对他的哪部作品印象最深？](https://www.zhihu.com/question/2111313491462199000)
1. [如果你去了乡下，你最想干什么？](https://www.zhihu.com/question/2084693308157313800)
1. [人脉的本质是价值互换，没有筹码的社交还有意义吗？](https://www.zhihu.com/question/2099437552491144000)
1. [如何评价2026年12月米哈游《绝区零》3.4版本卡池，挽昼，知更鸟？](https://www.zhihu.com/question/2111112340506727700)
1. [豆包等 AI 工具进入工作流之后，你的工作发生了哪些真实改变？](https://www.zhihu.com/question/2109244994284536800)
1. [有观点称运动健身并不需要过多意志力，这一说法有科学依据吗？](https://www.zhihu.com/question/2108721442812589600)
1. [有哪些做到「视觉欺骗」的建筑？是怎么做到的？](https://www.zhihu.com/question/62389785)
1. [曝追觅资金货物双缺、业务停摆两月，随后追觅否认传闻并称公司业务稳定，现在其真实的运营情况到底如何？](https://www.zhihu.com/question/2111039937940119800)
1. [车企 11 月交付成绩单出炉，小鹏单月首次突破 6 万台，小米交付超 5 万台，如何评价各家车企表现？](https://www.zhihu.com/question/2111029293514020400)
1. [如何看待DeepSeek 开源生产级昇腾推理代码，称国产算力已能按最高标准提供 AI 推理服务？](https://www.zhihu.com/question/2111195290569131800)
1. [12 月 1 日，朝鲜劳动党总书记、国务委员长金正恩抵达北京，哪些信息值得关注？](https://www.zhihu.com/question/2110676979896809200)
1. [娃哈哈下沙基地停工，全国至少有 6 家工厂暂停生产，反映出怎样的经营状况？企业当前面临哪些经营压力？](https://www.zhihu.com/question/2110852346619982000)
1. [LPL进入大休息时代，曝JackeyLove、Bin、Knight 新赛季休息，会对战队带来哪些影响？](https://www.zhihu.com/question/2110931514984874200)
1. [杨毅透露男篮集训有球员未对抗就称腿疼要走，宁让俱乐部开除也不肯留训，这暴露出哪些问题？](https://www.zhihu.com/question/2111019030500984600)
1. [曝多家槟榔企业暂停原果收购、代加工下料，槟榔行业进入倒计时了吗？](https://www.zhihu.com/question/2111082879308637200)
1. [《西游记》里龙王为何对孙悟空掏心掏肺？好像是全书里唯一对孙悟空好的？](https://www.zhihu.com/question/1973391148606313000)
1. [为什么广西、广东、海南这三地方热衷于吃老鼠肉，老鼠肉真的那么好吃吗？你们吃过吗？还是有其他历史原因？](https://www.zhihu.com/question/2106053849970746000)
1. [长春女子救命药被跑腿放电梯遭人偷走，药物失活后导致其发病，涉事者将面临怎样的法律责任？](https://www.zhihu.com/question/2110797548243744800)
1. [网传《后会友期》文吉儿后续正片将不会出现，会是真的吗？](https://www.zhihu.com/question/2110823351098631000)
1. [贵州「猪屎坪」改名为「珠饰坪」，四川「杀人坳、屙屎梁」等多地也将改名，这背后有哪些考量？你支持改名吗？](https://www.zhihu.com/question/2110781875212109600)
1. [12名师范生通过人才引进入职三个月后被口头解聘，校方有权要求其解约吗？由此产生的损失该由谁承担？](https://www.zhihu.com/question/2111043624532010800)
1. [U17世界杯淘汰赛1/16决赛，中国男足 2-4 塞尔维亚，如何评价本场比赛？](https://www.zhihu.com/question/2111098161812825900)
1. [大家都公认的军队中的“兵王”非常厉害，可是他们为什么不能提干呢？](https://www.zhihu.com/question/2110527487436395000)
1. [董明珠称格力将推奢侈品级空调用满 10 年可原价转卖，这种模式可行吗？](https://www.zhihu.com/question/2109962773912348200)
1. [如何看待 Anthropic 宣布推迟下一代 AI 模型训练至少六周，并呼吁立法限制 RSI 的速度？](https://www.zhihu.com/question/2111025423232586200)
1. [如何看待新能源车的轮胎磨损远超燃油车？](https://www.zhihu.com/question/1941202248358163700)
1. [如何看待「中餐」申遗成功？中餐作为融入一日三餐的饮食文化，其非遗价值体现在哪些方面？](https://www.zhihu.com/question/2111132318865647000)
1. [为什么牛肉片切面会发绿莹莹的光？](https://www.zhihu.com/question/267635280)
1. [你如何看待全球科研城市十强中国占六席，武汉稳居第八，东京、巴黎、芝加哥全部跌出前十？](https://www.zhihu.com/question/2109579163854181400)
1. [Deepseek目前还在用flash/pro做产品后缀，有没有什么更有格调的代号？](https://www.zhihu.com/question/2110864091229188900)
1. [乌克兰语与俄语的距离，相当于哪两种汉语方言的距离？](https://www.zhihu.com/question/570322379)
1. [曝奈雪创始人夫妇因离岸信托个税新规，面临22亿元潜在补税且资产已无法覆盖，公司否认，具体是咋回事？](https://www.zhihu.com/question/2110776703450444500)
1. [孩子低年级时，家长要不要陪着一起学习？](https://www.zhihu.com/question/2084173613771514400)
1. [海外博主将《GTA6》现任编剧与丹·豪瑟对比贬低，这种评价合理吗？](https://www.zhihu.com/question/2107819668228544000)
1. [美国科技巨头高薪争抢电工、管道工，部分岗位薪资达本地分包商的三倍，背后的原因是什么？会带来哪些影响？](https://www.zhihu.com/question/2110837422753674500)
1. [有哪些有趣的地名，背后都藏着什么历史故事？](https://www.zhihu.com/question/592475164)
1. [《影之刃零》中，最令你印象深刻的boss是谁，他有什么故事？](https://www.zhihu.com/question/2098861847906620000)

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
<!-- 最后更新时间 Wed Dec 02 2026 05:32:03 GMT+0800 (China Standard Time) -->

1. [习近平在京同金正恩会谈](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%9C%A8%E4%BA%AC%E5%90%8C%E9%87%91%E6%AD%A3%E6%81%A9%E4%BC%9A%E8%B0%88%23&Refer=new_time)
1. [黄仁勋穿西装打领带抵达美国国会](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A9%BF%E8%A5%BF%E8%A3%85%E6%89%93%E9%A2%86%E5%B8%A6%E6%8A%B5%E8%BE%BE%E7%BE%8E%E5%9B%BD%E5%9B%BD%E4%BC%9A%23&t=31&band_rank=1&Refer=top)
1. [杉杉来了赶上好时候了](https://s.weibo.com//weibo?q=%23%E6%9D%89%E6%9D%89%E6%9D%A5%E4%BA%86%E8%B5%B6%E4%B8%8A%E5%A5%BD%E6%97%B6%E5%80%99%E4%BA%86%23&t=31&band_rank=2&Refer=top)
1. [神23载人飞行任务全回顾](https://s.weibo.com//weibo?q=%23%E7%A5%9E23%E8%BD%BD%E4%BA%BA%E9%A3%9E%E8%A1%8C%E4%BB%BB%E5%8A%A1%E5%85%A8%E5%9B%9E%E9%A1%BE%23&t=31&band_rank=3&Refer=top)
1. [日本推人事件致3.8万人受影响](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E4%BA%8B%E4%BB%B6%E8%87%B43.8%E4%B8%87%E4%BA%BA%E5%8F%97%E5%BD%B1%E5%93%8D%23&t=31&band_rank=4&Refer=top)
1. [哈尔滨一初中2026级新生仅3人](https://s.weibo.com//weibo?q=%23%E5%93%88%E5%B0%94%E6%BB%A8%E4%B8%80%E5%88%9D%E4%B8%AD2026%E7%BA%A7%E6%96%B0%E7%94%9F%E4%BB%853%E4%BA%BA%23&t=31&band_rank=5&Refer=top)
1. [这竟然是赵本山家晚饭吃的菜](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%AB%9F%E7%84%B6%E6%98%AF%E8%B5%B5%E6%9C%AC%E5%B1%B1%E5%AE%B6%E6%99%9A%E9%A5%AD%E5%90%83%E7%9A%84%E8%8F%9C%23&t=31&band_rank=6&Refer=top)
1. [傅如乔退圈](https://s.weibo.com//weibo?q=%23%E5%82%85%E5%A6%82%E4%B9%94%E9%80%80%E5%9C%88%23&t=31&band_rank=7&Refer=top)
1. [厉娜广告文案被指内涵许飞](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E5%B9%BF%E5%91%8A%E6%96%87%E6%A1%88%E8%A2%AB%E6%8C%87%E5%86%85%E6%B6%B5%E8%AE%B8%E9%A3%9E&t=31&band_rank=8&Refer=top)
1. [詹俊谈U17男足2比4塞尔维亚](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E4%BF%8A%E8%B0%88U17%E7%94%B7%E8%B6%B32%E6%AF%944%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%23&t=31&band_rank=9&Refer=top)
1. [U17世界杯中国队无缘16强](https://s.weibo.com//weibo?q=%23U17%E4%B8%96%E7%95%8C%E6%9D%AF%E4%B8%AD%E5%9B%BD%E9%98%9F%E6%97%A0%E7%BC%9816%E5%BC%BA%23&t=31&band_rank=10&Refer=top)
1. [红果](https://s.weibo.com//weibo?q=%E7%BA%A2%E6%9E%9C&t=31&band_rank=11&Refer=top)
1. [24岁女主播遭入室杀害知情人发声](https://s.weibo.com//weibo?q=%2324%E5%B2%81%E5%A5%B3%E4%B8%BB%E6%92%AD%E9%81%AD%E5%85%A5%E5%AE%A4%E6%9D%80%E5%AE%B3%E7%9F%A5%E6%83%85%E4%BA%BA%E5%8F%91%E5%A3%B0%23&t=31&band_rank=12&Refer=top)
1. [U17国足2比4塞尔维亚](https://s.weibo.com//weibo?q=%23U17%E5%9B%BD%E8%B6%B32%E6%AF%944%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%23&t=31&band_rank=13&Refer=top)
1. [U17世界杯亚洲仅日本进16强](https://s.weibo.com//weibo?q=U17%E4%B8%96%E7%95%8C%E6%9D%AF%E4%BA%9A%E6%B4%B2%E4%BB%85%E6%97%A5%E6%9C%AC%E8%BF%9B16%E5%BC%BA&t=31&band_rank=14&Refer=top)
1. [男子突发脑梗自救捡回一命](https://s.weibo.com//weibo?q=%E7%94%B7%E5%AD%90%E7%AA%81%E5%8F%91%E8%84%91%E6%A2%97%E8%87%AA%E6%95%91%E6%8D%A1%E5%9B%9E%E4%B8%80%E5%91%BD&t=31&band_rank=15&Refer=top)
1. [U17国足止步世界杯32强](https://s.weibo.com//weibo?q=%23U17%E5%9B%BD%E8%B6%B3%E6%AD%A2%E6%AD%A5%E4%B8%96%E7%95%8C%E6%9D%AF32%E5%BC%BA%23&t=31&band_rank=16&Refer=top)
1. [日本推人下站台男子称清楚可能致死](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E4%B8%8B%E7%AB%99%E5%8F%B0%E7%94%B7%E5%AD%90%E7%A7%B0%E6%B8%85%E6%A5%9A%E5%8F%AF%E8%83%BD%E8%87%B4%E6%AD%BB%23&t=31&band_rank=17&Refer=top)
1. [转转就5090显卡回收道歉](https://s.weibo.com//weibo?q=%E8%BD%AC%E8%BD%AC%E5%B0%B15090%E6%98%BE%E5%8D%A1%E5%9B%9E%E6%94%B6%E9%81%93%E6%AD%89&t=31&band_rank=18&Refer=top)
1. [万项世界波破门](https://s.weibo.com//weibo?q=%23%E4%B8%87%E9%A1%B9%E4%B8%96%E7%95%8C%E6%B3%A2%E7%A0%B4%E9%97%A8%23&t=31&band_rank=19&Refer=top)
1. [转转](https://s.weibo.com//weibo?q=%E8%BD%AC%E8%BD%AC&t=31&band_rank=20&Refer=top)
1. [原来皮肤好是可以养出来的](https://s.weibo.com//weibo?q=%E5%8E%9F%E6%9D%A5%E7%9A%AE%E8%82%A4%E5%A5%BD%E6%98%AF%E5%8F%AF%E4%BB%A5%E5%85%BB%E5%87%BA%E6%9D%A5%E7%9A%84&t=31&band_rank=21&Refer=top)
1. [u17世界杯](https://s.weibo.com//weibo?q=u17%E4%B8%96%E7%95%8C%E6%9D%AF&t=31&band_rank=22&Refer=top)
1. [贝儿的腿也太细了](https://s.weibo.com//weibo?q=%23%E8%B4%9D%E5%84%BF%E7%9A%84%E8%85%BF%E4%B9%9F%E5%A4%AA%E7%BB%86%E4%BA%86%23&t=31&band_rank=23&Refer=top)
1. [张家齐伞兵连麦差点保密协议出走](https://s.weibo.com//weibo?q=%E5%BC%A0%E5%AE%B6%E9%BD%90%E4%BC%9E%E5%85%B5%E8%BF%9E%E9%BA%A6%E5%B7%AE%E7%82%B9%E4%BF%9D%E5%AF%86%E5%8D%8F%E8%AE%AE%E5%87%BA%E8%B5%B0&t=31&band_rank=24&Refer=top)
1. [方琼说电视台不录新节目了](https://s.weibo.com//weibo?q=%E6%96%B9%E7%90%BC%E8%AF%B4%E7%94%B5%E8%A7%86%E5%8F%B0%E4%B8%8D%E5%BD%95%E6%96%B0%E8%8A%82%E7%9B%AE%E4%BA%86&t=31&band_rank=25&Refer=top)
1. [不会护肤的人天亮了](https://s.weibo.com//weibo?q=%E4%B8%8D%E4%BC%9A%E6%8A%A4%E8%82%A4%E7%9A%84%E4%BA%BA%E5%A4%A9%E4%BA%AE%E4%BA%86&t=31&band_rank=26&Refer=top)
1. [两京十五日打分](https://s.weibo.com//weibo?q=%E4%B8%A4%E4%BA%AC%E5%8D%81%E4%BA%94%E6%97%A5%E6%89%93%E5%88%86&t=31&band_rank=27&Refer=top)
1. [U17国足球员哭了](https://s.weibo.com//weibo?q=%23U17%E5%9B%BD%E8%B6%B3%E7%90%83%E5%91%98%E5%93%AD%E4%BA%86%23&t=31&band_rank=28&Refer=top)
1. [长相思曾连夜开会救杨紫梅林戏](https://s.weibo.com//weibo?q=%23%E9%95%BF%E7%9B%B8%E6%80%9D%E6%9B%BE%E8%BF%9E%E5%A4%9C%E5%BC%80%E4%BC%9A%E6%95%91%E6%9D%A8%E7%B4%AB%E6%A2%85%E6%9E%97%E6%88%8F%23&t=31&band_rank=29&Refer=top)
1. [商家回应狗试穿婴儿衣服后退货](https://s.weibo.com//weibo?q=%23%E5%95%86%E5%AE%B6%E5%9B%9E%E5%BA%94%E7%8B%97%E8%AF%95%E7%A9%BF%E5%A9%B4%E5%84%BF%E8%A1%A3%E6%9C%8D%E5%90%8E%E9%80%80%E8%B4%A7%23&t=31&band_rank=30&Refer=top)
1. [杭州一电车起火193秒发生7次爆炸](https://s.weibo.com//weibo?q=%E6%9D%AD%E5%B7%9E%E4%B8%80%E7%94%B5%E8%BD%A6%E8%B5%B7%E7%81%AB193%E7%A7%92%E5%8F%91%E7%94%9F7%E6%AC%A1%E7%88%86%E7%82%B8&t=31&band_rank=31&Refer=top)
1. [沙溢字体一股老人味](https://s.weibo.com//weibo?q=%23%E6%B2%99%E6%BA%A2%E5%AD%97%E4%BD%93%E4%B8%80%E8%82%A1%E8%80%81%E4%BA%BA%E5%91%B3%23&t=31&band_rank=32&Refer=top)
1. [工作人员解释乳腺彩超为何配备男医生](https://s.weibo.com//weibo?q=%23%E5%B7%A5%E4%BD%9C%E4%BA%BA%E5%91%98%E8%A7%A3%E9%87%8A%E4%B9%B3%E8%85%BA%E5%BD%A9%E8%B6%85%E4%B8%BA%E4%BD%95%E9%85%8D%E5%A4%87%E7%94%B7%E5%8C%BB%E7%94%9F%23&t=31&band_rank=33&Refer=top)
1. [所有人都去看天霸青训和1队对掏](https://s.weibo.com//weibo?q=%23%E6%89%80%E6%9C%89%E4%BA%BA%E9%83%BD%E5%8E%BB%E7%9C%8B%E5%A4%A9%E9%9C%B8%E9%9D%92%E8%AE%AD%E5%92%8C1%E9%98%9F%E5%AF%B9%E6%8E%8F%23&t=31&band_rank=34&Refer=top)
1. [日本推人案受害者家属暂未发声](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E6%8E%A8%E4%BA%BA%E6%A1%88%E5%8F%97%E5%AE%B3%E8%80%85%E5%AE%B6%E5%B1%9E%E6%9A%82%E6%9C%AA%E5%8F%91%E5%A3%B0%23&t=31&band_rank=35&Refer=top)
1. [这个脑梗信号易被当成没睡好](https://s.weibo.com//weibo?q=%23%E8%BF%99%E4%B8%AA%E8%84%91%E6%A2%97%E4%BF%A1%E5%8F%B7%E6%98%93%E8%A2%AB%E5%BD%93%E6%88%90%E6%B2%A1%E7%9D%A1%E5%A5%BD%23&t=31&band_rank=36&Refer=top)
1. [婚礼前一天发现93年新娘是86年的](https://s.weibo.com//weibo?q=%23%E5%A9%9A%E7%A4%BC%E5%89%8D%E4%B8%80%E5%A4%A9%E5%8F%91%E7%8E%B093%E5%B9%B4%E6%96%B0%E5%A8%98%E6%98%AF86%E5%B9%B4%E7%9A%84%23&t=31&band_rank=37&Refer=top)
1. [再离谱的班都有人上](https://s.weibo.com//weibo?q=%E5%86%8D%E7%A6%BB%E8%B0%B1%E7%9A%84%E7%8F%AD%E9%83%BD%E6%9C%89%E4%BA%BA%E4%B8%8A&t=31&band_rank=38&Refer=top)
1. [星光大赏](https://s.weibo.com//weibo?q=%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F&t=31&band_rank=39&Refer=top)
1. [警惕脑梗发生前的5个不典型症状](https://s.weibo.com//weibo?q=%23%E8%AD%A6%E6%83%95%E8%84%91%E6%A2%97%E5%8F%91%E7%94%9F%E5%89%8D%E7%9A%845%E4%B8%AA%E4%B8%8D%E5%85%B8%E5%9E%8B%E7%97%87%E7%8A%B6%23&t=31&band_rank=40&Refer=top)
1. [女儿拒生3胎父亲称晚年没盼头](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%84%BF%E6%8B%92%E7%94%9F3%E8%83%8E%E7%88%B6%E4%BA%B2%E7%A7%B0%E6%99%9A%E5%B9%B4%E6%B2%A1%E7%9B%BC%E5%A4%B4%23&t=31&band_rank=41&Refer=top)
1. [槟榔割脸人俱乐部](https://s.weibo.com//weibo?q=%E6%A7%9F%E6%A6%94%E5%89%B2%E8%84%B8%E4%BA%BA%E4%BF%B1%E4%B9%90%E9%83%A8&t=31&band_rank=42&Refer=top)
1. [U17国足vs塞尔维亚U17](https://s.weibo.com//weibo?q=U17%E5%9B%BD%E8%B6%B3vs%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9AU17&t=31&band_rank=43&Refer=top)
1. [天霸青训](https://s.weibo.com//weibo?q=%E5%A4%A9%E9%9C%B8%E9%9D%92%E8%AE%AD&t=31&band_rank=44&Refer=top)
1. [U17国足 门将](https://s.weibo.com//weibo?q=U17%E5%9B%BD%E8%B6%B3%20%E9%97%A8%E5%B0%86&t=31&band_rank=45&Refer=top)
1. [塞尔维亚U17主帅说中国队实力强劲](https://s.weibo.com//weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9AU17%E4%B8%BB%E5%B8%85%E8%AF%B4%E4%B8%AD%E5%9B%BD%E9%98%9F%E5%AE%9E%E5%8A%9B%E5%BC%BA%E5%8A%B2%23&t=31&band_rank=46&Refer=top)
1. [2026年成都混合团体世界杯](https://s.weibo.com//weibo?q=2026%E5%B9%B4%E6%88%90%E9%83%BD%E6%B7%B7%E5%90%88%E5%9B%A2%E4%BD%93%E4%B8%96%E7%95%8C%E6%9D%AF&t=31&band_rank=47&Refer=top)
1. [青稚淘汰榜第一](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E6%B7%98%E6%B1%B0%E6%A6%9C%E7%AC%AC%E4%B8%80&t=31&band_rank=48&Refer=top)
1. [欧阳娜娜 我爱我的肉肉](https://s.weibo.com//weibo?q=%E6%AC%A7%E9%98%B3%E5%A8%9C%E5%A8%9C%20%E6%88%91%E7%88%B1%E6%88%91%E7%9A%84%E8%82%89%E8%82%89&t=31&band_rank=49&Refer=top)
1. [优衣库婴幼儿衣服拆包不退](https://s.weibo.com//weibo?q=%E4%BC%98%E8%A1%A3%E5%BA%93%E5%A9%B4%E5%B9%BC%E5%84%BF%E8%A1%A3%E6%9C%8D%E6%8B%86%E5%8C%85%E4%B8%8D%E9%80%80&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
