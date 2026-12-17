# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-17 10:28:08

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
<!-- 最后更新时间 Thu Dec 17 2026 08:35:00 GMT+0800 (China Standard Time) -->

1. [中央多部门集中增设省部级新闻发言人](https://so.toutiao.com/search?keyword=中央多部门集中增设省部级新闻发言人)
1. [特朗普又没叫高市早苗名字](https://so.toutiao.com/search?keyword=特朗普又没叫高市早苗名字)
1. [“六张网”托起热气腾腾的日子](https://so.toutiao.com/search?keyword=“六张网”托起热气腾腾的日子)
1. [外卖员回应雪天别点外卖](https://so.toutiao.com/search?keyword=外卖员回应雪天别点外卖)
1. [国家将对猪肉价格释放什么组合拳](https://so.toutiao.com/search?keyword=国家将对猪肉价格释放什么组合拳)
1. [李连杰AI新片首映](https://so.toutiao.com/search?keyword=李连杰AI新片首映)
1. [特朗普点名赖清德 “台独”遭暴击](https://so.toutiao.com/search?keyword=特朗普点名赖清德%20“台独”遭暴击)
1. [胖东来公布68页洗发水调查报告](https://so.toutiao.com/search?keyword=胖东来公布68页洗发水调查报告)
1. [“中原粮仓”韧性足](https://so.toutiao.com/search?keyword=“中原粮仓”韧性足)
1. [高市早苗G20记者会避谈无核三原则](https://so.toutiao.com/search?keyword=高市早苗G20记者会避谈无核三原则)
1. [网传“河南濮阳地震了”不实](https://so.toutiao.com/search?keyword=网传“河南濮阳地震了”不实)
1. [小狗雪地玩耍后裹上一圈雪花](https://so.toutiao.com/search?keyword=小狗雪地玩耍后裹上一圈雪花)
1. [刘德华朱丽蒨被偶遇](https://so.toutiao.com/search?keyword=刘德华朱丽蒨被偶遇)
1. [以军误击联合国哨所致人死伤](https://so.toutiao.com/search?keyword=以军误击联合国哨所致人死伤)
1. [湖北5地积雪深度突破12月极值](https://so.toutiao.com/search?keyword=湖北5地积雪深度突破12月极值)
1. [两只A股提前锁定退市](https://so.toutiao.com/search?keyword=两只A股提前锁定退市)
1. [水云间羽绒服鹅毛绒含量不达标](https://so.toutiao.com/search?keyword=水云间羽绒服鹅毛绒含量不达标)
1. [C罗儿子将获生涯首份职业合同](https://so.toutiao.com/search?keyword=C罗儿子将获生涯首份职业合同)
1. [高市离开后墨西哥女总统表情亮了](https://so.toutiao.com/search?keyword=高市离开后墨西哥女总统表情亮了)
1. [民航局回应拟收紧充电宝乘机规定](https://so.toutiao.com/search?keyword=民航局回应拟收紧充电宝乘机规定)
1. [男子钓上3斤半大黄鱼3000元卖掉](https://so.toutiao.com/search?keyword=男子钓上3斤半大黄鱼3000元卖掉)
1. [60万的保时捷卖13万都没人要](https://so.toutiao.com/search?keyword=60万的保时捷卖13万都没人要)
1. [C罗：我们不能停下也不会停下](https://so.toutiao.com/search?keyword=C罗：我们不能停下也不会停下)
1. [90岁焦晃《广州风云》中再演乾隆](https://so.toutiao.com/search?keyword=90岁焦晃《广州风云》中再演乾隆)
1. [龙餐馆进入奥斯卡国际影片短名单](https://so.toutiao.com/search?keyword=龙餐馆进入奥斯卡国际影片短名单)
1. [古特雷斯回应维和人员遇袭身亡](https://so.toutiao.com/search?keyword=古特雷斯回应维和人员遇袭身亡)
1. [稳市贵在“该出手时就出手”](https://so.toutiao.com/search?keyword=稳市贵在“该出手时就出手”)
1. [市场止跌反弹后多头信心能修复吗](https://so.toutiao.com/search?keyword=市场止跌反弹后多头信心能修复吗)
1. [小朋友帮扫车上积雪要价3元](https://so.toutiao.com/search?keyword=小朋友帮扫车上积雪要价3元)
1. [中国11月动力电池装车量突破100GWh](https://so.toutiao.com/search?keyword=中国11月动力电池装车量突破100GWh)
1. [车船税将进行调整](https://so.toutiao.com/search?keyword=车船税将进行调整)
1. [特朗普：已要求胡塞停止袭击沙特](https://so.toutiao.com/search?keyword=特朗普：已要求胡塞停止袭击沙特)
1. [特朗普：不支持台湾地区领导人的举动](https://so.toutiao.com/search?keyword=特朗普：不支持台湾地区领导人的举动)
1. [餐饮店老板煨藕汤送给扫雪人](https://so.toutiao.com/search?keyword=餐饮店老板煨藕汤送给扫雪人)
1. [影迷说不会二刷复联5](https://so.toutiao.com/search?keyword=影迷说不会二刷复联5)
1. [中国主张为全球治理提供新思路](https://so.toutiao.com/search?keyword=中国主张为全球治理提供新思路)
1. [冬天戴帽子有4个重要作用](https://so.toutiao.com/search?keyword=冬天戴帽子有4个重要作用)
1. [朱之文称已查清造谣抹黑者身份](https://so.toutiao.com/search?keyword=朱之文称已查清造谣抹黑者身份)
1. [男子零下25度穿短袖游长白山雪岭](https://so.toutiao.com/search?keyword=男子零下25度穿短袖游长白山雪岭)
1. [C罗当选利雅得胜利vs费哈全场最佳](https://so.toutiao.com/search?keyword=C罗当选利雅得胜利vs费哈全场最佳)
1. [马克龙：希望俄乌节日停火变持久休战](https://so.toutiao.com/search?keyword=马克龙：希望俄乌节日停火变持久休战)
1. [中方回应巴西拒绝联署G20峰会宣言](https://so.toutiao.com/search?keyword=中方回应巴西拒绝联署G20峰会宣言)
1. [台学者：日本迟早走上毁灭的单行道](https://so.toutiao.com/search?keyword=台学者：日本迟早走上毁灭的单行道)
1. [吕礼诗：台湾民众不想上战场](https://so.toutiao.com/search?keyword=吕礼诗：台湾民众不想上战场)
1. [国防部第二位80后发言人来了](https://so.toutiao.com/search?keyword=国防部第二位80后发言人来了)
1. [证监会再提输入性风险](https://so.toutiao.com/search?keyword=证监会再提输入性风险)
1. [胡塞称也门南部一营地遭袭致13死](https://so.toutiao.com/search?keyword=胡塞称也门南部一营地遭袭致13死)
1. [2026年A股监管风暴升级](https://so.toutiao.com/search?keyword=2026年A股监管风暴升级)
1. [阿里木大叔在会宁震区送温暖](https://so.toutiao.com/search?keyword=阿里木大叔在会宁震区送温暖)
1. [智驾现阶段该不该收费](https://so.toutiao.com/search?keyword=智驾现阶段该不该收费)
1. [中美元首迈阿密会晤为何规格特殊](https://so.toutiao.com/search?keyword=中美元首迈阿密会晤为何规格特殊)
1. [雪天有人点外卖存负罪感 外卖员回应](https://so.toutiao.com/search?keyword=雪天有人点外卖存负罪感%20外卖员回应)
1. [高市被提醒想想蘑菇云下曾发生过啥](https://so.toutiao.com/search?keyword=高市被提醒想想蘑菇云下曾发生过啥)
1. [《复联5》口碑出炉](https://so.toutiao.com/search?keyword=《复联5》口碑出炉)
1. [网络辟谣沙龙第四季在西安举行](https://so.toutiao.com/search?keyword=网络辟谣沙龙第四季在西安举行)
1. [拉夫罗夫G20现场当面回击默茨](https://so.toutiao.com/search?keyword=拉夫罗夫G20现场当面回击默茨)
1. [郭德纲回应拜干爹争议：是临时起意](https://so.toutiao.com/search?keyword=郭德纲回应拜干爹争议：是临时起意)
1. [特朗普：美国愿向中国出口更多芯片](https://so.toutiao.com/search?keyword=特朗普：美国愿向中国出口更多芯片)
1. [豪车价格集体跳水意味着什么](https://so.toutiao.com/search?keyword=豪车价格集体跳水意味着什么)
1. [亲绿学者称歼-35涂层一擦就掉被群嘲](https://so.toutiao.com/search?keyword=亲绿学者称歼-35涂层一擦就掉被群嘲)
1. [张晓刚升任国防部新闻局局长](https://so.toutiao.com/search?keyword=张晓刚升任国防部新闻局局长)
1. [高市G20合影站最后让日网民破防](https://so.toutiao.com/search?keyword=高市G20合影站最后让日网民破防)
1. [南方多地暴雪12月少见](https://so.toutiao.com/search?keyword=南方多地暴雪12月少见)
1. [男子穿卤鹅哥同款花棉袄送甲亢哥鸡腿](https://so.toutiao.com/search?keyword=男子穿卤鹅哥同款花棉袄送甲亢哥鸡腿)
1. [特朗普回应为何没在G20峰会批评普京](https://so.toutiao.com/search?keyword=特朗普回应为何没在G20峰会批评普京)
1. [1岁东北虎破冰下水泡起冷水澡](https://so.toutiao.com/search?keyword=1岁东北虎破冰下水泡起冷水澡)
1. [从年初追涨到年底浮亏：黄金牛止步](https://so.toutiao.com/search?keyword=从年初追涨到年底浮亏：黄金牛止步)
1. [中央和地方400位新闻发言人“亮相”](https://so.toutiao.com/search?keyword=中央和地方400位新闻发言人“亮相”)
1. [冬天戴帽子有这4个重要作用](https://so.toutiao.com/search?keyword=冬天戴帽子有这4个重要作用)
1. [巴西考虑限制向美国科技企业出口稀土](https://so.toutiao.com/search?keyword=巴西考虑限制向美国科技企业出口稀土)
1. [南京一医院1小时接诊5例雪天摔伤者](https://so.toutiao.com/search?keyword=南京一医院1小时接诊5例雪天摔伤者)
1. [保时捷CEO称永远不会推出纯电动911](https://so.toutiao.com/search?keyword=保时捷CEO称永远不会推出纯电动911)
1. [《复联5》是在消耗粉丝情怀吗](https://so.toutiao.com/search?keyword=《复联5》是在消耗粉丝情怀吗)
1. [国家为何如此重视2027年股市](https://so.toutiao.com/search?keyword=国家为何如此重视2027年股市)
1. [参与抓捕马杜罗押注获利士兵出庭作证](https://so.toutiao.com/search?keyword=参与抓捕马杜罗押注获利士兵出庭作证)
1. [巴菲特遗嘱真正值得看的是什么](https://so.toutiao.com/search?keyword=巴菲特遗嘱真正值得看的是什么)
1. [外交部回应特朗普涉台言论](https://so.toutiao.com/search?keyword=外交部回应特朗普涉台言论)
1. [汪明荃大赞霍家三位儿媳](https://so.toutiao.com/search?keyword=汪明荃大赞霍家三位儿媳)
1. [OpenAI：如人类跟不上AI就该放慢研发](https://so.toutiao.com/search?keyword=OpenAI：如人类跟不上AI就该放慢研发)
1. [中央财办为稳股市亮出哪张牌](https://so.toutiao.com/search?keyword=中央财办为稳股市亮出哪张牌)
1. [哈尔滨冰雪大世界万人蹦迪嗨翻全场](https://so.toutiao.com/search?keyword=哈尔滨冰雪大世界万人蹦迪嗨翻全场)
1. [《复仇者联盟5》有何看点](https://so.toutiao.com/search?keyword=《复仇者联盟5》有何看点)
1. [专家：低价股正被加速绞杀](https://so.toutiao.com/search?keyword=专家：低价股正被加速绞杀)
1. [为什么说有棱角的企业家人设更吃香](https://so.toutiao.com/search?keyword=为什么说有棱角的企业家人设更吃香)
1. [《复仇者联盟5》上映首日IMAX厅爆满](https://so.toutiao.com/search?keyword=《复仇者联盟5》上映首日IMAX厅爆满)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Thu Dec 17 2026 13:43:15 GMT+0800 (China Standard Time) -->

1. [特朗普称愿向中国出口更多芯片](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%84%BF%E5%90%91%E4%B8%AD%E5%9B%BD%E5%87%BA%E5%8F%A3%E6%9B%B4%E5%A4%9A%E8%8A%AF%E7%89%87)
1. [网红白虎宫百万在乌遭举报带走](https://www.zhihu.com/search?q=%E7%BD%91%E7%BA%A2%E7%99%BD%E8%99%8E%E5%AE%AB%E7%99%BE%E4%B8%87%E5%9C%A8%E4%B9%8C%E9%81%AD%E4%B8%BE%E6%8A%A5%E5%B8%A6%E8%B5%B0)
1. [民航局回应充电宝新规](https://www.zhihu.com/search?q=%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84)
1. [复联5口碑](https://www.zhihu.com/search?q=%E5%A4%8D%E8%81%945%E5%8F%A3%E7%A2%91)
1. [家长群接龙驱逐9岁骨折学生](https://www.zhihu.com/search?q=%E5%AE%B6%E9%95%BF%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E9%AA%A8%E6%8A%98%E5%AD%A6%E7%94%9F)
1. [知乎2026年度盘点](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E2026%E5%B9%B4%E5%BA%A6%E7%9B%98%E7%82%B9)
1. [高市早苗赴美会谈遭冷遇](https://www.zhihu.com/search?q=%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%B5%B4%E7%BE%8E%E4%BC%9A%E8%B0%88%E9%81%AD%E5%86%B7%E9%81%87)
1. [胖东来暂时下架卡蓓诺洗发水](https://www.zhihu.com/search?q=%E8%83%96%E4%B8%9C%E6%9D%A5%E6%9A%82%E6%97%B6%E4%B8%8B%E6%9E%B6%E5%8D%A1%E8%93%93%E8%AF%BA%E6%B4%97%E5%8F%91%E6%B0%B4)
1. [羊年总台春晚官宣](https://www.zhihu.com/search?q=%E7%BE%8A%E5%B9%B4%E6%80%BB%E5%8F%B0%E6%98%A5%E6%99%9A%E5%AE%98%E5%AE%A3)
1. [《后会友期》第十期](https://www.zhihu.com/search?q=%E3%80%8A%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E3%80%8B%E7%AC%AC%E5%8D%81%E6%9C%9F)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [媒体报道卖淫女母亲被杀案](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E6%8A%A5%E9%81%93%E5%8D%96%E6%B7%AB%E5%A5%B3%E6%AF%8D%E4%BA%B2%E8%A2%AB%E6%9D%80%E6%A1%88)
1. [中美元首迈阿密会晤](https://www.zhihu.com/search?q=%E4%B8%AD%E7%BE%8E%E5%85%83%E9%A6%96%E8%BF%88%E9%98%BF%E5%AF%86%E4%BC%9A%E6%99%A4)
1. [冯骥称GPT6.3强到惨绝人寰](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E7%A7%B0GPT6.3%E5%BC%BA%E5%88%B0%E6%83%A8%E7%BB%9D%E4%BA%BA%E5%AF%B0)
1. [偷骑同学电动车身亡车主被判赔](https://www.zhihu.com/search?q=%E5%81%B7%E9%AA%91%E5%90%8C%E5%AD%A6%E7%94%B5%E5%8A%A8%E8%BD%A6%E8%BA%AB%E4%BA%A1%E8%BD%A6%E4%B8%BB%E8%A2%AB%E5%88%A4%E8%B5%94)
1. [漳州要求办白事提前5天报备](https://www.zhihu.com/search?q=%E6%BC%B3%E5%B7%9E%E8%A6%81%E6%B1%82%E5%8A%9E%E7%99%BD%E4%BA%8B%E6%8F%90%E5%89%8D5%E5%A4%A9%E6%8A%A5%E5%A4%87)
1. [DeepSeek V4.1 Flash 更新](https://www.zhihu.com/search?q=DeepSeek%20V4.1%20Flash%20%E6%9B%B4%E6%96%B0)
1. [反抗霸凌被羁押少年拒绝检方道歉](https://www.zhihu.com/search?q=%E5%8F%8D%E6%8A%97%E9%9C%B8%E5%87%8C%E8%A2%AB%E7%BE%81%E6%8A%BC%E5%B0%91%E5%B9%B4%E6%8B%92%E7%BB%9D%E6%A3%80%E6%96%B9%E9%81%93%E6%AD%89)
1. [宇树科技拟用35亿闲置资金理财](https://www.zhihu.com/search?q=%E5%AE%87%E6%A0%91%E7%A7%91%E6%8A%80%E6%8B%9F%E7%94%A835%E4%BA%BF%E9%97%B2%E7%BD%AE%E8%B5%84%E9%87%91%E7%90%86%E8%B4%A2)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Thu Dec 17 2026 10:28:08 GMT+0800 (China Standard Time) -->

1. [特朗普表示美国愿向中国出口更多芯片，双方同意在芯片领域开展合作，释放了哪些信号？](https://www.zhihu.com/question/2116561077471286300)
1. [网红白虎「宫百万」在乌克兰遭举报带走，主人称后续可能把老虎带回中国，具体情况如何？带回中国可行吗？](https://www.zhihu.com/question/2116576005494137900)
1. [胖东来发布「卡蓓诺洗发水阶段调查报告」回应「假洋牌」争论，将暂下架该商品，后续核验工作该如何推进？](https://www.zhihu.com/question/2116707029028958200)
1. [怎样看待一年多内充电宝已迎三次标准变化，成了「年抛」，消费者只能被迫反复买单？商家该负责售后吗？](https://www.zhihu.com/question/2116285932609594400)
1. [如何看待《复仇者联盟5》豆瓣开分6.3，系列最低，高了还是低了？实至名归吗？](https://www.zhihu.com/question/2116605824663556600)
1. [英伟达一度跌破每股 120 美元， 股价较历史高点腰斩，市值蒸发 2.9 万亿美元，哪些信息值得关注？](https://www.zhihu.com/question/2116464003002152200)
1. [如何看待比亚迪与巴西工厂建筑公司取消合同？可能是受哪些因素影响？对比亚迪出海业务有何影响？](https://www.zhihu.com/question/2116304763230876200)
1. [百度文心智能体平台宣布 12 月 31 日停运，背后有何考量？目前各大厂的智能体业务布局有何变化？](https://www.zhihu.com/question/2116551503343382500)
1. [张无忌身怀两大神功都无法打败少林三位神僧，为什么阳顶天可以？](https://www.zhihu.com/question/533556864)
1. [全球变暖正在让毛乌素沙漠消失，为啥大家还认为变暖是坏事？](https://www.zhihu.com/question/2116446911280501200)
1. [DeepSeek 逼近 500 tokens/s，人眼根本读不了这么快，大模型继续提速究竟有什么意义？](https://www.zhihu.com/question/2116243809835152400)
1. [GPT-6.3 Astra 已经能破解打码内容，那以后我们发截图打码还管用吗？](https://www.zhihu.com/question/2116637998494381600)
1. [马斯克旗下Grok被指生成儿童性虐待及深度伪造色情内容，SpaceX被起诉，股价跳水，具体情况如何？](https://www.zhihu.com/question/2108924074198034000)
1. [莆田马拉松赛前 5 天封路被指扰民影响送娃上学，赛事管制该如何平衡办赛和民生需求？](https://www.zhihu.com/question/2116254490034698000)
1. [14岁少年反抗霸凌被羁押336天，无罪释放后不接受检方道歉，司法道歉有何标准？道歉之外还应如何纠错？](https://www.zhihu.com/question/2115145808836289800)
1. [为什么有的说法认为黄瓜和花生是相克的呢？吃了会肚子疼吗？](https://www.zhihu.com/question/2115021025348002300)
1. [腾讯旗下阅文宣布汇报不超三层，干部深入一线， CEO 称「 AI 越强大越需善用 AI 」，你怎么看？](https://www.zhihu.com/question/2116191906434753800)
1. [华春莹再度出任外交部新闻发言人，哪些信息值得关注？](https://www.zhihu.com/question/2116652239800629200)
1. [宗馥莉拟布局新品牌「哈兜兜」「呦yo快线」，明年销售目标 300 多亿元，如何解读？](https://www.zhihu.com/question/2115590042341077000)
1. [如何评价复旦大学代谢与整合学院李某明带公式造假，随后复旦大学回应举报属实将严肃处理?](https://www.zhihu.com/question/2116166038517830700)
1. [RTX3070Ti 显卡复产，仅三家英伟达合作伙伴规划供货，该显卡值得入手吗？](https://www.zhihu.com/question/2114895308991755800)
1. [为什么杜姆认为美队穿越害死了自己的妻儿，他的复仇方式却是要让所有的地球陪葬？](https://www.zhihu.com/question/2116593694757359900)
1. [如何评价2026LCK世界赛纪录片《The Moment》？有哪些内容值得关注？](https://www.zhihu.com/question/2115662521927473000)
1. [影视作品里有哪些绝妙的镜头语言设计？](https://www.zhihu.com/question/302776750)
1. [在研究生涯中，你的第一个研究方向/选题是如何确定的？](https://www.zhihu.com/question/2069054052843926500)
1. [为啥赵奢只赢秦国了一次，却可以名留青史？](https://www.zhihu.com/question/656181598)
1. [如何评价《复仇者联盟 5》中的雷神？](https://www.zhihu.com/question/2116521912100844500)
1. [如何评价中国足协主席宋凯称「中国足球绝对值得投资，当下是最好时代窗口」？](https://www.zhihu.com/question/2116436228614665200)
1. [问界新 M7 上市 1 小时大定突破 5800 台，该车型热销的核心原因是什么？](https://www.zhihu.com/question/2116284249565294800)
1. [如何评价《勇闯夺命岛》这部电影？](https://www.zhihu.com/question/21276195)
1. [中美元首在迈阿密举行会晤，有哪些信息值得关注？](https://www.zhihu.com/question/2116436456860395000)
1. [G20晚宴以蟹肉、牛柳配海鲈鱼、苹果甜点等菜品招待各国领导人，如何评价这份菜单？菜品搭配有哪些讲究？](https://www.zhihu.com/question/2116267446273438200)
1. [武汉这轮暴雪为什么下得又急又大？](https://www.zhihu.com/question/2116110195482943700)
1. [特朗普表示美方对台政策不变，不支持台湾地区领导人的想法和举动，如何理解这一表态？](https://www.zhihu.com/question/2116511518892356900)
1. [如何评价刚发布的GPT（Skydive）在具身智能上展现出惊人的zero-shot 泛化能力？](https://www.zhihu.com/question/2116227615560299500)
1. [澳大利亚央行抛售 36 吨黄金，接近该行黄金持仓总量的一半，释放了什么信号？](https://www.zhihu.com/question/2116188993637332500)
1. [如何看待《原神》7.3版本剧情？](https://www.zhihu.com/question/2116498720195987000)
1. [怎么看待deepseek v4.1 flash 1214在AA榜单拿下41分？符合你心理预期吗？](https://www.zhihu.com/question/2116459641458668800)
1. [罗永浩怒批索尼 3 万元随身听和砖头一样，宣称有「镀金螺丝」的这类高端随身听实际使用体验如何？](https://www.zhihu.com/question/2106164975773430800)
1. [为什么外卖都要二三十分钟才能到?](https://www.zhihu.com/question/1979274555198568000)
1. [孩子小时候是立规矩严管好还是顺其自然好？](https://www.zhihu.com/question/2083084809522394000)
1. [腾讯NBA新签女主播在NBA官方直播中穿短裙高跟疯狂抽象尬舞，对此你怎么看，现在专业直播间也这么扯吗？](https://www.zhihu.com/question/2115424644710912800)
1. [《欢迎来龙餐馆》进入 2027 奥斯卡国际影片初选短名单，你觉得最终入围的概率有多大？](https://www.zhihu.com/question/2116401260458988000)
1. [你的家乡有哪些「名人」，本地人却不太知道？](https://www.zhihu.com/question/2111617139929104600)
1. [马丽艾伦魏翔都是好演员，为何离了沈腾票房就是不行？](https://www.zhihu.com/question/2022350806599434800)
1. [你要是不缺钱，还会上班吗？](https://www.zhihu.com/question/2113342328597435400)
1. [5090 显卡从 4 万多跌至 2 万 8，中端显卡普遍降价 2000 元，现在适合入手显卡吗？](https://www.zhihu.com/question/2108245176665760500)
1. [学习电动力学前需要学习普通物理学的电磁学部分吗？](https://www.zhihu.com/question/334447277)
1. [大学期间学到的哪些知识或技能，让你觉得特别实用？](https://www.zhihu.com/question/2113317899704198100)
1. [为什么说装修的尽头是妥协？](https://www.zhihu.com/question/1919012603633578500)
1. [零基础做菜先学哪几道家常菜？](https://www.zhihu.com/question/2068411724097643300)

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
<!-- 最后更新时间 Thu Dec 17 2026 11:20:44 GMT+0800 (China Standard Time) -->

1. [中美关系大年画上圆满句号](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E7%BE%8E%E5%85%B3%E7%B3%BB%E5%A4%A7%E5%B9%B4%E7%94%BB%E4%B8%8A%E5%9C%86%E6%BB%A1%E5%8F%A5%E5%8F%B7%23&Refer=new_time)
1. [羊年春晚官宣](https://s.weibo.com//weibo?q=%23%E7%BE%8A%E5%B9%B4%E6%98%A5%E6%99%9A%E5%AE%98%E5%AE%A3%23&t=31&band_rank=1&Refer=top)
1. [孩子越养才越有感情](https://s.weibo.com//weibo?q=%E5%AD%A9%E5%AD%90%E8%B6%8A%E5%85%BB%E6%89%8D%E8%B6%8A%E6%9C%89%E6%84%9F%E6%83%85&t=31&band_rank=2&Refer=top)
1. [全国统一大市场破壁垒畅循环](https://s.weibo.com//weibo?q=%23%E5%85%A8%E5%9B%BD%E7%BB%9F%E4%B8%80%E5%A4%A7%E5%B8%82%E5%9C%BA%E7%A0%B4%E5%A3%81%E5%9E%92%E7%95%85%E5%BE%AA%E7%8E%AF%23&t=31&band_rank=3&Refer=top)
1. [C罗打破尘封近90年头球纪录](https://s.weibo.com//weibo?q=%23C%E7%BD%97%E6%89%93%E7%A0%B4%E5%B0%98%E5%B0%81%E8%BF%9190%E5%B9%B4%E5%A4%B4%E7%90%83%E7%BA%AA%E5%BD%95%23&t=31&band_rank=4&Refer=top)
1. [海底捞奖励一线员工近亿元黄金](https://s.weibo.com//weibo?q=%23%E6%B5%B7%E5%BA%95%E6%8D%9E%E5%A5%96%E5%8A%B1%E4%B8%80%E7%BA%BF%E5%91%98%E5%B7%A5%E8%BF%91%E4%BA%BF%E5%85%83%E9%BB%84%E9%87%91%23&t=31&band_rank=5&Refer=top)
1. [杨幂手握多部爆剧](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E5%B9%82%E6%89%8B%E6%8F%A1%E5%A4%9A%E9%83%A8%E7%88%86%E5%89%A7%23&t=31&band_rank=6&Refer=top)
1. [以军误击致联合国维和人员死亡](https://s.weibo.com//weibo?q=%23%E4%BB%A5%E5%86%9B%E8%AF%AF%E5%87%BB%E8%87%B4%E8%81%94%E5%90%88%E5%9B%BD%E7%BB%B4%E5%92%8C%E4%BA%BA%E5%91%98%E6%AD%BB%E4%BA%A1%23&t=31&band_rank=7&Refer=top)
1. [胖东来卡蓓诺洗发水原产地为日本](https://s.weibo.com//weibo?q=%23%E8%83%96%E4%B8%9C%E6%9D%A5%E5%8D%A1%E8%93%93%E8%AF%BA%E6%B4%97%E5%8F%91%E6%B0%B4%E5%8E%9F%E4%BA%A7%E5%9C%B0%E4%B8%BA%E6%97%A5%E6%9C%AC%23&t=31&band_rank=8&Refer=top)
1. [绵绵吉祥喜气洋洋](https://s.weibo.com//weibo?q=%23%E7%BB%B5%E7%BB%B5%E5%90%89%E7%A5%A5%E5%96%9C%E6%B0%94%E6%B4%8B%E6%B4%8B%23&t=31&band_rank=9&Refer=top)
1. [高市早苗被35分钟日美会谈泼冷水](https://s.weibo.com//weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%A2%AB35%E5%88%86%E9%92%9F%E6%97%A5%E7%BE%8E%E4%BC%9A%E8%B0%88%E6%B3%BC%E5%86%B7%E6%B0%B4%23&t=31&band_rank=10&Refer=top)
1. [娜然现在的黑头发都是染的](https://s.weibo.com//weibo?q=%23%E5%A8%9C%E7%84%B6%E7%8E%B0%E5%9C%A8%E7%9A%84%E9%BB%91%E5%A4%B4%E5%8F%91%E9%83%BD%E6%98%AF%E6%9F%93%E7%9A%84%23&t=31&band_rank=11&Refer=top)
1. [女子冒用副教授身份3年领薪20万](https://s.weibo.com//weibo?q=%E5%A5%B3%E5%AD%90%E5%86%92%E7%94%A8%E5%89%AF%E6%95%99%E6%8E%88%E8%BA%AB%E4%BB%BD3%E5%B9%B4%E9%A2%86%E8%96%AA20%E4%B8%87&t=31&band_rank=12&Refer=top)
1. [赵昭仪颜安开机](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E6%98%AD%E4%BB%AA%E9%A2%9C%E5%AE%89%E5%BC%80%E6%9C%BA%23&t=31&band_rank=13&Refer=top)
1. [C罗嘲笑球场安保又矮又胖](https://s.weibo.com//weibo?q=%23C%E7%BD%97%E5%98%B2%E7%AC%91%E7%90%83%E5%9C%BA%E5%AE%89%E4%BF%9D%E5%8F%88%E7%9F%AE%E5%8F%88%E8%83%96%23&t=31&band_rank=14&Refer=top)
1. [后会友期](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F&t=31&band_rank=15&Refer=top)
1. [许晋亨有多爱李嘉欣](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E6%99%8B%E4%BA%A8%E6%9C%89%E5%A4%9A%E7%88%B1%E6%9D%8E%E5%98%89%E6%AC%A3%23&t=31&band_rank=16&Refer=top)
1. [圆明园出现罕见冰蝴蝶景观](https://s.weibo.com//weibo?q=%23%E5%9C%86%E6%98%8E%E5%9B%AD%E5%87%BA%E7%8E%B0%E7%BD%95%E8%A7%81%E5%86%B0%E8%9D%B4%E8%9D%B6%E6%99%AF%E8%A7%82%23&t=31&band_rank=17&Refer=top)
1. [AI递归自我改进潜在时间节点预测提前](https://s.weibo.com//weibo?q=%23AI%E9%80%92%E5%BD%92%E8%87%AA%E6%88%91%E6%94%B9%E8%BF%9B%E6%BD%9C%E5%9C%A8%E6%97%B6%E9%97%B4%E8%8A%82%E7%82%B9%E9%A2%84%E6%B5%8B%E6%8F%90%E5%89%8D%23&t=31&band_rank=18&Refer=top)
1. [陈晓新剧阴湿男鬼味溢出屏幕了](https://s.weibo.com//weibo?q=%23%E9%99%88%E6%99%93%E6%96%B0%E5%89%A7%E9%98%B4%E6%B9%BF%E7%94%B7%E9%AC%BC%E5%91%B3%E6%BA%A2%E5%87%BA%E5%B1%8F%E5%B9%95%E4%BA%86%23&t=31&band_rank=19&Refer=top)
1. [航司回应哪些充电宝能上飞机](https://s.weibo.com//weibo?q=%23%E8%88%AA%E5%8F%B8%E5%9B%9E%E5%BA%94%E5%93%AA%E4%BA%9B%E5%85%85%E7%94%B5%E5%AE%9D%E8%83%BD%E4%B8%8A%E9%A3%9E%E6%9C%BA%23&t=31&band_rank=20&Refer=top)
1. [王鹤棣徐若晗领衔主演新剧](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%A3%A3%E5%BE%90%E8%8B%A5%E6%99%97%E9%A2%86%E8%A1%94%E4%B8%BB%E6%BC%94%E6%96%B0%E5%89%A7%23&t=31&band_rank=21&Refer=top)
1. [孙千和金世佳吻戏](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E5%92%8C%E9%87%91%E4%B8%96%E4%BD%B3%E5%90%BB%E6%88%8F%23&t=31&band_rank=22&Refer=top)
1. [拉宏致歉](https://s.weibo.com//weibo?q=%23%E6%8B%89%E5%AE%8F%E8%87%B4%E6%AD%89%23&t=31&band_rank=23&Refer=top)
1. [曝青稚为训练拒我家那小子邀约](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9D%92%E7%A8%9A%E4%B8%BA%E8%AE%AD%E7%BB%83%E6%8B%92%E6%88%91%E5%AE%B6%E9%82%A3%E5%B0%8F%E5%AD%90%E9%82%80%E7%BA%A6%23&t=31&band_rank=24&Refer=top)
1. [复联5美队拿不起雷神之锤](https://s.weibo.com//weibo?q=%23%E5%A4%8D%E8%81%945%E7%BE%8E%E9%98%9F%E6%8B%BF%E4%B8%8D%E8%B5%B7%E9%9B%B7%E7%A5%9E%E4%B9%8B%E9%94%A4%23&t=31&band_rank=25&Refer=top)
1. [问界新M7交付庄达菲](https://s.weibo.com//weibo?q=%23%E9%97%AE%E7%95%8C%E6%96%B0M7%E4%BA%A4%E4%BB%98%E5%BA%84%E8%BE%BE%E8%8F%B2%23&t=31&band_rank=26&Refer=top)
1. [女子带狗吃自助火锅门店永久关停](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C%23&t=31&band_rank=27&Refer=top)
1. [10岁男孩结肠密密麻麻全是息肉](https://s.weibo.com//weibo?q=%2310%E5%B2%81%E7%94%B7%E5%AD%A9%E7%BB%93%E8%82%A0%E5%AF%86%E5%AF%86%E9%BA%BB%E9%BA%BB%E5%85%A8%E6%98%AF%E6%81%AF%E8%82%89%23&t=31&band_rank=28&Refer=top)
1. [体坛不考虑放白小纯](https://s.weibo.com//weibo?q=%23%E4%BD%93%E5%9D%9B%E4%B8%8D%E8%80%83%E8%99%91%E6%94%BE%E7%99%BD%E5%B0%8F%E7%BA%AF%23&t=31&band_rank=29&Refer=top)
1. [英伟达大涨](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E4%BC%9F%E8%BE%BE%E5%A4%A7%E6%B6%A8%23&t=31&band_rank=30&Refer=top)
1. [韩国男人吃麻辣烫从吐槽到彻底上头](https://s.weibo.com//weibo?q=%E9%9F%A9%E5%9B%BD%E7%94%B7%E4%BA%BA%E5%90%83%E9%BA%BB%E8%BE%A3%E7%83%AB%E4%BB%8E%E5%90%90%E6%A7%BD%E5%88%B0%E5%BD%BB%E5%BA%95%E4%B8%8A%E5%A4%B4&t=31&band_rank=31&Refer=top)
1. [多部门向甘肃调拨1000套救灾板房](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E9%83%A8%E9%97%A8%E5%90%91%E7%94%98%E8%82%83%E8%B0%83%E6%8B%A81000%E5%A5%97%E6%95%91%E7%81%BE%E6%9D%BF%E6%88%BF%23&t=31&band_rank=32&Refer=top)
1. [脂肪肝早期可以逆转](https://s.weibo.com//weibo?q=%E8%84%82%E8%82%AA%E8%82%9D%E6%97%A9%E6%9C%9F%E5%8F%AF%E4%BB%A5%E9%80%86%E8%BD%AC&t=31&band_rank=33&Refer=top)
1. [画师拒接杀人犯梦女稿被索赔30%](https://s.weibo.com//weibo?q=%E7%94%BB%E5%B8%88%E6%8B%92%E6%8E%A5%E6%9D%80%E4%BA%BA%E7%8A%AF%E6%A2%A6%E5%A5%B3%E7%A8%BF%E8%A2%AB%E7%B4%A2%E8%B5%9430%25&t=31&band_rank=34&Refer=top)
1. [女儿非要养狗家长快被逼疯了](https://s.weibo.com//weibo?q=%E5%A5%B3%E5%84%BF%E9%9D%9E%E8%A6%81%E5%85%BB%E7%8B%97%E5%AE%B6%E9%95%BF%E5%BF%AB%E8%A2%AB%E9%80%BC%E7%96%AF%E4%BA%86&t=31&band_rank=35&Refer=top)
1. [向太透露霍启山娜然婚礼有几千人去](https://s.weibo.com//weibo?q=%23%E5%90%91%E5%A4%AA%E9%80%8F%E9%9C%B2%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E6%9C%89%E5%87%A0%E5%8D%83%E4%BA%BA%E5%8E%BB%23&t=31&band_rank=36&Refer=top)
1. [云初令大结局](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E5%A4%A7%E7%BB%93%E5%B1%80%23&t=31&band_rank=37&Refer=top)
1. [夏之光给李乃文把脉](https://s.weibo.com//weibo?q=%E5%A4%8F%E4%B9%8B%E5%85%89%E7%BB%99%E6%9D%8E%E4%B9%83%E6%96%87%E6%8A%8A%E8%84%89&t=31&band_rank=38&Refer=top)
1. [致裂管产销乱象调查](https://s.weibo.com//weibo?q=%23%E8%87%B4%E8%A3%82%E7%AE%A1%E4%BA%A7%E9%94%80%E4%B9%B1%E8%B1%A1%E8%B0%83%E6%9F%A5%23&t=31&band_rank=39&Refer=top)
1. [复联5 多元宇宙覆灭](https://s.weibo.com//weibo?q=%E5%A4%8D%E8%81%945%20%E5%A4%9A%E5%85%83%E5%AE%87%E5%AE%99%E8%A6%86%E7%81%AD&t=31&band_rank=40&Refer=top)
1. [33svan回应](https://s.weibo.com//weibo?q=%2333svan%E5%9B%9E%E5%BA%94%23&t=31&band_rank=41&Refer=top)
1. [拉宏妈妈为年会被网友挤爆致歉](https://s.weibo.com//weibo?q=%23%E6%8B%89%E5%AE%8F%E5%A6%88%E5%A6%88%E4%B8%BA%E5%B9%B4%E4%BC%9A%E8%A2%AB%E7%BD%91%E5%8F%8B%E6%8C%A4%E7%88%86%E8%87%B4%E6%AD%89%23&t=31&band_rank=42&Refer=top)
1. [1岁东北虎破冰下水泡起冷水澡](https://s.weibo.com//weibo?q=%231%E5%B2%81%E4%B8%9C%E5%8C%97%E8%99%8E%E7%A0%B4%E5%86%B0%E4%B8%8B%E6%B0%B4%E6%B3%A1%E8%B5%B7%E5%86%B7%E6%B0%B4%E6%BE%A1%23&t=31&band_rank=43&Refer=top)
1. [丁程鑫内娱洗澡vlog第一人](https://s.weibo.com//weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E5%86%85%E5%A8%B1%E6%B4%97%E6%BE%A1vlog%E7%AC%AC%E4%B8%80%E4%BA%BA%23&t=31&band_rank=44&Refer=top)
1. [李雪琴脸没什么变化只有身体瘦了](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%84%B8%E6%B2%A1%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%E5%8F%AA%E6%9C%89%E8%BA%AB%E4%BD%93%E7%98%A6%E4%BA%86%23&t=31&band_rank=45&Refer=top)
1. [手握5部以上爆剧的演员](https://s.weibo.com//weibo?q=%23%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%E7%9A%84%E6%BC%94%E5%91%98%23&t=31&band_rank=46&Refer=top)
1. [2030世界杯亚足联获8.5个名额](https://s.weibo.com//weibo?q=%232030%E4%B8%96%E7%95%8C%E6%9D%AF%E4%BA%9A%E8%B6%B3%E8%81%94%E8%8E%B78.5%E4%B8%AA%E5%90%8D%E9%A2%9D%23&t=31&band_rank=47&Refer=top)
1. [大冰连麦牛贩子说牛腱子是猪肉](https://s.weibo.com//weibo?q=%E5%A4%A7%E5%86%B0%E8%BF%9E%E9%BA%A6%E7%89%9B%E8%B4%A9%E5%AD%90%E8%AF%B4%E7%89%9B%E8%85%B1%E5%AD%90%E6%98%AF%E7%8C%AA%E8%82%89&t=31&band_rank=48&Refer=top)
1. [AI省时间不是让你多干活](https://s.weibo.com//weibo?q=AI%E7%9C%81%E6%97%B6%E9%97%B4%E4%B8%8D%E6%98%AF%E8%AE%A9%E4%BD%A0%E5%A4%9A%E5%B9%B2%E6%B4%BB&t=31&band_rank=49&Refer=top)
1. [马克龙公开反驳特朗普](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%85%8B%E9%BE%99%E5%85%AC%E5%BC%80%E5%8F%8D%E9%A9%B3%E7%89%B9%E6%9C%97%E6%99%AE%23&t=31&band_rank=50&Refer=top)
1. [习近平圆满结束出席G20峰会](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E5%9C%86%E6%BB%A1%E7%BB%93%E6%9D%9F%E5%87%BA%E5%B8%ADG20%E5%B3%B0%E4%BC%9A%23&Refer=new_time)
1. [外卖员回应雪天别点外卖](https://s.weibo.com//weibo?q=%23%E5%A4%96%E5%8D%96%E5%91%98%E5%9B%9E%E5%BA%94%E9%9B%AA%E5%A4%A9%E5%88%AB%E7%82%B9%E5%A4%96%E5%8D%96%23&t=31&band_rank=1&Refer=top)
1. [民航局回应充电宝新规](https://s.weibo.com//weibo?q=%23%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84%23&t=31&band_rank=2&Refer=top)
1. [两场峰会中国主张如一](https://s.weibo.com//weibo?q=%23%E4%B8%A4%E5%9C%BA%E5%B3%B0%E4%BC%9A%E4%B8%AD%E5%9B%BD%E4%B8%BB%E5%BC%A0%E5%A6%82%E4%B8%80%23&t=31&band_rank=3&Refer=top)
1. [圆明园出现罕见冰蝴蝶景观](https://s.weibo.com//weibo?q=%23%E5%9C%86%E6%98%8E%E5%9B%AD%E5%87%BA%E7%8E%B0%E7%BD%95%E8%A7%81%E5%86%B0%E8%9D%B4%E8%9D%B6%E6%99%AF%E8%A7%82%23&t=31&band_rank=4&Refer=top)
1. [复联5 滥用死亡](https://s.weibo.com//weibo?q=%E5%A4%8D%E8%81%945%20%E6%BB%A5%E7%94%A8%E6%AD%BB%E4%BA%A1&t=31&band_rank=5&Refer=top)
1. [年度精品国剧](https://s.weibo.com//weibo?q=%23%E5%B9%B4%E5%BA%A6%E7%B2%BE%E5%93%81%E5%9B%BD%E5%89%A7%23&t=31&band_rank=6&Refer=top)
1. [白小纯咚咚最后一把连追14分](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%92%9A%E5%92%9A%E6%9C%80%E5%90%8E%E4%B8%80%E6%8A%8A%E8%BF%9E%E8%BF%BD14%E5%88%86%23&t=31&band_rank=7&Refer=top)
1. [小城良方国剧盛典获奖感谢肖战](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E5%9F%8E%E8%89%AF%E6%96%B9%E5%9B%BD%E5%89%A7%E7%9B%9B%E5%85%B8%E8%8E%B7%E5%A5%96%E6%84%9F%E8%B0%A2%E8%82%96%E6%88%98%23&t=31&band_rank=8&Refer=top)
1. [复仇者联盟5真是塑料感满满](https://s.weibo.com//weibo?q=%23%E5%A4%8D%E4%BB%87%E8%80%85%E8%81%94%E7%9B%9F5%E7%9C%9F%E6%98%AF%E5%A1%91%E6%96%99%E6%84%9F%E6%BB%A1%E6%BB%A1%23&t=31&band_rank=9&Refer=top)
1. [TEC无缘刺激杯决赛](https://s.weibo.com//weibo?q=%23TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23&t=31&band_rank=10&Refer=top)
1. [女子带狗吃自助火锅门店永久关停](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C%23&t=31&band_rank=11&Refer=top)
1. [向太透露霍启山娜然婚礼有几千人去](https://s.weibo.com//weibo?q=%23%E5%90%91%E5%A4%AA%E9%80%8F%E9%9C%B2%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E6%9C%89%E5%87%A0%E5%8D%83%E4%BA%BA%E5%8E%BB%23&t=31&band_rank=12&Refer=top)
1. [张家齐首次澄清搬家原因](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%AE%B6%E9%BD%90%E9%A6%96%E6%AC%A1%E6%BE%84%E6%B8%85%E6%90%AC%E5%AE%B6%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=13&Refer=top)
1. [33svan回应](https://s.weibo.com//weibo?q=%2333svan%E5%9B%9E%E5%BA%94%23&t=31&band_rank=14&Refer=top)
1. [关晓彤被李佳琦的狗震惊了](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%A2%AB%E6%9D%8E%E4%BD%B3%E7%90%A6%E7%9A%84%E7%8B%97%E9%9C%87%E6%83%8A%E4%BA%86%23&t=31&band_rank=15&Refer=top)
1. [印度公布军用人形机器人](https://s.weibo.com//weibo?q=%23%E5%8D%B0%E5%BA%A6%E5%85%AC%E5%B8%83%E5%86%9B%E7%94%A8%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA%23&t=31&band_rank=16&Refer=top)
1. [甲亢哥弟弟沉迷中式零食吃不停](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E5%BC%9F%E5%BC%9F%E6%B2%89%E8%BF%B7%E4%B8%AD%E5%BC%8F%E9%9B%B6%E9%A3%9F%E5%90%83%E4%B8%8D%E5%81%9C%23&t=31&band_rank=17&Refer=top)
1. [李雪琴脸没什么变化只有身体瘦了](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E8%84%B8%E6%B2%A1%E4%BB%80%E4%B9%88%E5%8F%98%E5%8C%96%E5%8F%AA%E6%9C%89%E8%BA%AB%E4%BD%93%E7%98%A6%E4%BA%86%23&t=31&band_rank=18&Refer=top)
1. [台独遭当头暴击](https://s.weibo.com//weibo?q=%23%E5%8F%B0%E7%8B%AC%E9%81%AD%E5%BD%93%E5%A4%B4%E6%9A%B4%E5%87%BB%23&t=31&band_rank=19&Refer=top)
1. [GPT6.3Astra读唇语](https://s.weibo.com//weibo?q=GPT6.3Astra%E8%AF%BB%E5%94%87%E8%AF%AD&t=31&band_rank=20&Refer=top)
1. [手握5部以上爆剧的演员](https://s.weibo.com//weibo?q=%23%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%E7%9A%84%E6%BC%94%E5%91%98%23&t=31&band_rank=21&Refer=top)
1. [看似在控糖实则巨升糖的食物](https://s.weibo.com//weibo?q=%23%E7%9C%8B%E4%BC%BC%E5%9C%A8%E6%8E%A7%E7%B3%96%E5%AE%9E%E5%88%99%E5%B7%A8%E5%8D%87%E7%B3%96%E7%9A%84%E9%A3%9F%E7%89%A9%23&t=31&band_rank=22&Refer=top)
1. [脂肪肝发展到肝癌只有4步](https://s.weibo.com//weibo?q=%23%E8%84%82%E8%82%AA%E8%82%9D%E5%8F%91%E5%B1%95%E5%88%B0%E8%82%9D%E7%99%8C%E5%8F%AA%E6%9C%894%E6%AD%A5%23&t=31&band_rank=23&Refer=top)
1. [章莹颖父母仍在小红书直播带货](https://s.weibo.com//weibo?q=%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E6%AF%8D%E4%BB%8D%E5%9C%A8%E5%B0%8F%E7%BA%A2%E4%B9%A6%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7&t=31&band_rank=24&Refer=top)
1. [3纯](https://s.weibo.com//weibo?q=3%E7%BA%AF&t=31&band_rank=25&Refer=top)
1. [男子捉奸连捅情夫12刀获刑14年](https://s.weibo.com//weibo?q=%E7%94%B7%E5%AD%90%E6%8D%89%E5%A5%B8%E8%BF%9E%E6%8D%85%E6%83%85%E5%A4%AB12%E5%88%80%E8%8E%B7%E5%88%9114%E5%B9%B4&t=31&band_rank=26&Refer=top)
1. [王一博已续签乐华独家经纪合约](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%B7%B2%E7%BB%AD%E7%AD%BE%E4%B9%90%E5%8D%8E%E7%8B%AC%E5%AE%B6%E7%BB%8F%E7%BA%AA%E5%90%88%E7%BA%A6%23&t=31&band_rank=27&Refer=top)
1. [博主晒百万捐款截图实际捐一毛](https://s.weibo.com//weibo?q=%23%E5%8D%9A%E4%B8%BB%E6%99%92%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E6%88%AA%E5%9B%BE%E5%AE%9E%E9%99%85%E6%8D%90%E4%B8%80%E6%AF%9B%23&t=31&band_rank=28&Refer=top)
1. [关注甘肃会宁地震救援](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%B3%A8%E7%94%98%E8%82%83%E4%BC%9A%E5%AE%81%E5%9C%B0%E9%9C%87%E6%95%91%E6%8F%B4%23&t=31&band_rank=29&Refer=top)
1. [镜头转到董洁的时候](https://s.weibo.com//weibo?q=%23%E9%95%9C%E5%A4%B4%E8%BD%AC%E5%88%B0%E8%91%A3%E6%B4%81%E7%9A%84%E6%97%B6%E5%80%99%23&t=31&band_rank=30&Refer=top)
1. [45岁前患脂肪肝的人多年后患癌风险更高](https://s.weibo.com//weibo?q=%2345%E5%B2%81%E5%89%8D%E6%82%A3%E8%84%82%E8%82%AA%E8%82%9D%E7%9A%84%E4%BA%BA%E5%A4%9A%E5%B9%B4%E5%90%8E%E6%82%A3%E7%99%8C%E9%A3%8E%E9%99%A9%E6%9B%B4%E9%AB%98%23&t=31&band_rank=31&Refer=top)
1. [AI抗癌药研发或迎3年突破](https://s.weibo.com//weibo?q=AI%E6%8A%97%E7%99%8C%E8%8D%AF%E7%A0%94%E5%8F%91%E6%88%96%E8%BF%8E3%E5%B9%B4%E7%AA%81%E7%A0%B4&t=31&band_rank=32&Refer=top)
1. [妻子出轨被捉奸第三者携子上门寻衅](https://s.weibo.com//weibo?q=%23%E5%A6%BB%E5%AD%90%E5%87%BA%E8%BD%A8%E8%A2%AB%E6%8D%89%E5%A5%B8%E7%AC%AC%E4%B8%89%E8%80%85%E6%90%BA%E5%AD%90%E4%B8%8A%E9%97%A8%E5%AF%BB%E8%A1%85%23&t=31&band_rank=33&Refer=top)
1. [华春莹再度出任外交部新闻发言人](https://s.weibo.com//weibo?q=%23%E5%8D%8E%E6%98%A5%E8%8E%B9%E5%86%8D%E5%BA%A6%E5%87%BA%E4%BB%BB%E5%A4%96%E4%BA%A4%E9%83%A8%E6%96%B0%E9%97%BB%E5%8F%91%E8%A8%80%E4%BA%BA%23&t=31&band_rank=34&Refer=top)
1. [孙颖莎明年瞄准更重要赛事](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%98%8E%E5%B9%B4%E7%9E%84%E5%87%86%E6%9B%B4%E9%87%8D%E8%A6%81%E8%B5%9B%E4%BA%8B%23&t=31&band_rank=35&Refer=top)
1. [父母用孩子身份证买一等座自己坐](https://s.weibo.com//weibo?q=%E7%88%B6%E6%AF%8D%E7%94%A8%E5%AD%A9%E5%AD%90%E8%BA%AB%E4%BB%BD%E8%AF%81%E4%B9%B0%E4%B8%80%E7%AD%89%E5%BA%A7%E8%87%AA%E5%B7%B1%E5%9D%90&t=31&band_rank=36&Refer=top)
1. [王鹤润获奖感谢了任嘉伦](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E9%B9%A4%E6%B6%A6%E8%8E%B7%E5%A5%96%E6%84%9F%E8%B0%A2%E4%BA%86%E4%BB%BB%E5%98%89%E4%BC%A6%23&t=31&band_rank=37&Refer=top)
1. [高市早苗被35分钟日美会谈泼冷水](https://s.weibo.com//weibo?q=%23%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%A2%AB35%E5%88%86%E9%92%9F%E6%97%A5%E7%BE%8E%E4%BC%9A%E8%B0%88%E6%B3%BC%E5%86%B7%E6%B0%B4%23&t=31&band_rank=38&Refer=top)
1. [男子买冰柜多付10800元被拉黑](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E4%B9%B0%E5%86%B0%E6%9F%9C%E5%A4%9A%E4%BB%9810800%E5%85%83%E8%A2%AB%E6%8B%89%E9%BB%91%23&t=31&band_rank=39&Refer=top)
1. [AI省时间不是让你多干活](https://s.weibo.com//weibo?q=AI%E7%9C%81%E6%97%B6%E9%97%B4%E4%B8%8D%E6%98%AF%E8%AE%A9%E4%BD%A0%E5%A4%9A%E5%B9%B2%E6%B4%BB&t=31&band_rank=40&Refer=top)
1. [青稚被夺取淘汰次数最多](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A2%AB%E5%A4%BA%E5%8F%96%E6%B7%98%E6%B1%B0%E6%AC%A1%E6%95%B0%E6%9C%80%E5%A4%9A%23&t=31&band_rank=41&Refer=top)
1. [李雪琴张月的身形](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E5%BC%A0%E6%9C%88%E7%9A%84%E8%BA%AB%E5%BD%A2%23&t=31&band_rank=42&Refer=top)
1. [女子带狗吃自助火锅店长劝阻未果](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E5%BA%97%E9%95%BF%E5%8A%9D%E9%98%BB%E6%9C%AA%E6%9E%9C%23&t=31&band_rank=43&Refer=top)
1. [合肥高架桥积雪直播在线5000人](https://s.weibo.com//weibo?q=%E5%90%88%E8%82%A5%E9%AB%98%E6%9E%B6%E6%A1%A5%E7%A7%AF%E9%9B%AA%E7%9B%B4%E6%92%AD%E5%9C%A8%E7%BA%BF5000%E4%BA%BA&t=31&band_rank=44&Refer=top)
1. [倪虹洁领奖发言cue任嘉伦](https://s.weibo.com//weibo?q=%23%E5%80%AA%E8%99%B9%E6%B4%81%E9%A2%86%E5%A5%96%E5%8F%91%E8%A8%80cue%E4%BB%BB%E5%98%89%E4%BC%A6%23&t=31&band_rank=45&Refer=top)
1. [董璇说是于正找小酒窝演白鹿小时候](https://s.weibo.com//weibo?q=%23%E8%91%A3%E7%92%87%E8%AF%B4%E6%98%AF%E4%BA%8E%E6%AD%A3%E6%89%BE%E5%B0%8F%E9%85%92%E7%AA%9D%E6%BC%94%E7%99%BD%E9%B9%BF%E5%B0%8F%E6%97%B6%E5%80%99%23&t=31&band_rank=46&Refer=top)
1. [1米63女子花39万断骨增高后坐轮椅](https://s.weibo.com//weibo?q=%231%E7%B1%B363%E5%A5%B3%E5%AD%90%E8%8A%B139%E4%B8%87%E6%96%AD%E9%AA%A8%E5%A2%9E%E9%AB%98%E5%90%8E%E5%9D%90%E8%BD%AE%E6%A4%85%23&t=31&band_rank=47&Refer=top)
1. [复联5吐槽](https://s.weibo.com//weibo?q=%23%E5%A4%8D%E8%81%945%E5%90%90%E6%A7%BD%23&t=31&band_rank=48&Refer=top)
1. [意大利网红遭5名劫匪入室抢劫](https://s.weibo.com//weibo?q=%23%E6%84%8F%E5%A4%A7%E5%88%A9%E7%BD%91%E7%BA%A2%E9%81%AD5%E5%90%8D%E5%8A%AB%E5%8C%AA%E5%85%A5%E5%AE%A4%E6%8A%A2%E5%8A%AB%23&t=31&band_rank=49&Refer=top)
1. [曝我家那小子合租季嘉宾](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%88%91%E5%AE%B6%E9%82%A3%E5%B0%8F%E5%AD%90%E5%90%88%E7%A7%9F%E5%AD%A3%E5%98%89%E5%AE%BE%23&t=31&band_rank=50&Refer=top)
1. [TEC无缘刺激杯决赛](https://s.weibo.com//weibo?q=%23TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23&t=31&band_rank=1&Refer=top)
1. [华春莹再度出任中国外交部新闻发言人](https://s.weibo.com//weibo?q=%23%E5%8D%8E%E6%98%A5%E8%8E%B9%E5%86%8D%E5%BA%A6%E5%87%BA%E4%BB%BB%E4%B8%AD%E5%9B%BD%E5%A4%96%E4%BA%A4%E9%83%A8%E6%96%B0%E9%97%BB%E5%8F%91%E8%A8%80%E4%BA%BA%23&t=31&band_rank=2&Refer=top)
1. [一图解读11月我国经济运行亮点](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%9B%BE%E8%A7%A3%E8%AF%BB11%E6%9C%88%E6%88%91%E5%9B%BD%E7%BB%8F%E6%B5%8E%E8%BF%90%E8%A1%8C%E4%BA%AE%E7%82%B9%23&t=31&band_rank=3&Refer=top)
1. [Suk回应TEC无缘刺激杯决赛](https://s.weibo.com//weibo?q=%23Suk%E5%9B%9E%E5%BA%94TEC%E6%97%A0%E7%BC%98%E5%88%BA%E6%BF%80%E6%9D%AF%E5%86%B3%E8%B5%9B%23&t=31&band_rank=4&Refer=top)
1. [suk说白小纯越到关键时候越能站起来](https://s.weibo.com//weibo?q=%23suk%E8%AF%B4%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B6%8A%E5%88%B0%E5%85%B3%E9%94%AE%E6%97%B6%E5%80%99%E8%B6%8A%E8%83%BD%E7%AB%99%E8%B5%B7%E6%9D%A5%23&t=31&band_rank=6&Refer=top)
1. [民航局回应充电宝新规](https://s.weibo.com//weibo?q=%23%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84%23&t=31&band_rank=7&Refer=top)
1. [国剧盛典内场](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E5%89%A7%E7%9B%9B%E5%85%B8%E5%86%85%E5%9C%BA%23&t=31&band_rank=8&Refer=top)
1. [外卖员回应雪天别点外卖](https://s.weibo.com//weibo?q=%23%E5%A4%96%E5%8D%96%E5%91%98%E5%9B%9E%E5%BA%94%E9%9B%AA%E5%A4%A9%E5%88%AB%E7%82%B9%E5%A4%96%E5%8D%96%23&t=31&band_rank=9&Refer=top)
1. [郭宇欣获奖时哭了](https://s.weibo.com//weibo?q=%23%E9%83%AD%E5%AE%87%E6%AC%A3%E8%8E%B7%E5%A5%96%E6%97%B6%E5%93%AD%E4%BA%86%23&t=31&band_rank=10&Refer=top)
1. [关晓彤被李佳琦的狗震惊了](https://s.weibo.com//weibo?q=%23%E5%85%B3%E6%99%93%E5%BD%A4%E8%A2%AB%E6%9D%8E%E4%BD%B3%E7%90%A6%E7%9A%84%E7%8B%97%E9%9C%87%E6%83%8A%E4%BA%86%23&t=31&band_rank=11&Refer=top)
1. [青稚被夺取淘汰次数最多](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E8%A2%AB%E5%A4%BA%E5%8F%96%E6%B7%98%E6%B1%B0%E6%AC%A1%E6%95%B0%E6%9C%80%E5%A4%9A%23&t=31&band_rank=12&Refer=top)
1. [女子带狗吃自助火锅门店永久关停](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E5%B8%A6%E7%8B%97%E5%90%83%E8%87%AA%E5%8A%A9%E7%81%AB%E9%94%85%E9%97%A8%E5%BA%97%E6%B0%B8%E4%B9%85%E5%85%B3%E5%81%9C%23&t=31&band_rank=13&Refer=top)
1. [3纯](https://s.weibo.com//weibo?q=3%E7%BA%AF&t=31&band_rank=14&Refer=top)
1. [博主晒百万捐款截图实际捐一毛](https://s.weibo.com//weibo?q=%23%E5%8D%9A%E4%B8%BB%E6%99%92%E7%99%BE%E4%B8%87%E6%8D%90%E6%AC%BE%E6%88%AA%E5%9B%BE%E5%AE%9E%E9%99%85%E6%8D%90%E4%B8%80%E6%AF%9B%23&t=31&band_rank=15&Refer=top)
1. [体坛超话](https://s.weibo.com//weibo?q=%E4%BD%93%E5%9D%9B%E8%B6%85%E8%AF%9D&t=31&band_rank=16&Refer=top)
1. [DeepSeek心理医生让我崩溃](https://s.weibo.com//weibo?q=DeepSeek%E5%BF%83%E7%90%86%E5%8C%BB%E7%94%9F%E8%AE%A9%E6%88%91%E5%B4%A9%E6%BA%83&t=31&band_rank=17&Refer=top)
1. [台独遭当头暴击](https://s.weibo.com//weibo?q=%23%E5%8F%B0%E7%8B%AC%E9%81%AD%E5%BD%93%E5%A4%B4%E6%9A%B4%E5%87%BB%23&t=31&band_rank=18&Refer=top)
1. [华谊兄弟股价首次跌破1元](https://s.weibo.com//weibo?q=%23%E5%8D%8E%E8%B0%8A%E5%85%84%E5%BC%9F%E8%82%A1%E4%BB%B7%E9%A6%96%E6%AC%A1%E8%B7%8C%E7%A0%B41%E5%85%83%23&t=31&band_rank=19&Refer=top)
1. [名创优品的分层社保就是在公然违法](https://s.weibo.com//weibo?q=%23%E5%90%8D%E5%88%9B%E4%BC%98%E5%93%81%E7%9A%84%E5%88%86%E5%B1%82%E7%A4%BE%E4%BF%9D%E5%B0%B1%E6%98%AF%E5%9C%A8%E5%85%AC%E7%84%B6%E8%BF%9D%E6%B3%95%23&t=31&band_rank=20&Refer=top)
1. [临沂中医院干部被指接受有偿陪侍](https://s.weibo.com//weibo?q=%23%E4%B8%B4%E6%B2%82%E4%B8%AD%E5%8C%BB%E9%99%A2%E5%B9%B2%E9%83%A8%E8%A2%AB%E6%8C%87%E6%8E%A5%E5%8F%97%E6%9C%89%E5%81%BF%E9%99%AA%E4%BE%8D%23&t=31&band_rank=21&Refer=top)
1. [参加央视跨年晚会录制的明星](https://s.weibo.com//weibo?q=%23%E5%8F%82%E5%8A%A0%E5%A4%AE%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%99%9A%E4%BC%9A%E5%BD%95%E5%88%B6%E7%9A%84%E6%98%8E%E6%98%9F%23&t=31&band_rank=22&Refer=top)
1. [手握5部以上爆剧的演员](https://s.weibo.com//weibo?q=%23%E6%89%8B%E6%8F%A15%E9%83%A8%E4%BB%A5%E4%B8%8A%E7%88%86%E5%89%A7%E7%9A%84%E6%BC%94%E5%91%98%23&t=31&band_rank=23&Refer=top)
1. [白小纯此生从此分明了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%AD%A4%E7%94%9F%E4%BB%8E%E6%AD%A4%E5%88%86%E6%98%8E%E4%BA%86%23&t=31&band_rank=24&Refer=top)
1. [李雪琴张月的身形](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E5%BC%A0%E6%9C%88%E7%9A%84%E8%BA%AB%E5%BD%A2%23&t=31&band_rank=25&Refer=top)
1. [章莹颖父母仍在小红书直播带货](https://s.weibo.com//weibo?q=%E7%AB%A0%E8%8E%B9%E9%A2%96%E7%88%B6%E6%AF%8D%E4%BB%8D%E5%9C%A8%E5%B0%8F%E7%BA%A2%E4%B9%A6%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7&t=31&band_rank=26&Refer=top)
1. [父母用孩子身份证买一等座自己坐](https://s.weibo.com//weibo?q=%E7%88%B6%E6%AF%8D%E7%94%A8%E5%AD%A9%E5%AD%90%E8%BA%AB%E4%BB%BD%E8%AF%81%E4%B9%B0%E4%B8%80%E7%AD%89%E5%BA%A7%E8%87%AA%E5%B7%B1%E5%9D%90&t=31&band_rank=27&Refer=top)
1. [男子钓3斤半大黄鱼卖3000被抢着买](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E9%92%933%E6%96%A4%E5%8D%8A%E5%A4%A7%E9%BB%84%E9%B1%BC%E5%8D%963000%E8%A2%AB%E6%8A%A2%E7%9D%80%E4%B9%B0%23&t=31&band_rank=28&Refer=top)
1. [辛鲍姆被高市早苗挡得无法落座](https://s.weibo.com//weibo?q=%23%E8%BE%9B%E9%B2%8D%E5%A7%86%E8%A2%AB%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E6%8C%A1%E5%BE%97%E6%97%A0%E6%B3%95%E8%90%BD%E5%BA%A7%23&t=31&band_rank=29&Refer=top)
1. [广东加入全国下雪群聊](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C%E5%8A%A0%E5%85%A5%E5%85%A8%E5%9B%BD%E4%B8%8B%E9%9B%AA%E7%BE%A4%E8%81%8A%23&t=31&band_rank=30&Refer=top)
1. [妻子出轨被捉奸第三者携子上门寻衅](https://s.weibo.com//weibo?q=%23%E5%A6%BB%E5%AD%90%E5%87%BA%E8%BD%A8%E8%A2%AB%E6%8D%89%E5%A5%B8%E7%AC%AC%E4%B8%89%E8%80%85%E6%90%BA%E5%AD%90%E4%B8%8A%E9%97%A8%E5%AF%BB%E8%A1%85%23&t=31&band_rank=31&Refer=top)
1. [向太回应没去霍启山娜然婚礼酒会](https://s.weibo.com//weibo?q=%23%E5%90%91%E5%A4%AA%E5%9B%9E%E5%BA%94%E6%B2%A1%E5%8E%BB%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%E9%85%92%E4%BC%9A%23&t=31&band_rank=32&Refer=top)
1. [看似在控糖实则巨升糖的食物](https://s.weibo.com//weibo?q=%23%E7%9C%8B%E4%BC%BC%E5%9C%A8%E6%8E%A7%E7%B3%96%E5%AE%9E%E5%88%99%E5%B7%A8%E5%8D%87%E7%B3%96%E7%9A%84%E9%A3%9F%E7%89%A9%23&t=31&band_rank=33&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=34&Refer=top)
1. [1米63女子花39万断骨增高后坐轮椅](https://s.weibo.com//weibo?q=%231%E7%B1%B363%E5%A5%B3%E5%AD%90%E8%8A%B139%E4%B8%87%E6%96%AD%E9%AA%A8%E5%A2%9E%E9%AB%98%E5%90%8E%E5%9D%90%E8%BD%AE%E6%A4%85%23&t=31&band_rank=35&Refer=top)
1. [丁程鑫疑似安慰粉丝](https://s.weibo.com//weibo?q=%23%E4%B8%81%E7%A8%8B%E9%91%AB%E7%96%91%E4%BC%BC%E5%AE%89%E6%85%B0%E7%B2%89%E4%B8%9D%23&t=31&band_rank=36&Refer=top)
1. [体坛](https://s.weibo.com//weibo?q=%E4%BD%93%E5%9D%9B&t=31&band_rank=37&Refer=top)
1. [花花直播](https://s.weibo.com//weibo?q=%E8%8A%B1%E8%8A%B1%E7%9B%B4%E6%92%AD&t=31&band_rank=38&Refer=top)
1. [脂肪肝发展到肝癌只有4步](https://s.weibo.com//weibo?q=%23%E8%84%82%E8%82%AA%E8%82%9D%E5%8F%91%E5%B1%95%E5%88%B0%E8%82%9D%E7%99%8C%E5%8F%AA%E6%9C%894%E6%AD%A5%23&t=31&band_rank=39&Refer=top)
1. [瑞幸](https://s.weibo.com//weibo?q=%E7%91%9E%E5%B9%B8&t=31&band_rank=40&Refer=top)
1. [体坛两个突击手又被献祭](https://s.weibo.com//weibo?q=%E4%BD%93%E5%9D%9B%E4%B8%A4%E4%B8%AA%E7%AA%81%E5%87%BB%E6%89%8B%E5%8F%88%E8%A2%AB%E7%8C%AE%E7%A5%AD&t=31&band_rank=41&Refer=top)
1. [咚咚燃尽了](https://s.weibo.com//weibo?q=%23%E5%92%9A%E5%92%9A%E7%87%83%E5%B0%BD%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [Burberry展览DanielLee汤唯同框](https://s.weibo.com//weibo?q=%23Burberry%E5%B1%95%E8%A7%88DanielLee%E6%B1%A4%E5%94%AF%E5%90%8C%E6%A1%86%23&t=31&band_rank=43&Refer=top)
1. [男子捉奸连捅情夫12刀获刑14年](https://s.weibo.com//weibo?q=%E7%94%B7%E5%AD%90%E6%8D%89%E5%A5%B8%E8%BF%9E%E6%8D%85%E6%83%85%E5%A4%AB12%E5%88%80%E8%8E%B7%E5%88%9114%E5%B9%B4&t=31&band_rank=44&Refer=top)
1. [郭宇欣王鹤润国剧盛典美成啥了](https://s.weibo.com//weibo?q=%23%E9%83%AD%E5%AE%87%E6%AC%A3%E7%8E%8B%E9%B9%A4%E6%B6%A6%E5%9B%BD%E5%89%A7%E7%9B%9B%E5%85%B8%E7%BE%8E%E6%88%90%E5%95%A5%E4%BA%86%23&t=31&band_rank=45&Refer=top)
1. [现在就出发4](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914&t=31&band_rank=46&Refer=top)
1. [张淼怡新聊斋演技下沉口碑](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%B7%BC%E6%80%A1%E6%96%B0%E8%81%8A%E6%96%8B%E6%BC%94%E6%8A%80%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=47&Refer=top)
1. [TEC换人遭质疑](https://s.weibo.com//weibo?q=TEC%E6%8D%A2%E4%BA%BA%E9%81%AD%E8%B4%A8%E7%96%91&t=31&band_rank=48&Refer=top)
1. [GPT6.3看嘴唇还原语音](https://s.weibo.com//weibo?q=GPT6.3%E7%9C%8B%E5%98%B4%E5%94%87%E8%BF%98%E5%8E%9F%E8%AF%AD%E9%9F%B3&t=31&band_rank=49&Refer=top)
1. [特朗普回应为何没在G20批评普京](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E4%B8%BA%E4%BD%95%E6%B2%A1%E5%9C%A8G20%E6%89%B9%E8%AF%84%E6%99%AE%E4%BA%AC%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
