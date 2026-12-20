# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-20 14:22:35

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
<!-- 最后更新时间 Sun Dec 20 2026 09:23:57 GMT+0800 (China Standard Time) -->

1. [广东还要冷多久](https://so.toutiao.com/search?keyword=广东还要冷多久)
1. [章莹颖遇害10年男友至今未成家](https://so.toutiao.com/search?keyword=章莹颖遇害10年男友至今未成家)
1. [“三农”发展新图景](https://so.toutiao.com/search?keyword=“三农”发展新图景)
1. [清华博士用AI攻破数学难题为何被封号](https://so.toutiao.com/search?keyword=清华博士用AI攻破数学难题为何被封号)
1. [多地鼓励一周休2.5天](https://so.toutiao.com/search?keyword=多地鼓励一周休2.5天)
1. [李斌穿妻子旗下服饰出席活动](https://so.toutiao.com/search?keyword=李斌穿妻子旗下服饰出席活动)
1. [吴宜泽晋级苏格兰赛决赛](https://so.toutiao.com/search?keyword=吴宜泽晋级苏格兰赛决赛)
1. [远程导弹六连射 日本为何肆无忌惮](https://so.toutiao.com/search?keyword=远程导弹六连射%20日本为何肆无忌惮)
1. [泽连斯基感谢日本追加35亿美元援助](https://so.toutiao.com/search?keyword=泽连斯基感谢日本追加35亿美元援助)
1. [二手车市场彻底崩盘了吗](https://so.toutiao.com/search?keyword=二手车市场彻底崩盘了吗)
1. [5个辐射谣言别信](https://so.toutiao.com/search?keyword=5个辐射谣言别信)
1. [为什么刘德华始终在香港娱乐圈中心](https://so.toutiao.com/search?keyword=为什么刘德华始终在香港娱乐圈中心)
1. [女歌手伍佳丽病逝年仅40岁](https://so.toutiao.com/search?keyword=女歌手伍佳丽病逝年仅40岁)
1. [萧敬腾“雨神”的含金量还在上升](https://so.toutiao.com/search?keyword=萧敬腾“雨神”的含金量还在上升)
1. [梁朝伟刘嘉玲都去看刘德华演唱会](https://so.toutiao.com/search?keyword=梁朝伟刘嘉玲都去看刘德华演唱会)
1. [有考生被考研英语一难哭](https://so.toutiao.com/search?keyword=有考生被考研英语一难哭)
1. [广东室友第一次见到大雪不愿进屋](https://so.toutiao.com/search?keyword=广东室友第一次见到大雪不愿进屋)
1. [男子将烟气吹进瓶中11天瓶内挂满油垢](https://so.toutiao.com/search?keyword=男子将烟气吹进瓶中11天瓶内挂满油垢)
1. [多数985高校已出现本研倒挂现象](https://so.toutiao.com/search?keyword=多数985高校已出现本研倒挂现象)
1. [新能源车电池为何寿命短](https://so.toutiao.com/search?keyword=新能源车电池为何寿命短)
1. [俄方回应英首相拒邀普京参加明年G20](https://so.toutiao.com/search?keyword=俄方回应英首相拒邀普京参加明年G20)
1. [民航局提倡非必要不携带充电宝乘机](https://so.toutiao.com/search?keyword=民航局提倡非必要不携带充电宝乘机)
1. [奔驰新S级101.6万起有何看点](https://so.toutiao.com/search?keyword=奔驰新S级101.6万起有何看点)
1. [张亚中：台海唯一现状就是一个中国](https://so.toutiao.com/search?keyword=张亚中：台海唯一现状就是一个中国)
1. [特朗普一天两次盛赞中美关系](https://so.toutiao.com/search?keyword=特朗普一天两次盛赞中美关系)
1. [吉林：发生重大事故县党政一把手停职](https://so.toutiao.com/search?keyword=吉林：发生重大事故县党政一把手停职)
1. [美称塞尔维亚军工厂爆炸系俄方所为](https://so.toutiao.com/search?keyword=美称塞尔维亚军工厂爆炸系俄方所为)
1. [弗格：我们有很大空间继续往上冲](https://so.toutiao.com/search?keyword=弗格：我们有很大空间继续往上冲)
1. [高市早苗G20之行为何尴尬](https://so.toutiao.com/search?keyword=高市早苗G20之行为何尴尬)
1. [扎卢日内辞职或为参选乌总统布局](https://so.toutiao.com/search?keyword=扎卢日内辞职或为参选乌总统布局)
1. [澳门回归27周年](https://so.toutiao.com/search?keyword=澳门回归27周年)
1. [朝鲜俄罗斯韩国同一天谴责日本](https://so.toutiao.com/search?keyword=朝鲜俄罗斯韩国同一天谴责日本)
1. [中央考核巡查组暗访江苏](https://so.toutiao.com/search?keyword=中央考核巡查组暗访江苏)
1. [大风低温双预警齐发 多地气温偏低](https://so.toutiao.com/search?keyword=大风低温双预警齐发%20多地气温偏低)
1. [社保最低缴费年限已满就不用缴费了吗](https://so.toutiao.com/search?keyword=社保最低缴费年限已满就不用缴费了吗)
1. [持械入宋编剧：失败是我前半生底色](https://so.toutiao.com/search?keyword=持械入宋编剧：失败是我前半生底色)
1. [美国女子为护女开枪打死两女孩](https://so.toutiao.com/search?keyword=美国女子为护女开枪打死两女孩)
1. [世界冠军走进东南大学对战AI机器人](https://so.toutiao.com/search?keyword=世界冠军走进东南大学对战AI机器人)
1. [3元一条差评搞垮60万小店](https://so.toutiao.com/search?keyword=3元一条差评搞垮60万小店)
1. [这些习惯可能伤肾](https://so.toutiao.com/search?keyword=这些习惯可能伤肾)
1. [节日停火在即 俄乌前线交火不断](https://so.toutiao.com/search?keyword=节日停火在即%20俄乌前线交火不断)
1. [主力资金集中抢筹“易中天”](https://so.toutiao.com/search?keyword=主力资金集中抢筹“易中天”)
1. [斯诺克苏格兰公开赛中国选手会师决赛](https://so.toutiao.com/search?keyword=斯诺克苏格兰公开赛中国选手会师决赛)
1. [刘德华红馆开唱半个港圈都来了](https://so.toutiao.com/search?keyword=刘德华红馆开唱半个港圈都来了)
1. [阿富汗500万人将进入紧急饥饿状态](https://so.toutiao.com/search?keyword=阿富汗500万人将进入紧急饥饿状态)
1. [10岁女孩偷拿12700元买苹果手机](https://so.toutiao.com/search?keyword=10岁女孩偷拿12700元买苹果手机)
1. [刘德华罕见秀恩爱告白妻子](https://so.toutiao.com/search?keyword=刘德华罕见秀恩爱告白妻子)
1. [腾讯视频金鹅荣誉发布举行](https://so.toutiao.com/search?keyword=腾讯视频金鹅荣誉发布举行)
1. [曼城主帅：多纳鲁马有精彩扑救](https://so.toutiao.com/search?keyword=曼城主帅：多纳鲁马有精彩扑救)
1. [高层住宅未来怎么办](https://so.toutiao.com/search?keyword=高层住宅未来怎么办)
1. [中国好声音女歌手伍佳丽病逝 年仅40岁](https://so.toutiao.com/search?keyword=中国好声音女歌手伍佳丽病逝%20年仅40岁)
1. [人民日报：心疼骑手不点外卖有错吗](https://so.toutiao.com/search?keyword=人民日报：心疼骑手不点外卖有错吗)
1. [财政为何对养老和生育同时加码](https://so.toutiao.com/search?keyword=财政为何对养老和生育同时加码)
1. [刘德华披露结婚日期](https://so.toutiao.com/search?keyword=刘德华披露结婚日期)
1. [霍启山大婚后首亮相](https://so.toutiao.com/search?keyword=霍启山大婚后首亮相)
1. [苏林：永远铭记中国对越抗法战争支持](https://so.toutiao.com/search?keyword=苏林：永远铭记中国对越抗法战争支持)
1. [特朗普说芯片产自中国台湾](https://so.toutiao.com/search?keyword=特朗普说芯片产自中国台湾)
1. [同曦总经理回应冲突：董事长一时激动](https://so.toutiao.com/search?keyword=同曦总经理回应冲突：董事长一时激动)
1. [一部委原副司长、原司长接连主动投案](https://so.toutiao.com/search?keyword=一部委原副司长、原司长接连主动投案)
1. [中国制造这么强为何美元霸权还没松动](https://so.toutiao.com/search?keyword=中国制造这么强为何美元霸权还没松动)
1. [俄军为何不再追求炮弹洗地打法](https://so.toutiao.com/search?keyword=俄军为何不再追求炮弹洗地打法)
1. [媒体：保护学生隐私不是护短的挡箭牌](https://so.toutiao.com/search?keyword=媒体：保护学生隐私不是护短的挡箭牌)
1. [巴音布鲁克为何这么冷](https://so.toutiao.com/search?keyword=巴音布鲁克为何这么冷)
1. [网红保洁大叔：母亲翻来覆去刷我视频](https://so.toutiao.com/search?keyword=网红保洁大叔：母亲翻来覆去刷我视频)
1. [马筱梅回应霍启山娜然结婚没被邀请](https://so.toutiao.com/search?keyword=马筱梅回应霍启山娜然结婚没被邀请)
1. [广西高寒山区的冬日守护战](https://so.toutiao.com/search?keyword=广西高寒山区的冬日守护战)
1. [特朗普涉台表态为何指向台地区领导人](https://so.toutiao.com/search?keyword=特朗普涉台表态为何指向台地区领导人)
1. [正常咖啡杯到姚明手里秒变mini杯](https://so.toutiao.com/search?keyword=正常咖啡杯到姚明手里秒变mini杯)
1. [学生泼咖啡事件学校被指护犊子](https://so.toutiao.com/search?keyword=学生泼咖啡事件学校被指护犊子)
1. [林业局回应买家将鹦鹉冲进马桶](https://so.toutiao.com/search?keyword=林业局回应买家将鹦鹉冲进马桶)
1. [父亲写保证书阻止女儿离婚 法院判了](https://so.toutiao.com/search?keyword=父亲写保证书阻止女儿离婚%20法院判了)
1. [中央考核巡查组向山西反馈情况](https://so.toutiao.com/search?keyword=中央考核巡查组向山西反馈情况)
1. [A股市场底还有多远](https://so.toutiao.com/search?keyword=A股市场底还有多远)
1. [千岛群岛7.0级地震为何没引发海啸](https://so.toutiao.com/search?keyword=千岛群岛7.0级地震为何没引发海啸)
1. [欧印自贸协定对中国出口影响有多大](https://so.toutiao.com/search?keyword=欧印自贸协定对中国出口影响有多大)
1. [井柏然背后拥抱迟蓬引争议](https://so.toutiao.com/search?keyword=井柏然背后拥抱迟蓬引争议)
1. [记者直播看雪被“冻变色”](https://so.toutiao.com/search?keyword=记者直播看雪被“冻变色”)
1. [李斌：蔚来明年目标新增1000座换电站](https://so.toutiao.com/search?keyword=李斌：蔚来明年目标新增1000座换电站)
1. [日本疯狂扩军背后的经济逻辑](https://so.toutiao.com/search?keyword=日本疯狂扩军背后的经济逻辑)
1. [考研政治结束后考生分享感受](https://so.toutiao.com/search?keyword=考研政治结束后考生分享感受)
1. [马斯克称中国市场最大且最具挑战性](https://so.toutiao.com/search?keyword=马斯克称中国市场最大且最具挑战性)
1. [倪虹洁回应脸上被猫抓伤](https://so.toutiao.com/search?keyword=倪虹洁回应脸上被猫抓伤)
1. [徐帆新中式套装亮相搜狐时尚盛典](https://so.toutiao.com/search?keyword=徐帆新中式套装亮相搜狐时尚盛典)
1. [小伙撞脸少年张雪直播卖机车销量大涨](https://so.toutiao.com/search?keyword=小伙撞脸少年张雪直播卖机车销量大涨)
1. [俄官员：西方国家正深化敌俄政策](https://so.toutiao.com/search?keyword=俄官员：西方国家正深化敌俄政策)
1. [张萌龙丹妮携手出场意气风发](https://so.toutiao.com/search?keyword=张萌龙丹妮携手出场意气风发)
1. [电影人谈《后会友期》爆火原因](https://so.toutiao.com/search?keyword=电影人谈《后会友期》爆火原因)
1. [谭松韵隔空喊话刘学义](https://so.toutiao.com/search?keyword=谭松韵隔空喊话刘学义)
1. [钟丽缇张伦硕雪中走红毯](https://so.toutiao.com/search?keyword=钟丽缇张伦硕雪中走红毯)
1. [林高远回应伤病情况](https://so.toutiao.com/search?keyword=林高远回应伤病情况)
1. [日本军费大涨为何买不起宙斯盾舰](https://so.toutiao.com/search?keyword=日本军费大涨为何买不起宙斯盾舰)
1. [国产车真正的出海阻碍是什么](https://so.toutiao.com/search?keyword=国产车真正的出海阻碍是什么)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sun Dec 20 2026 12:50:56 GMT+0800 (China Standard Time) -->

1. [警方通报西安赛格商场坠亡事件](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6)
1. [尊界V800事件调查结果发布](https://www.zhihu.com/search?q=%E5%B0%8A%E7%95%8CV800%E4%BA%8B%E4%BB%B6%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%8F%91%E5%B8%83)
1. [演员荣梓杉涉嫌强奸罪被刑拘](https://www.zhihu.com/search?q=%E6%BC%94%E5%91%98%E8%8D%A3%E6%A2%93%E6%9D%89%E6%B6%89%E5%AB%8C%E5%BC%BA%E5%A5%B8%E7%BD%AA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [四部门就病猪一事约谈哈尔滨政府负责人](https://www.zhihu.com/search?q=%E5%9B%9B%E9%83%A8%E9%97%A8%E5%B0%B1%E7%97%85%E7%8C%AA%E4%B8%80%E4%BA%8B%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E8%B4%9F%E8%B4%A3%E4%BA%BA)
1. [OpenAI宣称攻克BSD猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8BBSD%E7%8C%9C%E6%83%B3)
1. [2027考研数学](https://www.zhihu.com/search?q=2027%E8%80%83%E7%A0%94%E6%95%B0%E5%AD%A6)
1. [特朗普称愿向中国出口更多芯片](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%84%BF%E5%90%91%E4%B8%AD%E5%9B%BD%E5%87%BA%E5%8F%A3%E6%9B%B4%E5%A4%9A%E8%8A%AF%E7%89%87)
1. [《沙丘3》中国首映礼及相关活动取消](https://www.zhihu.com/search?q=%E3%80%8A%E6%B2%99%E4%B8%983%E3%80%8B%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%98%A0%E7%A4%BC%E5%8F%8A%E7%9B%B8%E5%85%B3%E6%B4%BB%E5%8A%A8%E5%8F%96%E6%B6%88)
1. [交大「本质哥」全网求见梁文锋](https://www.zhihu.com/search?q=%E4%BA%A4%E5%A4%A7%E3%80%8C%E6%9C%AC%E8%B4%A8%E5%93%A5%E3%80%8D%E5%85%A8%E7%BD%91%E6%B1%82%E8%A7%81%E6%A2%81%E6%96%87%E9%94%8B)
1. [安卓版微信被攻破](https://www.zhihu.com/search?q=%E5%AE%89%E5%8D%93%E7%89%88%E5%BE%AE%E4%BF%A1%E8%A2%AB%E6%94%BB%E7%A0%B4)
1. [西安赛格一商户负责人坠亡](https://www.zhihu.com/search?q=%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E4%B8%80%E5%95%86%E6%88%B7%E8%B4%9F%E8%B4%A3%E4%BA%BA%E5%9D%A0%E4%BA%A1)
1. [网传刘国梁照片被撤下交大校友墙](https://www.zhihu.com/search?q=%E7%BD%91%E4%BC%A0%E5%88%98%E5%9B%BD%E6%A2%81%E7%85%A7%E7%89%87%E8%A2%AB%E6%92%A4%E4%B8%8B%E4%BA%A4%E5%A4%A7%E6%A0%A1%E5%8F%8B%E5%A2%99)
1. [路易吉因枪杀美医保CEO被判35年](https://www.zhihu.com/search?q=%E8%B7%AF%E6%98%93%E5%90%89%E5%9B%A0%E6%9E%AA%E6%9D%80%E7%BE%8E%E5%8C%BB%E4%BF%9DCEO%E8%A2%AB%E5%88%A435%E5%B9%B4)
1. [欧盟重罚TikTok19亿欧元](https://www.zhihu.com/search?q=%E6%AC%A7%E7%9B%9F%E9%87%8D%E7%BD%9ATikTok19%E4%BA%BF%E6%AC%A7%E5%85%83)
1. [2027考研英语](https://www.zhihu.com/search?q=2027%E8%80%83%E7%A0%94%E8%8B%B1%E8%AF%AD)
1. [男子因是试管婴儿被退婚](https://www.zhihu.com/search?q=%E7%94%B7%E5%AD%90%E5%9B%A0%E6%98%AF%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E8%A2%AB%E9%80%80%E5%A9%9A)
1. [胖东来暂时下架卡蓓诺洗发水](https://www.zhihu.com/search?q=%E8%83%96%E4%B8%9C%E6%9D%A5%E6%9A%82%E6%97%B6%E4%B8%8B%E6%9E%B6%E5%8D%A1%E8%93%93%E8%AF%BA%E6%B4%97%E5%8F%91%E6%B0%B4)
1. [央企高管给准女婿透内幕双双获刑](https://www.zhihu.com/search?q=%E5%A4%AE%E4%BC%81%E9%AB%98%E7%AE%A1%E7%BB%99%E5%87%86%E5%A5%B3%E5%A9%BF%E9%80%8F%E5%86%85%E5%B9%95%E5%8F%8C%E5%8F%8C%E8%8E%B7%E5%88%91)
1. [胖东来称因价格下架卡蓓诺洗发水](https://www.zhihu.com/search?q=%E8%83%96%E4%B8%9C%E6%9D%A5%E7%A7%B0%E5%9B%A0%E4%BB%B7%E6%A0%BC%E4%B8%8B%E6%9E%B6%E5%8D%A1%E8%93%93%E8%AF%BA%E6%B4%97%E5%8F%91%E6%B0%B4)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Dec 20 2026 14:22:35 GMT+0800 (China Standard Time) -->

1. [如何看待 Blacklight 对中国工程院院士、清华信息科学技术学院院长戴琼海团队论文的造假质疑？](https://www.zhihu.com/question/2117593105037894000)
1. [如何看待特朗普称「芯片产自中国，准确的说是中国台湾，有什么理由不卖芯片给出产芯片的国家」？](https://www.zhihu.com/question/2117742550350160100)
1. [DeepSeek 3FS 出来了，大伙咋评价？](https://www.zhihu.com/question/2117401071240991000)
1. [郑州一烧烤店遭同行刷近千条恶意差评，3元一条的差评拖垮60万的小店，暴露出哪些问题？商家该如何维权？](https://www.zhihu.com/question/2117644265862067500)
1. [自媒体称胖东来新乡旧址租金降到 400 万仍无人整体承租，还有盘活机会吗？](https://www.zhihu.com/question/2108249003762659300)
1. [如何看待甘肃省博物馆“马踏飞燕”将被国博借走半年？](https://www.zhihu.com/question/2115152161889961000)
1. [中国移动设计院因围标串标被暂停全军采购资格，什么是围标串标？哪些信息值得关注？](https://www.zhihu.com/question/2117254698457744600)
1. [为什么学校只教going to，而口语中从来都是gonna？](https://www.zhihu.com/question/1983091813662340600)
1. [如何评价小罗伯特·唐尼在《复仇者联盟 5》中饰演的毁灭博士？](https://www.zhihu.com/question/2116521570369921800)
1. [如何看待网传DeepSeek推出申请制闭源网络安全模型deepseek-flash-security？](https://www.zhihu.com/question/2117443676691550700)
1. [江淮汽车发公告称召回尊界对公司当期经营业绩不产生重大影响，客观来看，此事可能会对江淮产生多大的影响？](https://www.zhihu.com/question/2117605225066524700)
1. [张雪建议董路跟孙继海带队踢一场，称谁赢给谁赞助 1000 万，你们觉得孙继海敢应战吗？](https://www.zhihu.com/question/2117524516796745000)
1. [单打世界冠军石宇奇2-1险胜羽龙1号机器人，羽毛球机器人现在发展到了什么水平？](https://www.zhihu.com/question/2117679550024962300)
1. [国内电影圈是不是已经迎来它的“雅达利大崩溃”了？](https://www.zhihu.com/question/2105570906672308500)
1. [如何在美食方面像披萨放菠萝激怒意大利人一样激怒日本和韩国人？](https://www.zhihu.com/question/554499201)
1. [男子被录用后辞掉 23 万年薪工作，入职时被新公司拉黑，法院判赔 8.9 万余元，这赔偿能弥补损失吗？](https://www.zhihu.com/question/2116222293143720700)
1. [为什么“穷”字是穴宝盖加个力，而“富”字下面有一个口加一个田？](https://www.zhihu.com/question/1906253829713953300)
1. [如何评价北京大学数学教授不得已用 AI 加快论文进度，引用西游记感叹论文「不完美」？](https://www.zhihu.com/question/2117401245040366300)
1. [如果太阳熄灭 1 秒钟的话，地球上会在8分20秒后黑一秒钟吗？](https://www.zhihu.com/question/2116914100223604200)
1. [怎么看美国四州起诉 OpenAI、Anthropic 等巨头，要求暂停高风险 AI 研发？](https://www.zhihu.com/question/2116814561781213000)
1. [如何评价《现在就出发4》最后一期金晨回归？](https://www.zhihu.com/question/2116604214394753800)
1. [霍启刚接棒霍震霆任香港奥委会会长，将如何推动香港体育发展？](https://www.zhihu.com/question/2117005208928646700)
1. [如何看待比亚迪在英国硬刚捷豹路虎，正式起诉依法维护自身设计权益？](https://www.zhihu.com/question/2116843018527438600)
1. [如何评价《FX战士久留美》第十二集？](https://www.zhihu.com/question/2117041966831637800)
1. [为什么感觉现在大家都喜欢黛玉胜过宝钗呢？](https://www.zhihu.com/question/9117618133)
1. [《复仇者联盟5》都有哪些彩蛋？](https://www.zhihu.com/question/2116811669242377700)
1. [为什么王力宏这种六边形战士都会在婚恋上翻车？](https://www.zhihu.com/question/2116642261735950000)
1. [字节 CEO 称视频生成的 tokens 消耗仅占 1.4%，这种算力分配逻辑有哪些参考价值？](https://www.zhihu.com/question/2116511796781752800)
1. [博主称向甘肃灾区捐款 100 万元，实际仅捐 0.1 元，已被行政拘留，他还将承担哪些法律责任？](https://www.zhihu.com/question/2117004512871446500)
1. [漫威的成功之道是什么？为什么漫威能搭建起庞大成熟的电影宇宙，而 DC 始终没能做到？](https://www.zhihu.com/question/2111185022249951200)
1. [怎么看 OpenAI 用AI给 DeepSeek 和 Kimi 做性能优化，推理速度最高提升116%？](https://www.zhihu.com/question/2117571799584133400)
1. [“004型航母”会成为全球史上最大战舰吗？](https://www.zhihu.com/question/2007777533496677000)
1. [罗素兄弟直言《复联 5》不是打安全牌的电影，上映前已清楚哪里会有争议，并深思熟虑过，怎样看待这一表态？](https://www.zhihu.com/question/2117579452280595700)
1. [日本关西经济界代表团将访问北京，访华团规模约 80 人，释放了哪些信号？哪些信息值得关注？](https://www.zhihu.com/question/2117654940298638600)
1. [胖东来称卡蓓诺洗发水品牌和质量没有问题，是因价格及品牌营销模式问题下架，是这样吗？后续将如何处理？](https://www.zhihu.com/question/2117704458897584600)
1. [你都见过哪些最奇怪的汉字？](https://www.zhihu.com/question/412531730)
1. [Science 把 2026 年度科学突破授予「AI 改变数学」，对于这个结果你会意外吗？](https://www.zhihu.com/question/2117316254675628300)
1. [网友拍到哈尔滨极地公园的企鹅抖个不停，是因为冷吗？为啥企鹅也会被冻得发抖？](https://www.zhihu.com/question/2116295283046999600)
1. [如何看待《沙丘3》中国发行商传奇东方影业发表声明道歉，称将以最真诚的态度处理此事？](https://www.zhihu.com/question/2117851180198008600)
1. [尊界V800刹车支架断裂，给汽车研发中「沿用件」的使用和验证带来什么启示？](https://www.zhihu.com/question/2117555463487349200)
1. [英国首相伯纳姆提议废除近700年历史的贵族院，王室罕见表态，他能做到么，君主立宪制会受影响吗？](https://www.zhihu.com/question/2116993718838416400)
1. [服务器 DDR5 内存现货价格较峰值下跌近四成，为啥装电脑买内存还是这么贵？现在继续当「等等党」吗？](https://www.zhihu.com/question/2116897274458661400)
1. [如何评价网友爆料“赵一鸣零食”责成门店员工自掏腰包买下店内未售完的临期商品？](https://www.zhihu.com/question/2115244752308270600)
1. [为什么有些人存款已经有50万了，买一杯20元的奶茶还是要犹豫半天？](https://www.zhihu.com/question/2113663642373837300)
1. [给古代军队每人每天一瓶550 毫升的矿泉水、一罐红牛、一桶泡面，三选一哪项能对军队的加成更大？](https://www.zhihu.com/question/2095250067158464000)
1. [2026 年有哪些糟糕的游戏活动运营案例？它失败在哪？](https://www.zhihu.com/question/2111863779403232300)
1. [和最好的朋友慢慢走散之后，你有没有想过主动联系他一次？](https://www.zhihu.com/question/2117171985369261600)
1. [怎么看 DeepSeek 回应用 Claude Code 跑分，称绝不会像某些模型一样只适配自家产品？](https://www.zhihu.com/question/2117543860473685000)
1. [为什么现在很多90后，00后对领导缺乏敬畏之心？](https://www.zhihu.com/question/2116090977890977500)
1. [哪座城市的小吃让你至今念念不忘？每每想起来都会流口水，他们本地都有哪些出名好吃的美食？](https://www.zhihu.com/question/2106055740213421800)
1. [大学里有哪些习惯是看起来不起眼，坚持后却能带来复利的？](https://www.zhihu.com/question/2115858847084683300)
1. [如何评价《潜伏》里的戴笠？](https://www.zhihu.com/question/732583940)
1. [如何评价《复仇者联盟 5》中刘思慕饰演的尚气？](https://www.zhihu.com/question/2116522469888747300)
1. [小学生把「我重生了」写进作文，怎样看待这一现象？短剧对未成年人的生活可能有怎样的影响？](https://www.zhihu.com/question/2116960411773882600)
1. [如何看待诺奖得主 David Baker 用 AI 自查实验室论文，结果发现 4 篇有问题的论文？](https://www.zhihu.com/question/2117572483922633500)
1. [网传「本质哥」张林患双相情感障碍，真实情况如何？AI 行业极速内卷，会给从业者带来怎样的心理压力？](https://www.zhihu.com/question/2117276225890807800)
1. [如何评价《复仇者联盟 5》中由佩德罗·帕斯卡饰演的神奇先生？](https://www.zhihu.com/question/2116524725417670000)
1. [如何看待足协主席宋凯说「做足球，稳定很重要」，并点名成都蓉城「董事长三年换了仨，总经理换了俩」？](https://www.zhihu.com/question/2117326455273285400)
1. [试用期觉得工作不合适，应该趁早离职吗？](https://www.zhihu.com/question/2095475799944122400)
1. [火车和铁路工作人员怎么看待铁路迷？](https://www.zhihu.com/question/55975283)
1. [今年你为工作烧过最值的一笔 Token 是什么？它换回了什么？](https://www.zhihu.com/question/2113717825533756200)
1. [2026 年，你最庆幸自己及时离开了什么？](https://www.zhihu.com/question/2115920411359814400)
1. [正常城市通勤，一个月400-500的油费，有必要换电车吗？](https://www.zhihu.com/question/2116853954965522400)
1. [为什么聊天时「反复追问细节」会让人不舒服？](https://www.zhihu.com/question/2115052613112813600)
1. [为什么寄生生物普遍都很丑？](https://www.zhihu.com/question/2046140028510852900)
1. [硬件已经预装好了，座椅加热、部分智驾功能还要付费订阅，这种模式合理吗？](https://www.zhihu.com/question/2112614278733873200)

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
<!-- 最后更新时间 Sun Dec 20 2026 09:07:53 GMT+0800 (China Standard Time) -->

1. [习近平再次同这些领导人握手交流](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%86%8D%E6%AC%A1%E5%90%8C%E8%BF%99%E4%BA%9B%E9%A2%86%E5%AF%BC%E4%BA%BA%E6%8F%A1%E6%89%8B%E4%BA%A4%E6%B5%81%23&Refer=new_time)
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://s.weibo.com//weibo?q=%23%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E8%A2%AB%E5%B8%85%E5%B0%8F%E4%BC%99%E5%80%92%E8%BF%BD%E5%B7%B2%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23&t=31&band_rank=1&Refer=top)
1. [睡大觉正在成为一种新型成功学](https://s.weibo.com//weibo?q=%23%E7%9D%A1%E5%A4%A7%E8%A7%89%E6%AD%A3%E5%9C%A8%E6%88%90%E4%B8%BA%E4%B8%80%E7%A7%8D%E6%96%B0%E5%9E%8B%E6%88%90%E5%8A%9F%E5%AD%A6%23&t=31&band_rank=2&Refer=top)
1. [中国以自身发展为世界提供新机遇](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E4%BB%A5%E8%87%AA%E8%BA%AB%E5%8F%91%E5%B1%95%E4%B8%BA%E4%B8%96%E7%95%8C%E6%8F%90%E4%BE%9B%E6%96%B0%E6%9C%BA%E9%81%87%23&t=31&band_rank=3&Refer=top)
1. [日本上空出现大量乌鸦宛如末日景象](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%8A%E7%A9%BA%E5%87%BA%E7%8E%B0%E5%A4%A7%E9%87%8F%E4%B9%8C%E9%B8%A6%E5%AE%9B%E5%A6%82%E6%9C%AB%E6%97%A5%E6%99%AF%E8%B1%A1%23&t=31&band_rank=4&Refer=top)
1. [特朗普称中国台湾让台当局气急败坏](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E4%B8%AD%E5%9B%BD%E5%8F%B0%E6%B9%BE%E8%AE%A9%E5%8F%B0%E5%BD%93%E5%B1%80%E6%B0%94%E6%80%A5%E8%B4%A5%E5%9D%8F%23&t=31&band_rank=5&Refer=top)
1. [沙丘3发行商道歉](https://s.weibo.com//weibo?q=%23%E6%B2%99%E4%B8%983%E5%8F%91%E8%A1%8C%E5%95%86%E9%81%93%E6%AD%89%23&t=31&band_rank=6&Refer=top)
1. [10多只老虎组团上冰玩把冰踩塌了](https://s.weibo.com//weibo?q=%2310%E5%A4%9A%E5%8F%AA%E8%80%81%E8%99%8E%E7%BB%84%E5%9B%A2%E4%B8%8A%E5%86%B0%E7%8E%A9%E6%8A%8A%E5%86%B0%E8%B8%A9%E5%A1%8C%E4%BA%86%23&t=31&band_rank=7&Refer=top)
1. [男友和异性抖音养火花该分吗](https://s.weibo.com//weibo?q=%E7%94%B7%E5%8F%8B%E5%92%8C%E5%BC%82%E6%80%A7%E6%8A%96%E9%9F%B3%E5%85%BB%E7%81%AB%E8%8A%B1%E8%AF%A5%E5%88%86%E5%90%97&t=31&band_rank=8&Refer=top)
1. [章莹颖男友讲述遗体搜寻受阻原因](https://s.weibo.com//weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%94%B7%E5%8F%8B%E8%AE%B2%E8%BF%B0%E9%81%97%E4%BD%93%E6%90%9C%E5%AF%BB%E5%8F%97%E9%98%BB%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=9&Refer=top)
1. [兰香如故一晚拿了8个奖](https://s.weibo.com//weibo?q=%23%E5%85%B0%E9%A6%99%E5%A6%82%E6%95%85%E4%B8%80%E6%99%9A%E6%8B%BF%E4%BA%868%E4%B8%AA%E5%A5%96%23&t=31&band_rank=10&Refer=top)
1. [好声音学员伍佳丽离世](https://s.weibo.com//weibo?q=%23%E5%A5%BD%E5%A3%B0%E9%9F%B3%E5%AD%A6%E5%91%98%E4%BC%8D%E4%BD%B3%E4%B8%BD%E7%A6%BB%E4%B8%96%23&t=31&band_rank=11&Refer=top)
1. [钟丽缇冻得全程捂着肚子](https://s.weibo.com//weibo?q=%23%E9%92%9F%E4%B8%BD%E7%BC%87%E5%86%BB%E5%BE%97%E5%85%A8%E7%A8%8B%E6%8D%82%E7%9D%80%E8%82%9A%E5%AD%90%23&t=31&band_rank=12&Refer=top)
1. [白小纯输了粉丝群发言](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86%E7%B2%89%E4%B8%9D%E7%BE%A4%E5%8F%91%E8%A8%80%23&t=31&band_rank=13&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=14&Refer=top)
1. [刘德华14岁女儿正面照](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%BE%B7%E5%8D%8E14%E5%B2%81%E5%A5%B3%E5%84%BF%E6%AD%A3%E9%9D%A2%E7%85%A7%23&t=31&band_rank=15&Refer=top)
1. [唐艺昕瘦成这样了礼服还勒](https://s.weibo.com//weibo?q=%E5%94%90%E8%89%BA%E6%98%95%E7%98%A6%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%E7%A4%BC%E6%9C%8D%E8%BF%98%E5%8B%92&t=31&band_rank=16&Refer=top)
1. [金价震荡下跌](https://s.weibo.com//weibo?q=%E9%87%91%E4%BB%B7%E9%9C%87%E8%8D%A1%E4%B8%8B%E8%B7%8C&t=31&band_rank=17&Refer=top)
1. [22岁的张杰vs44岁的张杰](https://s.weibo.com//weibo?q=%2322%E5%B2%81%E7%9A%84%E5%BC%A0%E6%9D%B0vs44%E5%B2%81%E7%9A%84%E5%BC%A0%E6%9D%B0%23&t=31&band_rank=18&Refer=top)
1. [大奉打更人](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%A5%89%E6%89%93%E6%9B%B4%E4%BA%BA&t=31&band_rank=19&Refer=top)
1. [蔚来et5t](https://s.weibo.com//weibo?q=%E8%94%9A%E6%9D%A5et5t&t=31&band_rank=20&Refer=top)
1. [降低体脂率的7个技巧](https://s.weibo.com//weibo?q=%23%E9%99%8D%E4%BD%8E%E4%BD%93%E8%84%82%E7%8E%87%E7%9A%847%E4%B8%AA%E6%8A%80%E5%B7%A7%23&t=31&band_rank=21&Refer=top)
1. [王鹤棣圈内人口碑](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%9C%88%E5%86%85%E4%BA%BA%E5%8F%A3%E7%A2%91%23&t=31&band_rank=22&Refer=top)
1. [PEL](https://s.weibo.com//weibo?q=PEL&t=31&band_rank=23&Refer=top)
1. [纯稚混合双打吒宝](https://s.weibo.com//weibo?q=%23%E7%BA%AF%E7%A8%9A%E6%B7%B7%E5%90%88%E5%8F%8C%E6%89%93%E5%90%92%E5%AE%9D%23&t=31&band_rank=24&Refer=top)
1. [金饰克价年内已暴跌超600元](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%A5%B0%E5%85%8B%E4%BB%B7%E5%B9%B4%E5%86%85%E5%B7%B2%E6%9A%B4%E8%B7%8C%E8%B6%85600%E5%85%83%23&t=31&band_rank=25&Refer=top)
1. [曼城门将超级巨大离谱失误](https://s.weibo.com//weibo?q=%23%E6%9B%BC%E5%9F%8E%E9%97%A8%E5%B0%86%E8%B6%85%E7%BA%A7%E5%B7%A8%E5%A4%A7%E7%A6%BB%E8%B0%B1%E5%A4%B1%E8%AF%AF%23&t=31&band_rank=26&Refer=top)
1. [领域铁了心要嗑纯稚](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E9%93%81%E4%BA%86%E5%BF%83%E8%A6%81%E5%97%91%E7%BA%AF%E7%A8%9A%23&t=31&band_rank=27&Refer=top)
1. [AG领域直播](https://s.weibo.com//weibo?q=AG%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD&t=31&band_rank=28&Refer=top)
1. [白日提灯](https://s.weibo.com//weibo?q=%E7%99%BD%E6%97%A5%E6%8F%90%E7%81%AF&t=31&band_rank=29&Refer=top)
1. [金鹅荣誉没有尚公主](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%B9%85%E8%8D%A3%E8%AA%89%E6%B2%A1%E6%9C%89%E5%B0%9A%E5%85%AC%E4%B8%BB%23&t=31&band_rank=30&Refer=top)
1. [倒车10分钟被奔驰男求加微信](https://s.weibo.com//weibo?q=%E5%80%92%E8%BD%A610%E5%88%86%E9%92%9F%E8%A2%AB%E5%A5%94%E9%A9%B0%E7%94%B7%E6%B1%82%E5%8A%A0%E5%BE%AE%E4%BF%A1&t=31&band_rank=31&Refer=top)
1. [笔记本电脑价格涨疯了商家愁死了](https://s.weibo.com//weibo?q=%23%E7%AC%94%E8%AE%B0%E6%9C%AC%E7%94%B5%E8%84%91%E4%BB%B7%E6%A0%BC%E6%B6%A8%E7%96%AF%E4%BA%86%E5%95%86%E5%AE%B6%E6%84%81%E6%AD%BB%E4%BA%86%23&t=31&band_rank=32&Refer=top)
1. [PEL选手领域直播念ID被指低俗](https://s.weibo.com//weibo?q=%23PEL%E9%80%89%E6%89%8B%E9%A2%86%E5%9F%9F%E7%9B%B4%E6%92%AD%E5%BF%B5ID%E8%A2%AB%E6%8C%87%E4%BD%8E%E4%BF%97%23&t=31&band_rank=33&Refer=top)
1. [白敬亭给鹅加了范丞丞欧巴BGM](https://s.weibo.com//weibo?q=%23%E7%99%BD%E6%95%AC%E4%BA%AD%E7%BB%99%E9%B9%85%E5%8A%A0%E4%BA%86%E8%8C%83%E4%B8%9E%E4%B8%9E%E6%AC%A7%E5%B7%B4BGM%23&t=31&band_rank=34&Refer=top)
1. [监控AI思考只剩3到12个月](https://s.weibo.com//weibo?q=%E7%9B%91%E6%8E%A7AI%E6%80%9D%E8%80%83%E5%8F%AA%E5%89%A93%E5%88%B012%E4%B8%AA%E6%9C%88&t=31&band_rank=35&Refer=top)
1. [青稚选择吒宝](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E9%80%89%E6%8B%A9%E5%90%92%E5%AE%9D&t=31&band_rank=36&Refer=top)
1. [迪丽热巴剧组解救陷沙游客](https://s.weibo.com//weibo?q=%E8%BF%AA%E4%B8%BD%E7%83%AD%E5%B7%B4%E5%89%A7%E7%BB%84%E8%A7%A3%E6%95%91%E9%99%B7%E6%B2%99%E6%B8%B8%E5%AE%A2&t=31&band_rank=37&Refer=top)
1. [小孩读书真的不需要管吗](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E8%AF%BB%E4%B9%A6%E7%9C%9F%E7%9A%84%E4%B8%8D%E9%9C%80%E8%A6%81%E7%AE%A1%E5%90%97&t=31&band_rank=38&Refer=top)
1. [檀健次卢昱晓雪中共舞](https://s.weibo.com//weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E5%8D%A2%E6%98%B1%E6%99%93%E9%9B%AA%E4%B8%AD%E5%85%B1%E8%88%9E%23&t=31&band_rank=39&Refer=top)
1. [领域](https://s.weibo.com//weibo?q=%E9%A2%86%E5%9F%9F&t=31&band_rank=40&Refer=top)
1. [王鹤棣28岁生日下沉市场口碑](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A328%E5%B2%81%E7%94%9F%E6%97%A5%E4%B8%8B%E6%B2%89%E5%B8%82%E5%9C%BA%E5%8F%A3%E7%A2%91%23&t=31&band_rank=41&Refer=top)
1. [妈妈回应27岁脑瘫女孩结婚怀孕](https://s.weibo.com//weibo?q=%23%E5%A6%88%E5%A6%88%E5%9B%9E%E5%BA%9427%E5%B2%81%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23&t=31&band_rank=42&Refer=top)
1. [台舆论称特朗普提中国台湾并非口误](https://s.weibo.com//weibo?q=%23%E5%8F%B0%E8%88%86%E8%AE%BA%E7%A7%B0%E7%89%B9%E6%9C%97%E6%99%AE%E6%8F%90%E4%B8%AD%E5%9B%BD%E5%8F%B0%E6%B9%BE%E5%B9%B6%E9%9D%9E%E5%8F%A3%E8%AF%AF%23&t=31&band_rank=43&Refer=top)
1. [白小纯输了](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86&t=31&band_rank=44&Refer=top)
1. [鹭卓赵小童的关系](https://s.weibo.com//weibo?q=%23%E9%B9%AD%E5%8D%93%E8%B5%B5%E5%B0%8F%E7%AB%A5%E7%9A%84%E5%85%B3%E7%B3%BB%23&t=31&band_rank=45&Refer=top)
1. [负债300万武汉单亲妈妈摆摊卖卤味](https://s.weibo.com//weibo?q=%23%E8%B4%9F%E5%80%BA300%E4%B8%87%E6%AD%A6%E6%B1%89%E5%8D%95%E4%BA%B2%E5%A6%88%E5%A6%88%E6%91%86%E6%91%8A%E5%8D%96%E5%8D%A4%E5%91%B3%23&t=31&band_rank=46&Refer=top)
1. [王菲几乎零宣发拿下年度卓越歌手](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E8%8F%B2%E5%87%A0%E4%B9%8E%E9%9B%B6%E5%AE%A3%E5%8F%91%E6%8B%BF%E4%B8%8B%E5%B9%B4%E5%BA%A6%E5%8D%93%E8%B6%8A%E6%AD%8C%E6%89%8B%23&t=31&band_rank=47&Refer=top)
1. [白鹿陈哲远朝玉阶横店下雪玄学](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E9%99%88%E5%93%B2%E8%BF%9C%E6%9C%9D%E7%8E%89%E9%98%B6%E6%A8%AA%E5%BA%97%E4%B8%8B%E9%9B%AA%E7%8E%84%E5%AD%A6%23&t=31&band_rank=48&Refer=top)
1. [星星人跟羊有啥关系](https://s.weibo.com//weibo?q=%E6%98%9F%E6%98%9F%E4%BA%BA%E8%B7%9F%E7%BE%8A%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB&t=31&band_rank=49&Refer=top)
1. [明星海口星光大赏到达](https://s.weibo.com//weibo?q=%23%E6%98%8E%E6%98%9F%E6%B5%B7%E5%8F%A3%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%88%B0%E8%BE%BE%23&t=31&band_rank=50&Refer=top)
1. [日本上空出现大量乌鸦宛如末日景象](https://s.weibo.com//weibo?q=%23%E6%97%A5%E6%9C%AC%E4%B8%8A%E7%A9%BA%E5%87%BA%E7%8E%B0%E5%A4%A7%E9%87%8F%E4%B9%8C%E9%B8%A6%E5%AE%9B%E5%A6%82%E6%9C%AB%E6%97%A5%E6%99%AF%E8%B1%A1%23&t=31&band_rank=1&Refer=top)
1. [好声音学员伍佳丽离世](https://s.weibo.com//weibo?q=%23%E5%A5%BD%E5%A3%B0%E9%9F%B3%E5%AD%A6%E5%91%98%E4%BC%8D%E4%BD%B3%E4%B8%BD%E7%A6%BB%E4%B8%96%23&t=31&band_rank=2&Refer=top)
1. [白小纯输了](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86&t=31&band_rank=4&Refer=top)
1. [唐艺昕瘦成这样了礼服还勒](https://s.weibo.com//weibo?q=%E5%94%90%E8%89%BA%E6%98%95%E7%98%A6%E6%88%90%E8%BF%99%E6%A0%B7%E4%BA%86%E7%A4%BC%E6%9C%8D%E8%BF%98%E5%8B%92&t=31&band_rank=6&Refer=top)
1. [笔记本电脑价格涨疯了商家愁死了](https://s.weibo.com//weibo?q=%23%E7%AC%94%E8%AE%B0%E6%9C%AC%E7%94%B5%E8%84%91%E4%BB%B7%E6%A0%BC%E6%B6%A8%E7%96%AF%E4%BA%86%E5%95%86%E5%AE%B6%E6%84%81%E6%AD%BB%E4%BA%86%23&t=31&band_rank=7&Refer=top)
1. [金鹅荣誉没有尚公主](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%B9%85%E8%8D%A3%E8%AA%89%E6%B2%A1%E6%9C%89%E5%B0%9A%E5%85%AC%E4%B8%BB%23&t=31&band_rank=8&Refer=top)
1. [兰香如故一晚拿了8个奖](https://s.weibo.com//weibo?q=%23%E5%85%B0%E9%A6%99%E5%A6%82%E6%95%85%E4%B8%80%E6%99%9A%E6%8B%BF%E4%BA%868%E4%B8%AA%E5%A5%96%23&t=31&band_rank=9&Refer=top)
1. [蔚来et5t](https://s.weibo.com//weibo?q=%E8%94%9A%E6%9D%A5et5t&t=31&band_rank=10&Refer=top)
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://s.weibo.com//weibo?q=%23%E8%84%91%E7%98%AB%E5%A5%B3%E5%AD%A9%E8%A2%AB%E5%B8%85%E5%B0%8F%E4%BC%99%E5%80%92%E8%BF%BD%E5%B7%B2%E7%BB%93%E5%A9%9A%E6%80%80%E5%AD%95%23&t=31&band_rank=11&Refer=top)
1. [刘思慕第一次参加漫威晚宴没人理](https://s.weibo.com//weibo?q=%23%E5%88%98%E6%80%9D%E6%85%95%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%8F%82%E5%8A%A0%E6%BC%AB%E5%A8%81%E6%99%9A%E5%AE%B4%E6%B2%A1%E4%BA%BA%E7%90%86%23&t=31&band_rank=12&Refer=top)
1. [金饰克价年内已暴跌超600元](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%A5%B0%E5%85%8B%E4%BB%B7%E5%B9%B4%E5%86%85%E5%B7%B2%E6%9A%B4%E8%B7%8C%E8%B6%85600%E5%85%83%23&t=31&band_rank=13&Refer=top)
1. [章莹颖男友讲述遗体搜寻受阻原因](https://s.weibo.com//weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%94%B7%E5%8F%8B%E8%AE%B2%E8%BF%B0%E9%81%97%E4%BD%93%E6%90%9C%E5%AF%BB%E5%8F%97%E9%98%BB%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=14&Refer=top)
1. [花花输给青稚的原因](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E8%8A%B1%E8%BE%93%E7%BB%99%E9%9D%92%E7%A8%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=15&Refer=top)
1. [王菲几乎零宣发拿下年度卓越歌手](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E8%8F%B2%E5%87%A0%E4%B9%8E%E9%9B%B6%E5%AE%A3%E5%8F%91%E6%8B%BF%E4%B8%8B%E5%B9%B4%E5%BA%A6%E5%8D%93%E8%B6%8A%E6%AD%8C%E6%89%8B%23&t=31&band_rank=16&Refer=top)
1. [女子爬山意外找到去世发小坟墓](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E7%88%AC%E5%B1%B1%E6%84%8F%E5%A4%96%E6%89%BE%E5%88%B0%E5%8E%BB%E4%B8%96%E5%8F%91%E5%B0%8F%E5%9D%9F%E5%A2%93%23&t=31&band_rank=17&Refer=top)
1. [檀健次卢昱晓雪中共舞](https://s.weibo.com//weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E5%8D%A2%E6%98%B1%E6%99%93%E9%9B%AA%E4%B8%AD%E5%85%B1%E8%88%9E%23&t=31&band_rank=18&Refer=top)
1. [骄阳似我](https://s.weibo.com//weibo?q=%E9%AA%84%E9%98%B3%E4%BC%BC%E6%88%91&t=31&band_rank=19&Refer=top)
1. [白小纯直播](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9B%B4%E6%92%AD&t=31&band_rank=20&Refer=top)
1. [倒车10分钟被奔驰男求加微信](https://s.weibo.com//weibo?q=%E5%80%92%E8%BD%A610%E5%88%86%E9%92%9F%E8%A2%AB%E5%A5%94%E9%A9%B0%E7%94%B7%E6%B1%82%E5%8A%A0%E5%BE%AE%E4%BF%A1&t=31&band_rank=21&Refer=top)
1. [舔我的人直播火了后把我删了](https://s.weibo.com//weibo?q=%E8%88%94%E6%88%91%E7%9A%84%E4%BA%BA%E7%9B%B4%E6%92%AD%E7%81%AB%E4%BA%86%E5%90%8E%E6%8A%8A%E6%88%91%E5%88%A0%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [白日提灯](https://s.weibo.com//weibo?q=%E7%99%BD%E6%97%A5%E6%8F%90%E7%81%AF&t=31&band_rank=23&Refer=top)
1. [男朋友说一上来就索取很反感](https://s.weibo.com//weibo?q=%E7%94%B7%E6%9C%8B%E5%8F%8B%E8%AF%B4%E4%B8%80%E4%B8%8A%E6%9D%A5%E5%B0%B1%E7%B4%A2%E5%8F%96%E5%BE%88%E5%8F%8D%E6%84%9F&t=31&band_rank=24&Refer=top)
1. [星星人跟羊有啥关系](https://s.weibo.com//weibo?q=%E6%98%9F%E6%98%9F%E4%BA%BA%E8%B7%9F%E7%BE%8A%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB&t=31&band_rank=25&Refer=top)
1. [小孩读书真的不需要管吗](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E8%AF%BB%E4%B9%A6%E7%9C%9F%E7%9A%84%E4%B8%8D%E9%9C%80%E8%A6%81%E7%AE%A1%E5%90%97&t=31&band_rank=26&Refer=top)
1. [梁朝伟去看刘德华演唱会](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9C%9D%E4%BC%9F%E5%8E%BB%E7%9C%8B%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%23&t=31&band_rank=27&Refer=top)
1. [搜狐时尚盛典](https://s.weibo.com//weibo?q=%E6%90%9C%E7%8B%90%E6%97%B6%E5%B0%9A%E7%9B%9B%E5%85%B8&t=31&band_rank=28&Refer=top)
1. [领域说和青稚单挑被打到手抖](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E8%AF%B4%E5%92%8C%E9%9D%92%E7%A8%9A%E5%8D%95%E6%8C%91%E8%A2%AB%E6%89%93%E5%88%B0%E6%89%8B%E6%8A%96%23&t=31&band_rank=29&Refer=top)
1. [PEL刺激杯单挑王8进4分组](https://s.weibo.com//weibo?q=%23PEL%E5%88%BA%E6%BF%80%E6%9D%AF%E5%8D%95%E6%8C%91%E7%8E%8B8%E8%BF%9B4%E5%88%86%E7%BB%84%23&t=31&band_rank=30&Refer=top)
1. [沈阳保洁大叔火了之后活动不断](https://s.weibo.com//weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%81%AB%E4%BA%86%E4%B9%8B%E5%90%8E%E6%B4%BB%E5%8A%A8%E4%B8%8D%E6%96%AD%23&t=31&band_rank=31&Refer=top)
1. [雪地代写不是AI一张15](https://s.weibo.com//weibo?q=%E9%9B%AA%E5%9C%B0%E4%BB%A3%E5%86%99%E4%B8%8D%E6%98%AFAI%E4%B8%80%E5%BC%A015&t=31&band_rank=32&Refer=top)
1. [墨宝非宝说十二年故人戏没卖版权](https://s.weibo.com//weibo?q=%23%E5%A2%A8%E5%AE%9D%E9%9D%9E%E5%AE%9D%E8%AF%B4%E5%8D%81%E4%BA%8C%E5%B9%B4%E6%95%85%E4%BA%BA%E6%88%8F%E6%B2%A1%E5%8D%96%E7%89%88%E6%9D%83%23&t=31&band_rank=33&Refer=top)
1. [中国博主伦敦遭种族歧视辱骂](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E5%8D%9A%E4%B8%BB%E4%BC%A6%E6%95%A6%E9%81%AD%E7%A7%8D%E6%97%8F%E6%AD%A7%E8%A7%86%E8%BE%B1%E9%AA%82&t=31&band_rank=34&Refer=top)
1. [白鹿陈哲远朝玉阶横店下雪玄学](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E9%99%88%E5%93%B2%E8%BF%9C%E6%9C%9D%E7%8E%89%E9%98%B6%E6%A8%AA%E5%BA%97%E4%B8%8B%E9%9B%AA%E7%8E%84%E5%AD%A6%23&t=31&band_rank=35&Refer=top)
1. [周杰伦晴天5700万却排第三](https://s.weibo.com//weibo?q=%E5%91%A8%E6%9D%B0%E4%BC%A6%E6%99%B4%E5%A4%A95700%E4%B8%87%E5%8D%B4%E6%8E%92%E7%AC%AC%E4%B8%89&t=31&band_rank=36&Refer=top)
1. [奶奶床上铺了32层床单](https://s.weibo.com//weibo?q=%E5%A5%B6%E5%A5%B6%E5%BA%8A%E4%B8%8A%E9%93%BA%E4%BA%8632%E5%B1%82%E5%BA%8A%E5%8D%95&t=31&band_rank=37&Refer=top)
1. [特朗普说不卖给中国芯片相当荒唐](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E4%B8%8D%E5%8D%96%E7%BB%99%E4%B8%AD%E5%9B%BD%E8%8A%AF%E7%89%87%E7%9B%B8%E5%BD%93%E8%8D%92%E5%94%90%23&t=31&band_rank=38&Refer=top)
1. [监控AI思考只剩3到12个月](https://s.weibo.com//weibo?q=%E7%9B%91%E6%8E%A7AI%E6%80%9D%E8%80%83%E5%8F%AA%E5%89%A93%E5%88%B012%E4%B8%AA%E6%9C%88&t=31&band_rank=39&Refer=top)
1. [官方回应买家将鹦鹉冲进马桶](https://s.weibo.com//weibo?q=%23%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E4%B9%B0%E5%AE%B6%E5%B0%86%E9%B9%A6%E9%B9%89%E5%86%B2%E8%BF%9B%E9%A9%AC%E6%A1%B6%23&t=31&band_rank=40&Refer=top)
1. [玛莎拉蒂跌破35万元](https://s.weibo.com//weibo?q=%23%E7%8E%9B%E8%8E%8E%E6%8B%89%E8%92%82%E8%B7%8C%E7%A0%B435%E4%B8%87%E5%85%83%23&t=31&band_rank=41&Refer=top)
1. [陈钰琪怀孕风波后首次活动状态](https://s.weibo.com//weibo?q=%23%E9%99%88%E9%92%B0%E7%90%AA%E6%80%80%E5%AD%95%E9%A3%8E%E6%B3%A2%E5%90%8E%E9%A6%96%E6%AC%A1%E6%B4%BB%E5%8A%A8%E7%8A%B6%E6%80%81%23&t=31&band_rank=42&Refer=top)
1. [宋亚轩刘耀文又去滑雪了](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%88%98%E8%80%80%E6%96%87%E5%8F%88%E5%8E%BB%E6%BB%91%E9%9B%AA%E4%BA%86%23&t=31&band_rank=43&Refer=top)
1. [给婆婆录293只动物饲养教程](https://s.weibo.com//weibo?q=%E7%BB%99%E5%A9%86%E5%A9%86%E5%BD%95293%E5%8F%AA%E5%8A%A8%E7%89%A9%E9%A5%B2%E5%85%BB%E6%95%99%E7%A8%8B&t=31&band_rank=44&Refer=top)
1. [南方暴雪大暴雪又来了](https://s.weibo.com//weibo?q=%23%E5%8D%97%E6%96%B9%E6%9A%B4%E9%9B%AA%E5%A4%A7%E6%9A%B4%E9%9B%AA%E5%8F%88%E6%9D%A5%E4%BA%86%23&t=31&band_rank=45&Refer=top)
1. [单挑王](https://s.weibo.com//weibo?q=%E5%8D%95%E6%8C%91%E7%8E%8B&t=31&band_rank=46&Refer=top)
1. [许飞听到独美的反应](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E5%90%AC%E5%88%B0%E7%8B%AC%E7%BE%8E%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=47&Refer=top)
1. [男婴身亡涉事母亲怀孕被监视居住](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%A9%B4%E8%BA%AB%E4%BA%A1%E6%B6%89%E4%BA%8B%E6%AF%8D%E4%BA%B2%E6%80%80%E5%AD%95%E8%A2%AB%E7%9B%91%E8%A7%86%E5%B1%85%E4%BD%8F%23&t=31&band_rank=48&Refer=top)
1. [吴青峰怎么了](https://s.weibo.com//weibo?q=%E5%90%B4%E9%9D%92%E5%B3%B0%E6%80%8E%E4%B9%88%E4%BA%86&t=31&band_rank=49&Refer=top)
1. [陈广川 CBA](https://s.weibo.com//weibo?q=%E9%99%88%E5%B9%BF%E5%B7%9D%20CBA&t=31&band_rank=50&Refer=top)
1. [好声音学员伍佳丽离世](https://s.weibo.com//weibo?q=%23%E5%A5%BD%E5%A3%B0%E9%9F%B3%E5%AD%A6%E5%91%98%E4%BC%8D%E4%BD%B3%E4%B8%BD%E7%A6%BB%E4%B8%96%23&t=31&band_rank=1&Refer=top)
1. [白小纯输了](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BE%93%E4%BA%86&t=31&band_rank=2&Refer=top)
1. [中国在G20发出强音](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%9C%A8G20%E5%8F%91%E5%87%BA%E5%BC%BA%E9%9F%B3%23&t=31&band_rank=3&Refer=top)
1. [兰香如故一晚拿了8个奖](https://s.weibo.com//weibo?q=%23%E5%85%B0%E9%A6%99%E5%A6%82%E6%95%85%E4%B8%80%E6%99%9A%E6%8B%BF%E4%BA%868%E4%B8%AA%E5%A5%96%23&t=31&band_rank=7&Refer=top)
1. [笔记本电脑价格涨疯了商家愁死了](https://s.weibo.com//weibo?q=%23%E7%AC%94%E8%AE%B0%E6%9C%AC%E7%94%B5%E8%84%91%E4%BB%B7%E6%A0%BC%E6%B6%A8%E7%96%AF%E4%BA%86%E5%95%86%E5%AE%B6%E6%84%81%E6%AD%BB%E4%BA%86%23&t=31&band_rank=8&Refer=top)
1. [金鹅荣誉没有尚公主](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%B9%85%E8%8D%A3%E8%AA%89%E6%B2%A1%E6%9C%89%E5%B0%9A%E5%85%AC%E4%B8%BB%23&t=31&band_rank=9&Refer=top)
1. [奶奶床上铺了32层床单](https://s.weibo.com//weibo?q=%E5%A5%B6%E5%A5%B6%E5%BA%8A%E4%B8%8A%E9%93%BA%E4%BA%8632%E5%B1%82%E5%BA%8A%E5%8D%95&t=31&band_rank=10&Refer=top)
1. [领域说和青稚单挑被打到手抖](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E8%AF%B4%E5%92%8C%E9%9D%92%E7%A8%9A%E5%8D%95%E6%8C%91%E8%A2%AB%E6%89%93%E5%88%B0%E6%89%8B%E6%8A%96%23&t=31&band_rank=12&Refer=top)
1. [玛莎拉蒂跌破35万元](https://s.weibo.com//weibo?q=%23%E7%8E%9B%E8%8E%8E%E6%8B%89%E8%92%82%E8%B7%8C%E7%A0%B435%E4%B8%87%E5%85%83%23&t=31&band_rank=13&Refer=top)
1. [刘思慕第一次参加漫威晚宴没人理](https://s.weibo.com//weibo?q=%23%E5%88%98%E6%80%9D%E6%85%95%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%8F%82%E5%8A%A0%E6%BC%AB%E5%A8%81%E6%99%9A%E5%AE%B4%E6%B2%A1%E4%BA%BA%E7%90%86%23&t=31&band_rank=14&Refer=top)
1. [檀健次卢昱晓雪中共舞](https://s.weibo.com//weibo?q=%23%E6%AA%80%E5%81%A5%E6%AC%A1%E5%8D%A2%E6%98%B1%E6%99%93%E9%9B%AA%E4%B8%AD%E5%85%B1%E8%88%9E%23&t=31&band_rank=15&Refer=top)
1. [陈钰琪怀孕风波后首次活动状态](https://s.weibo.com//weibo?q=%23%E9%99%88%E9%92%B0%E7%90%AA%E6%80%80%E5%AD%95%E9%A3%8E%E6%B3%A2%E5%90%8E%E9%A6%96%E6%AC%A1%E6%B4%BB%E5%8A%A8%E7%8A%B6%E6%80%81%23&t=31&band_rank=16&Refer=top)
1. [花花输给青稚的原因](https://s.weibo.com//weibo?q=%23%E8%8A%B1%E8%8A%B1%E8%BE%93%E7%BB%99%E9%9D%92%E7%A8%9A%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=17&Refer=top)
1. [白小纯直播](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%9B%B4%E6%92%AD&t=31&band_rank=18&Refer=top)
1. [章莹颖男友讲述遗体搜寻受阻原因](https://s.weibo.com//weibo?q=%23%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%94%B7%E5%8F%8B%E8%AE%B2%E8%BF%B0%E9%81%97%E4%BD%93%E6%90%9C%E5%AF%BB%E5%8F%97%E9%98%BB%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=19&Refer=top)
1. [骄阳似我](https://s.weibo.com//weibo?q=%E9%AA%84%E9%98%B3%E4%BC%BC%E6%88%91&t=31&band_rank=20&Refer=top)
1. [星星人跟羊有啥关系](https://s.weibo.com//weibo?q=%E6%98%9F%E6%98%9F%E4%BA%BA%E8%B7%9F%E7%BE%8A%E6%9C%89%E5%95%A5%E5%85%B3%E7%B3%BB&t=31&band_rank=22&Refer=top)
1. [男朋友说一上来就索取很反感](https://s.weibo.com//weibo?q=%E7%94%B7%E6%9C%8B%E5%8F%8B%E8%AF%B4%E4%B8%80%E4%B8%8A%E6%9D%A5%E5%B0%B1%E7%B4%A2%E5%8F%96%E5%BE%88%E5%8F%8D%E6%84%9F&t=31&band_rank=23&Refer=top)
1. [金饰克价年内已暴跌超600元](https://s.weibo.com//weibo?q=%23%E9%87%91%E9%A5%B0%E5%85%8B%E4%BB%B7%E5%B9%B4%E5%86%85%E5%B7%B2%E6%9A%B4%E8%B7%8C%E8%B6%85600%E5%85%83%23&t=31&band_rank=24&Refer=top)
1. [白鹿陈哲远朝玉阶横店下雪玄学](https://s.weibo.com//weibo?q=%23%E7%99%BD%E9%B9%BF%E9%99%88%E5%93%B2%E8%BF%9C%E6%9C%9D%E7%8E%89%E9%98%B6%E6%A8%AA%E5%BA%97%E4%B8%8B%E9%9B%AA%E7%8E%84%E5%AD%A6%23&t=31&band_rank=25&Refer=top)
1. [女子爬山意外找到去世发小坟墓](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E7%88%AC%E5%B1%B1%E6%84%8F%E5%A4%96%E6%89%BE%E5%88%B0%E5%8E%BB%E4%B8%96%E5%8F%91%E5%B0%8F%E5%9D%9F%E5%A2%93%23&t=31&band_rank=26&Refer=top)
1. [周杰伦晴天5700万却排第三](https://s.weibo.com//weibo?q=%E5%91%A8%E6%9D%B0%E4%BC%A6%E6%99%B4%E5%A4%A95700%E4%B8%87%E5%8D%B4%E6%8E%92%E7%AC%AC%E4%B8%89&t=31&band_rank=27&Refer=top)
1. [吴青峰怎么了](https://s.weibo.com//weibo?q=%E5%90%B4%E9%9D%92%E5%B3%B0%E6%80%8E%E4%B9%88%E4%BA%86&t=31&band_rank=28&Refer=top)
1. [王楚然丞磊否认恋情](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%9E%E7%A3%8A%E5%90%A6%E8%AE%A4%E6%81%8B%E6%83%85&t=31&band_rank=29&Refer=top)
1. [宋亚轩刘耀文又去滑雪了](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E5%88%98%E8%80%80%E6%96%87%E5%8F%88%E5%8E%BB%E6%BB%91%E9%9B%AA%E4%BA%86%23&t=31&band_rank=30&Refer=top)
1. [墨宝非宝说十二年故人戏没卖版权](https://s.weibo.com//weibo?q=%23%E5%A2%A8%E5%AE%9D%E9%9D%9E%E5%AE%9D%E8%AF%B4%E5%8D%81%E4%BA%8C%E5%B9%B4%E6%95%85%E4%BA%BA%E6%88%8F%E6%B2%A1%E5%8D%96%E7%89%88%E6%9D%83%23&t=31&band_rank=31&Refer=top)
1. [白日提灯](https://s.weibo.com//weibo?q=%E7%99%BD%E6%97%A5%E6%8F%90%E7%81%AF&t=31&band_rank=32&Refer=top)
1. [朱珠私宴邀请了刘冲李现刘亦菲杨天真](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E7%8F%A0%E7%A7%81%E5%AE%B4%E9%82%80%E8%AF%B7%E4%BA%86%E5%88%98%E5%86%B2%E6%9D%8E%E7%8E%B0%E5%88%98%E4%BA%A6%E8%8F%B2%E6%9D%A8%E5%A4%A9%E7%9C%9F%23&t=31&band_rank=33&Refer=top)
1. [沈阳保洁大叔火了之后活动不断](https://s.weibo.com//weibo?q=%23%E6%B2%88%E9%98%B3%E4%BF%9D%E6%B4%81%E5%A4%A7%E5%8F%94%E7%81%AB%E4%BA%86%E4%B9%8B%E5%90%8E%E6%B4%BB%E5%8A%A8%E4%B8%8D%E6%96%AD%23&t=31&band_rank=34&Refer=top)
1. [李勒优忙活一上午没饭吃](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E5%8B%92%E4%BC%98%E5%BF%99%E6%B4%BB%E4%B8%80%E4%B8%8A%E5%8D%88%E6%B2%A1%E9%A5%AD%E5%90%83%23&t=31&band_rank=35&Refer=top)
1. [南方暴雪大暴雪又来了](https://s.weibo.com//weibo?q=%23%E5%8D%97%E6%96%B9%E6%9A%B4%E9%9B%AA%E5%A4%A7%E6%9A%B4%E9%9B%AA%E5%8F%88%E6%9D%A5%E4%BA%86%23&t=31&band_rank=36&Refer=top)
1. [小孩读书真的不需要管吗](https://s.weibo.com//weibo?q=%E5%B0%8F%E5%AD%A9%E8%AF%BB%E4%B9%A6%E7%9C%9F%E7%9A%84%E4%B8%8D%E9%9C%80%E8%A6%81%E7%AE%A1%E5%90%97&t=31&band_rank=37&Refer=top)
1. [蔚来et5t](https://s.weibo.com//weibo?q=%E8%94%9A%E6%9D%A5et5t&t=31&band_rank=38&Refer=top)
1. [特朗普说不卖给中国芯片相当荒唐](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E8%AF%B4%E4%B8%8D%E5%8D%96%E7%BB%99%E4%B8%AD%E5%9B%BD%E8%8A%AF%E7%89%87%E7%9B%B8%E5%BD%93%E8%8D%92%E5%94%90%23&t=31&band_rank=39&Refer=top)
1. [中国博主伦敦遭种族歧视辱骂](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E5%8D%9A%E4%B8%BB%E4%BC%A6%E6%95%A6%E9%81%AD%E7%A7%8D%E6%97%8F%E6%AD%A7%E8%A7%86%E8%BE%B1%E9%AA%82&t=31&band_rank=40&Refer=top)
1. [王菲几乎零宣发拿下年度卓越歌手](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E8%8F%B2%E5%87%A0%E4%B9%8E%E9%9B%B6%E5%AE%A3%E5%8F%91%E6%8B%BF%E4%B8%8B%E5%B9%B4%E5%BA%A6%E5%8D%93%E8%B6%8A%E6%AD%8C%E6%89%8B%23&t=31&band_rank=41&Refer=top)
1. [监控AI思考只剩3到12个月](https://s.weibo.com//weibo?q=%E7%9B%91%E6%8E%A7AI%E6%80%9D%E8%80%83%E5%8F%AA%E5%89%A93%E5%88%B012%E4%B8%AA%E6%9C%88&t=31&band_rank=42&Refer=top)
1. [腾讯今年四部赚钱大剧](https://s.weibo.com//weibo?q=%23%E8%85%BE%E8%AE%AF%E4%BB%8A%E5%B9%B4%E5%9B%9B%E9%83%A8%E8%B5%9A%E9%92%B1%E5%A4%A7%E5%89%A7%23&t=31&band_rank=43&Refer=top)
1. [朱志鑫梓渝肖战星光人物TOP3](https://s.weibo.com//weibo?q=%23%E6%9C%B1%E5%BF%97%E9%91%AB%E6%A2%93%E6%B8%9D%E8%82%96%E6%88%98%E6%98%9F%E5%85%89%E4%BA%BA%E7%89%A9TOP3%23&t=31&band_rank=44&Refer=top)
1. [Flandre安慰Viper](https://s.weibo.com//weibo?q=%23Flandre%E5%AE%89%E6%85%B0Viper%23&t=31&band_rank=45&Refer=top)
1. [梁朝伟去看刘德华演唱会](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9C%9D%E4%BC%9F%E5%8E%BB%E7%9C%8B%E5%88%98%E5%BE%B7%E5%8D%8E%E6%BC%94%E5%94%B1%E4%BC%9A%23&t=31&band_rank=46&Refer=top)
1. [虞书欣脱皮衣那一下](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E8%84%B1%E7%9A%AE%E8%A1%A3%E9%82%A3%E4%B8%80%E4%B8%8B%23&t=31&band_rank=47&Refer=top)
1. [PEL刺激杯单挑王8强](https://s.weibo.com//weibo?q=%23PEL%E5%88%BA%E6%BF%80%E6%9D%AF%E5%8D%95%E6%8C%91%E7%8E%8B8%E5%BC%BA%23&t=31&band_rank=48&Refer=top)
1. [石宇奇首局4比21机器人](https://s.weibo.com//weibo?q=%E7%9F%B3%E5%AE%87%E5%A5%87%E9%A6%96%E5%B1%804%E6%AF%9421%E6%9C%BA%E5%99%A8%E4%BA%BA&t=31&band_rank=49&Refer=top)
1. [男婴身亡涉事母亲怀孕被监视居住](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%A9%B4%E8%BA%AB%E4%BA%A1%E6%B6%89%E4%BA%8B%E6%AF%8D%E4%BA%B2%E6%80%80%E5%AD%95%E8%A2%AB%E7%9B%91%E8%A7%86%E5%B1%85%E4%BD%8F%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
