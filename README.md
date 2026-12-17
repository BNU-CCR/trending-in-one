# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-18 00:38:08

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
<!-- 最后更新时间 Thu Dec 17 2026 21:41:56 GMT+0800 (China Standard Time) -->

1. [2030年全国算力或将吃掉8个三峡大坝](https://so.toutiao.com/search?keyword=2030年全国算力或将吃掉8个三峡大坝)
1. [菲律宾副总统莎拉被定罪免职](https://so.toutiao.com/search?keyword=菲律宾副总统莎拉被定罪免职)
1. [沃野“耕”新好“丰”景](https://so.toutiao.com/search?keyword=沃野“耕”新好“丰”景)
1. [个人养老金1.2万额度将清零](https://so.toutiao.com/search?keyword=个人养老金1.2万额度将清零)
1. [霍启刚接棒霍震霆任香港奥委会会长](https://so.toutiao.com/search?keyword=霍启刚接棒霍震霆任香港奥委会会长)
1. [莎拉39岁弟弟或接棒参加菲大选](https://so.toutiao.com/search?keyword=莎拉39岁弟弟或接棒参加菲大选)
1. [博主晒捐100万截图实捐1毛钱被行拘](https://so.toutiao.com/search?keyword=博主晒捐100万截图实捐1毛钱被行拘)
1. [特朗普感慨拼命盖楼不如芯片赚钱](https://so.toutiao.com/search?keyword=特朗普感慨拼命盖楼不如芯片赚钱)
1. [高市在G20告了中国三状被无视](https://so.toutiao.com/search?keyword=高市在G20告了中国三状被无视)
1. [俄军为何不敢用车臣部队](https://so.toutiao.com/search?keyword=俄军为何不敢用车臣部队)
1. [A股再现奇葩炒作](https://so.toutiao.com/search?keyword=A股再现奇葩炒作)
1. [网传“甘肃定西5.8级地震”不实](https://so.toutiao.com/search?keyword=网传“甘肃定西5.8级地震”不实)
1. [复联5预测总票房跌了10亿](https://so.toutiao.com/search?keyword=复联5预测总票房跌了10亿)
1. [李雪琴张月同框](https://so.toutiao.com/search?keyword=李雪琴张月同框)
1. [高市献媚意总理日官员神情错愕](https://so.toutiao.com/search?keyword=高市献媚意总理日官员神情错愕)
1. [印度女演员感叹凌晨1点中国这么安全](https://so.toutiao.com/search?keyword=印度女演员感叹凌晨1点中国这么安全)
1. [一顿好早餐要有“双蛋白”](https://so.toutiao.com/search?keyword=一顿好早餐要有“双蛋白”)
1. [特朗普反对“台独”表态分量几何](https://so.toutiao.com/search?keyword=特朗普反对“台独”表态分量几何)
1. [C罗打破尘封近90年头球纪录](https://so.toutiao.com/search?keyword=C罗打破尘封近90年头球纪录)
1. [以军证实打死哈马斯高级官员之子](https://so.toutiao.com/search?keyword=以军证实打死哈马斯高级官员之子)
1. [俄外长提纳粹时埃尔多安用手指默茨](https://so.toutiao.com/search?keyword=俄外长提纳粹时埃尔多安用手指默茨)
1. [日网络热帖：高市让日外交陷入孤立](https://so.toutiao.com/search?keyword=日网络热帖：高市让日外交陷入孤立)
1. [布基纳法索阅兵主力武器清一色中国造](https://so.toutiao.com/search?keyword=布基纳法索阅兵主力武器清一色中国造)
1. [说好的暖冬怎么最近那么冷](https://so.toutiao.com/search?keyword=说好的暖冬怎么最近那么冷)
1. [美国操作“台湾牌”空间发生哪些变化](https://so.toutiao.com/search?keyword=美国操作“台湾牌”空间发生哪些变化)
1. [上海彩民坚持守号中得1700万大奖](https://so.toutiao.com/search?keyword=上海彩民坚持守号中得1700万大奖)
1. [内蒙古巴丹吉林冬日奇景上线](https://so.toutiao.com/search?keyword=内蒙古巴丹吉林冬日奇景上线)
1. [五粮液原董事长李曙光被判14年](https://so.toutiao.com/search?keyword=五粮液原董事长李曙光被判14年)
1. [《复联5》滥用死亡](https://so.toutiao.com/search?keyword=《复联5》滥用死亡)
1. [邵永灵：日本自卫队正在失控](https://so.toutiao.com/search?keyword=邵永灵：日本自卫队正在失控)
1. [V655列车人员回应中途停滞原因](https://so.toutiao.com/search?keyword=V655列车人员回应中途停滞原因)
1. [武汉学子用无人机为大棚除雪](https://so.toutiao.com/search?keyword=武汉学子用无人机为大棚除雪)
1. [尾盘资金追捧4股超亿元](https://so.toutiao.com/search?keyword=尾盘资金追捧4股超亿元)
1. [复联5票房已超3亿](https://so.toutiao.com/search?keyword=复联5票房已超3亿)
1. [男子用积雪堆出3米高屈原](https://so.toutiao.com/search?keyword=男子用积雪堆出3米高屈原)
1. [媒体：恶意差评低成本打击商家](https://so.toutiao.com/search?keyword=媒体：恶意差评低成本打击商家)
1. [国务院对哈尔滨濒死猪肉事件挂牌督办](https://so.toutiao.com/search?keyword=国务院对哈尔滨濒死猪肉事件挂牌督办)
1. [羊年春晚官宣](https://so.toutiao.com/search?keyword=羊年春晚官宣)
1. [二六三8天6板](https://so.toutiao.com/search?keyword=二六三8天6板)
1. [媒体评博主晒百万捐款截图实际捐1毛](https://so.toutiao.com/search?keyword=媒体评博主晒百万捐款截图实际捐1毛)
1. [南方孩子见到雪太激动了](https://so.toutiao.com/search?keyword=南方孩子见到雪太激动了)
1. [墨西哥女总统回应特朗普调侃](https://so.toutiao.com/search?keyword=墨西哥女总统回应特朗普调侃)
1. [70岁以上糖尿病患者要做好这7大准备](https://so.toutiao.com/search?keyword=70岁以上糖尿病患者要做好这7大准备)
1. [中方回应美国将禁止中国汽车输美](https://so.toutiao.com/search?keyword=中方回应美国将禁止中国汽车输美)
1. [傅园慧掀起人生新“wave”](https://so.toutiao.com/search?keyword=傅园慧掀起人生新“wave”)
1. [与辉同行官宣两位新主播](https://so.toutiao.com/search?keyword=与辉同行官宣两位新主播)
1. [中美领导人今年四次会面有何意义](https://so.toutiao.com/search?keyword=中美领导人今年四次会面有何意义)
1. [医生提醒这类患者泡脚别泡到出汗](https://so.toutiao.com/search?keyword=医生提醒这类患者泡脚别泡到出汗)
1. [山东舰入列七年远海实践有何收获](https://so.toutiao.com/search?keyword=山东舰入列七年远海实践有何收获)
1. [班主任允许学生打半小时雪仗](https://so.toutiao.com/search?keyword=班主任允许学生打半小时雪仗)
1. [特朗普建议领导人把玻璃席牌带回家](https://so.toutiao.com/search?keyword=特朗普建议领导人把玻璃席牌带回家)
1. [11月这些数据增长快](https://so.toutiao.com/search?keyword=11月这些数据增长快)
1. [特朗普：若美不卖 中国很快能造好芯片](https://so.toutiao.com/search?keyword=特朗普：若美不卖%20中国很快能造好芯片)
1. [莎拉弹劾案举证环节画上句号](https://so.toutiao.com/search?keyword=莎拉弹劾案举证环节画上句号)
1. [90岁焦晃再演乾隆](https://so.toutiao.com/search?keyword=90岁焦晃再演乾隆)
1. [甘肃会宁公告请暂缓捐赠](https://so.toutiao.com/search?keyword=甘肃会宁公告请暂缓捐赠)
1. [寒冬里的温暖守护](https://so.toutiao.com/search?keyword=寒冬里的温暖守护)
1. [两主播用直播打赏洗钱近5000万获刑](https://so.toutiao.com/search?keyword=两主播用直播打赏洗钱近5000万获刑)
1. [网传“河南濮阳地震了”不实](https://so.toutiao.com/search?keyword=网传“河南濮阳地震了”不实)
1. [印度女演员分享15天中国旅行见闻](https://so.toutiao.com/search?keyword=印度女演员分享15天中国旅行见闻)
1. [意大利总理母女联手外交有何意图](https://so.toutiao.com/search?keyword=意大利总理母女联手外交有何意图)
1. [特朗普又没叫高市早苗名字](https://so.toutiao.com/search?keyword=特朗普又没叫高市早苗名字)
1. [美参院通过法案禁售中国车至2042年](https://so.toutiao.com/search?keyword=美参院通过法案禁售中国车至2042年)
1. [弟媳抚养去世哥哥的5个孩子5年](https://so.toutiao.com/search?keyword=弟媳抚养去世哥哥的5个孩子5年)
1. [专家：越来越多国家支持中国统一](https://so.toutiao.com/search?keyword=专家：越来越多国家支持中国统一)
1. [爸爸搬回两大箱雪给孩子在家玩](https://so.toutiao.com/search?keyword=爸爸搬回两大箱雪给孩子在家玩)
1. [官员将受贿比特币套现获刑](https://so.toutiao.com/search?keyword=官员将受贿比特币套现获刑)
1. [卢秀燕与郑丽文会谈后三度比赞](https://so.toutiao.com/search?keyword=卢秀燕与郑丽文会谈后三度比赞)
1. [发改委：明年新的大政方针已定](https://so.toutiao.com/search?keyword=发改委：明年新的大政方针已定)
1. [DeepSeek V4.1 Flash-1214实测](https://so.toutiao.com/search?keyword=DeepSeek%20V4.1%20Flash-1214实测)
1. [南方宝宝们“入编”哈尔滨雪籍](https://so.toutiao.com/search?keyword=南方宝宝们“入编”哈尔滨雪籍)
1. [专家：最好的教育是接纳孩子慢慢来](https://so.toutiao.com/search?keyword=专家：最好的教育是接纳孩子慢慢来)
1. [以军误击致在叙维和人员伤亡](https://so.toutiao.com/search?keyword=以军误击致在叙维和人员伤亡)
1. [高市早苗G20记者会避谈无核三原则](https://so.toutiao.com/search?keyword=高市早苗G20记者会避谈无核三原则)
1. [山东德州6人开餐车奔赴甘肃会宁](https://so.toutiao.com/search?keyword=山东德州6人开餐车奔赴甘肃会宁)
1. [居民存款创新高是不敢消费吗](https://so.toutiao.com/search?keyword=居民存款创新高是不敢消费吗)
1. [中国气象局：大范围雨雪冰冻天气来袭](https://so.toutiao.com/search?keyword=中国气象局：大范围雨雪冰冻天气来袭)
1. [在美被释俄媒记者搭俄外长专机回国](https://so.toutiao.com/search?keyword=在美被释俄媒记者搭俄外长专机回国)
1. [孙颖莎回应高烧坚持比赛](https://so.toutiao.com/search?keyword=孙颖莎回应高烧坚持比赛)
1. [湖北5地积雪深度突破12月极值](https://so.toutiao.com/search?keyword=湖北5地积雪深度突破12月极值)
1. [美财长透露中美元首晚宴细节](https://so.toutiao.com/search?keyword=美财长透露中美元首晚宴细节)
1. [东契奇单节31分刷新生涯纪录](https://so.toutiao.com/search?keyword=东契奇单节31分刷新生涯纪录)
1. [小车雪中集体趴窝 越野车主来回拖车](https://so.toutiao.com/search?keyword=小车雪中集体趴窝%20越野车主来回拖车)
1. [民航局回应拟收紧充电宝乘机规定](https://so.toutiao.com/search?keyword=民航局回应拟收紧充电宝乘机规定)
1. [独臂骑手雪天跑单超时无人投诉](https://so.toutiao.com/search?keyword=独臂骑手雪天跑单超时无人投诉)
1. [刘敏涛获奖后和孙怡拥抱](https://so.toutiao.com/search?keyword=刘敏涛获奖后和孙怡拥抱)
1. [特朗普为何点名棒打“台独金孙”](https://so.toutiao.com/search?keyword=特朗普为何点名棒打“台独金孙”)
1. [罗智强：大目标一致终能找到公约数](https://so.toutiao.com/search?keyword=罗智强：大目标一致终能找到公约数)
1. [国台办回应会宁地震是否有台胞伤亡](https://so.toutiao.com/search?keyword=国台办回应会宁地震是否有台胞伤亡)
1. [两只A股提前锁定退市](https://so.toutiao.com/search?keyword=两只A股提前锁定退市)
1. [上海网红骑手推动骑手互助](https://so.toutiao.com/search?keyword=上海网红骑手推动骑手互助)
1. [邵永灵：乌克兰对调停丧失信心](https://so.toutiao.com/search?keyword=邵永灵：乌克兰对调停丧失信心)
1. [荣耀联名张雪机车是谁在借谁的势](https://so.toutiao.com/search?keyword=荣耀联名张雪机车是谁在借谁的势)
1. [从最新房价成绩单看未来买房逻辑](https://so.toutiao.com/search?keyword=从最新房价成绩单看未来买房逻辑)
1. [路人一个手势司机秒懂放慢车速](https://so.toutiao.com/search?keyword=路人一个手势司机秒懂放慢车速)
1. [中央多部门集中增设省部级新闻发言人](https://so.toutiao.com/search?keyword=中央多部门集中增设省部级新闻发言人)
1. [“六张网”托起热气腾腾的日子](https://so.toutiao.com/search?keyword=“六张网”托起热气腾腾的日子)
1. [外卖员回应雪天别点外卖](https://so.toutiao.com/search?keyword=外卖员回应雪天别点外卖)
1. [国家将对猪肉价格释放什么组合拳](https://so.toutiao.com/search?keyword=国家将对猪肉价格释放什么组合拳)
1. [李连杰AI新片首映](https://so.toutiao.com/search?keyword=李连杰AI新片首映)
1. [特朗普点名赖清德 “台独”遭暴击](https://so.toutiao.com/search?keyword=特朗普点名赖清德%20“台独”遭暴击)
1. [胖东来公布68页洗发水调查报告](https://so.toutiao.com/search?keyword=胖东来公布68页洗发水调查报告)
1. [“中原粮仓”韧性足](https://so.toutiao.com/search?keyword=“中原粮仓”韧性足)
1. [小狗雪地玩耍后裹上一圈雪花](https://so.toutiao.com/search?keyword=小狗雪地玩耍后裹上一圈雪花)
1. [刘德华朱丽蒨被偶遇](https://so.toutiao.com/search?keyword=刘德华朱丽蒨被偶遇)
1. [以军误击联合国哨所致人死伤](https://so.toutiao.com/search?keyword=以军误击联合国哨所致人死伤)
1. [水云间羽绒服鹅毛绒含量不达标](https://so.toutiao.com/search?keyword=水云间羽绒服鹅毛绒含量不达标)
1. [C罗儿子将获生涯首份职业合同](https://so.toutiao.com/search?keyword=C罗儿子将获生涯首份职业合同)
1. [高市离开后墨西哥女总统表情亮了](https://so.toutiao.com/search?keyword=高市离开后墨西哥女总统表情亮了)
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
<!-- 最后更新时间 Thu Dec 17 2026 20:53:48 GMT+0800 (China Standard Time) -->

1. [特朗普称愿向中国出口更多芯片](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%84%BF%E5%90%91%E4%B8%AD%E5%9B%BD%E5%87%BA%E5%8F%A3%E6%9B%B4%E5%A4%9A%E8%8A%AF%E7%89%87)
1. [演员荣梓杉涉嫌强奸罪被刑拘](https://www.zhihu.com/search?q=%E6%BC%94%E5%91%98%E8%8D%A3%E6%A2%93%E6%9D%89%E6%B6%89%E5%AB%8C%E5%BC%BA%E5%A5%B8%E7%BD%AA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [复联5口碑](https://www.zhihu.com/search?q=%E5%A4%8D%E8%81%945%E5%8F%A3%E7%A2%91)
1. [网红白虎宫百万在乌遭举报带走](https://www.zhihu.com/search?q=%E7%BD%91%E7%BA%A2%E7%99%BD%E8%99%8E%E5%AE%AB%E7%99%BE%E4%B8%87%E5%9C%A8%E4%B9%8C%E9%81%AD%E4%B8%BE%E6%8A%A5%E5%B8%A6%E8%B5%B0)
1. [快手涉幽灵外卖被罚4.17亿](https://www.zhihu.com/search?q=%E5%BF%AB%E6%89%8B%E6%B6%89%E5%B9%BD%E7%81%B5%E5%A4%96%E5%8D%96%E8%A2%AB%E7%BD%9A4.17%E4%BA%BF)
1. [知乎2026年度盘点](https://www.zhihu.com/search?q=%E7%9F%A5%E4%B9%8E2026%E5%B9%B4%E5%BA%A6%E7%9B%98%E7%82%B9)
1. [浙大孙俊涵称解决JEPA难题](https://www.zhihu.com/search?q=%E6%B5%99%E5%A4%A7%E5%AD%99%E4%BF%8A%E6%B6%B5%E7%A7%B0%E8%A7%A3%E5%86%B3JEPA%E9%9A%BE%E9%A2%98)
1. [法国议会正式废除婚内性义务](https://www.zhihu.com/search?q=%E6%B3%95%E5%9B%BD%E8%AE%AE%E4%BC%9A%E6%AD%A3%E5%BC%8F%E5%BA%9F%E9%99%A4%E5%A9%9A%E5%86%85%E6%80%A7%E4%B9%89%E5%8A%A1)
1. [比亚迪终止与巴西工厂建筑公司合同](https://www.zhihu.com/search?q=%E6%AF%94%E4%BA%9A%E8%BF%AA%E7%BB%88%E6%AD%A2%E4%B8%8E%E5%B7%B4%E8%A5%BF%E5%B7%A5%E5%8E%82%E5%BB%BA%E7%AD%91%E5%85%AC%E5%8F%B8%E5%90%88%E5%90%8C)
1. [华春莹再度出任外交部新闻发言人](https://www.zhihu.com/search?q=%E5%8D%8E%E6%98%A5%E8%8E%B9%E5%86%8D%E5%BA%A6%E5%87%BA%E4%BB%BB%E5%A4%96%E4%BA%A4%E9%83%A8%E6%96%B0%E9%97%BB%E5%8F%91%E8%A8%80%E4%BA%BA)
1. [中美元首迈阿密会晤](https://www.zhihu.com/search?q=%E4%B8%AD%E7%BE%8E%E5%85%83%E9%A6%96%E8%BF%88%E9%98%BF%E5%AF%86%E4%BC%9A%E6%99%A4)
1. [胖东来暂时下架卡蓓诺洗发水](https://www.zhihu.com/search?q=%E8%83%96%E4%B8%9C%E6%9D%A5%E6%9A%82%E6%97%B6%E4%B8%8B%E6%9E%B6%E5%8D%A1%E8%93%93%E8%AF%BA%E6%B4%97%E5%8F%91%E6%B0%B4)
1. [民航局回应充电宝新规](https://www.zhihu.com/search?q=%E6%B0%91%E8%88%AA%E5%B1%80%E5%9B%9E%E5%BA%94%E5%85%85%E7%94%B5%E5%AE%9D%E6%96%B0%E8%A7%84)
1. [家长群接龙驱逐9岁骨折学生](https://www.zhihu.com/search?q=%E5%AE%B6%E9%95%BF%E7%BE%A4%E6%8E%A5%E9%BE%99%E9%A9%B1%E9%80%909%E5%B2%81%E9%AA%A8%E6%8A%98%E5%AD%A6%E7%94%9F)
1. [高市早苗赴美会谈遭冷遇](https://www.zhihu.com/search?q=%E9%AB%98%E5%B8%82%E6%97%A9%E8%8B%97%E8%B5%B4%E7%BE%8E%E4%BC%9A%E8%B0%88%E9%81%AD%E5%86%B7%E9%81%87)
1. [羊年总台春晚官宣](https://www.zhihu.com/search?q=%E7%BE%8A%E5%B9%B4%E6%80%BB%E5%8F%B0%E6%98%A5%E6%99%9A%E5%AE%98%E5%AE%A3)
1. [《后会友期》第十期](https://www.zhihu.com/search?q=%E3%80%8A%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E3%80%8B%E7%AC%AC%E5%8D%81%E6%9C%9F)
1. [媒体报道卖淫女母亲被杀案](https://www.zhihu.com/search?q=%E5%AA%92%E4%BD%93%E6%8A%A5%E9%81%93%E5%8D%96%E6%B7%AB%E5%A5%B3%E6%AF%8D%E4%BA%B2%E8%A2%AB%E6%9D%80%E6%A1%88)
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
<!-- 最后更新时间 Fri Dec 18 2026 00:38:08 GMT+0800 (China Standard Time) -->

1. [如何看待湖北劲牌宣布2027年起全员每周工作4.5天、年涨薪6000元且不裁员，称这是AI带来的红利？](https://www.zhihu.com/question/2116860774421369300)
1. [水均益坦言后悔把孩子送加拿大读书，这类亲子常年分离的困境该如何应对？](https://www.zhihu.com/question/2116153487671163000)
1. [欧盟因「成瘾性」对TikTok开出19.1亿欧元罚单，TikTok称将上诉，如何看待这一处罚？](https://www.zhihu.com/question/2116973431816190000)
1. [一向以「真诚」打动消费者的胖东来，为何在卡蓓诺洗发水事件中翻车了？若造假属实，企业要承担哪些法律责任？](https://www.zhihu.com/question/2116829571647664600)
1. [如何看待人民日报发文《倘若加班常态化，可能需反思》？你身边有表演式加班吗？](https://www.zhihu.com/question/2116813624744461300)
1. [OpenAI发明了新数学工具”算术张量几何“，是否意味着2030菲尔兹奖已经提前锁定一席？](https://www.zhihu.com/question/2116265796653545200)
1. [如何看待Anna's Archive（安娜的档案）可能终止运营？](https://www.zhihu.com/question/2116825025974105600)
1. [如何看待《复仇者联盟 5》正片末尾的「史塔克彩蛋」，《复仇者联盟 6》的剧情可能会如何展开？](https://www.zhihu.com/question/2116564862134441000)
1. [以军误击致联合国4名维和人员死亡，以军称系炮弹偏离目标所致，其行为将受到哪些处置？](https://www.zhihu.com/question/2116821228145205200)
1. [媒体称追觅因拖欠合作款，将被停用飞书账号，发生了什么？追觅目前的经营状况如何？](https://www.zhihu.com/question/2116277779859894800)
1. [张家齐称工资依旧被妈妈管着，妈妈从疯狂发消息到互不打扰，怎样看待这种变化？她们之间还有哪些问题难解？](https://www.zhihu.com/question/2116592710689874000)
1. [高市早苗被35分钟日美会谈泼冷水，无联合声明与新成果，为何她此次赴美屡遭冷遇？](https://www.zhihu.com/question/2116796175462557400)
1. [华春莹再度出任外交部新闻发言人，哪些信息值得关注？](https://www.zhihu.com/question/2116652239800629200)
1. [网坛名将李娜称「对回报率 3%以上的项目都会提高警惕」，如何看待这种投资观？](https://www.zhihu.com/question/2116899227108501200)
1. [2027 总台春晚主题定为「绵绵吉祥 喜气洋洋」，主标识是绵绵吉祥纹，这套设计藏了哪些传统文化巧思？](https://www.zhihu.com/question/2116840044145139700)
1. [黄仁勋对企业 5% 末等淘汰的看法有道理吗？](https://www.zhihu.com/question/2114411266437665300)
1. [第三降临者为什么在冰封女皇后又向天理谈判，以自己死亡复活女皇？](https://www.zhihu.com/question/2116576658840934100)
1. [保时捷明确 911 永远不会电动化，为什么很多人宁愿「死守油车」也不换电车？](https://www.zhihu.com/question/2116629751930659600)
1. [宗馥莉拟布局新品牌「哈兜兜」「呦yo快线」，明年销售目标 300 多亿元，如何解读？](https://www.zhihu.com/question/2115590042341077000)
1. [有什么做起来简单，但是好吃的菜吗？](https://www.zhihu.com/question/2062465543542666500)
1. [男孩不想上学被爸爸带出海打渔吐到站不起，这种教育方式可取吗？](https://www.zhihu.com/question/2116695820749874200)
1. [ai时代普通人何去何从？](https://www.zhihu.com/question/9583592844)
1. [你心心念念的最喜欢的美食是什么？](https://www.zhihu.com/question/1925126327968703000)
1. [感觉孩子被我养废了，如何改掉拖拉习惯？](https://www.zhihu.com/question/2112131273246495700)
1. [为什么健身将近三年，身材还是没有变好？](https://www.zhihu.com/question/2100640971071427600)
1. [晚上孩子作业没写完，你会先去睡觉吗？](https://www.zhihu.com/question/1910269406702966500)
1. [当外行也能用 AI 做出像样的成果，怎样判断一个人是否真的懂行？](https://www.zhihu.com/question/2113717825311397400)
1. [【原神7.3】继承记忆后的安娜斯塔夏仍是原来的冰之女皇吗？](https://www.zhihu.com/question/2116832603546435600)
1. [带孩子拜访领导，孩子认为父母「谄媚奉承」，我该怎么回应才能既尊重孩子感受又说明成年人社交中的分寸呢？](https://www.zhihu.com/question/2115721361943435000)
1. [人到中年，工作时被脾气暴躁的领导训斥，是该怼回去还是默默忍受？](https://www.zhihu.com/question/2030342465685820000)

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
<!-- 最后更新时间 Fri Dec 18 2026 00:43:06 GMT+0800 (China Standard Time) -->

1. [习近平主席的G20峰会时间](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E5%B8%AD%E7%9A%84G20%E5%B3%B0%E4%BC%9A%E6%97%B6%E9%97%B4%23&Refer=new_time)
1. [苹果收紧Apple账户限制](https://s.weibo.com//weibo?q=%23%E8%8B%B9%E6%9E%9C%E6%94%B6%E7%B4%A7Apple%E8%B4%A6%E6%88%B7%E9%99%90%E5%88%B6%23&t=31&band_rank=1&Refer=top)
1. [一天三顿热饭把德国女友逼疯了](https://s.weibo.com//weibo?q=%E4%B8%80%E5%A4%A9%E4%B8%89%E9%A1%BF%E7%83%AD%E9%A5%AD%E6%8A%8A%E5%BE%B7%E5%9B%BD%E5%A5%B3%E5%8F%8B%E9%80%BC%E7%96%AF%E4%BA%86&t=31&band_rank=2&Refer=top)
1. [中国高水平开放释放澎湃新动能](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E9%AB%98%E6%B0%B4%E5%B9%B3%E5%BC%80%E6%94%BE%E9%87%8A%E6%94%BE%E6%BE%8E%E6%B9%83%E6%96%B0%E5%8A%A8%E8%83%BD%23&t=31&band_rank=3&Refer=top)
1. [发明这个攒钱法的人是天才](https://s.weibo.com//weibo?q=%E5%8F%91%E6%98%8E%E8%BF%99%E4%B8%AA%E6%94%92%E9%92%B1%E6%B3%95%E7%9A%84%E4%BA%BA%E6%98%AF%E5%A4%A9%E6%89%8D&t=31&band_rank=4&Refer=top)
1. [死亡数月被发现中国留学生长期独居](https://s.weibo.com//weibo?q=%23%E6%AD%BB%E4%BA%A1%E6%95%B0%E6%9C%88%E8%A2%AB%E5%8F%91%E7%8E%B0%E4%B8%AD%E5%9B%BD%E7%95%99%E5%AD%A6%E7%94%9F%E9%95%BF%E6%9C%9F%E7%8B%AC%E5%B1%85%23&t=31&band_rank=5&Refer=top)
1. [宇树科技35亿买理财研发不足3亿](https://s.weibo.com//weibo?q=%E5%AE%87%E6%A0%91%E7%A7%91%E6%8A%8035%E4%BA%BF%E4%B9%B0%E7%90%86%E8%B4%A2%E7%A0%94%E5%8F%91%E4%B8%8D%E8%B6%B33%E4%BA%BF&t=31&band_rank=6&Refer=top)
1. [霍震霆卸任港奥委会会长霍启刚接棒](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E9%9C%87%E9%9C%86%E5%8D%B8%E4%BB%BB%E6%B8%AF%E5%A5%A5%E5%A7%94%E4%BC%9A%E4%BC%9A%E9%95%BF%E9%9C%8D%E5%90%AF%E5%88%9A%E6%8E%A5%E6%A3%92%23&t=31&band_rank=7&Refer=top)
1. [雪中悍刀行](https://s.weibo.com//weibo?q=%E9%9B%AA%E4%B8%AD%E6%82%8D%E5%88%80%E8%A1%8C&t=31&band_rank=8&Refer=top)
1. [歌手2027名单](https://s.weibo.com//weibo?q=%23%E6%AD%8C%E6%89%8B2027%E5%90%8D%E5%8D%95%23&t=31&band_rank=9&Refer=top)
1. [后会友期正片删光文王线](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%AD%A3%E7%89%87%E5%88%A0%E5%85%89%E6%96%87%E7%8E%8B%E7%BA%BF%23&t=31&band_rank=10&Refer=top)
1. [王大陆](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%A4%A7%E9%99%86&t=31&band_rank=11&Refer=top)
1. [王楚然17年艺考已经是一脸星相](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B617%E5%B9%B4%E8%89%BA%E8%80%83%E5%B7%B2%E7%BB%8F%E6%98%AF%E4%B8%80%E8%84%B8%E6%98%9F%E7%9B%B8%23&t=31&band_rank=12&Refer=top)
1. [怪不得老一辈觉得考公简单](https://s.weibo.com//weibo?q=%E6%80%AA%E4%B8%8D%E5%BE%97%E8%80%81%E4%B8%80%E8%BE%88%E8%A7%89%E5%BE%97%E8%80%83%E5%85%AC%E7%AE%80%E5%8D%95&t=31&band_rank=13&Refer=top)
1. [新聊斋素秋海报女配站C位](https://s.weibo.com//weibo?q=%E6%96%B0%E8%81%8A%E6%96%8B%E7%B4%A0%E7%A7%8B%E6%B5%B7%E6%8A%A5%E5%A5%B3%E9%85%8D%E7%AB%99C%E4%BD%8D&t=31&band_rank=14&Refer=top)
1. [Viper EDG](https://s.weibo.com//weibo?q=Viper%20EDG&t=31&band_rank=15&Refer=top)
1. [曝霍启山婚礼信托出钱礼金自留](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A9%9A%E7%A4%BC%E4%BF%A1%E6%89%98%E5%87%BA%E9%92%B1%E7%A4%BC%E9%87%91%E8%87%AA%E7%95%99%23&t=31&band_rank=16&Refer=top)
1. [大美晒跟高迪聊天记录](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E7%BE%8E%E6%99%92%E8%B7%9F%E9%AB%98%E8%BF%AA%E8%81%8A%E5%A4%A9%E8%AE%B0%E5%BD%95%23&t=31&band_rank=17&Refer=top)
1. [张云龙首个破万剧](https://s.weibo.com//weibo?q=%E5%BC%A0%E4%BA%91%E9%BE%99%E9%A6%96%E4%B8%AA%E7%A0%B4%E4%B8%87%E5%89%A7&t=31&band_rank=18&Refer=top)
1. [官方通报哈尔滨猪肉事件](https://s.weibo.com//weibo?q=%23%E5%AE%98%E6%96%B9%E9%80%9A%E6%8A%A5%E5%93%88%E5%B0%94%E6%BB%A8%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6%23&t=31&band_rank=19&Refer=top)
1. [一只虾为了不被吃逃遍中国美术史](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%8F%AA%E8%99%BE%E4%B8%BA%E4%BA%86%E4%B8%8D%E8%A2%AB%E5%90%83%E9%80%83%E9%81%8D%E4%B8%AD%E5%9B%BD%E7%BE%8E%E6%9C%AF%E5%8F%B2%23&t=31&band_rank=20&Refer=top)
1. [高迪回应与大美离婚](https://s.weibo.com//weibo?q=%23%E9%AB%98%E8%BF%AA%E5%9B%9E%E5%BA%94%E4%B8%8E%E5%A4%A7%E7%BE%8E%E7%A6%BB%E5%A9%9A%23&t=31&band_rank=21&Refer=top)
1. [一个爱吃焖子的人轻轻地碎了](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AA%E7%88%B1%E5%90%83%E7%84%96%E5%AD%90%E7%9A%84%E4%BA%BA%E8%BD%BB%E8%BD%BB%E5%9C%B0%E7%A2%8E%E4%BA%86%23&t=31&band_rank=22&Refer=top)
1. [大美](https://s.weibo.com//weibo?q=%E5%A4%A7%E7%BE%8E&t=31&band_rank=23&Refer=top)
1. [白小纯两滴血反杀凌杀晋级16强](https://s.weibo.com//weibo?q=%E7%99%BD%E5%B0%8F%E7%BA%AF%E4%B8%A4%E6%BB%B4%E8%A1%80%E5%8F%8D%E6%9D%80%E5%87%8C%E6%9D%80%E6%99%8B%E7%BA%A716%E5%BC%BA&t=31&band_rank=24&Refer=top)
1. [学生被露臀鞭打还要说谢谢](https://s.weibo.com//weibo?q=%23%E5%AD%A6%E7%94%9F%E8%A2%AB%E9%9C%B2%E8%87%80%E9%9E%AD%E6%89%93%E8%BF%98%E8%A6%81%E8%AF%B4%E8%B0%A2%E8%B0%A2%23&t=31&band_rank=25&Refer=top)
1. [无人在意的角落王子璇又串了王俊凯](https://s.weibo.com//weibo?q=%23%E6%97%A0%E4%BA%BA%E5%9C%A8%E6%84%8F%E7%9A%84%E8%A7%92%E8%90%BD%E7%8E%8B%E5%AD%90%E7%92%87%E5%8F%88%E4%B8%B2%E4%BA%86%E7%8E%8B%E4%BF%8A%E5%87%AF%23&t=31&band_rank=26&Refer=top)
1. [星星人春晚吉祥物](https://s.weibo.com//weibo?q=%23%E6%98%9F%E6%98%9F%E4%BA%BA%E6%98%A5%E6%99%9A%E5%90%89%E7%A5%A5%E7%89%A9%23&t=31&band_rank=27&Refer=top)
1. [中国人更瘦却更易得糖尿病](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E4%BA%BA%E6%9B%B4%E7%98%A6%E5%8D%B4%E6%9B%B4%E6%98%93%E5%BE%97%E7%B3%96%E5%B0%BF%E7%97%85&t=31&band_rank=28&Refer=top)
1. [后会友期这段空镜请神上身了](https://s.weibo.com//weibo?q=%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E8%BF%99%E6%AE%B5%E7%A9%BA%E9%95%9C%E8%AF%B7%E7%A5%9E%E4%B8%8A%E8%BA%AB%E4%BA%86&t=31&band_rank=29&Refer=top)
1. [韩国人都在中国爽吃](https://s.weibo.com//weibo?q=%E9%9F%A9%E5%9B%BD%E4%BA%BA%E9%83%BD%E5%9C%A8%E4%B8%AD%E5%9B%BD%E7%88%BD%E5%90%83&t=31&band_rank=30&Refer=top)
1. [凌杀回应白小纯赢了](https://s.weibo.com//weibo?q=%23%E5%87%8C%E6%9D%80%E5%9B%9E%E5%BA%94%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%B5%A2%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [虞书欣只剩一部待播剧了](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%8F%AA%E5%89%A9%E4%B8%80%E9%83%A8%E5%BE%85%E6%92%AD%E5%89%A7%E4%BA%86%23&t=31&band_rank=32&Refer=top)
1. [泡泡玛特回应星星人春晚吉祥物](https://s.weibo.com//weibo?q=%23%E6%B3%A1%E6%B3%A1%E7%8E%9B%E7%89%B9%E5%9B%9E%E5%BA%94%E6%98%9F%E6%98%9F%E4%BA%BA%E6%98%A5%E6%99%9A%E5%90%89%E7%A5%A5%E7%89%A9%23&t=31&band_rank=33&Refer=top)
1. [2000多张女童照片被标注性暗示出售](https://s.weibo.com//weibo?q=%232000%E5%A4%9A%E5%BC%A0%E5%A5%B3%E7%AB%A5%E7%85%A7%E7%89%87%E8%A2%AB%E6%A0%87%E6%B3%A8%E6%80%A7%E6%9A%97%E7%A4%BA%E5%87%BA%E5%94%AE%23&t=31&band_rank=34&Refer=top)
1. [4AM 气人](https://s.weibo.com//weibo?q=4AM%20%E6%B0%94%E4%BA%BA&t=31&band_rank=35&Refer=top)
1. [TC拿46分逆转第一](https://s.weibo.com//weibo?q=%23TC%E6%8B%BF46%E5%88%86%E9%80%86%E8%BD%AC%E7%AC%AC%E4%B8%80%23&t=31&band_rank=36&Refer=top)
1. [恋与深空实习生泄密](https://s.weibo.com//weibo?q=%23%E6%81%8B%E4%B8%8E%E6%B7%B1%E7%A9%BA%E5%AE%9E%E4%B9%A0%E7%94%9F%E6%B3%84%E5%AF%86%23&t=31&band_rank=37&Refer=top)
1. [高迪大美正式离婚](https://s.weibo.com//weibo?q=%23%E9%AB%98%E8%BF%AA%E5%A4%A7%E7%BE%8E%E6%AD%A3%E5%BC%8F%E7%A6%BB%E5%A9%9A%23&t=31&band_rank=38&Refer=top)
1. [虞书欣 谢谢小石榴们和达令们](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%20%E8%B0%A2%E8%B0%A2%E5%B0%8F%E7%9F%B3%E6%A6%B4%E4%BB%AC%E5%92%8C%E8%BE%BE%E4%BB%A4%E4%BB%AC&t=31&band_rank=39&Refer=top)
1. [对哈尔滨猪肉事件挂牌督办](https://s.weibo.com//weibo?q=%23%E5%AF%B9%E5%93%88%E5%B0%94%E6%BB%A8%E7%8C%AA%E8%82%89%E4%BA%8B%E4%BB%B6%E6%8C%82%E7%89%8C%E7%9D%A3%E5%8A%9E%23&t=31&band_rank=40&Refer=top)
1. [ally给张元英姐姐颁奖](https://s.weibo.com//weibo?q=%23ally%E7%BB%99%E5%BC%A0%E5%85%83%E8%8B%B1%E5%A7%90%E5%A7%90%E9%A2%81%E5%A5%96%23&t=31&band_rank=41&Refer=top)
1. [高迪让大美从自己家出去](https://s.weibo.com//weibo?q=%23%E9%AB%98%E8%BF%AA%E8%AE%A9%E5%A4%A7%E7%BE%8E%E4%BB%8E%E8%87%AA%E5%B7%B1%E5%AE%B6%E5%87%BA%E5%8E%BB%23&t=31&band_rank=42&Refer=top)
1. [于适李思潼 和平之舟](https://s.weibo.com//weibo?q=%E4%BA%8E%E9%80%82%E6%9D%8E%E6%80%9D%E6%BD%BC%20%E5%92%8C%E5%B9%B3%E4%B9%8B%E8%88%9F&t=31&band_rank=43&Refer=top)
1. [怪不得南方人有钱是真能吃苦](https://s.weibo.com//weibo?q=%E6%80%AA%E4%B8%8D%E5%BE%97%E5%8D%97%E6%96%B9%E4%BA%BA%E6%9C%89%E9%92%B1%E6%98%AF%E7%9C%9F%E8%83%BD%E5%90%83%E8%8B%A6&t=31&band_rank=44&Refer=top)
1. [复联5票房预期已崩溃](https://s.weibo.com//weibo?q=%23%E5%A4%8D%E8%81%945%E7%A5%A8%E6%88%BF%E9%A2%84%E6%9C%9F%E5%B7%B2%E5%B4%A9%E6%BA%83%23&t=31&band_rank=45&Refer=top)
1. [极氪推出光辉车型专属徽标](https://s.weibo.com//weibo?q=%23%E6%9E%81%E6%B0%AA%E6%8E%A8%E5%87%BA%E5%85%89%E8%BE%89%E8%BD%A6%E5%9E%8B%E4%B8%93%E5%B1%9E%E5%BE%BD%E6%A0%87%23&t=31&band_rank=46&Refer=top)
1. [广东男篮55分队史最低](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C%E7%94%B7%E7%AF%AE55%E5%88%86%E9%98%9F%E5%8F%B2%E6%9C%80%E4%BD%8E%23&t=31&band_rank=47&Refer=top)
1. [2027立春除夕春节连一块了](https://s.weibo.com//weibo?q=%232027%E7%AB%8B%E6%98%A5%E9%99%A4%E5%A4%95%E6%98%A5%E8%8A%82%E8%BF%9E%E4%B8%80%E5%9D%97%E4%BA%86%23&t=31&band_rank=48&Refer=top)
1. [名创优品 胖东来](https://s.weibo.com//weibo?q=%E5%90%8D%E5%88%9B%E4%BC%98%E5%93%81%20%E8%83%96%E4%B8%9C%E6%9D%A5&t=31&band_rank=49&Refer=top)
1. [小米相机功能适配计划](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E7%9B%B8%E6%9C%BA%E5%8A%9F%E8%83%BD%E9%80%82%E9%85%8D%E8%AE%A1%E5%88%92&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
