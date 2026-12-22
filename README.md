# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-23 00:49:13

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
<!-- 最后更新时间 Tue Dec 22 2026 17:28:54 GMT+0800 (China Standard Time) -->

1. [银行回应存12万点钞机震落1700元](https://so.toutiao.com/search?keyword=银行回应存12万点钞机震落1700元)
1. [油价将于12月24日24时调整](https://so.toutiao.com/search?keyword=油价将于12月24日24时调整)
1. [“三农”向好传暖意](https://so.toutiao.com/search?keyword=“三农”向好传暖意)
1. [浏阳烟花厂爆炸致38死调查报告公布](https://so.toutiao.com/search?keyword=浏阳烟花厂爆炸致38死调查报告公布)
1. [俄罗斯已邀请泽连斯基赴莫斯科](https://so.toutiao.com/search?keyword=俄罗斯已邀请泽连斯基赴莫斯科)
1. [台南安倍铜像放山上区 刺客也姓山上](https://so.toutiao.com/search?keyword=台南安倍铜像放山上区%20刺客也姓山上)
1. [A股短期方向如何抉择](https://so.toutiao.com/search?keyword=A股短期方向如何抉择)
1. [中方回应美吊销拉美4国9人签证](https://so.toutiao.com/search?keyword=中方回应美吊销拉美4国9人签证)
1. [董路回应黄健翔：欲加之罪何患无辞](https://so.toutiao.com/search?keyword=董路回应黄健翔：欲加之罪何患无辞)
1. [对适当提高养老金该有怎样预期](https://so.toutiao.com/search?keyword=对适当提高养老金该有怎样预期)
1. [国产半导体概念和科创50指数为何跳水](https://so.toutiao.com/search?keyword=国产半导体概念和科创50指数为何跳水)
1. [41名员工替公司背贷5000万](https://so.toutiao.com/search?keyword=41名员工替公司背贷5000万)
1. [李健喊话《再别康桥》作曲者拿版权费](https://so.toutiao.com/search?keyword=李健喊话《再别康桥》作曲者拿版权费)
1. [中国人吃出近2000亿饺子生意](https://so.toutiao.com/search?keyword=中国人吃出近2000亿饺子生意)
1. [冬至四不做五不吃](https://so.toutiao.com/search?keyword=冬至四不做五不吃)
1. [上海乘客称打车难度没有上升](https://so.toutiao.com/search?keyword=上海乘客称打车难度没有上升)
1. [河南造摩托卖到全世界](https://so.toutiao.com/search?keyword=河南造摩托卖到全世界)
1. [冬至为何要像过年一样庆祝](https://so.toutiao.com/search?keyword=冬至为何要像过年一样庆祝)
1. [业内：大盘向下空间不大](https://so.toutiao.com/search?keyword=业内：大盘向下空间不大)
1. [美特斯邦威面临退市危机](https://so.toutiao.com/search?keyword=美特斯邦威面临退市危机)
1. [刘德华梁咏琪牵手合唱《短发》](https://so.toutiao.com/search?keyword=刘德华梁咏琪牵手合唱《短发》)
1. [全国大部地区气温将再度进入偏低状态](https://so.toutiao.com/search?keyword=全国大部地区气温将再度进入偏低状态)
1. [认识9天就订婚的新娘已婚欠债](https://so.toutiao.com/search?keyword=认识9天就订婚的新娘已婚欠债)
1. [伊朗称将报复针对伊朗的暗杀行动](https://so.toutiao.com/search?keyword=伊朗称将报复针对伊朗的暗杀行动)
1. [Anthropic预测：明年实现AI自我改进](https://so.toutiao.com/search?keyword=Anthropic预测：明年实现AI自我改进)
1. [宫百万主人放弃认领连夜回国](https://so.toutiao.com/search?keyword=宫百万主人放弃认领连夜回国)
1. [马光远：中国应下决心提高养老金](https://so.toutiao.com/search?keyword=马光远：中国应下决心提高养老金)
1. [前沿AI开始分级开放赚商单](https://so.toutiao.com/search?keyword=前沿AI开始分级开放赚商单)
1. [日本采购400枚战斧导弹只收到数十枚](https://so.toutiao.com/search?keyword=日本采购400枚战斧导弹只收到数十枚)
1. [沈腾贾玲合体录制王牌](https://so.toutiao.com/search?keyword=沈腾贾玲合体录制王牌)
1. [冬至饺子店排队超11000桌](https://so.toutiao.com/search?keyword=冬至饺子店排队超11000桌)
1. [冬至吃羊肉进补？医生提醒](https://so.toutiao.com/search?keyword=冬至吃羊肉进补？医生提醒)
1. [广东人过冬至有多讲究](https://so.toutiao.com/search?keyword=广东人过冬至有多讲究)
1. [郑州猪蹄饺子馆冬至队伍排到10米开外](https://so.toutiao.com/search?keyword=郑州猪蹄饺子馆冬至队伍排到10米开外)
1. [美国大模型互掐对中国AI有何影响](https://so.toutiao.com/search?keyword=美国大模型互掐对中国AI有何影响)
1. [男子聚一起聊天太冷直接垒煤炭烤火](https://so.toutiao.com/search?keyword=男子聚一起聊天太冷直接垒煤炭烤火)
1. [曝特朗普内阁成员因英伟达事项争执](https://so.toutiao.com/search?keyword=曝特朗普内阁成员因英伟达事项争执)
1. [山东24日夜间至26日将迎新一轮雨雪](https://so.toutiao.com/search?keyword=山东24日夜间至26日将迎新一轮雨雪)
1. [32.42亿元出逃新易盛](https://so.toutiao.com/search?keyword=32.42亿元出逃新易盛)
1. [医生：三层穿衣比穿厚更管用](https://so.toutiao.com/search?keyword=医生：三层穿衣比穿厚更管用)
1. [商务部批美涉芯片出口管制相关法案](https://so.toutiao.com/search?keyword=商务部批美涉芯片出口管制相关法案)
1. [年轻人忙着用AI给互联网翻旧账](https://so.toutiao.com/search?keyword=年轻人忙着用AI给互联网翻旧账)
1. [成都回应市民在河道挖铜钱：请上交](https://so.toutiao.com/search?keyword=成都回应市民在河道挖铜钱：请上交)
1. [欧洲为何要对美隐瞒乌作战情报](https://so.toutiao.com/search?keyword=欧洲为何要对美隐瞒乌作战情报)
1. [你心中封神的饺子馅是哪一款](https://so.toutiao.com/search?keyword=你心中封神的饺子馅是哪一款)
1. [美国会硬推芯片出口管制](https://so.toutiao.com/search?keyword=美国会硬推芯片出口管制)
1. [中方回应对中日经济交流合作有何期待](https://so.toutiao.com/search?keyword=中方回应对中日经济交流合作有何期待)
1. [医生提醒乱穿弹力袜可能加重病情](https://so.toutiao.com/search?keyword=医生提醒乱穿弹力袜可能加重病情)
1. [冬至中国最北和最南的白天长度差多少](https://so.toutiao.com/search?keyword=冬至中国最北和最南的白天长度差多少)
1. [媒体评河滩寻宝：文物上交是法律规定](https://so.toutiao.com/search?keyword=媒体评河滩寻宝：文物上交是法律规定)
1. [张雪峰安葬地为何选浙江安吉](https://so.toutiao.com/search?keyword=张雪峰安葬地为何选浙江安吉)
1. [冬管农事正当时 特色产业助增收](https://so.toutiao.com/search?keyword=冬管农事正当时%20特色产业助增收)
1. [武契奇回应塞尔维亚前总理被捕](https://so.toutiao.com/search?keyword=武契奇回应塞尔维亚前总理被捕)
1. [甲亢哥取消东京直播后发中国行内容](https://so.toutiao.com/search?keyword=甲亢哥取消东京直播后发中国行内容)
1. [920万美国儿童已收到SpaceX股票](https://so.toutiao.com/search?keyword=920万美国儿童已收到SpaceX股票)
1. [为何说冬至大如年](https://so.toutiao.com/search?keyword=为何说冬至大如年)
1. [毛宁向世界分享AI复原后的圆明园](https://so.toutiao.com/search?keyword=毛宁向世界分享AI复原后的圆明园)
1. [中方将全力支持联合国代理秘书长](https://so.toutiao.com/search?keyword=中方将全力支持联合国代理秘书长)
1. [今日冬至](https://so.toutiao.com/search?keyword=今日冬至)
1. [“80后死亡超千万”数据不实](https://so.toutiao.com/search?keyword=“80后死亡超千万”数据不实)
1. [黄仁勋年终信：英伟达将走向太空计算](https://so.toutiao.com/search?keyword=黄仁勋年终信：英伟达将走向太空计算)
1. [护航辨谣止暴](https://so.toutiao.com/search?keyword=护航辨谣止暴)
1. [冬至后白天变长为何还会更冷](https://so.toutiao.com/search?keyword=冬至后白天变长为何还会更冷)
1. [台南竟给安倍晋三立铜像](https://so.toutiao.com/search?keyword=台南竟给安倍晋三立铜像)
1. [敬一丹丈夫发长文怀念亡妻](https://so.toutiao.com/search?keyword=敬一丹丈夫发长文怀念亡妻)
1. [黄金可以抄底了吗](https://so.toutiao.com/search?keyword=黄金可以抄底了吗)
1. [耐克与杜兰特解约](https://so.toutiao.com/search?keyword=耐克与杜兰特解约)
1. [关晓彤棕色皮衣造型太飒了](https://so.toutiao.com/search?keyword=关晓彤棕色皮衣造型太飒了)
1. [近期低温雨雪天气为近两年来最强](https://so.toutiao.com/search?keyword=近期低温雨雪天气为近两年来最强)
1. [波拉德被推荐任联合国代理秘书长](https://so.toutiao.com/search?keyword=波拉德被推荐任联合国代理秘书长)
1. [女儿悼念张雪峰：再也不能见面了吗](https://so.toutiao.com/search?keyword=女儿悼念张雪峰：再也不能见面了吗)
1. [冬至吃饺子还是汤圆](https://so.toutiao.com/search?keyword=冬至吃饺子还是汤圆)
1. [贾玲回归录制王牌对王牌](https://so.toutiao.com/search?keyword=贾玲回归录制王牌对王牌)
1. [易炼红被双开：贪婪无度](https://so.toutiao.com/search?keyword=易炼红被双开：贪婪无度)
1. [冬至有哪些冷知识](https://so.toutiao.com/search?keyword=冬至有哪些冷知识)
1. [冬至为什么要祭孟子](https://so.toutiao.com/search?keyword=冬至为什么要祭孟子)
1. [当漫天烟花遇上极北篝火](https://so.toutiao.com/search?keyword=当漫天烟花遇上极北篝火)
1. [观影暂停影院全场寻找脚臭味来源](https://so.toutiao.com/search?keyword=观影暂停影院全场寻找脚臭味来源)
1. [冬至养生关键是什么](https://so.toutiao.com/search?keyword=冬至养生关键是什么)
1. [专家：2027年普通人可能没那么卷了](https://so.toutiao.com/search?keyword=专家：2027年普通人可能没那么卷了)
1. [DeepSeek将首次向普通用户收费](https://so.toutiao.com/search?keyword=DeepSeek将首次向普通用户收费)
1. [东京房价崩了](https://so.toutiao.com/search?keyword=东京房价崩了)
1. [冬天科学晒太阳对血管有益](https://so.toutiao.com/search?keyword=冬天科学晒太阳对血管有益)
1. [美芯片禁令气势汹汹 中国为何淡定](https://so.toutiao.com/search?keyword=美芯片禁令气势汹汹%20中国为何淡定)
1. [俄称英法正准备迈向对俄战争](https://so.toutiao.com/search?keyword=俄称英法正准备迈向对俄战争)
1. [曝宝马5系国补后裸车22.98万](https://so.toutiao.com/search?keyword=曝宝马5系国补后裸车22.98万)
1. [网友剪星舰16次发射点火瞬间视频](https://so.toutiao.com/search?keyword=网友剪星舰16次发射点火瞬间视频)
1. [投资人：2027年AI将10倍速爆发](https://so.toutiao.com/search?keyword=投资人：2027年AI将10倍速爆发)
1. [王树国校长谈张雪：隐形知识很重要](https://so.toutiao.com/search?keyword=王树国校长谈张雪：隐形知识很重要)
1. [俄军新导弹将钢混桥梁炸出2.5米大洞](https://so.toutiao.com/search?keyword=俄军新导弹将钢混桥梁炸出2.5米大洞)
1. [美国第一夫人怒斥议员：请你自重](https://so.toutiao.com/search?keyword=美国第一夫人怒斥议员：请你自重)
1. [在千年文物里读懂千年中国](https://so.toutiao.com/search?keyword=在千年文物里读懂千年中国)
1. [花3万多装的楼梯像满地掉头发](https://so.toutiao.com/search?keyword=花3万多装的楼梯像满地掉头发)
1. [南方大雪的水汽从哪来](https://so.toutiao.com/search?keyword=南方大雪的水汽从哪来)
1. [全球无人机袭击一年猛增八成](https://so.toutiao.com/search?keyword=全球无人机袭击一年猛增八成)
1. [王楚钦：梦想要亲自上路](https://so.toutiao.com/search?keyword=王楚钦：梦想要亲自上路)
1. [网友在新疆偶遇绝美雾凇](https://so.toutiao.com/search?keyword=网友在新疆偶遇绝美雾凇)
1. [特朗普涉台芯片言论引发不同解读](https://so.toutiao.com/search?keyword=特朗普涉台芯片言论引发不同解读)
1. [桑托斯官宣与34岁内马尔完成续约](https://so.toutiao.com/search?keyword=桑托斯官宣与34岁内马尔完成续约)
1. [塞尔维亚前总理武切维奇被捕](https://so.toutiao.com/search?keyword=塞尔维亚前总理武切维奇被捕)
1. [上海出租车司机称流水翻倍](https://so.toutiao.com/search?keyword=上海出租车司机称流水翻倍)
1. [马光远：降息不能再等了](https://so.toutiao.com/search?keyword=马光远：降息不能再等了)
1. [中国篮协2人被查](https://so.toutiao.com/search?keyword=中国篮协2人被查)
1. [贾玲低调现身上海机场](https://so.toutiao.com/search?keyword=贾玲低调现身上海机场)
1. [专家：降息是稳楼市股市最大公约数](https://so.toutiao.com/search?keyword=专家：降息是稳楼市股市最大公约数)
1. [专家：冬至养生不等于大吃大喝](https://so.toutiao.com/search?keyword=专家：冬至养生不等于大吃大喝)
1. [金价会重演2015年历史吗](https://so.toutiao.com/search?keyword=金价会重演2015年历史吗)
1. [便宜猪肉还能吃多久](https://so.toutiao.com/search?keyword=便宜猪肉还能吃多久)
1. [上海清退几万辆网约车？官方回应](https://so.toutiao.com/search?keyword=上海清退几万辆网约车？官方回应)
1. [冬至大如年人间小团圆](https://so.toutiao.com/search?keyword=冬至大如年人间小团圆)
1. [最爱发钱老板回应辞退嫌母丑员工](https://so.toutiao.com/search?keyword=最爱发钱老板回应辞退嫌母丑员工)
1. [华侨城原“一二把手”同日被通报处理](https://so.toutiao.com/search?keyword=华侨城原“一二把手”同日被通报处理)
1. [沈腾孙红雷于和伟退场偷感好重](https://so.toutiao.com/search?keyword=沈腾孙红雷于和伟退场偷感好重)
1. [徐志胜领奖特意感谢孟子义孙千](https://so.toutiao.com/search?keyword=徐志胜领奖特意感谢孟子义孙千)
1. [人民日报谈濒死猪肉事件](https://so.toutiao.com/search?keyword=人民日报谈濒死猪肉事件)
1. [冬至为什么要吃饺子](https://so.toutiao.com/search?keyword=冬至为什么要吃饺子)
1. [希拉里为何示警以色列](https://so.toutiao.com/search?keyword=希拉里为何示警以色列)
1. [邱震海：美国决定不了中国买不买芯片](https://so.toutiao.com/search?keyword=邱震海：美国决定不了中国买不买芯片)
1. [特朗普提中国台湾折射美涉台政策转向](https://so.toutiao.com/search?keyword=特朗普提中国台湾折射美涉台政策转向)
1. [河南矿山用现金发奖金是为了避税吗](https://so.toutiao.com/search?keyword=河南矿山用现金发奖金是为了避税吗)
1. [日本关西财界为何顶着压力访华](https://so.toutiao.com/search?keyword=日本关西财界为何顶着压力访华)
1. [今年冬至这样养护](https://so.toutiao.com/search?keyword=今年冬至这样养护)
1. [博主：全球加息潮已经杀到](https://so.toutiao.com/search?keyword=博主：全球加息潮已经杀到)
1. [媒体：让养老保险成为一张足信契约](https://so.toutiao.com/search?keyword=媒体：让养老保险成为一张足信契约)
1. [邵永灵：马科斯的清算一环套一环](https://so.toutiao.com/search?keyword=邵永灵：马科斯的清算一环套一环)
1. [华侨城集团原董事长段先念被开除党籍](https://so.toutiao.com/search?keyword=华侨城集团原董事长段先念被开除党籍)
1. [广州大降温地铁安检员只穿衬衫](https://so.toutiao.com/search?keyword=广州大降温地铁安检员只穿衬衫)
1. [罗家英肌肉流失双脚站不稳](https://so.toutiao.com/search?keyword=罗家英肌肉流失双脚站不稳)
1. [日本拿5660亿日元援乌引不满](https://so.toutiao.com/search?keyword=日本拿5660亿日元援乌引不满)
1. [专家：日右翼势力正提升军事打击能力](https://so.toutiao.com/search?keyword=专家：日右翼势力正提升军事打击能力)
1. [OpenAI推出Voyager计划](https://so.toutiao.com/search?keyword=OpenAI推出Voyager计划)
1. [评论员批“台独”势力分裂台湾社会](https://so.toutiao.com/search?keyword=评论员批“台独”势力分裂台湾社会)
1. [胡连馨回应星光大赏座位争议](https://so.toutiao.com/search?keyword=胡连馨回应星光大赏座位争议)
1. [冬至起为啥“一天长一线”](https://so.toutiao.com/search?keyword=冬至起为啥“一天长一线”)
1. [乌指挥官为何说别指望回归正常生活](https://so.toutiao.com/search?keyword=乌指挥官为何说别指望回归正常生活)
1. [顾客就餐时老板用同款勺子喂狗](https://so.toutiao.com/search?keyword=顾客就餐时老板用同款勺子喂狗)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 22 2026 19:27:37 GMT+0800 (China Standard Time) -->

1. [OpenAI发布GPT-Ada模型](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-Ada%E6%A8%A1%E5%9E%8B)
1. [宫百万饲主已弃虎回国](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E9%A5%B2%E4%B8%BB%E5%B7%B2%E5%BC%83%E8%99%8E%E5%9B%9E%E5%9B%BD)
1. [女童误饮饮料瓶装工业液体身亡](https://www.zhihu.com/search?q=%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E9%A5%AE%E6%96%99%E7%93%B6%E8%A3%85%E5%B7%A5%E4%B8%9A%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1)
1. [京东决定向追觅科技注资](https://www.zhihu.com/search?q=%E4%BA%AC%E4%B8%9C%E5%86%B3%E5%AE%9A%E5%90%91%E8%BF%BD%E8%A7%85%E7%A7%91%E6%8A%80%E6%B3%A8%E8%B5%84)
1. [曝宫百万一案已被乌警方刑事立案](https://www.zhihu.com/search?q=%E6%9B%9D%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%80%E6%A1%88%E5%B7%B2%E8%A2%AB%E4%B9%8C%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88)
1. [2026 个人年度报告](https://www.zhihu.com/search?q=2026%20%E4%B8%AA%E4%BA%BA%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A)
1. [上海统一监管出租车网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E7%BB%9F%E4%B8%80%E7%9B%91%E7%AE%A1%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [日本东京房价大崩盘](https://www.zhihu.com/search?q=%E6%97%A5%E6%9C%AC%E4%B8%9C%E4%BA%AC%E6%88%BF%E4%BB%B7%E5%A4%A7%E5%B4%A9%E7%9B%98)
1. [DeepSeek将向普通用户开放付费](https://www.zhihu.com/search?q=DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E5%BC%80%E6%94%BE%E4%BB%98%E8%B4%B9)
1. [浏阳烟花厂爆炸致38死调查报告公布](https://www.zhihu.com/search?q=%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B8%E8%87%B438%E6%AD%BB%E8%B0%83%E6%9F%A5%E6%8A%A5%E5%91%8A%E5%85%AC%E5%B8%83)
1. [宫百万主人否认畏罪潜逃](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%90%A6%E8%AE%A4%E7%95%8F%E7%BD%AA%E6%BD%9C%E9%80%83)
1. [Claude 5.6系列模型发布](https://www.zhihu.com/search?q=Claude%205.6%E7%B3%BB%E5%88%97%E6%A8%A1%E5%9E%8B%E5%8F%91%E5%B8%83)
1. [星舰第 16 次发射助推器回收成功](https://www.zhihu.com/search?q=%E6%98%9F%E8%88%B0%E7%AC%AC%2016%20%E6%AC%A1%E5%8F%91%E5%B0%84%E5%8A%A9%E6%8E%A8%E5%99%A8%E5%9B%9E%E6%94%B6%E6%88%90%E5%8A%9F)
1. [耐克终止与杜兰特合作](https://www.zhihu.com/search?q=%E8%80%90%E5%85%8B%E7%BB%88%E6%AD%A2%E4%B8%8E%E6%9D%9C%E5%85%B0%E7%89%B9%E5%90%88%E4%BD%9C)
1. [濒死病猪事件60人被采取刑事强制措施](https://www.zhihu.com/search?q=%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B660%E4%BA%BA%E8%A2%AB%E9%87%87%E5%8F%96%E5%88%91%E4%BA%8B%E5%BC%BA%E5%88%B6%E6%8E%AA%E6%96%BD)
1. [尊界V800事件调查结果发布](https://www.zhihu.com/search?q=%E5%B0%8A%E7%95%8CV800%E4%BA%8B%E4%BB%B6%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%8F%91%E5%B8%83)
1. [OpenAI内部AI给自己办婚礼训练女儿](https://www.zhihu.com/search?q=OpenAI%E5%86%85%E9%83%A8AI%E7%BB%99%E8%87%AA%E5%B7%B1%E5%8A%9E%E5%A9%9A%E7%A4%BC%E8%AE%AD%E7%BB%83%E5%A5%B3%E5%84%BF)
1. [警方通报西安赛格商场坠亡事件](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6)
1. [OpenAI宣称攻克BSD猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8BBSD%E7%8C%9C%E6%83%B3)
1. [上海交通委回应清退几万辆网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E4%BA%A4%E9%80%9A%E5%A7%94%E5%9B%9E%E5%BA%94%E6%B8%85%E9%80%80%E5%87%A0%E4%B8%87%E8%BE%86%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [四部门就病猪一事约谈哈尔滨政府负责人](https://www.zhihu.com/search?q=%E5%9B%9B%E9%83%A8%E9%97%A8%E5%B0%B1%E7%97%85%E7%8C%AA%E4%B8%80%E4%BA%8B%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E8%B4%9F%E8%B4%A3%E4%BA%BA)
1. [多位头部吃播网红遭禁言](https://www.zhihu.com/search?q=%E5%A4%9A%E4%BD%8D%E5%A4%B4%E9%83%A8%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%81%AD%E7%A6%81%E8%A8%80)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Wed Dec 23 2026 00:49:13 GMT+0800 (China Standard Time) -->

1. [中国「大睡理论」走红海外科技圈，从投资自己的角度看，这个理论靠谱吗？](https://www.zhihu.com/question/2118650321845219300)
1. [京东集团决定向追觅科技注资，如何看待双方的合作？京东入局能解决追觅面临的问题吗？](https://www.zhihu.com/question/2118691188056384000)
1. [沈阳一影院飘出史诗级脚臭味，电影一度中场暂停全场寻大臭脚，脚臭真能这么严重吗？有没有可能是其他异味？](https://www.zhihu.com/question/2118725537506125000)
1. [浏阳一烟花厂爆炸致38人死事故调查报告公布，事故直接原因系作业人员违章操作，哪些信息值得关注？](https://www.zhihu.com/question/2118754013613253600)
1. [西安庞大乐欣集团41名员工替公司贷款5000万，公司负责人失联后，员工被银行追债，这些债务该如何处理？](https://www.zhihu.com/question/2118660103784158000)
1. [如何看待比亚迪「西安号」4472台新车运抵西班牙港口，卸货6天后遭遇风暴海浪侵袭起火受损严重？](https://www.zhihu.com/question/2118424947232093700)
1. [深圳一公立学校被曝要求教师统一着装、强制指定发型，不达标将通报，如何平衡校方管理与教师权益？](https://www.zhihu.com/question/2118637055458678000)
1. [为什么印度小吃摊的卫生看起来那么糟，很多国人去吃了闹肚子，可是印度人却不受影响？](https://www.zhihu.com/question/2060535612919363300)
1. [周雨在全锦赛中多次摔拍，被乒协以违反赛风赛纪处罚禁赛一年，对此你怎么看，量刑是否过于严厉？](https://www.zhihu.com/question/2118759437334795500)
1. [你为什么喜欢一代蜘蛛侠（托比马奎尔）?](https://www.zhihu.com/question/339405615)
1. [如何看待许昕在直播中要找官方封网友号，并表示「被普通老百姓这么贬低」「上海队有几个成绩比我好的」？](https://www.zhihu.com/question/2118675376893456400)
1. [曝一汽车品牌方向盘加热功能仅提供两次试用机会，永久使用需要额外付费，是真的吗？这合理吗？](https://www.zhihu.com/question/2118421792759079700)
1. [内塔尼亚胡呼吁推翻以色列新政府，特拉维夫再爆反政府示威活动，以色列政局可能如何变动？](https://www.zhihu.com/question/2118284675613587200)
1. [博客园因滥发 170 万篇 AI 生成 GEO 软文被罚 100 万，这类信息污染该如何治理？](https://www.zhihu.com/question/2117893601418125600)
1. [如何看待广东女孩黄嫒嫒上岸五线城市黑龙江鹤岗气象台工作？](https://www.zhihu.com/question/2118478785238648600)
1. [美国MATCH法案对中芯国际的国内市场与产线稳定运行会构成什么实际影响？](https://www.zhihu.com/question/2115228937928308000)
1. [女子租房要求必须安静，入住第二天被鸟吵醒，起诉中介要求赔偿被法院驳回，如何从法律角度解读？](https://www.zhihu.com/question/2118403106509738500)
1. [苹果Vision Pro多个门店几个月卖不出一台，美国99%门店已无法到店取货，如何评价这一战略收缩？](https://www.zhihu.com/question/2116839731929665500)
1. [在 2026年 12 月底，选codex+ds flash 还是 dsh + ds flash？](https://www.zhihu.com/question/2117668594603578600)
1. [《复仇者联盟 5：毁灭之日》几乎看不到普通平民，超级英雄的行动逻辑该怎么自洽？](https://www.zhihu.com/question/2117934553373356000)
1. [发现没，今年的车企越来越少提智驾问题了，是什么原因呢？](https://www.zhihu.com/question/2076444880646289200)
1. [国宴为什么不能吃汤面？](https://www.zhihu.com/question/2039258144304583400)
1. [装机确定要 32GB 内存，为以后升级到 64GB 留余地，该选单条 32GB 还是两条 16GB？](https://www.zhihu.com/question/2117783084733153500)
1. [天气不好，就不想上班，你会这样吗？](https://www.zhihu.com/question/2117181991166678000)
1. [历史上有哪些以才华闻名，实际上却是运动高手的人物？](https://www.zhihu.com/question/2118373915290624000)
1. [考完试后，你最想做的第一件事是什么？](https://www.zhihu.com/question/2113317899406406000)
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
<!-- 最后更新时间 Wed Dec 23 2026 00:58:50 GMT+0800 (China Standard Time) -->

1. [甘肃会宁抗震救灾取得阶段性成效](https://s.weibo.com//weibo?q=%23%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E6%8A%97%E9%9C%87%E6%95%91%E7%81%BE%E5%8F%96%E5%BE%97%E9%98%B6%E6%AE%B5%E6%80%A7%E6%88%90%E6%95%88%23&Refer=new_time)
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
1. [李乃文在暗示谁](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23&t=31&band_rank=15&Refer=top)
1. [多地医保缴费年限延至男30女25](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%9C%B0%E5%8C%BB%E4%BF%9D%E7%BC%B4%E8%B4%B9%E5%B9%B4%E9%99%90%E5%BB%B6%E8%87%B3%E7%94%B730%E5%A5%B325&t=31&band_rank=16&Refer=top)
1. [张昊玥辟谣活杀鳄鱼](https://s.weibo.com//weibo?q=%E5%BC%A0%E6%98%8A%E7%8E%A5%E8%BE%9F%E8%B0%A3%E6%B4%BB%E6%9D%80%E9%B3%84%E9%B1%BC&t=31&band_rank=17&Refer=top)
1. [卢昱晓说拍完轧戏不减肥就会没工作](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E6%98%B1%E6%99%93%E8%AF%B4%E6%8B%8D%E5%AE%8C%E8%BD%A7%E6%88%8F%E4%B8%8D%E5%87%8F%E8%82%A5%E5%B0%B1%E4%BC%9A%E6%B2%A1%E5%B7%A5%E4%BD%9C%23&t=31&band_rank=18&Refer=top)
1. [需要多少出租车由市场说了算](https://s.weibo.com//weibo?q=%23%E9%9C%80%E8%A6%81%E5%A4%9A%E5%B0%91%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%94%B1%E5%B8%82%E5%9C%BA%E8%AF%B4%E4%BA%86%E7%AE%97%23&t=31&band_rank=19&Refer=top)
1. [你的工作被AI烤到几分熟了](https://s.weibo.com//weibo?q=%E4%BD%A0%E7%9A%84%E5%B7%A5%E4%BD%9C%E8%A2%ABAI%E7%83%A4%E5%88%B0%E5%87%A0%E5%88%86%E7%86%9F%E4%BA%86&t=31&band_rank=20&Refer=top)
1. [张凌赫外网断层](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E5%A4%96%E7%BD%91%E6%96%AD%E5%B1%82%23&t=31&band_rank=21&Refer=top)
1. [张昊玥直播砍鳄鱼](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%98%8A%E7%8E%A5%E7%9B%B4%E6%92%AD%E7%A0%8D%E9%B3%84%E9%B1%BC%23&t=31&band_rank=22&Refer=top)
1. [文王](https://s.weibo.com//weibo?q=%E6%96%87%E7%8E%8B&t=31&band_rank=23&Refer=top)
1. [麦当劳8年前卖大陆业务又买回](https://s.weibo.com//weibo?q=%E9%BA%A6%E5%BD%93%E5%8A%B38%E5%B9%B4%E5%89%8D%E5%8D%96%E5%A4%A7%E9%99%86%E4%B8%9A%E5%8A%A1%E5%8F%88%E4%B9%B0%E5%9B%9E&t=31&band_rank=24&Refer=top)
1. [张萌青稚王子璇初次见面合照](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E9%9D%92%E7%A8%9A%E7%8E%8B%E5%AD%90%E7%92%87%E5%88%9D%E6%AC%A1%E8%A7%81%E9%9D%A2%E5%90%88%E7%85%A7%23&t=31&band_rank=25&Refer=top)
1. [赵丽颖谭松韵同框](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%B0%AD%E6%9D%BE%E9%9F%B5%E5%90%8C%E6%A1%86%23&t=31&band_rank=26&Refer=top)
1. [小公司老板能抠门到什么地步](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%85%AC%E5%8F%B8%E8%80%81%E6%9D%BF%E8%83%BD%E6%8A%A0%E9%97%A8%E5%88%B0%E4%BB%80%E4%B9%88%E5%9C%B0%E6%AD%A5&t=31&band_rank=27&Refer=top)
1. [许飞看厉娜的眼神都变了](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E7%9C%8B%E5%8E%89%E5%A8%9C%E7%9A%84%E7%9C%BC%E7%A5%9E%E9%83%BD%E5%8F%98%E4%BA%86%23&t=31&band_rank=28&Refer=top)
1. [羊年纪念币](https://s.weibo.com//weibo?q=%E7%BE%8A%E5%B9%B4%E7%BA%AA%E5%BF%B5%E5%B8%81&t=31&band_rank=29&Refer=top)
1. [浏阳烟花厂爆炸73名公职人员被问责](https://s.weibo.com//weibo?q=%23%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B873%E5%90%8D%E5%85%AC%E8%81%8C%E4%BA%BA%E5%91%98%E8%A2%AB%E9%97%AE%E8%B4%A3%23&t=31&band_rank=30&Refer=top)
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
