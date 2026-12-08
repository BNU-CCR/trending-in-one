# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-08 15:44:58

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
<!-- 最后更新时间 Tue Dec 08 2026 23:51:37 GMT+0800 (China Standard Time) -->

1. [为什么说2027年日子会明显好起来](https://so.toutiao.com/search?keyword=为什么说2027年日子会明显好起来)
1. [纽约又有2名亚裔遇袭](https://so.toutiao.com/search?keyword=纽约又有2名亚裔遇袭)
1. [我国部署服务业发展促就业行动](https://so.toutiao.com/search?keyword=我国部署服务业发展促就业行动)
1. [珠海原市长被开除党籍：使用假身份证](https://so.toutiao.com/search?keyword=珠海原市长被开除党籍：使用假身份证)
1. [“养了128个人”不是霸座的理由](https://so.toutiao.com/search?keyword=“养了128个人”不是霸座的理由)
1. [微软Excel世界锦标赛有多硬核](https://so.toutiao.com/search?keyword=微软Excel世界锦标赛有多硬核)
1. [黑人法官宽慰梁杰财案嫌犯引众怒](https://so.toutiao.com/search?keyword=黑人法官宽慰梁杰财案嫌犯引众怒)
1. [海军舰艇心愿墙写收复台湾祖国统一](https://so.toutiao.com/search?keyword=海军舰艇心愿墙写收复台湾祖国统一)
1. [美空军准将现身中国航展有何意味](https://so.toutiao.com/search?keyword=美空军准将现身中国航展有何意味)
1. [甲亢哥正对唱中文情歌 男子一脸尴尬](https://so.toutiao.com/search?keyword=甲亢哥正对唱中文情歌%20男子一脸尴尬)
1. [周杰伦声援遇害华人厨师](https://so.toutiao.com/search?keyword=周杰伦声援遇害华人厨师)
1. [陈赫瘦成刀郎了](https://so.toutiao.com/search?keyword=陈赫瘦成刀郎了)
1. [警惕虚假天气信息、事故谣言](https://so.toutiao.com/search?keyword=警惕虚假天气信息、事故谣言)
1. [医生直观呈现什么是骨质疏松](https://so.toutiao.com/search?keyword=医生直观呈现什么是骨质疏松)
1. [天津最新基本养老金计发基数公布](https://so.toutiao.com/search?keyword=天津最新基本养老金计发基数公布)
1. [苹果糖怎么突然火了](https://so.toutiao.com/search?keyword=苹果糖怎么突然火了)
1. [韩国为何急着给楼市股市求稳](https://so.toutiao.com/search?keyword=韩国为何急着给楼市股市求稳)
1. [中医解读冬吃萝卜](https://so.toutiao.com/search?keyword=中医解读冬吃萝卜)
1. [标配大战打完 车企开收“智驾税”](https://so.toutiao.com/search?keyword=标配大战打完%20车企开收“智驾税”)
1. [珠海航展上的大国重器有多牛](https://so.toutiao.com/search?keyword=珠海航展上的大国重器有多牛)
1. [北京大雪“温太医”拎包暴走](https://so.toutiao.com/search?keyword=北京大雪“温太医”拎包暴走)
1. [政治局会议定调2027楼市](https://so.toutiao.com/search?keyword=政治局会议定调2027楼市)
1. [中国航展为什么在珠海举办](https://so.toutiao.com/search?keyword=中国航展为什么在珠海举办)
1. [俄安全部门抓获6名为乌工作的人员](https://so.toutiao.com/search?keyword=俄安全部门抓获6名为乌工作的人员)
1. [女婿能被丈母娘宠成啥样](https://so.toutiao.com/search?keyword=女婿能被丈母娘宠成啥样)
1. [女子列车上霸座自称养128个人](https://so.toutiao.com/search?keyword=女子列车上霸座自称养128个人)
1. [千亿央企给张雪机车当乙方图啥](https://so.toutiao.com/search?keyword=千亿央企给张雪机车当乙方图啥)
1. [学者：稳定是经济腾飞首要前提](https://so.toutiao.com/search?keyword=学者：稳定是经济腾飞首要前提)
1. [中国女性在日本遭殴打至严重颅脑损伤](https://so.toutiao.com/search?keyword=中国女性在日本遭殴打至严重颅脑损伤)
1. [老人掌掴空姐后因高龄不适暂未问询](https://so.toutiao.com/search?keyword=老人掌掴空姐后因高龄不适暂未问询)
1. [俄传奇试飞员打卡珠海低空装备](https://so.toutiao.com/search?keyword=俄传奇试飞员打卡珠海低空装备)
1. [华尔街投行唱多中国AI股](https://so.toutiao.com/search?keyword=华尔街投行唱多中国AI股)
1. [军迷看到“天山”发动机激动不已](https://so.toutiao.com/search?keyword=军迷看到“天山”发动机激动不已)
1. [专家：稳定市场预期先要接受上涨](https://so.toutiao.com/search?keyword=专家：稳定市场预期先要接受上涨)
1. [A股领涨全球 市场迎来转机了吗](https://so.toutiao.com/search?keyword=A股领涨全球%20市场迎来转机了吗)
1. [男子陪妻儿散步时下河救人不幸离世](https://so.toutiao.com/search?keyword=男子陪妻儿散步时下河救人不幸离世)
1. [泽连斯基称美施压对象应是俄罗斯](https://so.toutiao.com/search?keyword=泽连斯基称美施压对象应是俄罗斯)
1. [巴基斯坦防务专家点赞珠海航展](https://so.toutiao.com/search?keyword=巴基斯坦防务专家点赞珠海航展)
1. [山东高速男篮主场力克浙江广厦](https://so.toutiao.com/search?keyword=山东高速男篮主场力克浙江广厦)
1. [中俄一致认为要制止日本再武装图谋](https://so.toutiao.com/search?keyword=中俄一致认为要制止日本再武装图谋)
1. [甲亢哥被中国美女机器人吓一跳](https://so.toutiao.com/search?keyword=甲亢哥被中国美女机器人吓一跳)
1. [银行利息一降再降该存钱还是还贷](https://so.toutiao.com/search?keyword=银行利息一降再降该存钱还是还贷)
1. [市场或将迎英伟达季报等多重冲击](https://so.toutiao.com/search?keyword=市场或将迎英伟达季报等多重冲击)
1. [中央经济工作会议释放了哪些信号](https://so.toutiao.com/search?keyword=中央经济工作会议释放了哪些信号)
1. [运-20三款机型怎么认](https://so.toutiao.com/search?keyword=运-20三款机型怎么认)
1. [韩国总统为何喊话稳楼市稳股市](https://so.toutiao.com/search?keyword=韩国总统为何喊话稳楼市稳股市)
1. [智驾收费的两道必答题](https://so.toutiao.com/search?keyword=智驾收费的两道必答题)
1. [政治局会议释放2027年八大关键信号](https://so.toutiao.com/search?keyword=政治局会议释放2027年八大关键信号)
1. [航展罗尔斯罗伊斯主打航空动力](https://so.toutiao.com/search?keyword=航展罗尔斯罗伊斯主打航空动力)
1. [WorkBuddy宣布接入苹果办公三件套](https://so.toutiao.com/search?keyword=WorkBuddy宣布接入苹果办公三件套)
1. [媒体：政治局会议定调2027楼市](https://so.toutiao.com/search?keyword=媒体：政治局会议定调2027楼市)
1. [梁杰财家属：感谢特朗普促成签证安排](https://so.toutiao.com/search?keyword=梁杰财家属：感谢特朗普促成签证安排)
1. [“六张网”蓝图变为实景图](https://so.toutiao.com/search?keyword=“六张网”蓝图变为实景图)
1. [直击珠海航展](https://so.toutiao.com/search?keyword=直击珠海航展)
1. [特朗普回应梁杰财案：凶手是禽兽](https://so.toutiao.com/search?keyword=特朗普回应梁杰财案：凶手是禽兽)
1. [多地仍可一次性补缴居民养老金](https://so.toutiao.com/search?keyword=多地仍可一次性补缴居民养老金)
1. [解放军拎出了珠海航展最靓的包](https://so.toutiao.com/search?keyword=解放军拎出了珠海航展最靓的包)
1. [梁杰财案两名嫌疑人被控谋杀罪](https://so.toutiao.com/search?keyword=梁杰财案两名嫌疑人被控谋杀罪)
1. [绍伊古抵京](https://so.toutiao.com/search?keyword=绍伊古抵京)
1. [试飞员牺牲前说再做一遍一二三](https://so.toutiao.com/search?keyword=试飞员牺牲前说再做一遍一二三)
1. [打完疫苗反而得流感了？谣言](https://so.toutiao.com/search?keyword=打完疫苗反而得流感了？谣言)
1. [多位明星为纽约遇害中国厨师发声](https://so.toutiao.com/search?keyword=多位明星为纽约遇害中国厨师发声)
1. [外国军人集体围观歼-35A](https://so.toutiao.com/search?keyword=外国军人集体围观歼-35A)
1. [大雪过后北京实现雪人自由](https://so.toutiao.com/search?keyword=大雪过后北京实现雪人自由)
1. [外交部回应中国公民在纽约遇袭身亡](https://so.toutiao.com/search?keyword=外交部回应中国公民在纽约遇袭身亡)
1. [台新党副主席：中国已拥有战略主动权](https://so.toutiao.com/search?keyword=台新党副主席：中国已拥有战略主动权)
1. [泽连斯基：无法判断特朗普是不是朋友](https://so.toutiao.com/search?keyword=泽连斯基：无法判断特朗普是不是朋友)
1. [特斯拉市值一夜蒸发1.12万亿](https://so.toutiao.com/search?keyword=特斯拉市值一夜蒸发1.12万亿)
1. [歼-35A马赫环太炫了](https://so.toutiao.com/search?keyword=歼-35A马赫环太炫了)
1. [演员张佳宁近况曝光](https://so.toutiao.com/search?keyword=演员张佳宁近况曝光)
1. [双胞胎飞行员讲解双胞胎飞机](https://so.toutiao.com/search?keyword=双胞胎飞行员讲解双胞胎飞机)
1. [杜文龙：运-20B是安全方舟](https://so.toutiao.com/search?keyword=杜文龙：运-20B是安全方舟)
1. [贾玲账号已停更10个月](https://so.toutiao.com/search?keyword=贾玲账号已停更10个月)
1. [甲亢哥与卤鹅哥再见面激动相拥](https://so.toutiao.com/search?keyword=甲亢哥与卤鹅哥再见面激动相拥)
1. [多家车企宣布智驾要收费](https://so.toutiao.com/search?keyword=多家车企宣布智驾要收费)
1. [大批中国人形机器人将在美国参展](https://so.toutiao.com/search?keyword=大批中国人形机器人将在美国参展)
1. [美军准将现身珠海航展](https://so.toutiao.com/search?keyword=美军准将现身珠海航展)
1. [遭遇冻雨 大学生上演硬核上学路](https://so.toutiao.com/search?keyword=遭遇冻雨%20大学生上演硬核上学路)
1. [高层会议1个月三提稳市](https://so.toutiao.com/search?keyword=高层会议1个月三提稳市)
1. [湖北舰登舰入口成大型追星现场](https://so.toutiao.com/search?keyword=湖北舰登舰入口成大型追星现场)
1. [多国嘉宾打卡拍照机器狼机器虎](https://so.toutiao.com/search?keyword=多国嘉宾打卡拍照机器狼机器虎)
1. [纽约再现针对华裔暴力事件](https://so.toutiao.com/search?keyword=纽约再现针对华裔暴力事件)
1. [美国民主党盯上马斯克](https://so.toutiao.com/search?keyword=美国民主党盯上马斯克)
1. [“万吨大驱”珠海舰首次面向公众开放](https://so.toutiao.com/search?keyword=“万吨大驱”珠海舰首次面向公众开放)
1. [WTT总决赛明日赛程](https://so.toutiao.com/search?keyword=WTT总决赛明日赛程)
1. [特斯拉股价重挫](https://so.toutiao.com/search?keyword=特斯拉股价重挫)
1. [99岁南京大屠杀幸存者坚持升国旗](https://so.toutiao.com/search?keyword=99岁南京大屠杀幸存者坚持升国旗)
1. [俄中将盯中国武器40分钟](https://so.toutiao.com/search?keyword=俄中将盯中国武器40分钟)
1. [金价周线两连阳](https://so.toutiao.com/search?keyword=金价周线两连阳)
1. [美国人去医院做CT开始用中国机器了](https://so.toutiao.com/search?keyword=美国人去医院做CT开始用中国机器了)
1. [海军陆战队亮相航展气场全开](https://so.toutiao.com/search?keyword=海军陆战队亮相航展气场全开)
1. [库里伤愈复出连得9分](https://so.toutiao.com/search?keyword=库里伤愈复出连得9分)
1. [巴恩斯生涯新高54分 猛龙险胜黄蜂](https://so.toutiao.com/search?keyword=巴恩斯生涯新高54分%20猛龙险胜黄蜂)
1. [沙特客商观看中国战车机器狼协同作战](https://so.toutiao.com/search?keyword=沙特客商观看中国战车机器狼协同作战)
1. [美国为何反复炒作中国太空威胁](https://so.toutiao.com/search?keyword=美国为何反复炒作中国太空威胁)
1. [牛弹琴：时代真大不一样了](https://so.toutiao.com/search?keyword=牛弹琴：时代真大不一样了)
1. [水利部原副部长田学斌被公诉](https://so.toutiao.com/search?keyword=水利部原副部长田学斌被公诉)
1. [中国海警舰艇编队在我钓鱼岛领海巡航](https://so.toutiao.com/search?keyword=中国海警舰艇编队在我钓鱼岛领海巡航)
1. [新质战斗力闪耀珠海航展](https://so.toutiao.com/search?keyword=新质战斗力闪耀珠海航展)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Tue Dec 08 2026 21:08:01 GMT+0800 (China Standard Time) -->

1. [特朗普回应华人厨师被殴身亡](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E8%BA%AB%E4%BA%A1)
1. [福建隧道火灾致26死](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB)
1. [黄仁勋安全许可已被撤销](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80)
1. [饶毅个人公众号被禁止关注](https://www.zhihu.com/search?q=%E9%A5%B6%E6%AF%85%E4%B8%AA%E4%BA%BA%E5%85%AC%E4%BC%97%E5%8F%B7%E8%A2%AB%E7%A6%81%E6%AD%A2%E5%85%B3%E6%B3%A8)
1. [中科院通报中国天眼付费参观](https://www.zhihu.com/search?q=%E4%B8%AD%E7%A7%91%E9%99%A2%E9%80%9A%E6%8A%A5%E4%B8%AD%E5%9B%BD%E5%A4%A9%E7%9C%BC%E4%BB%98%E8%B4%B9%E5%8F%82%E8%A7%82)
1. [曝纽约法官安慰17岁杀人嫌犯](https://www.zhihu.com/search?q=%E6%9B%9D%E7%BA%BD%E7%BA%A6%E6%B3%95%E5%AE%98%E5%AE%89%E6%85%B017%E5%B2%81%E6%9D%80%E4%BA%BA%E5%AB%8C%E7%8A%AF)
1. [Key社创作者麻枝准离世](https://www.zhihu.com/search?q=Key%E7%A4%BE%E5%88%9B%E4%BD%9C%E8%80%85%E9%BA%BB%E6%9E%9D%E5%87%86%E7%A6%BB%E4%B8%96)
1. [华人在纽约地铁遭殴打致死](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%9C%A8%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E9%81%AD%E6%AE%B4%E6%89%93%E8%87%B4%E6%AD%BB)
1. [政治局定调2027经济工作](https://www.zhihu.com/search?q=%E6%94%BF%E6%B2%BB%E5%B1%80%E5%AE%9A%E8%B0%832027%E7%BB%8F%E6%B5%8E%E5%B7%A5%E4%BD%9C)
1. [美空军准将现身珠海航展](https://www.zhihu.com/search?q=%E7%BE%8E%E7%A9%BA%E5%86%9B%E5%87%86%E5%B0%86%E7%8E%B0%E8%BA%AB%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95)
1. [字节跳动组织架构大调整](https://www.zhihu.com/search?q=%E5%AD%97%E8%8A%82%E8%B7%B3%E5%8A%A8%E7%BB%84%E7%BB%87%E6%9E%B6%E6%9E%84%E5%A4%A7%E8%B0%83%E6%95%B4)
1. [华人厨师在美遇袭两名嫌犯被控谋杀罪](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E5%9C%A8%E7%BE%8E%E9%81%87%E8%A2%AD%E4%B8%A4%E5%90%8D%E5%AB%8C%E7%8A%AF%E8%A2%AB%E6%8E%A7%E8%B0%8B%E6%9D%80%E7%BD%AA)
1. [27天女婴候诊插队无果夭折](https://www.zhihu.com/search?q=27%E5%A4%A9%E5%A5%B3%E5%A9%B4%E5%80%99%E8%AF%8A%E6%8F%92%E9%98%9F%E6%97%A0%E6%9E%9C%E5%A4%AD%E6%8A%98)
1. [江西萍乡一烟花爆竹厂发生爆炸](https://www.zhihu.com/search?q=%E6%B1%9F%E8%A5%BF%E8%90%8D%E4%B9%A1%E4%B8%80%E7%83%9F%E8%8A%B1%E7%88%86%E7%AB%B9%E5%8E%82%E5%8F%91%E7%94%9F%E7%88%86%E7%82%B8)
1. [黄仁勋离职概率再飙升](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A6%BB%E8%81%8C%E6%A6%82%E7%8E%87%E5%86%8D%E9%A3%99%E5%8D%87)
1. [比特币跌破4.1万美元](https://www.zhihu.com/search?q=%E6%AF%94%E7%89%B9%E5%B8%81%E8%B7%8C%E7%A0%B44.1%E4%B8%87%E7%BE%8E%E5%85%83)
1. [美股交易将与A股重合3.5小时](https://www.zhihu.com/search?q=%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E5%B0%86%E4%B8%8EA%E8%82%A1%E9%87%8D%E5%90%883.5%E5%B0%8F%E6%97%B6)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Tue Dec 08 2026 15:44:58 GMT+0800 (China Standard Time) -->

1. [中科院发布网传中国天眼付费参观的情况通报，国家天文台存在管理失职，全面停止相关活动，哪些信息值得关注？](https://www.zhihu.com/question/2113363648899052000)
1. [政治局定调2027年经济工作，强调「把实施扩大内需战略和就业优先战略摆在突出位置」，哪些信息值得关注？](https://www.zhihu.com/question/2113546978433036300)
1. [多家车企宣布智驾开启收费，支持按月订阅或一次性买断，如何看待这种模式？你愿意为智驾付费吗？](https://www.zhihu.com/question/2113393233808078300)
1. [鹅肉是不是只能称得上“拉”？](https://www.zhihu.com/question/2039479417404118800)
1. [中国生产了全球约 90% 的烟花，为什么这个行业却几乎跑不出一家稳健的上市公司？](https://www.zhihu.com/question/2113239526210664200)
1. [华人厨师在美遇袭身亡案中两名嫌疑人面临的指控升级为谋杀罪，哪些信息值得关注？](https://www.zhihu.com/question/2113550211817797000)
1. [女子以个人原因主动辞职，一个多月后查出早已怀孕，想回公司上班被拒，仲裁也被驳回，这个裁决合理吗？](https://www.zhihu.com/question/2113032793701750500)
1. [如何评价 Levent Alpöge 宣称得到了包括 ABC 猜想在内的多个成果？](https://www.zhihu.com/question/2113548347650975200)
1. [一男子在纽约地铁站遇刺后不治身亡，短期内纽约地铁发生多起命案，病根在哪？作为在美普通人该如何防范？](https://www.zhihu.com/question/2113357316208845000)
1. [段永平称「Claude已经写了99%的代码，码农基本都会失业」，有道理吗？程序员未来的竞争力会是什么？](https://www.zhihu.com/question/2113565941862884600)
1. [为什么学霸不能直接拿着高考成绩找工作，必须要等到有毕业证？](https://www.zhihu.com/question/2113348633491923200)
1. [媒体称长城魏牌CEO赵永坡疑似离职，是真的吗？魏牌九年更换八位 CEO，频繁换帅对品牌发展意味着什么？](https://www.zhihu.com/question/2112437952487936800)
1. [广州一小学把周三设为「粤语日」，当天上下课铃声换成粤语，这个做法你支持吗？能帮助孩子说好粤语吗？](https://www.zhihu.com/question/2113327369889003300)
1. [如何评价「翼龙」系列无人机？](https://www.zhihu.com/question/2108657015949981000)
1. [在《西游记》中，为什么孙悟空可以使唤土地公，而猪八戒却不可以？](https://www.zhihu.com/question/2049628949458826800)
1. [曾经的「最快女护士」张水华，近8周8赛6冠2亚、奖金超34万元，算不算国内最强劳模跑者？](https://www.zhihu.com/question/2112945099562932000)
1. [如果恐龙还存在，人类应该如何对付恐龙？](https://www.zhihu.com/question/2066865412860596700)
1. [如何评价「车企排队找宁德做换电」？2027年换电风起云涌，会彻底改变用户心智吗？](https://www.zhihu.com/question/2112209122380797700)
1. [马航 MH370 于 12 月 6 日重启搜寻，哪些信息值得关注？](https://www.zhihu.com/question/2112836357244700400)
1. [特斯拉、小鹏、蔚来等多家车企陆续开启智驾收费，意味着什么？你愿意为尚需持续迭代的辅助驾驶功能付费吗？](https://www.zhihu.com/question/2113555468140541200)
1. [库里复出狂砍47分，2627赛季NBA常规赛勇士 120:119 鹈鹕，如何评价这场比赛？](https://www.zhihu.com/question/2113561784766445000)
1. [电视剧《疾风劲草》第5-6 集主要讲了什么，有哪些细节值得关注？](https://www.zhihu.com/question/2113019383056541400)
1. [传闻富士康获 OpenAI 手机项目订单，若 OpenAI 真的做 AI 手机，可能会带来哪些突破？](https://www.zhihu.com/question/2106791347248166400)
1. [儿子今年初二，最近我发现他偷偷吸烟，告诉他太小不能吸，他说朋友都吸，我该怎么制止他？](https://www.zhihu.com/question/2112914618263905800)
1. [有哪些植物在南方随处可见，而在北方就很金贵？](https://www.zhihu.com/question/2107033702404572700)
1. [做出最耐吃的豆腐有么诀窍？](https://www.zhihu.com/question/2108639085262812200)
1. [常年维持 15% 的体脂有多难？](https://www.zhihu.com/question/591310244)
1. [如果提名一部最___的江南文学作品，你会挑选哪部作品「代表江南参赛」？](https://www.zhihu.com/question/2106741951491826000)
1. [如果有一件你喜欢的事情，你坚持了但是没有意义，那你还要继续坚持吗？](https://www.zhihu.com/question/2061161275418211300)
1. [《无畏契约》2026 年的城市巡回赛有哪些画面让你印象深刻？](https://www.zhihu.com/question/2112196401308366600)
1. [如何看视频博主「无穷小亮的科普日常」所讨论的「基围虾」问题？](https://www.zhihu.com/question/2113016033703368400)
1. [华人厨师在纽约地铁遇袭身亡后，特朗普喊话称可帮助纽约摆脱犯罪，释放了什么信号？这是在避重就轻吗？](https://www.zhihu.com/question/2113205883715055900)
1. [字节腾讯阿里等公司陷入算力饥渴，背后的原因是什么？国产算力生态还需要突破哪些技术瓶颈？](https://www.zhihu.com/question/2113195573767698200)
1. [杨紫琼爆料《流浪地球3》是在南极的反乌托邦故事，你有什么期待？](https://www.zhihu.com/question/2112502437147829500)
1. [独居老人收到上百个到付包裹，被骗4万多，顺丰明知商家「坑老」仍承接业务，暴露了哪些问题？该如何维权？](https://www.zhihu.com/question/2113276539303487500)
1. [奥迪中国被曝裁员，涉及研发、销售、公关多个部门，补偿方案为「N+4」，裁员的原因是啥？将带来哪些影响？](https://www.zhihu.com/question/2113233229562114800)
1. [特斯拉与SpaceX终止合并谈判，双方未能就估值等条款达成一致，造成双方合并谈判黄了的最大原因是啥？](https://www.zhihu.com/question/2113360657865368300)
1. [C919、C929等国产大飞机亮相中国航展，中国商飞首日获超200架订单，怎样看待这一成绩？](https://www.zhihu.com/question/2113301822706410800)
1. [福建沈海高速公路隧道发生火灾事故，已造成26死，遇到此类事故我们应如何自救？](https://www.zhihu.com/question/2112480614314263000)
1. [美股进入「23 小时交易」时代，与 A 股将重合 3.5 小时，对投资者来说意味着什么？](https://www.zhihu.com/question/2113199512382616000)
1. [王力宏要求孩子入读常规学校李靓蕾选私塾教育，争执三年，哪种教育模式更利于孩子成长？](https://www.zhihu.com/question/2111847159343616300)
1. [如何评价「棍棒底下出孝子」的教育理念？](https://www.zhihu.com/question/47791489)
1. [多家地方性中小银行下调存款利率，释放了什么信号？](https://www.zhihu.com/question/2112509085329404700)
1. [2026年北京短池游泳世锦赛落幕，美国队狂揽22金稳居金牌榜第一，中国队夺3金，怎么评价这一次赛事？](https://www.zhihu.com/question/2113036768425660700)
1. [娃哈哈下沙基地被曝多产线停摆，员工待岗收入锐减，部分或按0.6N签离职，大桶水出现缺货，具体情况如何？](https://www.zhihu.com/question/2112694103788017000)
1. [如何看待绝区零新更新的活动：迷宫诡域：拍卖大亨？](https://www.zhihu.com/question/2111697839491503000)
1. [为什么王漫妮在上海当个柜员，都能当出优越感，觉得比公务员强？](https://www.zhihu.com/question/415822512)
1. [哪些数学细分方向受AI冲击较小？](https://www.zhihu.com/question/2112513266048045600)
1. [美国为何不担心文化入侵？](https://www.zhihu.com/question/8384328507)
1. [一个战力强大的武痴在战锤里面是会更加吸引恐虐还是色虐？](https://www.zhihu.com/question/14539886589)
1. [你的 2026 年度游戏是什么？](https://www.zhihu.com/question/2111863779088778800)
1. [很好奇，即然律师需要付律所工位费来上班，那为什么律所还存在上下级关系，大家不都是租客吗？](https://www.zhihu.com/question/2112112803897263900)
1. [历史上有哪些了不起的小人物?](https://www.zhihu.com/question/1968762128199587300)
1. [为什么东汉出了很多小皇帝却能维持190年，而曹魏只出了一个小皇帝就被篡权了？](https://www.zhihu.com/question/1978783439688844800)
1. [王皇后要怎样宫斗才能战胜武则天？或者保全自身？](https://www.zhihu.com/question/12040781134)
1. [好的球星是不是不适合做教练？如果是，为什么？](https://www.zhihu.com/question/40890366)
1. [顺丰回应子公司被暂停军采资格，已成立专项工作组，如实配合核查，此事对顺丰影响有多大？](https://www.zhihu.com/question/2112167218247229700)
1. [为什么家财万贯的奇异博士，只是因为遭遇了一场小车祸导致手骨折了，就彻底返贫了呢？](https://www.zhihu.com/question/1986437554686431200)
1. [莫斯科再遭 484 架无人机大规模袭击，其中大部分在远距离被摧毁，将对战争局势造成哪些影响？](https://www.zhihu.com/question/2113176677236990200)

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
<!-- 最后更新时间 Tue Dec 08 2026 19:01:51 GMT+0800 (China Standard Time) -->

1. [总书记勉励文艺工作者扎根人民](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E5%8B%89%E5%8A%B1%E6%96%87%E8%89%BA%E5%B7%A5%E4%BD%9C%E8%80%85%E6%89%8E%E6%A0%B9%E4%BA%BA%E6%B0%91%23&Refer=new_time)
1. [黑人法官宽慰梁杰财案嫌犯被要求撤职](https://s.weibo.com//weibo?q=%23%E9%BB%91%E4%BA%BA%E6%B3%95%E5%AE%98%E5%AE%BD%E6%85%B0%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%88%E5%AB%8C%E7%8A%AF%E8%A2%AB%E8%A6%81%E6%B1%82%E6%92%A4%E8%81%8C%23&t=31&band_rank=1&Refer=top)
1. [小米汽车11月上险量51590台](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B3%E6%B1%BD%E8%BD%A611%E6%9C%88%E4%B8%8A%E9%99%A9%E9%87%8F51590%E5%8F%B0&t=31&band_rank=2&Refer=top)
1. [2026中国经济高频词](https://s.weibo.com//weibo?q=%232026%E4%B8%AD%E5%9B%BD%E7%BB%8F%E6%B5%8E%E9%AB%98%E9%A2%91%E8%AF%8D%23&t=31&band_rank=3&Refer=top)
1. [梁杰财筹款已超675万美元](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E7%AD%B9%E6%AC%BE%E5%B7%B2%E8%B6%85675%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=4&Refer=top)
1. [林书豪为梁杰财发声](https://s.weibo.com//weibo?q=%23%E6%9E%97%E4%B9%A6%E8%B1%AA%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=5&Refer=top)
1. [原来眼睛生病了世界是这个样子](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E7%9C%BC%E7%9D%9B%E7%94%9F%E7%97%85%E4%BA%86%E4%B8%96%E7%95%8C%E6%98%AF%E8%BF%99%E4%B8%AA%E6%A0%B7%E5%AD%90%23&t=31&band_rank=6&Refer=top)
1. [孩子被喂布洛芬2年确诊肾病综合征](https://s.weibo.com//weibo?q=%23%E5%AD%A9%E5%AD%90%E8%A2%AB%E5%96%82%E5%B8%83%E6%B4%9B%E8%8A%AC2%E5%B9%B4%E7%A1%AE%E8%AF%8A%E8%82%BE%E7%97%85%E7%BB%BC%E5%90%88%E5%BE%81%23&t=31&band_rank=7&Refer=top)
1. [麻枝准去世](https://s.weibo.com//weibo?q=%23%E9%BA%BB%E6%9E%9D%E5%87%86%E5%8E%BB%E4%B8%96%23&t=31&band_rank=8&Refer=top)
1. [一中国公民日本横滨遇袭](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AD%E5%9B%BD%E5%85%AC%E6%B0%91%E6%97%A5%E6%9C%AC%E6%A8%AA%E6%BB%A8%E9%81%87%E8%A2%AD%23&t=31&band_rank=9&Refer=top)
1. [曝湖南卫视跨年演唱会嘉宾](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%B9%96%E5%8D%97%E5%8D%AB%E8%A7%86%E8%B7%A8%E5%B9%B4%E6%BC%94%E5%94%B1%E4%BC%9A%E5%98%89%E5%AE%BE%23&t=31&band_rank=10&Refer=top)
1. [刘亦菲 永远怀念Jacky](https://s.weibo.com//weibo?q=%E5%88%98%E4%BA%A6%E8%8F%B2%20%E6%B0%B8%E8%BF%9C%E6%80%80%E5%BF%B5Jacky&t=31&band_rank=11&Refer=top)
1. [梁杰财遇害后其表弟表现令人佩服](https://s.weibo.com//weibo?q=%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E5%90%8E%E5%85%B6%E8%A1%A8%E5%BC%9F%E8%A1%A8%E7%8E%B0%E4%BB%A4%E4%BA%BA%E4%BD%A9%E6%9C%8D&t=31&band_rank=12&Refer=top)
1. [沈佳润一声姐姐给田曦薇听美了](https://s.weibo.com//weibo?q=%23%E6%B2%88%E4%BD%B3%E6%B6%A6%E4%B8%80%E5%A3%B0%E5%A7%90%E5%A7%90%E7%BB%99%E7%94%B0%E6%9B%A6%E8%96%87%E5%90%AC%E7%BE%8E%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [MTJJ木头 剧透](https://s.weibo.com//weibo?q=MTJJ%E6%9C%A8%E5%A4%B4%20%E5%89%A7%E9%80%8F&t=31&band_rank=14&Refer=top)
1. [华裔美甲店老板遭袭退伍军人相救](https://s.weibo.com//weibo?q=%E5%8D%8E%E8%A3%94%E7%BE%8E%E7%94%B2%E5%BA%97%E8%80%81%E6%9D%BF%E9%81%AD%E8%A2%AD%E9%80%80%E4%BC%8D%E5%86%9B%E4%BA%BA%E7%9B%B8%E6%95%91&t=31&band_rank=15&Refer=top)
1. [PEL](https://s.weibo.com//weibo?q=PEL&t=31&band_rank=16&Refer=top)
1. [人民日报谈赵丽颖等人担任体制内职务](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%97%A5%E6%8A%A5%E8%B0%88%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%AD%89%E4%BA%BA%E6%8B%85%E4%BB%BB%E4%BD%93%E5%88%B6%E5%86%85%E8%81%8C%E5%8A%A1%23&t=31&band_rank=17&Refer=top)
1. [下一届白玉兰奖入围预测](https://s.weibo.com//weibo?q=%23%E4%B8%8B%E4%B8%80%E5%B1%8A%E7%99%BD%E7%8E%89%E5%85%B0%E5%A5%96%E5%85%A5%E5%9B%B4%E9%A2%84%E6%B5%8B%23&t=31&band_rank=18&Refer=top)
1. [甲亢哥西湖遇国产人形机器人](https://s.weibo.com//weibo?q=%E7%94%B2%E4%BA%A2%E5%93%A5%E8%A5%BF%E6%B9%96%E9%81%87%E5%9B%BD%E4%BA%A7%E4%BA%BA%E5%BD%A2%E6%9C%BA%E5%99%A8%E4%BA%BA&t=31&band_rank=19&Refer=top)
1. [鲁尼夺冠回来发现曼联天塌了](https://s.weibo.com//weibo?q=%23%E9%B2%81%E5%B0%BC%E5%A4%BA%E5%86%A0%E5%9B%9E%E6%9D%A5%E5%8F%91%E7%8E%B0%E6%9B%BC%E8%81%94%E5%A4%A9%E5%A1%8C%E4%BA%86%23&t=31&band_rank=20&Refer=top)
1. [王嘉尔为梁杰财捐十万美元](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%8D%90%E5%8D%81%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=21&Refer=top)
1. [美国白人为梁杰财遇害事件吵架方式离谱](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%9B%BD%E7%99%BD%E4%BA%BA%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E4%BA%8B%E4%BB%B6%E5%90%B5%E6%9E%B6%E6%96%B9%E5%BC%8F%E7%A6%BB%E8%B0%B1&t=31&band_rank=22&Refer=top)
1. [刘亦菲为梁杰财捐款](https://s.weibo.com//weibo?q=%E5%88%98%E4%BA%A6%E8%8F%B2%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%8D%90%E6%AC%BE&t=31&band_rank=23&Refer=top)
1. [谷爱凌ins转发了自己的时尚帖](https://s.weibo.com//weibo?q=%E8%B0%B7%E7%88%B1%E5%87%8Cins%E8%BD%AC%E5%8F%91%E4%BA%86%E8%87%AA%E5%B7%B1%E7%9A%84%E6%97%B6%E5%B0%9A%E5%B8%96&t=31&band_rank=24&Refer=top)
1. [罗小黑蓝溪镇动画化](https://s.weibo.com//weibo?q=%E7%BD%97%E5%B0%8F%E9%BB%91%E8%93%9D%E6%BA%AA%E9%95%87%E5%8A%A8%E7%94%BB%E5%8C%96&t=31&band_rank=25&Refer=top)
1. [孙凡清改回本名的原因](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%87%A1%E6%B8%85%E6%94%B9%E5%9B%9E%E6%9C%AC%E5%90%8D%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=26&Refer=top)
1. [小罗伯特唐尼 无视刘思慕](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%20%E6%97%A0%E8%A7%86%E5%88%98%E6%80%9D%E6%85%95&t=31&band_rank=27&Refer=top)
1. [华人主播批判黑人针对亚裔暴力遭开除](https://s.weibo.com//weibo?q=%E5%8D%8E%E4%BA%BA%E4%B8%BB%E6%92%AD%E6%89%B9%E5%88%A4%E9%BB%91%E4%BA%BA%E9%92%88%E5%AF%B9%E4%BA%9A%E8%A3%94%E6%9A%B4%E5%8A%9B%E9%81%AD%E5%BC%80%E9%99%A4&t=31&band_rank=28&Refer=top)
1. [田曦薇沈佳润贴贴](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%B2%88%E4%BD%B3%E6%B6%A6%E8%B4%B4%E8%B4%B4%23&t=31&band_rank=29&Refer=top)
1. [开空调和交暖气费谁划算](https://s.weibo.com//weibo?q=%23%E5%BC%80%E7%A9%BA%E8%B0%83%E5%92%8C%E4%BA%A4%E6%9A%96%E6%B0%94%E8%B4%B9%E8%B0%81%E5%88%92%E7%AE%97%23&t=31&band_rank=30&Refer=top)
1. [众星悼念梁杰财](https://s.weibo.com//weibo?q=%23%E4%BC%97%E6%98%9F%E6%82%BC%E5%BF%B5%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=31&Refer=top)
1. [今年哪款榜单最懂你](https://s.weibo.com//weibo?q=%23%E4%BB%8A%E5%B9%B4%E5%93%AA%E6%AC%BE%E6%A6%9C%E5%8D%95%E6%9C%80%E6%87%82%E4%BD%A0%23&t=31&band_rank=32&Refer=top)
1. [小罗伯特唐尼后天将来华宣传复联5](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E5%90%8E%E5%A4%A9%E5%B0%86%E6%9D%A5%E5%8D%8E%E5%AE%A3%E4%BC%A0%E5%A4%8D%E8%81%945%23&t=31&band_rank=33&Refer=top)
1. [卢伟冰称小米18定价4999做不到](https://s.weibo.com//weibo?q=%23%E5%8D%A2%E4%BC%9F%E5%86%B0%E7%A7%B0%E5%B0%8F%E7%B1%B318%E5%AE%9A%E4%BB%B74999%E5%81%9A%E4%B8%8D%E5%88%B0%23&t=31&band_rank=34&Refer=top)
1. [王楚钦和周星驰吃饭](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%92%8C%E5%91%A8%E6%98%9F%E9%A9%B0%E5%90%83%E9%A5%AD%23&t=31&band_rank=35&Refer=top)
1. [人类对闲鱼的开发根本没有瓶颈期](https://s.weibo.com//weibo?q=%E4%BA%BA%E7%B1%BB%E5%AF%B9%E9%97%B2%E9%B1%BC%E7%9A%84%E5%BC%80%E5%8F%91%E6%A0%B9%E6%9C%AC%E6%B2%A1%E6%9C%89%E7%93%B6%E9%A2%88%E6%9C%9F&t=31&band_rank=36&Refer=top)
1. [成都警方通报持刀伤人案致2死4伤](https://s.weibo.com//weibo?q=%23%E6%88%90%E9%83%BD%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E6%8C%81%E5%88%80%E4%BC%A4%E4%BA%BA%E6%A1%88%E8%87%B42%E6%AD%BB4%E4%BC%A4%23&t=31&band_rank=37&Refer=top)
1. [王嘉尔发文悼念梁杰财](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E5%8F%91%E6%96%87%E6%82%BC%E5%BF%B5%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=38&Refer=top)
1. [女子自曝陪人聊天月入1万5](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%87%AA%E6%9B%9D%E9%99%AA%E4%BA%BA%E8%81%8A%E5%A4%A9%E6%9C%88%E5%85%A51%E4%B8%875%23&t=31&band_rank=39&Refer=top)
1. [王楚然摸黄景瑜手](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%91%B8%E9%BB%84%E6%99%AF%E7%91%9C%E6%89%8B%23&t=31&band_rank=40&Refer=top)
1. [养老金补缴多地可办但窗口收紧](https://s.weibo.com//weibo?q=%23%E5%85%BB%E8%80%81%E9%87%91%E8%A1%A5%E7%BC%B4%E5%A4%9A%E5%9C%B0%E5%8F%AF%E5%8A%9E%E4%BD%86%E7%AA%97%E5%8F%A3%E6%94%B6%E7%B4%A7%23&t=31&band_rank=41&Refer=top)
1. [140斤宝妈半年减47斤美回孕前](https://s.weibo.com//weibo?q=%23140%E6%96%A4%E5%AE%9D%E5%A6%88%E5%8D%8A%E5%B9%B4%E5%87%8F47%E6%96%A4%E7%BE%8E%E5%9B%9E%E5%AD%95%E5%89%8D%23&t=31&band_rank=42&Refer=top)
1. [中国网友2万2买小樽精装一户建](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E7%BD%91%E5%8F%8B2%E4%B8%872%E4%B9%B0%E5%B0%8F%E6%A8%BD%E7%B2%BE%E8%A3%85%E4%B8%80%E6%88%B7%E5%BB%BA&t=31&band_rank=43&Refer=top)
1. [车企换芯片平台要7到8个月](https://s.weibo.com//weibo?q=%E8%BD%A6%E4%BC%81%E6%8D%A2%E8%8A%AF%E7%89%87%E5%B9%B3%E5%8F%B0%E8%A6%817%E5%88%B08%E4%B8%AA%E6%9C%88&t=31&band_rank=44&Refer=top)
1. [空姐提醒上洗手间反遭老人一巴掌](https://s.weibo.com//weibo?q=%23%E7%A9%BA%E5%A7%90%E6%8F%90%E9%86%92%E4%B8%8A%E6%B4%97%E6%89%8B%E9%97%B4%E5%8F%8D%E9%81%AD%E8%80%81%E4%BA%BA%E4%B8%80%E5%B7%B4%E6%8E%8C%23&t=31&band_rank=45&Refer=top)
1. [提醒在日本的中国公民注意安全](https://s.weibo.com//weibo?q=%E6%8F%90%E9%86%92%E5%9C%A8%E6%97%A5%E6%9C%AC%E7%9A%84%E4%B8%AD%E5%9B%BD%E5%85%AC%E6%B0%91%E6%B3%A8%E6%84%8F%E5%AE%89%E5%85%A8&t=31&band_rank=46&Refer=top)
1. [三甲医生回应杨幂脖子前倾](https://s.weibo.com//weibo?q=%23%E4%B8%89%E7%94%B2%E5%8C%BB%E7%94%9F%E5%9B%9E%E5%BA%94%E6%9D%A8%E5%B9%82%E8%84%96%E5%AD%90%E5%89%8D%E5%80%BE%23&t=31&band_rank=47&Refer=top)
1. [曝厉娜拒绝声生不息飞行](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%8E%89%E5%A8%9C%E6%8B%92%E7%BB%9D%E5%A3%B0%E7%94%9F%E4%B8%8D%E6%81%AF%E9%A3%9E%E8%A1%8C%23&t=31&band_rank=48&Refer=top)
1. [白玉兰奖报名表新增演员原声项](https://s.weibo.com//weibo?q=%23%E7%99%BD%E7%8E%89%E5%85%B0%E5%A5%96%E6%8A%A5%E5%90%8D%E8%A1%A8%E6%96%B0%E5%A2%9E%E6%BC%94%E5%91%98%E5%8E%9F%E5%A3%B0%E9%A1%B9%23&t=31&band_rank=49&Refer=top)
1. [发现AI有点像00年的互联网](https://s.weibo.com//weibo?q=%E5%8F%91%E7%8E%B0AI%E6%9C%89%E7%82%B9%E5%83%8F00%E5%B9%B4%E7%9A%84%E4%BA%92%E8%81%94%E7%BD%91&t=31&band_rank=50&Refer=top)
1. [中共中央政治局召开会议](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%85%B1%E4%B8%AD%E5%A4%AE%E6%94%BF%E6%B2%BB%E5%B1%80%E5%8F%AC%E5%BC%80%E4%BC%9A%E8%AE%AE%23&Refer=new_time)
1. [独生女转走母亲57万遗产遭外婆起诉](https://s.weibo.com//weibo?q=%23%E7%8B%AC%E7%94%9F%E5%A5%B3%E8%BD%AC%E8%B5%B0%E6%AF%8D%E4%BA%B257%E4%B8%87%E9%81%97%E4%BA%A7%E9%81%AD%E5%A4%96%E5%A9%86%E8%B5%B7%E8%AF%89%23&t=31&band_rank=1&Refer=top)
1. [178厘米儿子不满14岁还得挂儿科](https://s.weibo.com//weibo?q=%23178%E5%8E%98%E7%B1%B3%E5%84%BF%E5%AD%90%E4%B8%8D%E6%BB%A114%E5%B2%81%E8%BF%98%E5%BE%97%E6%8C%82%E5%84%BF%E7%A7%91%23&t=31&band_rank=2&Refer=top)
1. [文化中国行大雪节气](https://s.weibo.com//weibo?q=%23%E6%96%87%E5%8C%96%E4%B8%AD%E5%9B%BD%E8%A1%8C%E5%A4%A7%E9%9B%AA%E8%8A%82%E6%B0%94%23&t=31&band_rank=3&Refer=top)
1. [肩颈不舒服试试靠墙拉伸](https://s.weibo.com//weibo?q=%23%E8%82%A9%E9%A2%88%E4%B8%8D%E8%88%92%E6%9C%8D%E8%AF%95%E8%AF%95%E9%9D%A0%E5%A2%99%E6%8B%89%E4%BC%B8%23&t=31&band_rank=4&Refer=top)
1. [纽约法官安慰17岁杀人嫌犯](https://s.weibo.com//weibo?q=%E7%BA%BD%E7%BA%A6%E6%B3%95%E5%AE%98%E5%AE%89%E6%85%B017%E5%B2%81%E6%9D%80%E4%BA%BA%E5%AB%8C%E7%8A%AF&t=31&band_rank=5&Refer=top)
1. [美国华人处境](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%9B%BD%E5%8D%8E%E4%BA%BA%E5%A4%84%E5%A2%83&t=31&band_rank=6&Refer=top)
1. [贾玲低调打磨新片](https://s.weibo.com//weibo?q=%23%E8%B4%BE%E7%8E%B2%E4%BD%8E%E8%B0%83%E6%89%93%E7%A3%A8%E6%96%B0%E7%89%87%23&t=31&band_rank=7&Refer=top)
1. [两名试飞员牺牲前说再做一遍一二三](https://s.weibo.com//weibo?q=%E4%B8%A4%E5%90%8D%E8%AF%95%E9%A3%9E%E5%91%98%E7%89%BA%E7%89%B2%E5%89%8D%E8%AF%B4%E5%86%8D%E5%81%9A%E4%B8%80%E9%81%8D%E4%B8%80%E4%BA%8C%E4%B8%89&t=31&band_rank=8&Refer=top)
1. [A股定心丸来了](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E5%AE%9A%E5%BF%83%E4%B8%B8%E6%9D%A5%E4%BA%86%23&t=31&band_rank=9&Refer=top)
1. [2026国剧盛典艺人阵容](https://s.weibo.com//weibo?q=2026%E5%9B%BD%E5%89%A7%E7%9B%9B%E5%85%B8%E8%89%BA%E4%BA%BA%E9%98%B5%E5%AE%B9&t=31&band_rank=10&Refer=top)
1. [陈赫家里到处漏水只有健身房不漏](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E5%AE%B6%E9%87%8C%E5%88%B0%E5%A4%84%E6%BC%8F%E6%B0%B4%E5%8F%AA%E6%9C%89%E5%81%A5%E8%BA%AB%E6%88%BF%E4%B8%8D%E6%BC%8F%23&t=31&band_rank=11&Refer=top)
1. [女童抑郁住院期间遭患者家属猥亵](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E7%AB%A5%E6%8A%91%E9%83%81%E4%BD%8F%E9%99%A2%E6%9C%9F%E9%97%B4%E9%81%AD%E6%82%A3%E8%80%85%E5%AE%B6%E5%B1%9E%E7%8C%A5%E4%BA%B5%23&t=31&band_rank=12&Refer=top)
1. [张震岳方回应低俗言论](https://s.weibo.com//weibo?q=%E5%BC%A0%E9%9C%87%E5%B2%B3%E6%96%B9%E5%9B%9E%E5%BA%94%E4%BD%8E%E4%BF%97%E8%A8%80%E8%AE%BA&t=31&band_rank=13&Refer=top)
1. [厉娜](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C&t=31&band_rank=14&Refer=top)
1. [韩裔演员金大贤质问纽约市长](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E8%A3%94%E6%BC%94%E5%91%98%E9%87%91%E5%A4%A7%E8%B4%A4%E8%B4%A8%E9%97%AE%E7%BA%BD%E7%BA%A6%E5%B8%82%E9%95%BF%23&t=31&band_rank=15&Refer=top)
1. [suk被制裁](https://s.weibo.com//weibo?q=%23suk%E8%A2%AB%E5%88%B6%E8%A3%81%23&t=31&band_rank=16&Refer=top)
1. [成毅朱瞻基 剧粉去景陵哭坟](https://s.weibo.com//weibo?q=%E6%88%90%E6%AF%85%E6%9C%B1%E7%9E%BB%E5%9F%BA%20%E5%89%A7%E7%B2%89%E5%8E%BB%E6%99%AF%E9%99%B5%E5%93%AD%E5%9D%9F&t=31&band_rank=17&Refer=top)
1. [刘宇宁直播删回放引热议](https://s.weibo.com//weibo?q=%23%E5%88%98%E5%AE%87%E5%AE%81%E7%9B%B4%E6%92%AD%E5%88%A0%E5%9B%9E%E6%94%BE%E5%BC%95%E7%83%AD%E8%AE%AE%23&t=31&band_rank=18&Refer=top)
1. [社保基金股票投资上限40%](https://s.weibo.com//weibo?q=%E7%A4%BE%E4%BF%9D%E5%9F%BA%E9%87%91%E8%82%A1%E7%A5%A8%E6%8A%95%E8%B5%84%E4%B8%8A%E9%99%9040%25&t=31&band_rank=19&Refer=top)
1. [小米18](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B318&t=31&band_rank=20&Refer=top)
1. [爸爸用针筒为女儿手搓出抓娃娃机](https://s.weibo.com//weibo?q=%23%E7%88%B8%E7%88%B8%E7%94%A8%E9%92%88%E7%AD%92%E4%B8%BA%E5%A5%B3%E5%84%BF%E6%89%8B%E6%90%93%E5%87%BA%E6%8A%93%E5%A8%83%E5%A8%83%E6%9C%BA%23&t=31&band_rank=21&Refer=top)
1. [测测你的大脑能不能反转箭头](https://s.weibo.com//weibo?q=%23%E6%B5%8B%E6%B5%8B%E4%BD%A0%E7%9A%84%E5%A4%A7%E8%84%91%E8%83%BD%E4%B8%8D%E8%83%BD%E5%8F%8D%E8%BD%AC%E7%AE%AD%E5%A4%B4%23&t=31&band_rank=22&Refer=top)
1. [同事回应表白被拒后霸凌女子5年](https://s.weibo.com//weibo?q=%23%E5%90%8C%E4%BA%8B%E5%9B%9E%E5%BA%94%E8%A1%A8%E7%99%BD%E8%A2%AB%E6%8B%92%E5%90%8E%E9%9C%B8%E5%87%8C%E5%A5%B3%E5%AD%905%E5%B9%B4%23&t=31&band_rank=23&Refer=top)
1. [甲亢哥接不住许昕发球](https://s.weibo.com//weibo?q=%E7%94%B2%E4%BA%A2%E5%93%A5%E6%8E%A5%E4%B8%8D%E4%BD%8F%E8%AE%B8%E6%98%95%E5%8F%91%E7%90%83&t=31&band_rank=24&Refer=top)
1. [马年最长的两个月要来了](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%B9%B4%E6%9C%80%E9%95%BF%E7%9A%84%E4%B8%A4%E4%B8%AA%E6%9C%88%E8%A6%81%E6%9D%A5%E4%BA%86%23&t=31&band_rank=25&Refer=top)
1. [曝黄旭熙要结婚](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E9%BB%84%E6%97%AD%E7%86%99%E8%A6%81%E7%BB%93%E5%A9%9A%23&t=31&band_rank=26&Refer=top)
1. [全红婵每天雪上练习8小时](https://s.weibo.com//weibo?q=%23%E5%85%A8%E7%BA%A2%E5%A9%B5%E6%AF%8F%E5%A4%A9%E9%9B%AA%E4%B8%8A%E7%BB%83%E4%B9%A08%E5%B0%8F%E6%97%B6%23&t=31&band_rank=27&Refer=top)
1. [云初令云包场](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4%E4%BA%91%E5%8C%85%E5%9C%BA&t=31&band_rank=28&Refer=top)
1. [信号2](https://s.weibo.com//weibo?q=%E4%BF%A1%E5%8F%B72&t=31&band_rank=29&Refer=top)
1. [一孕傻三年可能真是三年](https://s.weibo.com//weibo?q=%23%E4%B8%80%E5%AD%95%E5%82%BB%E4%B8%89%E5%B9%B4%E5%8F%AF%E8%83%BD%E7%9C%9F%E6%98%AF%E4%B8%89%E5%B9%B4%23&t=31&band_rank=30&Refer=top)
1. [上班后爱上低情商表情](https://s.weibo.com//weibo?q=%E4%B8%8A%E7%8F%AD%E5%90%8E%E7%88%B1%E4%B8%8A%E4%BD%8E%E6%83%85%E5%95%86%E8%A1%A8%E6%83%85&t=31&band_rank=31&Refer=top)
1. [月经出现6个变化要格外警惕](https://s.weibo.com//weibo?q=%23%E6%9C%88%E7%BB%8F%E5%87%BA%E7%8E%B06%E4%B8%AA%E5%8F%98%E5%8C%96%E8%A6%81%E6%A0%BC%E5%A4%96%E8%AD%A6%E6%83%95%23&t=31&band_rank=32&Refer=top)
1. [殴打梁杰财的12岁少年今年已被捕六次](https://s.weibo.com//weibo?q=%23%E6%AE%B4%E6%89%93%E6%A2%81%E6%9D%B0%E8%B4%A2%E7%9A%8412%E5%B2%81%E5%B0%91%E5%B9%B4%E4%BB%8A%E5%B9%B4%E5%B7%B2%E8%A2%AB%E6%8D%95%E5%85%AD%E6%AC%A1%23&t=31&band_rank=33&Refer=top)
1. [黄金又有重磅信号](https://s.weibo.com//weibo?q=%23%E9%BB%84%E9%87%91%E5%8F%88%E6%9C%89%E9%87%8D%E7%A3%85%E4%BF%A1%E5%8F%B7%23&t=31&band_rank=34&Refer=top)
1. [中国天眼](https://s.weibo.com//weibo?q=%E4%B8%AD%E5%9B%BD%E5%A4%A9%E7%9C%BC&t=31&band_rank=35&Refer=top)
1. [纽约地铁黑人男子用木棍打韩国人](https://s.weibo.com//weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E9%BB%91%E4%BA%BA%E7%94%B7%E5%AD%90%E7%94%A8%E6%9C%A8%E6%A3%8D%E6%89%93%E9%9F%A9%E5%9B%BD%E4%BA%BA%23&t=31&band_rank=36&Refer=top)
1. [王曼昱孙颖莎积分差距缩小](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%9B%BC%E6%98%B1%E5%AD%99%E9%A2%96%E8%8E%8E%E7%A7%AF%E5%88%86%E5%B7%AE%E8%B7%9D%E7%BC%A9%E5%B0%8F%23&t=31&band_rank=37&Refer=top)
1. [男子不满切菜方式55刀砍死妻子](https://s.weibo.com//weibo?q=%23%E7%94%B7%E5%AD%90%E4%B8%8D%E6%BB%A1%E5%88%87%E8%8F%9C%E6%96%B9%E5%BC%8F55%E5%88%80%E7%A0%8D%E6%AD%BB%E5%A6%BB%E5%AD%90%23&t=31&band_rank=38&Refer=top)
1. [汪峰跟每一任女朋友都这么和谐](https://s.weibo.com//weibo?q=%23%E6%B1%AA%E5%B3%B0%E8%B7%9F%E6%AF%8F%E4%B8%80%E4%BB%BB%E5%A5%B3%E6%9C%8B%E5%8F%8B%E9%83%BD%E8%BF%99%E4%B9%88%E5%92%8C%E8%B0%90%23&t=31&band_rank=39&Refer=top)
1. [上海迪士尼](https://s.weibo.com//weibo?q=%E4%B8%8A%E6%B5%B7%E8%BF%AA%E5%A3%AB%E5%B0%BC&t=31&band_rank=40&Refer=top)
1. [纽约地铁又发生一起命案](https://s.weibo.com//weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E5%8F%88%E5%8F%91%E7%94%9F%E4%B8%80%E8%B5%B7%E5%91%BD%E6%A1%88%23&t=31&band_rank=41&Refer=top)
1. [杨紫商务资源](https://s.weibo.com//weibo?q=%E6%9D%A8%E7%B4%AB%E5%95%86%E5%8A%A1%E8%B5%84%E6%BA%90&t=31&band_rank=42&Refer=top)
1. [白小纯引导粉丝切勿吵架攻击他人](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%BC%95%E5%AF%BC%E7%B2%89%E4%B8%9D%E5%88%87%E5%8B%BF%E5%90%B5%E6%9E%B6%E6%94%BB%E5%87%BB%E4%BB%96%E4%BA%BA%23&t=31&band_rank=43&Refer=top)
1. [陈赫展示自己在上海的豪宅](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E5%B1%95%E7%A4%BA%E8%87%AA%E5%B7%B1%E5%9C%A8%E4%B8%8A%E6%B5%B7%E7%9A%84%E8%B1%AA%E5%AE%85%23&t=31&band_rank=44&Refer=top)
1. [印度网红拍干净列车被垃圾抢镜](https://s.weibo.com//weibo?q=%E5%8D%B0%E5%BA%A6%E7%BD%91%E7%BA%A2%E6%8B%8D%E5%B9%B2%E5%87%80%E5%88%97%E8%BD%A6%E8%A2%AB%E5%9E%83%E5%9C%BE%E6%8A%A2%E9%95%9C&t=31&band_rank=45&Refer=top)
1. [现发4第九期封神](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%8F%914%E7%AC%AC%E4%B9%9D%E6%9C%9F%E5%B0%81%E7%A5%9E%23&t=31&band_rank=46&Refer=top)
1. [不许这么用AI](https://s.weibo.com//weibo?q=%23%E4%B8%8D%E8%AE%B8%E8%BF%99%E4%B9%88%E7%94%A8AI%23&t=31&band_rank=47&Refer=top)
1. [孙坚听到该有孩子了瞬间破防](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%9D%9A%E5%90%AC%E5%88%B0%E8%AF%A5%E6%9C%89%E5%AD%A9%E5%AD%90%E4%BA%86%E7%9E%AC%E9%97%B4%E7%A0%B4%E9%98%B2%23&t=31&band_rank=48&Refer=top)
1. [网传秦岚辛芷蕾胡先煦赵昭仪新综艺](https://s.weibo.com//weibo?q=%23%E7%BD%91%E4%BC%A0%E7%A7%A6%E5%B2%9A%E8%BE%9B%E8%8A%B7%E8%95%BE%E8%83%A1%E5%85%88%E7%85%A6%E8%B5%B5%E6%98%AD%E4%BB%AA%E6%96%B0%E7%BB%BC%E8%89%BA%23&t=31&band_rank=49&Refer=top)
1. [宋亚轩王牌6到王牌10变化](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E4%BA%9A%E8%BD%A9%E7%8E%8B%E7%89%8C6%E5%88%B0%E7%8E%8B%E7%89%8C10%E5%8F%98%E5%8C%96%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
