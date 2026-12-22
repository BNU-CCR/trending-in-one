# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-22 16:57:20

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
<!-- 最后更新时间 Tue Dec 22 2026 09:49:22 GMT+0800 (China Standard Time) -->

1. [冬至四不做五不吃](https://so.toutiao.com/search?keyword=冬至四不做五不吃)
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
<!-- 最后更新时间 Tue Dec 22 2026 11:52:55 GMT+0800 (China Standard Time) -->

1. [宫百万饲主已弃虎回国](https://www.zhihu.com/search?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E9%A5%B2%E4%B8%BB%E5%B7%B2%E5%BC%83%E8%99%8E%E5%9B%9E%E5%9B%BD)
1. [星舰第 16 次发射助推器回收成功](https://www.zhihu.com/search?q=%E6%98%9F%E8%88%B0%E7%AC%AC%2016%20%E6%AC%A1%E5%8F%91%E5%B0%84%E5%8A%A9%E6%8E%A8%E5%99%A8%E5%9B%9E%E6%94%B6%E6%88%90%E5%8A%9F)
1. [曝宫百万一案已被乌警方刑事立案](https://www.zhihu.com/search?q=%E6%9B%9D%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%80%E6%A1%88%E5%B7%B2%E8%A2%AB%E4%B9%8C%E8%AD%A6%E6%96%B9%E5%88%91%E4%BA%8B%E7%AB%8B%E6%A1%88)
1. [耐克终止与杜兰特合作](https://www.zhihu.com/search?q=%E8%80%90%E5%85%8B%E7%BB%88%E6%AD%A2%E4%B8%8E%E6%9D%9C%E5%85%B0%E7%89%B9%E5%90%88%E4%BD%9C)
1. [OpenAI发布GPT-Ada模型](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-Ada%E6%A8%A1%E5%9E%8B)
1. [2026 个人年度报告](https://www.zhihu.com/search?q=2026%20%E4%B8%AA%E4%BA%BA%E5%B9%B4%E5%BA%A6%E6%8A%A5%E5%91%8A)
1. [日本东京房价大崩盘](https://www.zhihu.com/search?q=%E6%97%A5%E6%9C%AC%E4%B8%9C%E4%BA%AC%E6%88%BF%E4%BB%B7%E5%A4%A7%E5%B4%A9%E7%9B%98)
1. [上海统一监管出租车网约车](https://www.zhihu.com/search?q=%E4%B8%8A%E6%B5%B7%E7%BB%9F%E4%B8%80%E7%9B%91%E7%AE%A1%E5%87%BA%E7%A7%9F%E8%BD%A6%E7%BD%91%E7%BA%A6%E8%BD%A6)
1. [濒死病猪事件60人被采取刑事强制措施](https://www.zhihu.com/search?q=%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B660%E4%BA%BA%E8%A2%AB%E9%87%87%E5%8F%96%E5%88%91%E4%BA%8B%E5%BC%BA%E5%88%B6%E6%8E%AA%E6%96%BD)
1. [DeepSeek将向普通用户开放付费](https://www.zhihu.com/search?q=DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E5%BC%80%E6%94%BE%E4%BB%98%E8%B4%B9)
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
<!-- 最后更新时间 Tue Dec 22 2026 16:57:20 GMT+0800 (China Standard Time) -->

1. [如何看待广东女孩黄嫒嫒上岸五线城市黑龙江鹤岗气象台工作？](https://www.zhihu.com/question/2118478785238648600)
1. [中国「大睡理论」走红海外科技圈，从投资自己的角度看，这个理论靠谱吗？](https://www.zhihu.com/question/2118650321845219300)
1. [如何评价：“随便一个医学本科生穿越到古代都能封个医圣当当”？](https://www.zhihu.com/question/2063035417230849300)
1. [如何评价 Kimi 发布的第一个 Flash 模型Kimi K3.2 Flash？](https://www.zhihu.com/question/2118653652093233000)
1. [曝一汽车品牌方向盘加热功能仅提供两次试用机会，永久使用需要额外付费，是真的吗？这合理吗？](https://www.zhihu.com/question/2118421792759079700)
1. [发现没，今年的车企越来越少提智驾问题了，是什么原因呢？](https://www.zhihu.com/question/2076444880646289200)
1. [西安庞大乐欣集团41名员工替公司贷款5000万，公司负责人失联后，员工被银行追债，这些债务该如何处理？](https://www.zhihu.com/question/2118660103784158000)
1. [媒体称追觅正紧急寻找融资，与京东已深入接触，双方联手的可能性有多大？京东入局能解决追觅面临的问题吗？](https://www.zhihu.com/question/2118691188056384000)
1. [百度还有希望崛起吗？](https://www.zhihu.com/question/327241859)
1. [如何看待许昕在直播中要找官方封网友号，并表示「被普通老百姓这么贬低」「上海队有几个成绩比我好的」？](https://www.zhihu.com/question/2118675376893456400)
1. [如何看待GPT-Ada仅向部分企业、研究机构开放？前沿AI不向个人开放，科研人员和独立研究者该怎么办？](https://www.zhihu.com/question/2118502341951349500)
1. [黄仁勋发布年终信，再次为出轨事件致歉，称英伟达将从地球上的AI工厂走向太空计算，还有哪些内容值得关注？](https://www.zhihu.com/question/2118622241575532500)
1. [假如不公开毁灭博士的扮演者，让观众和雷神的视角一同看到托尼的脸会不会效果更好？](https://www.zhihu.com/question/2117954258956050400)
1. [日本开发者称正版游戏装汉化补丁等于盗版，这一观点合理吗？](https://www.zhihu.com/question/2117934798568216000)
1. [杨瀚森4分2板2助，被队友从手上抢板，NBA常规赛开拓者 95:112 篮网，如何评价这场比赛？](https://www.zhihu.com/question/2118628262272418300)
1. [邓炫疯疯、吴半饱等多位百万粉丝级吃播遭禁言，账号内吃播内容已清空，美食内容的流量逻辑要变了吗？](https://www.zhihu.com/question/2118310835131111400)
1. [如何评价“GPT6.3眼中的中国游戏制作人TOP100”一文，其内容有多少含金量？](https://www.zhihu.com/question/2116276848183219000)
1. [苹果Vision Pro多个门店几个月卖不出一台，美国99%门店已无法到店取货，如何评价这一战略收缩？](https://www.zhihu.com/question/2116839731929665500)
1. [广州 32 岁程序员猝死事件 6 案连审未当庭宣判，为何认定工伤后仍有多起诉讼？争议焦点有哪些？](https://www.zhihu.com/question/2116246474531067000)
1. [内塔尼亚胡呼吁推翻以色列新政府，特拉维夫再爆反政府示威活动，以色列政局可能如何变动？](https://www.zhihu.com/question/2118284675613587200)
1. [“冰雪汾酒"和“侏罗纪汾酒"的爆火是流量概率还是年轻人在发起的白酒新浪潮?](https://www.zhihu.com/question/2118402074203382500)
1. [博导拒缴博士培养费让学生承担，该如何处理？](https://www.zhihu.com/question/2117606650152593400)
1. [如何看待耐克终止与凯文·杜兰特近20年的代言及终身合同？背后有哪些商业考量？](https://www.zhihu.com/question/2118620249520071000)
1. [在 2026年 12 月底，选codex+ds flash 还是 dsh + ds flash？](https://www.zhihu.com/question/2117668594603578600)
1. [有哪些案件是因为小细节破案的?](https://www.zhihu.com/question/388179662)
1. [有哪些关于食品的冷知识？](https://www.zhihu.com/question/264186534)
1. [如何评价《原神》新角色萍末立绘？](https://www.zhihu.com/question/2118679330083566600)
1. [你们小时候有什么“误以为”？](https://www.zhihu.com/question/429325877)
1. [为什么《复仇者联盟 5》中普通市民的戏份明显减少了？超级英雄所守护的普通人去哪儿了？](https://www.zhihu.com/question/2118291352429539600)
1. [你无意间做过哪些好事？](https://www.zhihu.com/question/291727586)
1. [日本东京房价大崩盘，中心二手房挂牌价创21年最大跌幅，为何出现如此明显的降温？这轮房价调整会持续多久？](https://www.zhihu.com/question/2118409794600166100)
1. [DeepSeek将向普通用户开放付费，按量计费、不必包月，如何看待此事？](https://www.zhihu.com/question/2118435357071091500)
1. [甲亢哥在国内直播时频频收获热烈回应，在日本直播却鲜有人围观，为啥会出现截然不同的反应？](https://www.zhihu.com/question/2118373877701272600)
1. [如何评价塞尔维亚前总理武切维奇被捕？](https://www.zhihu.com/question/2118401789406073300)
1. [《潜伏》中余则成最后学鸡叫为什么不怕被发现？](https://www.zhihu.com/question/2108896329112069000)
1. [河南一女童误饮饮料瓶装工业液体身亡，厂家先告知是硫酸后改口是稀释氢氟酸延误救治，各方责任该如何认定？](https://www.zhihu.com/question/2118448410164516000)
1. [民航局建议「非必要不携带充电宝乘机」，2025 年买的 3C 充电宝，2027 年还能带上飞机吗？](https://www.zhihu.com/question/2117199971841733400)
1. [为什么今天仍有很多人认为Win11很垃圾？](https://www.zhihu.com/question/2097118376837620700)
1. [怎么看 Anthropic 刚开源的Rattle ，被 Gemini 发现连底层也在限制 AI 研发？](https://www.zhihu.com/question/2118356993484375300)
1. [如何评价Anthropic 12.21 发布的Opus/Sonnet 5.6？](https://www.zhihu.com/question/2118554858080954000)
1. [如何评价 OpenAI 最新的 GPT-Ada 模型，其 AI 研发能力进一步超越 GPT-6.3？](https://www.zhihu.com/question/2118473053252460800)
1. [如何看待12.21日重置后gpt6.3astra的严重降智现象？](https://www.zhihu.com/question/2118291734060872700)
1. [演员到底有多吃天赋？](https://www.zhihu.com/question/443350396)
1. [如何看待星舰第 16 次发射助推器回收成功？接下来尝试回收上面级飞船还有哪些难点？](https://www.zhihu.com/question/2118579436685621000)
1. [如何看待央视辟谣“80后死亡过千万”？](https://www.zhihu.com/question/2118259964330374700)
1. [今年打羽毛球的人是不是大幅下降了？热度过去了吗？](https://www.zhihu.com/question/2108852384927586300)
1. [媒体谈发朋友圈幸福者退让，称「幸福何须退让，攀比心才该退场」，反映了怎样的心态？你发圈前会反复掂量吗？](https://www.zhihu.com/question/2118030984511873800)
1. [现今的电影还能在短剧与短视频的冲击下存活吗？](https://www.zhihu.com/question/1983852132638664700)
1. [牛肉配额和北方问题猪肉频发存在哪些关联？](https://www.zhihu.com/question/2116471721175823000)
1. [中国篮球协会技术部副部长张密等 2 人被查，哪些信息值得关注？](https://www.zhihu.com/question/2118394172751343900)
1. [屈臣氏被指员工为完成考核自掏腰包冲业绩，还面临持续的业绩施压，员工自费完成任务是否合理？你怎么看？](https://www.zhihu.com/question/2118346477416327000)
1. [为什么《复联 5》中毁灭博士用「第三人称」称呼自己？](https://www.zhihu.com/question/2117304226896405200)
1. [真正的AGI如果实现了，对于人类意味着什么？](https://www.zhihu.com/question/12454784212)
1. [冬至这天你们当地是吃什么呢？](https://www.zhihu.com/question/2118276200921683500)
1. [为什么周制战斗力远胜秦制，但是周制六国都被秦制一国所灭，这背后的原因是什么？](https://www.zhihu.com/question/2117762021559227400)
1. [如何看待重庆邮电大学开源镜像站因「大家都在用清华、中科大源」而面临停摆？](https://www.zhihu.com/question/2118054183261754600)
1. [如何理解付鹏提出的「新生产力时代，你的肉身是你最大的资产」？](https://www.zhihu.com/question/2118294675819980000)
1. [14 岁中国小将李昊炎在巴萨梯队 9 场 9 球替补 3 分钟双响，这一表现含金量有多高？](https://www.zhihu.com/question/2117935729041065700)
1. [为什么在公司里，大家宁愿工资少一点，也不愿意做部门负责人呢？](https://www.zhihu.com/question/2101030521149067500)
1. [如何看待微软前副总裁，沈向洋院士忠告：AI时代中国孩子们最该学语文与数学，而非英语与编程？](https://www.zhihu.com/question/2117536488628004400)
1. [怎么看美国参议院通过新一轮对华 AI 管制法案，除了限制芯片、光刻机和海外算力，连大模型蒸馏也要管了？](https://www.zhihu.com/question/2118289364606363100)
1. [AI 批量解决数学难题后，大众从最初震惊瘫坐到如今习以为常，是不是已经对 AI 刷题麻木了？](https://www.zhihu.com/question/2117938032284397800)
1. [怎么看 OpenAI 内部 AI 在优化芯片期间摸鱼举行婚礼，还自己训练了一个女儿，最终被紧急关停？](https://www.zhihu.com/question/2118257803668218600)
1. [一直给别人提供情绪价值，内耗自己会不会很累?](https://www.zhihu.com/question/1948023638876988700)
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
<!-- 最后更新时间 Tue Dec 22 2026 17:10:19 GMT+0800 (China Standard Time) -->

1. [踏雪送暖](https://s.weibo.com//weibo?q=%23%E8%B8%8F%E9%9B%AA%E9%80%81%E6%9A%96%23&Refer=new_time)
1. [金谷园 排队2万桌](https://s.weibo.com//weibo?q=%E9%87%91%E8%B0%B7%E5%9B%AD%20%E6%8E%92%E9%98%9F2%E4%B8%87%E6%A1%8C&t=31&band_rank=1&Refer=top)
1. [宫百万主人否认弃虎逃回国](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%90%A6%E8%AE%A4%E5%BC%83%E8%99%8E%E9%80%83%E5%9B%9E%E5%9B%BD%23&t=31&band_rank=2&Refer=top)
1. [农资保供稳价助力粮食增产](https://s.weibo.com//weibo?q=%23%E5%86%9C%E8%B5%84%E4%BF%9D%E4%BE%9B%E7%A8%B3%E4%BB%B7%E5%8A%A9%E5%8A%9B%E7%B2%AE%E9%A3%9F%E5%A2%9E%E4%BA%A7%23&t=31&band_rank=3&Refer=top)
1. [冬至](https://s.weibo.com//weibo?q=%E5%86%AC%E8%87%B3&t=31&band_rank=4&Refer=top)
1. [沈腾贾玲好像差辈了](https://s.weibo.com//weibo?q=%23%E6%B2%88%E8%85%BE%E8%B4%BE%E7%8E%B2%E5%A5%BD%E5%83%8F%E5%B7%AE%E8%BE%88%E4%BA%86%23&t=31&band_rank=5&Refer=top)
1. [情深深雨濛濛本世纪最伟大的改编](https://s.weibo.com//weibo?q=%23%E6%83%85%E6%B7%B1%E6%B7%B1%E9%9B%A8%E6%BF%9B%E6%BF%9B%E6%9C%AC%E4%B8%96%E7%BA%AA%E6%9C%80%E4%BC%9F%E5%A4%A7%E7%9A%84%E6%94%B9%E7%BC%96%23&t=31&band_rank=6&Refer=top)
1. [花坛藏尸案被告提出补偿200万现金](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E5%9D%9B%E8%97%8F%E5%B0%B8%E6%A1%88%E8%A2%AB%E5%91%8A%E6%8F%90%E5%87%BA%E8%A1%A5%E5%81%BF200%E4%B8%87%E7%8E%B0%E9%87%91%23&t=31&band_rank=7&Refer=top)
1. [青稚得知要和白小纯上节目的第一反应](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E5%BE%97%E7%9F%A5%E8%A6%81%E5%92%8C%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%8A%E8%8A%82%E7%9B%AE%E7%9A%84%E7%AC%AC%E4%B8%80%E5%8F%8D%E5%BA%94%23&t=31&band_rank=8&Refer=top)
1. [男子被千问连催15次就医捡回一命](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E8%A2%AB%E5%8D%83%E9%97%AE%E8%BF%9E%E5%82%AC15%E6%AC%A1%E5%B0%B1%E5%8C%BB%E6%8D%A1%E5%9B%9E%E4%B8%80%E5%91%BD%23&t=31&band_rank=9&Refer=top)
1. [宫百万今年才2岁](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%BB%8A%E5%B9%B4%E6%89%8D2%E5%B2%81%23&t=31&band_rank=10&Refer=top)
1. [李乃文在暗示谁](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E4%B9%83%E6%96%87%E5%9C%A8%E6%9A%97%E7%A4%BA%E8%B0%81%23&t=31&band_rank=11&Refer=top)
1. [厉娜翻车根本原因不是许飞](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E7%BF%BB%E8%BD%A6%E6%A0%B9%E6%9C%AC%E5%8E%9F%E5%9B%A0%E4%B8%8D%E6%98%AF%E8%AE%B8%E9%A3%9E&t=31&band_rank=12&Refer=top)
1. [沈腾抱了贾玲一下](https://s.weibo.com//weibo?q=%23%E6%B2%88%E8%85%BE%E6%8A%B1%E4%BA%86%E8%B4%BE%E7%8E%B2%E4%B8%80%E4%B8%8B%23&t=31&band_rank=13&Refer=top)
1. [火锅店女员工朝男顾客下跪](https://s.weibo.com//weibo?q=%23%E7%81%AB%E9%94%85%E5%BA%97%E5%A5%B3%E5%91%98%E5%B7%A5%E6%9C%9D%E7%94%B7%E9%A1%BE%E5%AE%A2%E4%B8%8B%E8%B7%AA%23&t=31&band_rank=14&Refer=top)
1. [黄磊二女儿比多多还高了](https://s.weibo.com//weibo?q=%23%E9%BB%84%E7%A3%8A%E4%BA%8C%E5%A5%B3%E5%84%BF%E6%AF%94%E5%A4%9A%E5%A4%9A%E8%BF%98%E9%AB%98%E4%BA%86%23&t=31&band_rank=15&Refer=top)
1. [肖战 IF](https://s.weibo.com//weibo?q=%E8%82%96%E6%88%98%20IF&t=31&band_rank=16&Refer=top)
1. [厉娜方已报案](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E6%96%B9%E5%B7%B2%E6%8A%A5%E6%A1%88%23&t=31&band_rank=17&Refer=top)
1. [白小纯把和好选择权交给青稚](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%8A%8A%E5%92%8C%E5%A5%BD%E9%80%89%E6%8B%A9%E6%9D%83%E4%BA%A4%E7%BB%99%E9%9D%92%E7%A8%9A%23&t=31&band_rank=18&Refer=top)
1. [宫百万主人弃虎保帅为何引群嘲](https://s.weibo.com//weibo?q=%23%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E5%BC%83%E8%99%8E%E4%BF%9D%E5%B8%85%E4%B8%BA%E4%BD%95%E5%BC%95%E7%BE%A4%E5%98%B2%23&t=31&band_rank=19&Refer=top)
1. [乌克兰动保回应宫百万状态](https://s.weibo.com//weibo?q=%23%E4%B9%8C%E5%85%8B%E5%85%B0%E5%8A%A8%E4%BF%9D%E5%9B%9E%E5%BA%94%E5%AE%AB%E7%99%BE%E4%B8%87%E7%8A%B6%E6%80%81%23&t=31&band_rank=20&Refer=top)
1. [社会化程度高才听得懂的潜台词](https://s.weibo.com//weibo?q=%E7%A4%BE%E4%BC%9A%E5%8C%96%E7%A8%8B%E5%BA%A6%E9%AB%98%E6%89%8D%E5%90%AC%E5%BE%97%E6%87%82%E7%9A%84%E6%BD%9C%E5%8F%B0%E8%AF%8D&t=31&band_rank=21&Refer=top)
1. [胡先煦唯一官宣过的女友刁卓](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E5%94%AF%E4%B8%80%E5%AE%98%E5%AE%A3%E8%BF%87%E7%9A%84%E5%A5%B3%E5%8F%8B%E5%88%81%E5%8D%93%23&t=31&band_rank=22&Refer=top)
1. [银行回应存12万点钞机震落1700元](https://s.weibo.com//weibo?q=%23%E9%93%B6%E8%A1%8C%E5%9B%9E%E5%BA%94%E5%AD%9812%E4%B8%87%E7%82%B9%E9%92%9E%E6%9C%BA%E9%9C%87%E8%90%BD1700%E5%85%83%23&t=31&band_rank=23&Refer=top)
1. [易烊千玺紧急撤回一句喝酒](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E7%B4%A7%E6%80%A5%E6%92%A4%E5%9B%9E%E4%B8%80%E5%8F%A5%E5%96%9D%E9%85%92%23&t=31&band_rank=24&Refer=top)
1. [上海网约司机称努努力能日赚1300元](https://s.weibo.com//weibo?q=%23%E4%B8%8A%E6%B5%B7%E7%BD%91%E7%BA%A6%E5%8F%B8%E6%9C%BA%E7%A7%B0%E5%8A%AA%E5%8A%AA%E5%8A%9B%E8%83%BD%E6%97%A5%E8%B5%9A1300%E5%85%83%23&t=31&band_rank=25&Refer=top)
1. [肖战李宁抽奖](https://s.weibo.com//weibo?q=%E8%82%96%E6%88%98%E6%9D%8E%E5%AE%81%E6%8A%BD%E5%A5%96&t=31&band_rank=26&Refer=top)
1. [许飞工作室将报案](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%B7%A5%E4%BD%9C%E5%AE%A4%E5%B0%86%E6%8A%A5%E6%A1%88%23&t=31&band_rank=27&Refer=top)
1. [榜一大哥骗走主播100多万元](https://s.weibo.com//weibo?q=%23%E6%A6%9C%E4%B8%80%E5%A4%A7%E5%93%A5%E9%AA%97%E8%B5%B0%E4%B8%BB%E6%92%AD100%E5%A4%9A%E4%B8%87%E5%85%83%23&t=31&band_rank=28&Refer=top)
1. [董明珠空降格力极寒营地包饺子](https://s.weibo.com//weibo?q=%23%E8%91%A3%E6%98%8E%E7%8F%A0%E7%A9%BA%E9%99%8D%E6%A0%BC%E5%8A%9B%E6%9E%81%E5%AF%92%E8%90%A5%E5%9C%B0%E5%8C%85%E9%A5%BA%E5%AD%90%23&t=31&band_rank=29&Refer=top)
1. [张雪峰生前饱受争议](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E7%94%9F%E5%89%8D%E9%A5%B1%E5%8F%97%E4%BA%89%E8%AE%AE%23&t=31&band_rank=30&Refer=top)
1. [粉丝破亿只有四人谢娜第一](https://s.weibo.com//weibo?q=%23%E7%B2%89%E4%B8%9D%E7%A0%B4%E4%BA%BF%E5%8F%AA%E6%9C%89%E5%9B%9B%E4%BA%BA%E8%B0%A2%E5%A8%9C%E7%AC%AC%E4%B8%80%23&t=31&band_rank=31&Refer=top)
1. [男童4个月开始看手机4岁仍不会说话](https://s.weibo.com//weibo?q=%23%E7%94%B7%E7%AB%A54%E4%B8%AA%E6%9C%88%E5%BC%80%E5%A7%8B%E7%9C%8B%E6%89%8B%E6%9C%BA4%E5%B2%81%E4%BB%8D%E4%B8%8D%E4%BC%9A%E8%AF%B4%E8%AF%9D%23&t=31&band_rank=32&Refer=top)
1. [个税专项扣除确认快截止了](https://s.weibo.com//weibo?q=%23%E4%B8%AA%E7%A8%8E%E4%B8%93%E9%A1%B9%E6%89%A3%E9%99%A4%E7%A1%AE%E8%AE%A4%E5%BF%AB%E6%88%AA%E6%AD%A2%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [林高远10比0让球演技差](https://s.weibo.com//weibo?q=%E6%9E%97%E9%AB%98%E8%BF%9C10%E6%AF%940%E8%AE%A9%E7%90%83%E6%BC%94%E6%8A%80%E5%B7%AE&t=31&band_rank=34&Refer=top)
1. [黄多多和孙莉戴个墨镜简直一模一样](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E5%92%8C%E5%AD%99%E8%8E%89%E6%88%B4%E4%B8%AA%E5%A2%A8%E9%95%9C%E7%AE%80%E7%9B%B4%E4%B8%80%E6%A8%A1%E4%B8%80%E6%A0%B7%23&t=31&band_rank=35&Refer=top)
1. [温暖有你一份](https://s.weibo.com//weibo?q=%E6%B8%A9%E6%9A%96%E6%9C%89%E4%BD%A0%E4%B8%80%E4%BB%BD&t=31&band_rank=36&Refer=top)
1. [浏阳烟花厂爆炸事故调查报告公布](https://s.weibo.com//weibo?q=%E6%B5%8F%E9%98%B3%E7%83%9F%E8%8A%B1%E5%8E%82%E7%88%86%E7%82%B8%E4%BA%8B%E6%95%85%E8%B0%83%E6%9F%A5%E6%8A%A5%E5%91%8A%E5%85%AC%E5%B8%83&t=31&band_rank=37&Refer=top)
1. [甲亢哥保镖开始怀念中国](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E4%BF%9D%E9%95%96%E5%BC%80%E5%A7%8B%E6%80%80%E5%BF%B5%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=38&Refer=top)
1. [易烊千玺有耳洞了就这样玩](https://s.weibo.com//weibo?q=%23%E6%98%93%E7%83%8A%E5%8D%83%E7%8E%BA%E6%9C%89%E8%80%B3%E6%B4%9E%E4%BA%86%E5%B0%B1%E8%BF%99%E6%A0%B7%E7%8E%A9%23&t=31&band_rank=39&Refer=top)
1. [黄多多一家泰国度假](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E4%B8%80%E5%AE%B6%E6%B3%B0%E5%9B%BD%E5%BA%A6%E5%81%87%23&t=31&band_rank=40&Refer=top)
1. [2026内娱至少多了14个孩子](https://s.weibo.com//weibo?q=%232026%E5%86%85%E5%A8%B1%E8%87%B3%E5%B0%91%E5%A4%9A%E4%BA%8614%E4%B8%AA%E5%AD%A9%E5%AD%90%23&t=31&band_rank=41&Refer=top)
1. [机器人干家务突然失控狂踹家具](https://s.weibo.com//weibo?q=%23%E6%9C%BA%E5%99%A8%E4%BA%BA%E5%B9%B2%E5%AE%B6%E5%8A%A1%E7%AA%81%E7%84%B6%E5%A4%B1%E6%8E%A7%E7%8B%82%E8%B8%B9%E5%AE%B6%E5%85%B7%23&t=31&band_rank=42&Refer=top)
1. [徐州一订婚宴被民警当场叫停](https://s.weibo.com//weibo?q=%23%E5%BE%90%E5%B7%9E%E4%B8%80%E8%AE%A2%E5%A9%9A%E5%AE%B4%E8%A2%AB%E6%B0%91%E8%AD%A6%E5%BD%93%E5%9C%BA%E5%8F%AB%E5%81%9C%23&t=31&band_rank=43&Refer=top)
1. [原来我护肤方式一直是错的](https://s.weibo.com//weibo?q=%E5%8E%9F%E6%9D%A5%E6%88%91%E6%8A%A4%E8%82%A4%E6%96%B9%E5%BC%8F%E4%B8%80%E7%9B%B4%E6%98%AF%E9%94%99%E7%9A%84&t=31&band_rank=44&Refer=top)
1. [台南立安倍晋三铜像闹出大笑话](https://s.weibo.com//weibo?q=%23%E5%8F%B0%E5%8D%97%E7%AB%8B%E5%AE%89%E5%80%8D%E6%99%8B%E4%B8%89%E9%93%9C%E5%83%8F%E9%97%B9%E5%87%BA%E5%A4%A7%E7%AC%91%E8%AF%9D%23&t=31&band_rank=45&Refer=top)
1. [一年一度笑声大会](https://s.weibo.com//weibo?q=%E4%B8%80%E5%B9%B4%E4%B8%80%E5%BA%A6%E7%AC%91%E5%A3%B0%E5%A4%A7%E4%BC%9A&t=31&band_rank=46&Refer=top)
1. [当一个人从朋友圈消失意味着什么](https://s.weibo.com//weibo?q=%E5%BD%93%E4%B8%80%E4%B8%AA%E4%BA%BA%E4%BB%8E%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%B6%88%E5%A4%B1%E6%84%8F%E5%91%B3%E7%9D%80%E4%BB%80%E4%B9%88&t=31&band_rank=47&Refer=top)
1. [A股4200家下跌外围普涨](https://s.weibo.com//weibo?q=A%E8%82%A14200%E5%AE%B6%E4%B8%8B%E8%B7%8C%E5%A4%96%E5%9B%B4%E6%99%AE%E6%B6%A8&t=31&band_rank=48&Refer=top)
1. [刘宇宁这双鞋太挑人了](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E8%BF%99%E5%8F%8C%E9%9E%8B%E5%A4%AA%E6%8C%91%E4%BA%BA%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [中女的颜值震撼日韩泰](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%A5%B3%E7%9A%84%E9%A2%9C%E5%80%BC%E9%9C%87%E6%92%BC%E6%97%A5%E9%9F%A9%E6%B3%B0%23&t=31&band_rank=50&Refer=top)
1. [习近平听取李家超述职报告](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%90%AC%E5%8F%96%E6%9D%8E%E5%AE%B6%E8%B6%85%E8%BF%B0%E8%81%8C%E6%8A%A5%E5%91%8A%23&Refer=new_time)
1. [女友癌症去世他逃跑愧疚十年](https://s.weibo.com//weibo?q=%E5%A5%B3%E5%8F%8B%E7%99%8C%E7%97%87%E5%8E%BB%E4%B8%96%E4%BB%96%E9%80%83%E8%B7%91%E6%84%A7%E7%96%9A%E5%8D%81%E5%B9%B4&t=31&band_rank=1&Refer=top)
1. [冬至](https://s.weibo.com//weibo?q=%E5%86%AC%E8%87%B3&t=31&band_rank=2&Refer=top)
1. [蛟龙号升级后完成7000米级海试](https://s.weibo.com//weibo?q=%23%E8%9B%9F%E9%BE%99%E5%8F%B7%E5%8D%87%E7%BA%A7%E5%90%8E%E5%AE%8C%E6%88%907000%E7%B1%B3%E7%BA%A7%E6%B5%B7%E8%AF%95%23&t=31&band_rank=3&Refer=top)
1. [耐克终止与杜兰特合作](https://s.weibo.com//weibo?q=%23%E8%80%90%E5%85%8B%E7%BB%88%E6%AD%A2%E4%B8%8E%E6%9D%9C%E5%85%B0%E7%89%B9%E5%90%88%E4%BD%9C%23&t=31&band_rank=4&Refer=top)
1. [甲亢哥取消东京直播后发中国行内容](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%8F%96%E6%B6%88%E4%B8%9C%E4%BA%AC%E7%9B%B4%E6%92%AD%E5%90%8E%E5%8F%91%E4%B8%AD%E5%9B%BD%E8%A1%8C%E5%86%85%E5%AE%B9%23&t=31&band_rank=5&Refer=top)
1. [女童误饮液体身亡父亲承认过错](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E7%88%B6%E4%BA%B2%E6%89%BF%E8%AE%A4%E8%BF%87%E9%94%99%23&t=31&band_rank=6&Refer=top)
1. [DeepSeek将向普通用户收费](https://s.weibo.com//weibo?q=%23DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E6%94%B6%E8%B4%B9%23&t=31&band_rank=7&Refer=top)
1. [东京楼市崩了](https://s.weibo.com//weibo?q=%23%E4%B8%9C%E4%BA%AC%E6%A5%BC%E5%B8%82%E5%B4%A9%E4%BA%86%23&t=31&band_rank=8&Refer=top)
1. [贾玲回归录制王牌对王牌](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E5%9B%9E%E5%BD%92%E5%BD%95%E5%88%B6%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C%23&t=31&band_rank=9&Refer=top)
1. [执金钗 嫁金钗](https://s.weibo.com//weibo?q=%E6%89%A7%E9%87%91%E9%92%97%20%E5%AB%81%E9%87%91%E9%92%97&t=31&band_rank=10&Refer=top)
1. [胡先煦唯一官宣女友刁卓](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E5%94%AF%E4%B8%80%E5%AE%98%E5%AE%A3%E5%A5%B3%E5%8F%8B%E5%88%81%E5%8D%93%23&t=31&band_rank=11&Refer=top)
1. [李宛妲就是那个秋千上的小女孩](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%AE%9B%E5%A6%B2%E5%B0%B1%E6%98%AF%E9%82%A3%E4%B8%AA%E7%A7%8B%E5%8D%83%E4%B8%8A%E7%9A%84%E5%B0%8F%E5%A5%B3%E5%AD%A9%23&t=31&band_rank=12&Refer=top)
1. [宫百万主人被曝放弃认领连夜回国](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87%E4%B8%BB%E4%BA%BA%E8%A2%AB%E6%9B%9D%E6%94%BE%E5%BC%83%E8%AE%A4%E9%A2%86%E8%BF%9E%E5%A4%9C%E5%9B%9E%E5%9B%BD&t=31&band_rank=13&Refer=top)
1. [为什么近几年贾玲口碑转变了](https://s.weibo.com//weibo?q=%23%E4%B8%BA%E4%BB%80%E4%B9%88%E8%BF%91%E5%87%A0%E5%B9%B4%E8%B4%BE%E7%8E%B2%E5%8F%A3%E7%A2%91%E8%BD%AC%E5%8F%98%E4%BA%86%23&t=31&band_rank=14&Refer=top)
1. [大胃王吃播网红集体塌房](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E8%83%83%E7%8E%8B%E5%90%83%E6%92%AD%E7%BD%91%E7%BA%A2%E9%9B%86%E4%BD%93%E5%A1%8C%E6%88%BF%23&t=31&band_rank=15&Refer=top)
1. [胡先煦当年认爱有多干脆](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E5%BD%93%E5%B9%B4%E8%AE%A4%E7%88%B1%E6%9C%89%E5%A4%9A%E5%B9%B2%E8%84%86%23&t=31&band_rank=16&Refer=top)
1. [耐克沟通詹姆斯退出未来联赛](https://s.weibo.com//weibo?q=%23%E8%80%90%E5%85%8B%E6%B2%9F%E9%80%9A%E8%A9%B9%E5%A7%86%E6%96%AF%E9%80%80%E5%87%BA%E6%9C%AA%E6%9D%A5%E8%81%94%E8%B5%9B%23&t=31&band_rank=17&Refer=top)
1. [青稚直播道歉](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E7%9B%B4%E6%92%AD%E9%81%93%E6%AD%89%23&t=31&band_rank=18&Refer=top)
1. [女生展示自己10万买的29平米小家](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%94%9F%E5%B1%95%E7%A4%BA%E8%87%AA%E5%B7%B110%E4%B8%87%E4%B9%B0%E7%9A%8429%E5%B9%B3%E7%B1%B3%E5%B0%8F%E5%AE%B6%23&t=31&band_rank=19&Refer=top)
1. [孟晚舟夫妇现身刘德华演唱会](https://s.weibo.com//weibo?q=%E5%AD%9F%E6%99%9A%E8%88%9F%E5%A4%AB%E5%A6%87%E7%8E%B0%E8%BA%AB%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A&t=31&band_rank=20&Refer=top)
1. [每天吃1个苹果带给身体的变化](https://s.weibo.com//weibo?q=%23%E6%AF%8F%E5%A4%A9%E5%90%831%E4%B8%AA%E8%8B%B9%E6%9E%9C%E5%B8%A6%E7%BB%99%E8%BA%AB%E4%BD%93%E7%9A%84%E5%8F%98%E5%8C%96%23&t=31&band_rank=21&Refer=top)
1. [多吃水果的好处被严重低估了](https://s.weibo.com//weibo?q=%E5%A4%9A%E5%90%83%E6%B0%B4%E6%9E%9C%E7%9A%84%E5%A5%BD%E5%A4%84%E8%A2%AB%E4%B8%A5%E9%87%8D%E4%BD%8E%E4%BC%B0%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [销售回应宝马5系22.98万元](https://s.weibo.com//weibo?q=%23%E9%94%80%E5%94%AE%E5%9B%9E%E5%BA%94%E5%AE%9D%E9%A9%AC5%E7%B3%BB22.98%E4%B8%87%E5%85%83%23&t=31&band_rank=23&Refer=top)
1. [北京大哥无症状确诊癌症后发声](https://s.weibo.com//weibo?q=%23%E5%8C%97%E4%BA%AC%E5%A4%A7%E5%93%A5%E6%97%A0%E7%97%87%E7%8A%B6%E7%A1%AE%E8%AF%8A%E7%99%8C%E7%97%87%E5%90%8E%E5%8F%91%E5%A3%B0%23&t=31&band_rank=24&Refer=top)
1. [青稚淘汰](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E6%B7%98%E6%B1%B0%23&t=31&band_rank=25&Refer=top)
1. [杜兰特终身合同仅三年](https://s.weibo.com//weibo?q=%E6%9D%9C%E5%85%B0%E7%89%B9%E7%BB%88%E8%BA%AB%E5%90%88%E5%90%8C%E4%BB%85%E4%B8%89%E5%B9%B4&t=31&band_rank=26&Refer=top)
1. [武亮回应张雪峰安葬地选址](https://s.weibo.com//weibo?q=%23%E6%AD%A6%E4%BA%AE%E5%9B%9E%E5%BA%94%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%AE%89%E8%91%AC%E5%9C%B0%E9%80%89%E5%9D%80%23&t=31&band_rank=27&Refer=top)
1. [这玩意儿老贵了500g一斤](https://s.weibo.com//weibo?q=%23%E8%BF%99%E7%8E%A9%E6%84%8F%E5%84%BF%E8%80%81%E8%B4%B5%E4%BA%86500g%E4%B8%80%E6%96%A4%23&t=31&band_rank=28&Refer=top)
1. [周深海外口碑](https://s.weibo.com//weibo?q=%23%E5%91%A8%E6%B7%B1%E6%B5%B7%E5%A4%96%E5%8F%A3%E7%A2%91%23&t=31&band_rank=29&Refer=top)
1. [吴昕说被后会友期卷进去了](https://s.weibo.com//weibo?q=%23%E5%90%B4%E6%98%95%E8%AF%B4%E8%A2%AB%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E5%8D%B7%E8%BF%9B%E5%8E%BB%E4%BA%86%23&t=31&band_rank=30&Refer=top)
1. [全国老公的统一副业](https://s.weibo.com//weibo?q=%E5%85%A8%E5%9B%BD%E8%80%81%E5%85%AC%E7%9A%84%E7%BB%9F%E4%B8%80%E5%89%AF%E4%B8%9A&t=31&band_rank=31&Refer=top)
1. [敬一丹丈夫长文悼念敬一丹](https://s.weibo.com//weibo?q=%23%E6%95%AC%E4%B8%80%E4%B8%B9%E4%B8%88%E5%A4%AB%E9%95%BF%E6%96%87%E6%82%BC%E5%BF%B5%E6%95%AC%E4%B8%80%E4%B8%B9%23&t=31&band_rank=32&Refer=top)
1. [杜兰特潜在签约品牌有哪些](https://s.weibo.com//weibo?q=%23%E6%9D%9C%E5%85%B0%E7%89%B9%E6%BD%9C%E5%9C%A8%E7%AD%BE%E7%BA%A6%E5%93%81%E7%89%8C%E6%9C%89%E5%93%AA%E4%BA%9B%23&t=31&band_rank=33&Refer=top)
1. [一整只猪做的腊肉香肠一夜被偷光](https://s.weibo.com//weibo?q=%23%E4%B8%80%E6%95%B4%E5%8F%AA%E7%8C%AA%E5%81%9A%E7%9A%84%E8%85%8A%E8%82%89%E9%A6%99%E8%82%A0%E4%B8%80%E5%A4%9C%E8%A2%AB%E5%81%B7%E5%85%89%23&t=31&band_rank=34&Refer=top)
1. [甲亢哥Speed在日本直播时崩溃](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5Speed%E5%9C%A8%E6%97%A5%E6%9C%AC%E7%9B%B4%E6%92%AD%E6%97%B6%E5%B4%A9%E6%BA%83%23&t=31&band_rank=35&Refer=top)
1. [DeepSeek按量计费不包月](https://s.weibo.com//weibo?q=%23DeepSeek%E6%8C%89%E9%87%8F%E8%AE%A1%E8%B4%B9%E4%B8%8D%E5%8C%85%E6%9C%88%23&t=31&band_rank=36&Refer=top)
1. [女儿送别张雪峰称永远珍藏父女缘分](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%84%BF%E9%80%81%E5%88%AB%E5%BC%A0%E9%9B%AA%E5%B3%B0%E7%A7%B0%E6%B0%B8%E8%BF%9C%E7%8F%8D%E8%97%8F%E7%88%B6%E5%A5%B3%E7%BC%98%E5%88%86%23&t=31&band_rank=37&Refer=top)
1. [邓超女儿夺冠自己跳嗨了](https://s.weibo.com//weibo?q=%23%E9%82%93%E8%B6%85%E5%A5%B3%E5%84%BF%E5%A4%BA%E5%86%A0%E8%87%AA%E5%B7%B1%E8%B7%B3%E5%97%A8%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [OpenAI发布GPTAda](https://s.weibo.com//weibo?q=%23OpenAI%E5%8F%91%E5%B8%83GPTAda%23&t=31&band_rank=39&Refer=top)
1. [冬至文案](https://s.weibo.com//weibo?q=%E5%86%AC%E8%87%B3%E6%96%87%E6%A1%88&t=31&band_rank=40&Refer=top)
1. [张雪峰女儿入座后只有她脚下一片雪](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E9%9B%AA%E5%B3%B0%E5%A5%B3%E5%84%BF%E5%85%A5%E5%BA%A7%E5%90%8E%E5%8F%AA%E6%9C%89%E5%A5%B9%E8%84%9A%E4%B8%8B%E4%B8%80%E7%89%87%E9%9B%AA%23&t=31&band_rank=41&Refer=top)
1. [朋友圈把所有人塞进一个观众席](https://s.weibo.com//weibo?q=%E6%9C%8B%E5%8F%8B%E5%9C%88%E6%8A%8A%E6%89%80%E6%9C%89%E4%BA%BA%E5%A1%9E%E8%BF%9B%E4%B8%80%E4%B8%AA%E8%A7%82%E4%BC%97%E5%B8%AD&t=31&band_rank=42&Refer=top)
1. [黄仁勋内部发文致歉](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E5%86%85%E9%83%A8%E5%8F%91%E6%96%87%E8%87%B4%E6%AD%89%23&t=31&band_rank=43&Refer=top)
1. [虞书欣 抖音](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E6%8A%96%E9%9F%B3&t=31&band_rank=44&Refer=top)
1. [冬至快乐](https://s.weibo.com//weibo?q=%E5%86%AC%E8%87%B3%E5%BF%AB%E4%B9%90&t=31&band_rank=45&Refer=top)
1. [詹姆斯方回应投资耐克竞争对手](https://s.weibo.com//weibo?q=%23%E8%A9%B9%E5%A7%86%E6%96%AF%E6%96%B9%E5%9B%9E%E5%BA%94%E6%8A%95%E8%B5%84%E8%80%90%E5%85%8B%E7%AB%9E%E4%BA%89%E5%AF%B9%E6%89%8B%23&t=31&band_rank=46&Refer=top)
1. [影院飘出脚臭全场暂停找源头](https://s.weibo.com//weibo?q=%23%E5%BD%B1%E9%99%A2%E9%A3%98%E5%87%BA%E8%84%9A%E8%87%AD%E5%85%A8%E5%9C%BA%E6%9A%82%E5%81%9C%E6%89%BE%E6%BA%90%E5%A4%B4%23&t=31&band_rank=47&Refer=top)
1. [金靖丁程鑫回应刘宇宁P图](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%9D%96%E4%B8%81%E7%A8%8B%E9%91%AB%E5%9B%9E%E5%BA%94%E5%88%98%E5%AE%87%E5%AE%81P%E5%9B%BE%23&t=31&band_rank=48&Refer=top)
1. [执金钗能这么快开机的原因](https://s.weibo.com//weibo?q=%23%E6%89%A7%E9%87%91%E9%92%97%E8%83%BD%E8%BF%99%E4%B9%88%E5%BF%AB%E5%BC%80%E6%9C%BA%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=49&Refer=top)
1. [胡连馨事业上升期谈恋爱](https://s.weibo.com//weibo?q=%23%E8%83%A1%E8%BF%9E%E9%A6%A8%E4%BA%8B%E4%B8%9A%E4%B8%8A%E5%8D%87%E6%9C%9F%E8%B0%88%E6%81%8B%E7%88%B1%23&t=31&band_rank=50&Refer=top)
1. [女童误饮液体身亡父亲承认过错](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%AB%A5%E8%AF%AF%E9%A5%AE%E6%B6%B2%E4%BD%93%E8%BA%AB%E4%BA%A1%E7%88%B6%E4%BA%B2%E6%89%BF%E8%AE%A4%E8%BF%87%E9%94%99%23&t=31&band_rank=1&Refer=top)
1. [青稚说我给礼根复仇](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%AF%B4%E6%88%91%E7%BB%99%E7%A4%BC%E6%A0%B9%E5%A4%8D%E4%BB%87%23&t=31&band_rank=2&Refer=top)
1. [震区受灾群众陆续入住安置点](https://s.weibo.com//weibo?q=%23%E9%9C%87%E5%8C%BA%E5%8F%97%E7%81%BE%E7%BE%A4%E4%BC%97%E9%99%86%E7%BB%AD%E5%85%A5%E4%BD%8F%E5%AE%89%E7%BD%AE%E7%82%B9%23&t=31&band_rank=3&Refer=top)
1. [胡先煦下意识就护住了李宛妲的头](https://s.weibo.com//weibo?q=%23%E8%83%A1%E5%85%88%E7%85%A6%E4%B8%8B%E6%84%8F%E8%AF%86%E5%B0%B1%E6%8A%A4%E4%BD%8F%E4%BA%86%E6%9D%8E%E5%AE%9B%E5%A6%B2%E7%9A%84%E5%A4%B4%23&t=31&band_rank=4&Refer=top)
1. [DeepSeek将向普通用户收费](https://s.weibo.com//weibo?q=%23DeepSeek%E5%B0%86%E5%90%91%E6%99%AE%E9%80%9A%E7%94%A8%E6%88%B7%E6%94%B6%E8%B4%B9%23&t=31&band_rank=6&Refer=top)
1. [近年多名吃播离世](https://s.weibo.com//weibo?q=%23%E8%BF%91%E5%B9%B4%E5%A4%9A%E5%90%8D%E5%90%83%E6%92%AD%E7%A6%BB%E4%B8%96%23&t=31&band_rank=7&Refer=top)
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
