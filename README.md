# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-02 00:08:18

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
<!-- 最后更新时间 Tue Dec 01 2026 12:57:52 GMT+0800 (China Standard Time) -->

1. [日本被美国敲了一笔大竹杠](https://so.toutiao.com/search?keyword=日本被美国敲了一笔大竹杠)
1. [金正恩乘专列离开平壤 启程访问中国](https://so.toutiao.com/search?keyword=金正恩乘专列离开平壤%20启程访问中国)
1. [城市更新锻韧性](https://so.toutiao.com/search?keyword=城市更新锻韧性)
1. [中国留学生将日本女子推下站台撞死](https://so.toutiao.com/search?keyword=中国留学生将日本女子推下站台撞死)
1. [官方通报12名师范生被口头解聘](https://so.toutiao.com/search?keyword=官方通报12名师范生被口头解聘)
1. [金正恩此前六次访华去了哪些地方](https://so.toutiao.com/search?keyword=金正恩此前六次访华去了哪些地方)
1. [黄仁勋被质询](https://so.toutiao.com/search?keyword=黄仁勋被质询)
1. [误入婚宴假装同事随礼的游客发声](https://so.toutiao.com/search?keyword=误入婚宴假装同事随礼的游客发声)
1. [天安门广场挂起中朝两国国旗](https://so.toutiao.com/search?keyword=天安门广场挂起中朝两国国旗)
1. [周鸿祎谈美国封锁中国AI](https://so.toutiao.com/search?keyword=周鸿祎谈美国封锁中国AI)
1. [洗涤剂泡沫越多清洁越好？误区](https://so.toutiao.com/search?keyword=洗涤剂泡沫越多清洁越好？误区)
1. [曝王耀庆已离婚](https://so.toutiao.com/search?keyword=曝王耀庆已离婚)
1. [高市早苗花天价搞妆造挨批](https://so.toutiao.com/search?keyword=高市早苗花天价搞妆造挨批)
1. [比亚迪黑色星期五在德国打响价格战](https://so.toutiao.com/search?keyword=比亚迪黑色星期五在德国打响价格战)
1. [天罡系统01组卫星发射成功](https://so.toutiao.com/search?keyword=天罡系统01组卫星发射成功)
1. [05后女大学生反向代购月入6万多](https://so.toutiao.com/search?keyword=05后女大学生反向代购月入6万多)
1. [大学生扎堆回炉读技校](https://so.toutiao.com/search?keyword=大学生扎堆回炉读技校)
1. [机器人去油田上班了](https://so.toutiao.com/search?keyword=机器人去油田上班了)
1. [这轮大回暖究竟有多罕见](https://so.toutiao.com/search?keyword=这轮大回暖究竟有多罕见)
1. [英伟达GPU现货积压 租金跌超30%](https://so.toutiao.com/search?keyword=英伟达GPU现货积压%20租金跌超30%)
1. [一元人民币上的贵州女子已66岁](https://so.toutiao.com/search?keyword=一元人民币上的贵州女子已66岁)
1. [今起三天重庆局地有降雨](https://so.toutiao.com/search?keyword=今起三天重庆局地有降雨)
1. [李在明重申一个中国原则](https://so.toutiao.com/search?keyword=李在明重申一个中国原则)
1. [泰国最大商业财团继承人身亡 年仅37岁](https://so.toutiao.com/search?keyword=泰国最大商业财团继承人身亡%20年仅37岁)
1. [大众汽车溃败意味着什么](https://so.toutiao.com/search?keyword=大众汽车溃败意味着什么)
1. [普京听到毛主席名言会心一笑](https://so.toutiao.com/search?keyword=普京听到毛主席名言会心一笑)
1. [12月起这些教育新变化将影响你我生活](https://so.toutiao.com/search?keyword=12月起这些教育新变化将影响你我生活)
1. [机器人出口限令哪些公司会受影响](https://so.toutiao.com/search?keyword=机器人出口限令哪些公司会受影响)
1. [中科宇航：力箭一号当前在手订单充足](https://so.toutiao.com/search?keyword=中科宇航：力箭一号当前在手订单充足)
1. [2026珠海航展阵容有多强大](https://so.toutiao.com/search?keyword=2026珠海航展阵容有多强大)
1. [外交部介绍金正恩访华安排](https://so.toutiao.com/search?keyword=外交部介绍金正恩访华安排)
1. [邵永灵：内塔尼亚胡有翻盘机会](https://so.toutiao.com/search?keyword=邵永灵：内塔尼亚胡有翻盘机会)
1. [AI革命何时才会真正爆发](https://so.toutiao.com/search?keyword=AI革命何时才会真正爆发)
1. [小米YU7GT将涨价](https://so.toutiao.com/search?keyword=小米YU7GT将涨价)
1. [台学者打脸沈伯洋放弃高薪回台说法](https://so.toutiao.com/search?keyword=台学者打脸沈伯洋放弃高薪回台说法)
1. [曝杜海涛沈梦辰没办婚礼的原因](https://so.toutiao.com/search?keyword=曝杜海涛沈梦辰没办婚礼的原因)
1. [多地立法明确艾滋病双轨告知制度](https://so.toutiao.com/search?keyword=多地立法明确艾滋病双轨告知制度)
1. [火箭5人上双胜湖人斩获4连胜](https://so.toutiao.com/search?keyword=火箭5人上双胜湖人斩获4连胜)
1. [U17世界杯16强已诞生8席](https://so.toutiao.com/search?keyword=U17世界杯16强已诞生8席)
1. [小米汽车11月交付超5万台](https://so.toutiao.com/search?keyword=小米汽车11月交付超5万台)
1. [至少4名中国选手晋级英锦赛16强](https://so.toutiao.com/search?keyword=至少4名中国选手晋级英锦赛16强)
1. [Anthropic股价5天涨30%背后](https://so.toutiao.com/search?keyword=Anthropic股价5天涨30%背后)
1. [神舟二十三号凯旋为何挑凌晨落地](https://so.toutiao.com/search?keyword=神舟二十三号凯旋为何挑凌晨落地)
1. [硬汉班长见到同年兵潸然泪下](https://so.toutiao.com/search?keyword=硬汉班长见到同年兵潸然泪下)
1. [丁俊晖英锦赛首轮涉险过关](https://so.toutiao.com/search?keyword=丁俊晖英锦赛首轮涉险过关)
1. [雄鹿击败马刺 两队均命中20+三分](https://so.toutiao.com/search?keyword=雄鹿击败马刺%20两队均命中20+三分)
1. [NBA球队实力榜：马刺蝉联榜首](https://so.toutiao.com/search?keyword=NBA球队实力榜：马刺蝉联榜首)
1. [马克龙喊话特朗普不要干涉法总统选举](https://so.toutiao.com/search?keyword=马克龙喊话特朗普不要干涉法总统选举)
1. [台北市长蒋万安选后召开首次市政会议](https://so.toutiao.com/search?keyword=台北市长蒋万安选后召开首次市政会议)
1. [肌肉不光靠练还要靠吃](https://so.toutiao.com/search?keyword=肌肉不光靠练还要靠吃)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 01 2026 09:52:03 GMT+0800 (China Standard Time) -->

1. [巴基斯坦航天员天宫驻留5天](https://www.zhihu.com/search?q=%E5%B7%B4%E5%9F%BA%E6%96%AF%E5%9D%A6%E8%88%AA%E5%A4%A9%E5%91%98%E5%A4%A9%E5%AE%AB%E9%A9%BB%E7%95%995%E5%A4%A9)
1. [张雪给员工买茅台求大客户通道](https://www.zhihu.com/search?q=%E5%BC%A0%E9%9B%AA%E7%BB%99%E5%91%98%E5%B7%A5%E4%B9%B0%E8%8C%85%E5%8F%B0%E6%B1%82%E5%A4%A7%E5%AE%A2%E6%88%B7%E9%80%9A%E9%81%93)
1. [女子救命药被跑腿放电梯遭男子偷走](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E6%95%91%E5%91%BD%E8%8D%AF%E8%A2%AB%E8%B7%91%E8%85%BF%E6%94%BE%E7%94%B5%E6%A2%AF%E9%81%AD%E7%94%B7%E5%AD%90%E5%81%B7%E8%B5%B0)
1. [上海地铁](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E5%9C%B0%E9%93%81)
1. [瑞丽中缅跨国马拉松要求选手戴定位](https://www.zhihu.com/search?q=%E7%91%9E%E4%B8%BD%E4%B8%AD%E7%BC%85%E8%B7%A8%E5%9B%BD%E9%A9%AC%E6%8B%89%E6%9D%BE%E8%A6%81%E6%B1%82%E9%80%89%E6%89%8B%E6%88%B4%E5%AE%9A%E4%BD%8D)
1. [国考多岗位无人报名](https://www.zhihu.com/search?q=%E5%9B%BD%E8%80%83%E5%A4%9A%E5%B2%97%E4%BD%8D%E6%97%A0%E4%BA%BA%E6%8A%A5%E5%90%8D)
1. [国资委要求央企坚决合并内卷板块](https://www.zhihu.com/search?q=%E5%9B%BD%E8%B5%84%E5%A7%94%E8%A6%81%E6%B1%82%E5%A4%AE%E4%BC%81%E5%9D%9A%E5%86%B3%E5%90%88%E5%B9%B6%E5%86%85%E5%8D%B7%E6%9D%BF%E5%9D%97)
1. [女子超40岁被酒店拒绝入住](https://www.zhihu.com/search?q=%E5%A5%B3%E5%AD%90%E8%B6%8540%E5%B2%81%E8%A2%AB%E9%85%92%E5%BA%97%E6%8B%92%E7%BB%9D%E5%85%A5%E4%BD%8F)
1. [冯骥谈后AI时代最重要的问题](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E8%B0%88%E5%90%8EAI%E6%97%B6%E4%BB%A3%E6%9C%80%E9%87%8D%E8%A6%81%E7%9A%84%E9%97%AE%E9%A2%98)
1. [34米人行道绿灯仅12秒致残疾人被撞身亡](https://www.zhihu.com/search?q=34%E7%B1%B3%E4%BA%BA%E8%A1%8C%E9%81%93%E7%BB%BF%E7%81%AF%E4%BB%8512%E7%A7%92%E8%87%B4%E6%AE%8B%E7%96%BE%E4%BA%BA%E8%A2%AB%E6%92%9E%E8%BA%AB%E4%BA%A1)
1. [达特茅斯暂停数学博士招生](https://www.zhihu.com/search?q=%E8%BE%BE%E7%89%B9%E8%8C%85%E6%96%AF%E6%9A%82%E5%81%9C%E6%95%B0%E5%AD%A6%E5%8D%9A%E5%A3%AB%E6%8B%9B%E7%94%9F)
1. [神舟二十三号返回舱成功着陆](https://www.zhihu.com/search?q=%E7%A5%9E%E8%88%9F%E4%BA%8C%E5%8D%81%E4%B8%89%E5%8F%B7%E8%BF%94%E5%9B%9E%E8%88%B1%E6%88%90%E5%8A%9F%E7%9D%80%E9%99%86)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Wed Dec 02 2026 00:08:18 GMT+0800 (China Standard Time) -->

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
<!-- 最后更新时间 Tue Dec 01 2026 10:34:32 GMT+0800 (China Standard Time) -->

1. [形成全社会尊法学法守法用法良好氛围](https://s.weibo.com//weibo?q=%23%E5%BD%A2%E6%88%90%E5%85%A8%E7%A4%BE%E4%BC%9A%E5%B0%8A%E6%B3%95%E5%AD%A6%E6%B3%95%E5%AE%88%E6%B3%95%E7%94%A8%E6%B3%95%E8%89%AF%E5%A5%BD%E6%B0%9B%E5%9B%B4%23&Refer=new_time)
1. [星光大赏 阵容](https://s.weibo.com//weibo?q=%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%20%E9%98%B5%E5%AE%B9&t=31&band_rank=1&Refer=top)
1. [曝追觅业务停摆近两月](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%BF%BD%E8%A7%85%E4%B8%9A%E5%8A%A1%E5%81%9C%E6%91%86%E8%BF%91%E4%B8%A4%E6%9C%88%23&t=31&band_rank=2&Refer=top)
1. [宪法点亮生活](https://s.weibo.com//weibo?q=%23%E5%AE%AA%E6%B3%95%E7%82%B9%E4%BA%AE%E7%94%9F%E6%B4%BB%23&t=31&band_rank=3&Refer=top)
1. [孩子没生殖器涉事医院已成被执行人](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E6%B6%89%E4%BA%8B%E5%8C%BB%E9%99%A2%E5%B7%B2%E6%88%90%E8%A2%AB%E6%89%A7%E8%A1%8C%E4%BA%BA%23&t=31&band_rank=4&Refer=top)
1. [suk道歉](https://s.weibo.com//weibo?q=%23suk%E9%81%93%E6%AD%89%23&t=31&band_rank=5&Refer=top)
1. [白小纯的嘉年华变成了公益基金](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9A%84%E5%98%89%E5%B9%B4%E5%8D%8E%E5%8F%98%E6%88%90%E4%BA%86%E5%85%AC%E7%9B%8A%E5%9F%BA%E9%87%91%23&t=31&band_rank=6&Refer=top)
1. [云初令定档](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%AE%9A%E6%A1%A3%23&t=31&band_rank=7&Refer=top)
1. [AI漫剧裁掉最会用AI的人](https://s.weibo.com//weibo?q=AI%E6%BC%AB%E5%89%A7%E8%A3%81%E6%8E%89%E6%9C%80%E4%BC%9A%E7%94%A8AI%E7%9A%84%E4%BA%BA&t=31&band_rank=8&Refer=top)
1. [迪卡侬回应男女同款不同价](https://s.weibo.com//weibo?q=%23%E8%BF%AA%E5%8D%A1%E4%BE%AC%E5%9B%9E%E5%BA%94%E7%94%B7%E5%A5%B3%E5%90%8C%E6%AC%BE%E4%B8%8D%E5%90%8C%E4%BB%B7%23&t=31&band_rank=9&Refer=top)
1. [张本智和致敬樊振东引国乒机制热议](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C%E8%87%B4%E6%95%AC%E6%A8%8A%E6%8C%AF%E4%B8%9C%E5%BC%95%E5%9B%BD%E4%B9%92%E6%9C%BA%E5%88%B6%E7%83%AD%E8%AE%AE%23&t=31&band_rank=10&Refer=top)
1. [曝姚琛和女友聊天记录](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%A7%9A%E7%90%9B%E5%92%8C%E5%A5%B3%E5%8F%8B%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=11&Refer=top)
1. [曝王耀庆已离婚](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E7%8E%8B%E8%80%80%E5%BA%86%E5%B7%B2%E7%A6%BB%E5%A9%9A%23&t=31&band_rank=12&Refer=top)
1. [孩子没生殖器产检无异常母亲发声](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E6%B2%A1%E7%94%9F%E6%AE%96%E5%99%A8%E4%BA%A7%E6%A3%80%E6%97%A0%E5%BC%82%E5%B8%B8%E6%AF%8D%E4%BA%B2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=13&Refer=top)
1. [小米汽车](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6&t=31&band_rank=14&Refer=top)
1. [上海地铁](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E5%9C%B0%E9%93%81&t=31&band_rank=15&Refer=top)
1. [厉娜的聊天记录](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E7%9A%84%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=16&Refer=top)
1. [于东来酒吧热舞风波澄清](https://s.weibo.com//weibo?q=%E4%BA%8E%E4%B8%9C%E6%9D%A5%E9%85%92%E5%90%A7%E7%83%AD%E8%88%9E%E9%A3%8E%E6%B3%A2%E6%BE%84%E6%B8%85&t=31&band_rank=17&Refer=top)
1. [老战友发文力挺许飞](https://s.weibo.com//weibo?q=%23%E8%80%81%E6%88%98%E5%8F%8B%E5%8F%91%E6%96%87%E5%8A%9B%E6%8C%BA%E8%AE%B8%E9%A3%9E%23&t=31&band_rank=18&Refer=top)
1. [金正恩乘专列离开平壤现场画面](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E4%B9%98%E4%B8%93%E5%88%97%E7%A6%BB%E5%BC%80%E5%B9%B3%E5%A3%A4%E7%8E%B0%E5%9C%BA%E7%94%BB%E9%9D%A2%23&t=31&band_rank=19&Refer=top)
1. [英伟达将在以色列部署超20万颗GPU](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%B0%86%E5%9C%A8%E4%BB%A5%E8%89%B2%E5%88%97%E9%83%A8%E7%BD%B2%E8%B6%8520%E4%B8%87%E9%A2%97GPU%23&t=31&band_rank=20&Refer=top)
1. [iPhone18全球首发9G内存](https://s.weibo.com//weibo?q=iPhone18%E5%85%A8%E7%90%83%E9%A6%96%E5%8F%919G%E5%86%85%E5%AD%98&t=31&band_rank=21&Refer=top)
1. [第一个被AI干掉的竟是演员行业](https://s.weibo.com//weibo?q=%E7%AC%AC%E4%B8%80%E4%B8%AA%E8%A2%ABAI%E5%B9%B2%E6%8E%89%E7%9A%84%E7%AB%9F%E6%98%AF%E6%BC%94%E5%91%98%E8%A1%8C%E4%B8%9A&t=31&band_rank=22&Refer=top)
1. [白小纯回应爱心助学](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%9B%9E%E5%BA%94%E7%88%B1%E5%BF%83%E5%8A%A9%E5%AD%A6%23&t=31&band_rank=23&Refer=top)
1. [猪场夫妇被羁押获国家赔偿41万](https://s.weibo.com//weibo?q=%E7%8C%AA%E5%9C%BA%E5%A4%AB%E5%A6%87%E8%A2%AB%E7%BE%81%E6%8A%BC%E8%8E%B7%E5%9B%BD%E5%AE%B6%E8%B5%94%E5%81%BF41%E4%B8%87&t=31&band_rank=24&Refer=top)
1. [姚琛回应网传恋情](https://s.weibo.com//weibo?q=%23%E5%A7%9A%E7%90%9B%E5%9B%9E%E5%BA%94%E7%BD%91%E4%BC%A0%E6%81%8B%E6%83%85%23&t=31&band_rank=25&Refer=top)
1. [67岁孕妇产女7年后女儿已上小学](https://s.weibo.com//weibo?q=%2367%E5%B2%81%E5%AD%95%E5%A6%87%E4%BA%A7%E5%A5%B37%E5%B9%B4%E5%90%8E%E5%A5%B3%E5%84%BF%E5%B7%B2%E4%B8%8A%E5%B0%8F%E5%AD%A6%23&t=31&band_rank=26&Refer=top)
1. [有点理解演员为啥很容易因戏生情了](https://s.weibo.com//weibo?q=%23%E6%9C%89%E7%82%B9%E7%90%86%E8%A7%A3%E6%BC%94%E5%91%98%E4%B8%BA%E5%95%A5%E5%BE%88%E5%AE%B9%E6%98%93%E5%9B%A0%E6%88%8F%E7%94%9F%E6%83%85%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [hoshi因伤病退役](https://s.weibo.com//weibo?q=%23hoshi%E5%9B%A0%E4%BC%A4%E7%97%85%E9%80%80%E5%BD%B9%23&t=31&band_rank=28&Refer=top)
1. [越来越多人站厉娜了](https://s.weibo.com//weibo?q=%23%E8%B6%8A%E6%9D%A5%E8%B6%8A%E5%A4%9A%E4%BA%BA%E7%AB%99%E5%8E%89%E5%A8%9C%E4%BA%86%23&t=31&band_rank=29&Refer=top)
1. [官方通报12名师范生被口头解聘](https://s.weibo.com//weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A512%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E8%A2%AB%E5%8F%A3%E5%A4%B4%E8%A7%A3%E8%81%98%23&t=31&band_rank=30&Refer=top)
1. [汪海林说黄渤接不到戏也就你们信](https://s.weibo.com//weibo?q=%23%E6%B1%AA%E6%B5%B7%E6%9E%97%E8%AF%B4%E9%BB%84%E6%B8%A4%E6%8E%A5%E4%B8%8D%E5%88%B0%E6%88%8F%E4%B9%9F%E5%B0%B1%E4%BD%A0%E4%BB%AC%E4%BF%A1%23&t=31&band_rank=31&Refer=top)
1. [疑似王耀庆回应离婚传闻](https://s.weibo.com//weibo?q=%23%E7%96%91%E4%BC%BC%E7%8E%8B%E8%80%80%E5%BA%86%E5%9B%9E%E5%BA%94%E7%A6%BB%E5%A9%9A%E4%BC%A0%E9%97%BB%23&t=31&band_rank=32&Refer=top)
1. [林更新持股70却成特别出演](https://s.weibo.com//weibo?q=%E6%9E%97%E6%9B%B4%E6%96%B0%E6%8C%81%E8%82%A170%E5%8D%B4%E6%88%90%E7%89%B9%E5%88%AB%E5%87%BA%E6%BC%94&t=31&band_rank=33&Refer=top)
1. [黄仁勋被质询](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E8%A2%AB%E8%B4%A8%E8%AF%A2%23&t=31&band_rank=34&Refer=top)
1. [12名师范生入职三月等来一句不能聘](https://s.weibo.com//weibo?q=%2312%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E5%85%A5%E8%81%8C%E4%B8%89%E6%9C%88%E7%AD%89%E6%9D%A5%E4%B8%80%E5%8F%A5%E4%B8%8D%E8%83%BD%E8%81%98%23&t=31&band_rank=35&Refer=top)
1. [李靓蕾王力宏育有2女1子](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9D%93%E8%95%BE%E7%8E%8B%E5%8A%9B%E5%AE%8F%E8%82%B2%E6%9C%892%E5%A5%B31%E5%AD%90%23&t=31&band_rank=36&Refer=top)
1. [柳智敏身材舞台造型引热议](https://s.weibo.com//weibo?q=%E6%9F%B3%E6%99%BA%E6%95%8F%E8%BA%AB%E6%9D%90%E8%88%9E%E5%8F%B0%E9%80%A0%E5%9E%8B%E5%BC%95%E7%83%AD%E8%AE%AE&t=31&band_rank=37&Refer=top)
1. [金正恩启程访问中国](https://s.weibo.com//weibo?q=%23%E9%87%91%E6%AD%A3%E6%81%A9%E5%90%AF%E7%A8%8B%E8%AE%BF%E9%97%AE%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=38&Refer=top)
1. [支付宝藏着免费英语启蒙](https://s.weibo.com//weibo?q=%E6%94%AF%E4%BB%98%E5%AE%9D%E8%97%8F%E7%9D%80%E5%85%8D%E8%B4%B9%E8%8B%B1%E8%AF%AD%E5%90%AF%E8%92%99&t=31&band_rank=39&Refer=top)
1. [教育局回应12名师范生被口头解聘](https://s.weibo.com//weibo?q=%23%E6%95%99%E8%82%B2%E5%B1%80%E5%9B%9E%E5%BA%9412%E5%90%8D%E5%B8%88%E8%8C%83%E7%94%9F%E8%A2%AB%E5%8F%A3%E5%A4%B4%E8%A7%A3%E8%81%98%23&t=31&band_rank=40&Refer=top)
1. [谢娜 你们不要再挑拨离间了](https://s.weibo.com//weibo?q=%E8%B0%A2%E5%A8%9C%20%E4%BD%A0%E4%BB%AC%E4%B8%8D%E8%A6%81%E5%86%8D%E6%8C%91%E6%8B%A8%E7%A6%BB%E9%97%B4%E4%BA%86&t=31&band_rank=41&Refer=top)
1. [云初令](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4&t=31&band_rank=42&Refer=top)
1. [赵丽颖复工登央媒封面](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%A4%8D%E5%B7%A5%E7%99%BB%E5%A4%AE%E5%AA%92%E5%B0%81%E9%9D%A2&t=31&band_rank=43&Refer=top)
1. [75岁的天赐爸爸称争取活到110岁](https://s.weibo.com//weibo?q=%2375%E5%B2%81%E7%9A%84%E5%A4%A9%E8%B5%90%E7%88%B8%E7%88%B8%E7%A7%B0%E4%BA%89%E5%8F%96%E6%B4%BB%E5%88%B0110%E5%B2%81%23&t=31&band_rank=44&Refer=top)
1. [追觅MOVA商城停服](https://s.weibo.com//weibo?q=%E8%BF%BD%E8%A7%85MOVA%E5%95%86%E5%9F%8E%E5%81%9C%E6%9C%8D&t=31&band_rank=45&Refer=top)
1. [11月小米汽车交付量](https://s.weibo.com//weibo?q=%2311%E6%9C%88%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A6%E4%BA%A4%E4%BB%98%E9%87%8F%23&t=31&band_rank=46&Refer=top)
1. [王虹菲尔兹奖后再获索菲热尔曼奖](https://s.weibo.com//weibo?q=%E7%8E%8B%E8%99%B9%E8%8F%B2%E5%B0%94%E5%85%B9%E5%A5%96%E5%90%8E%E5%86%8D%E8%8E%B7%E7%B4%A2%E8%8F%B2%E7%83%AD%E5%B0%94%E6%9B%BC%E5%A5%96&t=31&band_rank=47&Refer=top)
1. [王力宏李靓蕾离场方式](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%8A%9B%E5%AE%8F%E6%9D%8E%E9%9D%93%E8%95%BE%E7%A6%BB%E5%9C%BA%E6%96%B9%E5%BC%8F&t=31&band_rank=48&Refer=top)
1. [小米18Fold涨价了](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B318Fold%E6%B6%A8%E4%BB%B7%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [导演说朱瞻基除了成毅还能是谁](https://s.weibo.com//weibo?q=%23%E5%AF%BC%E6%BC%94%E8%AF%B4%E6%9C%B1%E7%9E%BB%E5%9F%BA%E9%99%A4%E4%BA%86%E6%88%90%E6%AF%85%E8%BF%98%E8%83%BD%E6%98%AF%E8%B0%81%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
