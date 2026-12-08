# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-09 04:30:24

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
<!-- 最后更新时间 Wed Dec 09 2026 04:30:24 GMT+0800 (China Standard Time) -->

1. [如何看待小罗伯特·唐尼《复联 5》首映礼故意忽视华裔演员刘思慕？此前曾忽视关继威被批，他为何要这样做？](https://www.zhihu.com/question/2113630392792246300)
1. [超4万人请愿更换「梁杰财」案主审法官，其当庭安慰少年嫌犯，称这只是指控而已，该做法是否符合司法规范？](https://www.zhihu.com/question/2113374636914364400)
1. [Key社发布麻枝准讣告，如何评价他的一生？](https://www.zhihu.com/question/2113670377872422400)
1. [如何看待新华社的文章：《长期喝无糖饮料，更容易得糖尿病》？](https://www.zhihu.com/question/2112164288102142500)
1. [Key 社核心创作者麻枝准去世，你对他有哪些回忆？此前罹患咽喉癌放弃积极治疗，这种病有多凶险？](https://www.zhihu.com/question/2113675576871614200)
1. [老鼠闯入沙特足球场乱窜被球员踢飞，裁判将球员红牌罚下，这判罚合理吗？](https://www.zhihu.com/question/2113208876904486000)
1. [华裔店主商店遭暴力袭击，袭击者大喊种族主义口号，纽约连续数天发生针对华裔暴力事件，问题出在哪？](https://www.zhihu.com/question/2113625135760668200)
1. [中国前 11 个月贸易顺差达 1.16 万亿美元，进口激增下顺差为何还在扩大？](https://www.zhihu.com/question/2113584817434580500)
1. [中国厨师遇害后纽约再现袭华人事件，在美华人应该如何保护自己免受不法侵害？](https://www.zhihu.com/question/2113633130120795000)
1. [为什么学霸不能直接拿着高考成绩找工作，必须要等到有毕业证？](https://www.zhihu.com/question/2113348633491923200)
1. [怎么看Google 宣布Gemini 4引入 SSD 持久化 KV Cache，全球缓存未命中量减半？](https://www.zhihu.com/question/2113539353624561200)
1. [11 月电影总票房 7.17 亿元，同比下降近 80%，传统电影正在失去观众吗？背后的原因是啥？](https://www.zhihu.com/question/2112277447324595000)
1. [学生因多吃一碗米饭遭三名老师当众围堵质问，被批「重大违纪」，涉事教师已被停职调离，怎样看待这一结果？](https://www.zhihu.com/question/2113708706844235300)
1. [四川简阳一茶楼发生持刀伤人案致2死4伤，目前具体情况如何？犯罪嫌疑人会面临哪些法律处罚？](https://www.zhihu.com/question/2113654231718819600)
1. [如何看待特朗普回应中国公民在美国遇害案称「不在乎凶手是12岁还是100岁，他简直是禽兽必须付出代价」？](https://www.zhihu.com/question/2113577648928707600)
1. [云南两名儿童被胡蜂蜇亡，养蜂人犯过失致人死亡罪一审被判四年，孩子父亲称将申请抗诉，判决结果还会改变吗？](https://www.zhihu.com/question/2113280568028938800)
1. [二战中苏德战争有多可怕？](https://www.zhihu.com/question/370879711)
1. [云南人为什么每年都要办杀猪饭？杀猪饭最让你破防的瞬间又是什么？](https://www.zhihu.com/question/2107052557382185200)
1. [阿里巴巴新一代视频生成大模型 HappyWan 正式发布，该产品有哪些值得关注的技术亮点？](https://www.zhihu.com/question/2113536668644947200)
1. [国外网友送修华硕游戏本后 4TBSSD 被调包为 1TB，这类维修纠纷该如何举证维权？](https://www.zhihu.com/question/2112820221274748200)
1. [木须肉里的“木须”代表什么？](https://www.zhihu.com/question/2062083319991424000)
1. [英伟达连续四个交易日收跌，特斯拉市值一夜蒸发 1.1 万亿元，科技股集体重挫，意味着什么？](https://www.zhihu.com/question/2113542725828211700)
1. [政治局定调2027年经济工作，强调「把实施扩大内需战略和就业优先战略摆在突出位置」，哪些信息值得关注？](https://www.zhihu.com/question/2113546978433036300)
1. [多家车企宣布智驾开启收费，支持按月订阅或一次性买断，如何看待这种模式？你愿意为智驾付费吗？](https://www.zhihu.com/question/2113393233808078300)
1. [不想读博只想毕业，但导师为了自己的科研成果要求小论文和毕业论文都很顶级我做不到怎么办？](https://www.zhihu.com/question/2064643132503995000)
1. [寿司在日本国家到底算普通食物，还是高端食材？本土人每天都吃寿司吗？](https://www.zhihu.com/question/2079122134283167200)
1. [小米总裁卢伟冰称内存涨价远未结束，手机价格接下来还会继续上涨，是这样吗？消费者该提前换机还是继续等待？](https://www.zhihu.com/question/2113273151622866400)
1. [如何看待丘成桐曾说：世界上所有的数学都是在微积分和线性代数上的变化?](https://www.zhihu.com/question/12149941829)
1. [为什么有些职场总把刻薄傲慢包装成「高审美、高标准」？职场「Mean 文化」是怎么形成的？](https://www.zhihu.com/question/2113299558621110800)
1. [为什么林黛玉总是偷听别人说话？](https://www.zhihu.com/question/2052493429947553000)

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
<!-- 最后更新时间 Wed Dec 09 2026 06:28:48 GMT+0800 (China Standard Time) -->

1. [不断开创文艺事业繁荣发展新局面](https://s.weibo.com//weibo?q=%23%E4%B8%8D%E6%96%AD%E5%BC%80%E5%88%9B%E6%96%87%E8%89%BA%E4%BA%8B%E4%B8%9A%E7%B9%81%E8%8D%A3%E5%8F%91%E5%B1%95%E6%96%B0%E5%B1%80%E9%9D%A2%23&Refer=new_time)
1. [梁杰财案15岁女嫌犯面带微笑出庭](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8815%E5%B2%81%E5%A5%B3%E5%AB%8C%E7%8A%AF%E9%9D%A2%E5%B8%A6%E5%BE%AE%E7%AC%91%E5%87%BA%E5%BA%AD%23&t=31&band_rank=1&Refer=top)
1. [谷爱凌称催发声是霸凌](https://s.weibo.com//weibo?q=%E8%B0%B7%E7%88%B1%E5%87%8C%E7%A7%B0%E5%82%AC%E5%8F%91%E5%A3%B0%E6%98%AF%E9%9C%B8%E5%87%8C&t=31&band_rank=2&Refer=top)
1. [中国外贸彰显制造业大国硬核实力](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%A4%96%E8%B4%B8%E5%BD%B0%E6%98%BE%E5%88%B6%E9%80%A0%E4%B8%9A%E5%A4%A7%E5%9B%BD%E7%A1%AC%E6%A0%B8%E5%AE%9E%E5%8A%9B%23&t=31&band_rank=3&Refer=top)
1. [音乐平台疯狂收费的代价](https://s.weibo.com//weibo?q=%23%E9%9F%B3%E4%B9%90%E5%B9%B3%E5%8F%B0%E7%96%AF%E7%8B%82%E6%94%B6%E8%B4%B9%E7%9A%84%E4%BB%A3%E4%BB%B7%23&t=31&band_rank=4&Refer=top)
1. [什么校规容不下孩子多吃一碗米饭](https://s.weibo.com//weibo?q=%23%E4%BB%80%E4%B9%88%E6%A0%A1%E8%A7%84%E5%AE%B9%E4%B8%8D%E4%B8%8B%E5%AD%A9%E5%AD%90%E5%A4%9A%E5%90%83%E4%B8%80%E7%A2%97%E7%B1%B3%E9%A5%AD%23&t=31&band_rank=5&Refer=top)
1. [萌马删微信这事被低估了](https://s.weibo.com//weibo?q=%E8%90%8C%E9%A9%AC%E5%88%A0%E5%BE%AE%E4%BF%A1%E8%BF%99%E4%BA%8B%E8%A2%AB%E4%BD%8E%E4%BC%B0%E4%BA%86&t=31&band_rank=6&Refer=top)
1. [多部门介入顺丰货到付款乱象](https://s.weibo.com//weibo?q=%23%E5%A4%9A%E9%83%A8%E9%97%A8%E4%BB%8B%E5%85%A5%E9%A1%BA%E4%B8%B0%E8%B4%A7%E5%88%B0%E4%BB%98%E6%AC%BE%E4%B9%B1%E8%B1%A1%23&t=31&band_rank=7&Refer=top)
1. [纽约又有2名亚裔遇袭](https://s.weibo.com//weibo?q=%23%E7%BA%BD%E7%BA%A6%E5%8F%88%E6%9C%892%E5%90%8D%E4%BA%9A%E8%A3%94%E9%81%87%E8%A2%AD%23&t=31&band_rank=8&Refer=top)
1. [中国女性在日被殴打画面曝光](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%A5%B3%E6%80%A7%E5%9C%A8%E6%97%A5%E8%A2%AB%E6%AE%B4%E6%89%93%E7%94%BB%E9%9D%A2%E6%9B%9D%E5%85%89%23&t=31&band_rank=9&Refer=top)
1. [颖儿付辛博女儿拉丁舞比赛第一名](https://s.weibo.com//weibo?q=%23%E9%A2%96%E5%84%BF%E4%BB%98%E8%BE%9B%E5%8D%9A%E5%A5%B3%E5%84%BF%E6%8B%89%E4%B8%81%E8%88%9E%E6%AF%94%E8%B5%9B%E7%AC%AC%E4%B8%80%E5%90%8D%23&t=31&band_rank=10&Refer=top)
1. [屋顶上的韩国人](https://s.weibo.com//weibo?q=%E5%B1%8B%E9%A1%B6%E4%B8%8A%E7%9A%84%E9%9F%A9%E5%9B%BD%E4%BA%BA&t=31&band_rank=11&Refer=top)
1. [梁杰财家属要求不要前去慰问](https://s.weibo.com//weibo?q=%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%AE%B6%E5%B1%9E%E8%A6%81%E6%B1%82%E4%B8%8D%E8%A6%81%E5%89%8D%E5%8E%BB%E6%85%B0%E9%97%AE&t=31&band_rank=12&Refer=top)
1. [王者荣耀羊年限定皮肤图透](https://s.weibo.com//weibo?q=%E7%8E%8B%E8%80%85%E8%8D%A3%E8%80%80%E7%BE%8A%E5%B9%B4%E9%99%90%E5%AE%9A%E7%9A%AE%E8%82%A4%E5%9B%BE%E9%80%8F&t=31&band_rank=13&Refer=top)
1. [陈熠把张本智和喊哑火](https://s.weibo.com//weibo?q=%E9%99%88%E7%86%A0%E6%8A%8A%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C%E5%96%8A%E5%93%91%E7%81%AB&t=31&band_rank=14&Refer=top)
1. [戚薇直接用手捂住李承铉嘴不让亲](https://s.weibo.com//weibo?q=%23%E6%88%9A%E8%96%87%E7%9B%B4%E6%8E%A5%E7%94%A8%E6%89%8B%E6%8D%82%E4%BD%8F%E6%9D%8E%E6%89%BF%E9%93%89%E5%98%B4%E4%B8%8D%E8%AE%A9%E4%BA%B2%23&t=31&band_rank=15&Refer=top)
1. [小罗伯特唐尼想尽快来中国](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E6%83%B3%E5%B0%BD%E5%BF%AB%E6%9D%A5%E4%B8%AD%E5%9B%BD%23&t=31&band_rank=16&Refer=top)
1. [小米正式任命原特斯拉高管孔艳双](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B3%E6%AD%A3%E5%BC%8F%E4%BB%BB%E5%91%BD%E5%8E%9F%E7%89%B9%E6%96%AF%E6%8B%89%E9%AB%98%E7%AE%A1%E5%AD%94%E8%89%B3%E5%8F%8C%23&t=31&band_rank=17&Refer=top)
1. [机票跌成地板价](https://s.weibo.com//weibo?q=%23%E6%9C%BA%E7%A5%A8%E8%B7%8C%E6%88%90%E5%9C%B0%E6%9D%BF%E4%BB%B7%23&t=31&band_rank=18&Refer=top)
1. [华大为梁杰财家人提出3项承诺](https://s.weibo.com//weibo?q=%23%E5%8D%8E%E5%A4%A7%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%AE%B6%E4%BA%BA%E6%8F%90%E5%87%BA3%E9%A1%B9%E6%89%BF%E8%AF%BA%23&t=31&band_rank=19&Refer=top)
1. [中国女子日本遇袭监控曝光](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E5%A5%B3%E5%AD%90%E6%97%A5%E6%9C%AC%E9%81%87%E8%A2%AD%E7%9B%91%E6%8E%A7%E6%9B%9D%E5%85%89%23&t=31&band_rank=20&Refer=top)
1. [九成美胜诉了](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E6%88%90%E7%BE%8E%E8%83%9C%E8%AF%89%E4%BA%86%23&t=31&band_rank=21&Refer=top)
1. [华裔店主掏枪闹事者秒冷静](https://s.weibo.com//weibo?q=%E5%8D%8E%E8%A3%94%E5%BA%97%E4%B8%BB%E6%8E%8F%E6%9E%AA%E9%97%B9%E4%BA%8B%E8%80%85%E7%A7%92%E5%86%B7%E9%9D%99&t=31&band_rank=22&Refer=top)
1. [地铁上黑人不断搭讪中学女孩](https://s.weibo.com//weibo?q=%E5%9C%B0%E9%93%81%E4%B8%8A%E9%BB%91%E4%BA%BA%E4%B8%8D%E6%96%AD%E6%90%AD%E8%AE%AA%E4%B8%AD%E5%AD%A6%E5%A5%B3%E5%AD%A9&t=31&band_rank=23&Refer=top)
1. [对方拒绝了你的恶意并回以真诚一击](https://s.weibo.com//weibo?q=%23%E5%AF%B9%E6%96%B9%E6%8B%92%E7%BB%9D%E4%BA%86%E4%BD%A0%E7%9A%84%E6%81%B6%E6%84%8F%E5%B9%B6%E5%9B%9E%E4%BB%A5%E7%9C%9F%E8%AF%9A%E4%B8%80%E5%87%BB%23&t=31&band_rank=24&Refer=top)
1. [众星悼念梁杰财](https://s.weibo.com//weibo?q=%23%E4%BC%97%E6%98%9F%E6%82%BC%E5%BF%B5%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=25&Refer=top)
1. [田栩宁工作室最新声明](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%A0%A9%E5%AE%81%E5%B7%A5%E4%BD%9C%E5%AE%A4%E6%9C%80%E6%96%B0%E5%A3%B0%E6%98%8E%23&t=31&band_rank=26&Refer=top)
1. [马化腾最担心的事情还是出现了](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%8C%96%E8%85%BE%E6%9C%80%E6%8B%85%E5%BF%83%E7%9A%84%E4%BA%8B%E6%83%85%E8%BF%98%E6%98%AF%E5%87%BA%E7%8E%B0%E4%BA%86%23&t=31&band_rank=27&Refer=top)
1. [女儿写作文劝妈妈别追星](https://s.weibo.com//weibo?q=%E5%A5%B3%E5%84%BF%E5%86%99%E4%BD%9C%E6%96%87%E5%8A%9D%E5%A6%88%E5%A6%88%E5%88%AB%E8%BF%BD%E6%98%9F&t=31&band_rank=28&Refer=top)
1. [梁杰财母亲现状](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%AF%8D%E4%BA%B2%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=29&Refer=top)
1. [苏翊鸣国际奥协最佳男运动员](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E7%BF%8A%E9%B8%A3%E5%9B%BD%E9%99%85%E5%A5%A5%E5%8D%8F%E6%9C%80%E4%BD%B3%E7%94%B7%E8%BF%90%E5%8A%A8%E5%91%98%23&t=31&band_rank=30&Refer=top)
1. [小罗伯特唐尼无视刘思慕韩网骂声一片](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E6%97%A0%E8%A7%86%E5%88%98%E6%80%9D%E6%85%95%E9%9F%A9%E7%BD%91%E9%AA%82%E5%A3%B0%E4%B8%80%E7%89%87%23&t=31&band_rank=31&Refer=top)
1. [村民看新闻才知梁杰财在美国很辛苦](https://s.weibo.com//weibo?q=%23%E6%9D%91%E6%B0%91%E7%9C%8B%E6%96%B0%E9%97%BB%E6%89%8D%E7%9F%A5%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%9C%A8%E7%BE%8E%E5%9B%BD%E5%BE%88%E8%BE%9B%E8%8B%A6%23&t=31&band_rank=32&Refer=top)
1. [田栩宁方称没收到九成美银行账户](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%A0%A9%E5%AE%81%E6%96%B9%E7%A7%B0%E6%B2%A1%E6%94%B6%E5%88%B0%E4%B9%9D%E6%88%90%E7%BE%8E%E9%93%B6%E8%A1%8C%E8%B4%A6%E6%88%B7%23&t=31&band_rank=33&Refer=top)
1. [看前任微博才知她不是不会爱](https://s.weibo.com//weibo?q=%E7%9C%8B%E5%89%8D%E4%BB%BB%E5%BE%AE%E5%8D%9A%E6%89%8D%E7%9F%A5%E5%A5%B9%E4%B8%8D%E6%98%AF%E4%B8%8D%E4%BC%9A%E7%88%B1&t=31&band_rank=34&Refer=top)
1. [刘亦菲 永远怀念Jacky](https://s.weibo.com//weibo?q=%E5%88%98%E4%BA%A6%E8%8F%B2%20%E6%B0%B8%E8%BF%9C%E6%80%80%E5%BF%B5Jacky&t=31&band_rank=35&Refer=top)
1. [白小纯6万会员534元退款](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF6%E4%B8%87%E4%BC%9A%E5%91%98534%E5%85%83%E9%80%80%E6%AC%BE%23&t=31&band_rank=36&Refer=top)
1. [字节跳动 抖音](https://s.weibo.com//weibo?q=%E5%AD%97%E8%8A%82%E8%B7%B3%E5%8A%A8%20%E6%8A%96%E9%9F%B3&t=31&band_rank=37&Refer=top)
1. [广东30岁小伙长期乱吃药双肾报废](https://s.weibo.com//weibo?q=%23%E5%B9%BF%E4%B8%9C30%E5%B2%81%E5%B0%8F%E4%BC%99%E9%95%BF%E6%9C%9F%E4%B9%B1%E5%90%83%E8%8D%AF%E5%8F%8C%E8%82%BE%E6%8A%A5%E5%BA%9F%23&t=31&band_rank=38&Refer=top)
1. [王一博耐力赛赛程](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E8%80%90%E5%8A%9B%E8%B5%9B%E8%B5%9B%E7%A8%8B%23&t=31&band_rank=39&Refer=top)
1. [曝安乾镐郑伊安恋情](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%AE%89%E4%B9%BE%E9%95%90%E9%83%91%E4%BC%8A%E5%AE%89%E6%81%8B%E6%83%85%23&t=31&band_rank=40&Refer=top)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=41&Refer=top)
1. [文韬妻子佳佳说刚得知怀孕时很崩溃](https://s.weibo.com//weibo?q=%E6%96%87%E9%9F%AC%E5%A6%BB%E5%AD%90%E4%BD%B3%E4%BD%B3%E8%AF%B4%E5%88%9A%E5%BE%97%E7%9F%A5%E6%80%80%E5%AD%95%E6%97%B6%E5%BE%88%E5%B4%A9%E6%BA%83&t=31&band_rank=42&Refer=top)
1. [谷爱凌称亚裔议题也是人类议题](https://s.weibo.com//weibo?q=%E8%B0%B7%E7%88%B1%E5%87%8C%E7%A7%B0%E4%BA%9A%E8%A3%94%E8%AE%AE%E9%A2%98%E4%B9%9F%E6%98%AF%E4%BA%BA%E7%B1%BB%E8%AE%AE%E9%A2%98&t=31&band_rank=43&Refer=top)
1. [信号](https://s.weibo.com//weibo?q=%E4%BF%A1%E5%8F%B7&t=31&band_rank=44&Refer=top)
1. [王曼昱被指缺勤](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%9B%BC%E6%98%B1%E8%A2%AB%E6%8C%87%E7%BC%BA%E5%8B%A4&t=31&band_rank=45&Refer=top)
1. [无畏一诺三角洲撞车](https://s.weibo.com//weibo?q=%23%E6%97%A0%E7%95%8F%E4%B8%80%E8%AF%BA%E4%B8%89%E8%A7%92%E6%B4%B2%E6%92%9E%E8%BD%A6%23&t=31&band_rank=46&Refer=top)
1. [钢铁侠演员疑似歧视亚裔](https://s.weibo.com//weibo?q=%23%E9%92%A2%E9%93%81%E4%BE%A0%E6%BC%94%E5%91%98%E7%96%91%E4%BC%BC%E6%AD%A7%E8%A7%86%E4%BA%9A%E8%A3%94%23&t=31&band_rank=47&Refer=top)
1. [李雪琴曝陈昊宇朋友圈误伤田曦薇](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E9%9B%AA%E7%90%B4%E6%9B%9D%E9%99%88%E6%98%8A%E5%AE%87%E6%9C%8B%E5%8F%8B%E5%9C%88%E8%AF%AF%E4%BC%A4%E7%94%B0%E6%9B%A6%E8%96%87%23&t=31&band_rank=48&Refer=top)
1. [辛芷蕾脱外套许光汉秒跟](https://s.weibo.com//weibo?q=%23%E8%BE%9B%E8%8A%B7%E8%95%BE%E8%84%B1%E5%A4%96%E5%A5%97%E8%AE%B8%E5%85%89%E6%B1%89%E7%A7%92%E8%B7%9F%23&t=31&band_rank=49&Refer=top)
1. [陈赫的贤合庄这么赚钱的吗](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E7%9A%84%E8%B4%A4%E5%90%88%E5%BA%84%E8%BF%99%E4%B9%88%E8%B5%9A%E9%92%B1%E7%9A%84%E5%90%97%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
