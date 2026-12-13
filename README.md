# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-13 10:58:05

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
<!-- 最后更新时间 Sun Dec 13 2026 18:14:21 GMT+0800 (China Standard Time) -->

1. [日本否认南京大屠杀就是新的犯罪](https://so.toutiao.com/search?keyword=日本否认南京大屠杀就是新的犯罪)
1. [特朗普：将在海湖庄园举行G20晚宴](https://so.toutiao.com/search?keyword=特朗普：将在海湖庄园举行G20晚宴)
1. [锚定合作初心笃行多边主义](https://so.toutiao.com/search?keyword=锚定合作初心笃行多边主义)
1. [安徽阜阳多所学校明天停课1天](https://so.toutiao.com/search?keyword=安徽阜阳多所学校明天停课1天)
1. [坐飞机带充电宝要求再升级](https://so.toutiao.com/search?keyword=坐飞机带充电宝要求再升级)
1. [木头姐再卖英伟达](https://so.toutiao.com/search?keyword=木头姐再卖英伟达)
1. [马库斯团队成员重回南京参加公祭仪式](https://so.toutiao.com/search?keyword=马库斯团队成员重回南京参加公祭仪式)
1. [俄萨尔马特导弹系统已投入战斗值班](https://so.toutiao.com/search?keyword=俄萨尔马特导弹系统已投入战斗值班)
1. [把握主动锐意进取做好明年经济工作](https://so.toutiao.com/search?keyword=把握主动锐意进取做好明年经济工作)
1. [今年国家公祭仪式没有幸存者到场](https://so.toutiao.com/search?keyword=今年国家公祭仪式没有幸存者到场)
1. [全麻一次记忆力退三年？真相来了](https://so.toutiao.com/search?keyword=全麻一次记忆力退三年？真相来了)
1. [奥迪A6L价格低至26万](https://so.toutiao.com/search?keyword=奥迪A6L价格低至26万)
1. [霍启刚致辞郭晶晶帮拿酒杯](https://so.toutiao.com/search?keyword=霍启刚致辞郭晶晶帮拿酒杯)
1. [珠海航展今日收官多款枪械震撼来袭](https://so.toutiao.com/search?keyword=珠海航展今日收官多款枪械震撼来袭)
1. [专家提醒这类人最好滴酒不沾](https://so.toutiao.com/search?keyword=专家提醒这类人最好滴酒不沾)
1. [中纪委回应一周打6虎](https://so.toutiao.com/search?keyword=中纪委回应一周打6虎)
1. [游客冒雪爬老君山冰美式越喝冰越多](https://so.toutiao.com/search?keyword=游客冒雪爬老君山冰美式越喝冰越多)
1. [台女子航展喊话：台湾人本就是中国人](https://so.toutiao.com/search?keyword=台女子航展喊话：台湾人本就是中国人)
1. [白岩松谈受贿22亿杨有林被执行死刑](https://so.toutiao.com/search?keyword=白岩松谈受贿22亿杨有林被执行死刑)
1. [南京市民沿城墙凭吊大屠杀遇难同胞](https://so.toutiao.com/search?keyword=南京市民沿城墙凭吊大屠杀遇难同胞)
1. [航拍塞尔维亚爆炸现场](https://so.toutiao.com/search?keyword=航拍塞尔维亚爆炸现场)
1. [顺风车司机猥亵女乘客被行拘6日](https://so.toutiao.com/search?keyword=顺风车司机猥亵女乘客被行拘6日)
1. [武汉：各区可根据天气情况灵活停课](https://so.toutiao.com/search?keyword=武汉：各区可根据天气情况灵活停课)
1. [青年带糖果祭奠南京大屠杀遇难同胞](https://so.toutiao.com/search?keyword=青年带糖果祭奠南京大屠杀遇难同胞)
1. [男子多次挖出文物不上报被刑拘](https://so.toutiao.com/search?keyword=男子多次挖出文物不上报被刑拘)
1. [GPT-6.3 Astra打造游戏演示细节惊人](https://so.toutiao.com/search?keyword=GPT-6.3%20Astra打造游戏演示细节惊人)
1. [“小徐”每年考六级出考场都痛哭流涕](https://so.toutiao.com/search?keyword=“小徐”每年考六级出考场都痛哭流涕)
1. [南京大屠杀幸存者侄孙：传承历史记忆](https://so.toutiao.com/search?keyword=南京大屠杀幸存者侄孙：传承历史记忆)
1. [一镜到底看珠海航展现场有多少人](https://so.toutiao.com/search?keyword=一镜到底看珠海航展现场有多少人)
1. [霍启山娜然婚礼照公布](https://so.toutiao.com/search?keyword=霍启山娜然婚礼照公布)
1. [九一八历史博物馆举行国家公祭日活动](https://so.toutiao.com/search?keyword=九一八历史博物馆举行国家公祭日活动)
1. [长城汽车在俄罗斯建厂能赚钱吗](https://so.toutiao.com/search?keyword=长城汽车在俄罗斯建厂能赚钱吗)
1. [美国想把中国汽车挡在外面15年](https://so.toutiao.com/search?keyword=美国想把中国汽车挡在外面15年)
1. [刘晓艳老师看完四六级翻译说回家吧](https://so.toutiao.com/search?keyword=刘晓艳老师看完四六级翻译说回家吧)
1. [专家：A股市场外围风险接近尾声](https://so.toutiao.com/search?keyword=专家：A股市场外围风险接近尾声)
1. [大马首相登上马东铁首发列车体验](https://so.toutiao.com/search?keyword=大马首相登上马东铁首发列车体验)
1. [张雪机车牵手美的释放何信号](https://so.toutiao.com/search?keyword=张雪机车牵手美的释放何信号)
1. [网友降温天直接“盖被”出门](https://so.toutiao.com/search?keyword=网友降温天直接“盖被”出门)
1. [安徽阜阳变更发布暴雪黄色预警](https://so.toutiao.com/search?keyword=安徽阜阳变更发布暴雪黄色预警)
1. [英国拟说服特朗普接受AI嵌入式评估](https://so.toutiao.com/search?keyword=英国拟说服特朗普接受AI嵌入式评估)
1. [塞尔维亚全国哀悼三天](https://so.toutiao.com/search?keyword=塞尔维亚全国哀悼三天)
1. [6人吃淡水鱼生确诊感染肝吸虫险丧命](https://so.toutiao.com/search?keyword=6人吃淡水鱼生确诊感染肝吸虫险丧命)
1. [湖南启动低温雨雪冰冻灾害四级响应](https://so.toutiao.com/search?keyword=湖南启动低温雨雪冰冻灾害四级响应)
1. [手机店老板为何不建议买新千元机](https://so.toutiao.com/search?keyword=手机店老板为何不建议买新千元机)
1. [山东梁山迎来降雪](https://so.toutiao.com/search?keyword=山东梁山迎来降雪)
1. [台青参加南京大屠杀死难者公祭仪式](https://so.toutiao.com/search?keyword=台青参加南京大屠杀死难者公祭仪式)
1. [孙颖莎挺进女单决赛](https://so.toutiao.com/search?keyword=孙颖莎挺进女单决赛)
1. [海军三艘舰艇结束航展任务离开珠海](https://so.toutiao.com/search?keyword=海军三艘舰艇结束航展任务离开珠海)
1. [冬季爱吃牛羊肉？这份提醒请查收](https://so.toutiao.com/search?keyword=冬季爱吃牛羊肉？这份提醒请查收)
1. [深圳举行国家公祭日悼念活动](https://so.toutiao.com/search?keyword=深圳举行国家公祭日悼念活动)
1. [重庆市委：坚决拥护党中央决定](https://so.toutiao.com/search?keyword=重庆市委：坚决拥护党中央决定)
1. [塞尔维亚爆炸致14名中国公民留院治疗](https://so.toutiao.com/search?keyword=塞尔维亚爆炸致14名中国公民留院治疗)
1. [培育和激发内需潜力，我们有底气](https://so.toutiao.com/search?keyword=培育和激发内需潜力，我们有底气)
1. [女副部卢小青被查](https://so.toutiao.com/search?keyword=女副部卢小青被查)
1. [女子赵公山徒步失联找到已无生命体征](https://so.toutiao.com/search?keyword=女子赵公山徒步失联找到已无生命体征)
1. [医生提醒天冷一定戴好帽子](https://so.toutiao.com/search?keyword=医生提醒天冷一定戴好帽子)
1. [中国电车渗透率破72%意味着什么](https://so.toutiao.com/search?keyword=中国电车渗透率破72%意味着什么)
1. [男子偷帮舍友报四六级临考才告知](https://so.toutiao.com/search?keyword=男子偷帮舍友报四六级临考才告知)
1. [人血白蛋白能增强免疫力？假的](https://so.toutiao.com/search?keyword=人血白蛋白能增强免疫力？假的)
1. [年轻人又把平价自助餐吃火了](https://so.toutiao.com/search?keyword=年轻人又把平价自助餐吃火了)
1. [巴基斯坦防长为何拿歼-35刺激印度](https://so.toutiao.com/search?keyword=巴基斯坦防长为何拿歼-35刺激印度)
1. [霍启山娜然大婚](https://so.toutiao.com/search?keyword=霍启山娜然大婚)
1. [1000至3000元的羽绒服为啥卡住了](https://so.toutiao.com/search?keyword=1000至3000元的羽绒服为啥卡住了)
1. [1.5亿个养老金账户为什么大多躺平了](https://so.toutiao.com/search?keyword=1.5亿个养老金账户为什么大多躺平了)
1. [朱玲玲现身霍启山婚礼](https://so.toutiao.com/search?keyword=朱玲玲现身霍启山婚礼)
1. [农村白事办席提前5天报备引质疑](https://so.toutiao.com/search?keyword=农村白事办席提前5天报备引质疑)
1. [全球股市集体跳水三大推手是谁](https://so.toutiao.com/search?keyword=全球股市集体跳水三大推手是谁)
1. [甘肃省博“马踏飞燕”将被国博借走](https://so.toutiao.com/search?keyword=甘肃省博“马踏飞燕”将被国博借走)
1. [“莎头”首夺WTT总决赛混双冠军](https://so.toutiao.com/search?keyword=“莎头”首夺WTT总决赛混双冠军)
1. [国家公祭日：以国之名悼念罹难同胞](https://so.toutiao.com/search?keyword=国家公祭日：以国之名悼念罹难同胞)
1. [以色列为何放话称不吞并加沙土地](https://so.toutiao.com/search?keyword=以色列为何放话称不吞并加沙土地)
1. [WTT香港总决赛国乒男单仅剩王楚钦](https://so.toutiao.com/search?keyword=WTT香港总决赛国乒男单仅剩王楚钦)
1. [辅助生殖进医保一年多生30万个娃](https://so.toutiao.com/search?keyword=辅助生殖进医保一年多生30万个娃)
1. [明年普通人的收入怎么增加](https://so.toutiao.com/search?keyword=明年普通人的收入怎么增加)
1. [20余名中企员工在塞军工厂爆炸中受伤](https://so.toutiao.com/search?keyword=20余名中企员工在塞军工厂爆炸中受伤)
1. [国家医保局：已追回医保基金312亿](https://so.toutiao.com/search?keyword=国家医保局：已追回医保基金312亿)
1. [国防科工局：坚决拥护党中央决定](https://so.toutiao.com/search?keyword=国防科工局：坚决拥护党中央决定)
1. [一群造飞机的05后演了1937年的南京](https://so.toutiao.com/search?keyword=一群造飞机的05后演了1937年的南京)
1. [王励勤为王楚钦孙颖莎颁奖](https://so.toutiao.com/search?keyword=王励勤为王楚钦孙颖莎颁奖)
1. [6毛钱1小时的网吧成“避风港”](https://so.toutiao.com/search?keyword=6毛钱1小时的网吧成“避风港”)
1. [菲副总统莎拉或无法出席弹劾案投票](https://so.toutiao.com/search?keyword=菲副总统莎拉或无法出席弹劾案投票)
1. [领克900L正式上市](https://so.toutiao.com/search?keyword=领克900L正式上市)
1. [控重减脂管不住嘴？试试这个吃饭顺序](https://so.toutiao.com/search?keyword=控重减脂管不住嘴？试试这个吃饭顺序)
1. [网友晒雪景鹅毛大雪具象化了](https://so.toutiao.com/search?keyword=网友晒雪景鹅毛大雪具象化了)
1. [中国军工为什么开始“卖体系”](https://so.toutiao.com/search?keyword=中国军工为什么开始“卖体系”)
1. [谷寿夫受审报纸原件陆续曝光](https://so.toutiao.com/search?keyword=谷寿夫受审报纸原件陆续曝光)
1. [江淮量子网已覆盖安徽16城](https://so.toutiao.com/search?keyword=江淮量子网已覆盖安徽16城)
1. [职工医保个人账户结余超1.5万亿](https://so.toutiao.com/search?keyword=职工医保个人账户结余超1.5万亿)
1. [高血压人群要警惕心脑血管风险](https://so.toutiao.com/search?keyword=高血压人群要警惕心脑血管风险)
1. [刘诗雯祝贺“莎头”夺冠](https://so.toutiao.com/search?keyword=刘诗雯祝贺“莎头”夺冠)
1. [中纪委国家监委连打两“虎”](https://so.toutiao.com/search?keyword=中纪委国家监委连打两“虎”)
1. [中国汽车出口首破千万意味着什么](https://so.toutiao.com/search?keyword=中国汽车出口首破千万意味着什么)
1. [美籍华人捐赠南京大屠杀史料二十载](https://so.toutiao.com/search?keyword=美籍华人捐赠南京大屠杀史料二十载)
1. [叶童段奕宏同框](https://so.toutiao.com/search?keyword=叶童段奕宏同框)
1. [中东变盘 石油美元会松动吗](https://so.toutiao.com/search?keyword=中东变盘%20石油美元会松动吗)
1. [沃勒回应收到特朗普邮件：读完就删了](https://so.toutiao.com/search?keyword=沃勒回应收到特朗普邮件：读完就删了)
1. [南京大屠杀登记在册幸存者仅剩19位](https://so.toutiao.com/search?keyword=南京大屠杀登记在册幸存者仅剩19位)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Sun Dec 13 2026 16:32:16 GMT+0800 (China Standard Time) -->

1. [英伟达芯片改售为租](https://www.zhihu.com/search?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE%E8%8A%AF%E7%89%87%E6%94%B9%E5%94%AE%E4%B8%BA%E7%A7%9F)
1. [网友喊话茶百道下架苹果糖](https://www.zhihu.com/search?q=%E7%BD%91%E5%8F%8B%E5%96%8A%E8%AF%9D%E8%8C%B6%E7%99%BE%E9%81%93%E4%B8%8B%E6%9E%B6%E8%8B%B9%E6%9E%9C%E7%B3%96)
1. [纽约游民杀害62岁华裔妇女](https://www.zhihu.com/search?q=%E7%BA%BD%E7%BA%A6%E6%B8%B8%E6%B0%91%E6%9D%80%E5%AE%B362%E5%B2%81%E5%8D%8E%E8%A3%94%E5%A6%87%E5%A5%B3)
1. [OpenAI发布GPT-6.3 Astra](https://www.zhihu.com/search?q=OpenAI%E5%8F%91%E5%B8%83GPT-6.3%20Astra)
1. [王楚钦不敌雨果无缘决赛](https://www.zhihu.com/search?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E4%B8%8D%E6%95%8C%E9%9B%A8%E6%9E%9C%E6%97%A0%E7%BC%98%E5%86%B3%E8%B5%9B)
1. [狂徒末路剧组伪造文件违规调用警力](https://www.zhihu.com/search?q=%E7%8B%82%E5%BE%92%E6%9C%AB%E8%B7%AF%E5%89%A7%E7%BB%84%E4%BC%AA%E9%80%A0%E6%96%87%E4%BB%B6%E8%BF%9D%E8%A7%84%E8%B0%83%E7%94%A8%E8%AD%A6%E5%8A%9B)
1. [民航局拟禁止飞机上使用充电宝](https://www.zhihu.com/search?q=%E6%B0%91%E8%88%AA%E5%B1%80%E6%8B%9F%E7%A6%81%E6%AD%A2%E9%A3%9E%E6%9C%BA%E4%B8%8A%E4%BD%BF%E7%94%A8%E5%85%85%E7%94%B5%E5%AE%9D)
1. [OpenAI连发12篇重大数学猜想研究手稿](https://www.zhihu.com/search?q=OpenAI%E8%BF%9E%E5%8F%9112%E7%AF%87%E9%87%8D%E5%A4%A7%E6%95%B0%E5%AD%A6%E7%8C%9C%E6%83%B3%E7%A0%94%E7%A9%B6%E6%89%8B%E7%A8%BF)
1. [冯骥称GPT6.3强到惨绝人寰](https://www.zhihu.com/search?q=%E5%86%AF%E9%AA%A5%E7%A7%B0GPT6.3%E5%BC%BA%E5%88%B0%E6%83%A8%E7%BB%9D%E4%BA%BA%E5%AF%B0)
1. [塞尔维亚爆炸已超1000人受伤](https://www.zhihu.com/search?q=%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E7%88%86%E7%82%B8%E5%B7%B2%E8%B6%851000%E4%BA%BA%E5%8F%97%E4%BC%A4)
1. [曝OpenAI解散数学团队](https://www.zhihu.com/search?q=%E6%9B%9DOpenAI%E8%A7%A3%E6%95%A3%E6%95%B0%E5%AD%A6%E5%9B%A2%E9%98%9F)
1. [霍启山娜然大婚](https://www.zhihu.com/search?q=%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A4%A7%E5%A9%9A)
1. [波司登旗舰店撤掉谷爱凌封面](https://www.zhihu.com/search?q=%E6%B3%A2%E5%8F%B8%E7%99%BB%E6%97%97%E8%88%B0%E5%BA%97%E6%92%A4%E6%8E%89%E8%B0%B7%E7%88%B1%E5%87%8C%E5%B0%81%E9%9D%A2)
1. [腾讯音乐被曝流失6400万月活](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E8%A2%AB%E6%9B%9D%E6%B5%81%E5%A4%B16400%E4%B8%87%E6%9C%88%E6%B4%BB)
1. [中央决定明年继续提高养老金](https://www.zhihu.com/search?q=%E4%B8%AD%E5%A4%AE%E5%86%B3%E5%AE%9A%E6%98%8E%E5%B9%B4%E7%BB%A7%E7%BB%AD%E6%8F%90%E9%AB%98%E5%85%BB%E8%80%81%E9%87%91)
1. [国家电网通报招考撞题事件](https://www.zhihu.com/search?q=%E5%9B%BD%E5%AE%B6%E7%94%B5%E7%BD%91%E9%80%9A%E6%8A%A5%E6%8B%9B%E8%80%83%E6%92%9E%E9%A2%98%E4%BA%8B%E4%BB%B6)
1. [高校通报师生互扇巴掌](https://www.zhihu.com/search?q=%E9%AB%98%E6%A0%A1%E9%80%9A%E6%8A%A5%E5%B8%88%E7%94%9F%E4%BA%92%E6%89%87%E5%B7%B4%E6%8E%8C)
1. [坐飞机带充电宝要求再升级](https://www.zhihu.com/search?q=%E5%9D%90%E9%A3%9E%E6%9C%BA%E5%B8%A6%E5%85%85%E7%94%B5%E5%AE%9D%E8%A6%81%E6%B1%82%E5%86%8D%E5%8D%87%E7%BA%A7)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Sun Dec 13 2026 10:58:05 GMT+0800 (China Standard Time) -->

1. [匡威等帆布鞋头部品牌营收暴跌，为什么曾经人手一双的帆布鞋不香了？](https://www.zhihu.com/question/2104983362112902700)
1. [民航局公开征求意见，拟禁止在飞机上使用充电宝，如何看待这项调整？安全和出行便利该如何平衡？](https://www.zhihu.com/question/2114768718823680000)
1. [为什么东北的女性对穿貂儿如此的执着，有个貂儿对东北女人到底意味着什么？](https://www.zhihu.com/question/22600905)
1. [塞尔维亚军工厂爆炸致超1000人受伤，武契奇称爆炸事件存疑，给国防工业造成沉重打击，哪些信息值得关注？](https://www.zhihu.com/question/2115113467040617200)
1. [如何看待华为昇腾UBL128与某竞品（疑似为英伟达NVL72）的推理效率差距？](https://www.zhihu.com/question/2111198110630295300)
1. [南京大屠杀惨案 89 周年，12 月 13 日是国家公祭日，我们该如何铭记这段历史？](https://www.zhihu.com/question/2115360759978972200)
1. [徐庶的能力到底如何，他为什么不回刘备身边？](https://www.zhihu.com/question/2093648436944019700)
1. [浙江一大学教师要求签到造假学生凭器官捐献登记截图恢复考试资格，校方称系个人不当行为，如何看待此事？](https://www.zhihu.com/question/2114824509643671300)
1. [AI影视能快速产出低成本短剧，长期来看，是拉低观众审美，还是给小众创作者更低门槛的创作机会？](https://www.zhihu.com/question/2104229786180645600)
1. [母猪产后突发胀气，兽医扎针点火针孔喷出火焰，为什么这样处置？有哪些科学依据？](https://www.zhihu.com/question/2035690099396933000)
1. [如何评价OpenAI刚刚发布证明拓展黎曼、ABC、Schanuel 猜想，以及算术张量几何新分支？](https://www.zhihu.com/question/2115273409206695000)
1. [Anthropic CEO 达里奥称「黄仁勋、扎克伯格不懂 AI」，他们背后的核心分歧是什么？](https://www.zhihu.com/question/2114682158409447400)
1. [如何看待一韩国用户因与 Claude 对话时扬言炸Anthropic总部，被FBI 通知韩国警方出动？](https://www.zhihu.com/question/2111778680821358800)
1. [霍启山与娜然在香港举行婚礼，婚宴以私人方式举行，为何如此低调？如何看待这样的婚礼安排？](https://www.zhihu.com/question/2115112120237024000)
1. [其实冷冻也可以杀菌为什么大家都在喝高温杀菌的水，很少有人喝冷冻杀菌的水？](https://www.zhihu.com/question/2086966898676315000)
1. [网上有不少人把 Levent 捧到了和高斯、黎曼等顶级数学家一样的历史地位，如何看待这类观点？](https://www.zhihu.com/question/2114486756842250800)
1. [金山软件公告雷军与求伯君终止投票同意协议，此举对公司治理有哪些实际影响？](https://www.zhihu.com/question/2112238324408640300)
1. [野猪群和狼群交战时，小猪为什么不躲起来，反而会跟随大猪冲锋？](https://www.zhihu.com/question/2104594693237498000)
1. [如何看待2026最新自然指数排名，吉林大学位列全球第15？这个榜单的含金量到底如何？](https://www.zhihu.com/question/2111835158487879700)
1. [国际油价跳水，单日跌超 7%，受哪些因素影响？哪些信息值得关注？](https://www.zhihu.com/question/2114861969903769300)
1. [如何评价华为Mate X8首销三天激活破10万？](https://www.zhihu.com/question/2114790311478280700)
1. [英伟达复产 RTX3070Ti 显卡仅限中国大陆销售，该卡值得消费者入手吗？](https://www.zhihu.com/question/2114406861415903700)
1. [人类有可能将火星改造成宜居星球吗？](https://www.zhihu.com/question/2069995653346997800)
1. [消费者称小米SU7智驾实线变道撞车，且碰撞前无任何接管提醒，门店称已上报厂家，哪些信息值得关注？](https://www.zhihu.com/question/2115028028497715700)
1. [比亚迪在德国黑五把部分车型降价近 40%，靠低价能抢下欧洲最大汽车市场吗？](https://www.zhihu.com/question/2110830220714496500)
1. [人到中年，最好的锻炼是什么？](https://www.zhihu.com/question/2113510029441634800)
1. [有什么清淡小菜的做法？](https://www.zhihu.com/question/9363123366)
1. [各地街头苹果糖悄然走红，改良传统糖葫芦痛点且适合拍照出片，你觉得这种网红甜品能火多久？](https://www.zhihu.com/question/2113215075091858000)
1. [打人不打脸，拳击为什么就喜欢打脸呢？](https://www.zhihu.com/question/2078577389785896000)
1. [人真的一辈子都注定平凡吗？](https://www.zhihu.com/question/1888160267084476700)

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
<!-- 最后更新时间 Sun Dec 13 2026 14:54:45 GMT+0800 (China Standard Time) -->

1. [习近平离京赴迈阿密](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E7%A6%BB%E4%BA%AC%E8%B5%B4%E8%BF%88%E9%98%BF%E5%AF%86%23&Refer=new_time)
1. [王楚钦3比4雨果](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A63%E6%AF%944%E9%9B%A8%E6%9E%9C%23&t=31&band_rank=1&Refer=top)
1. [国家公祭日南京地铁有1站只过不停](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E5%AE%B6%E5%85%AC%E7%A5%AD%E6%97%A5%E5%8D%97%E4%BA%AC%E5%9C%B0%E9%93%81%E6%9C%891%E7%AB%99%E5%8F%AA%E8%BF%87%E4%B8%8D%E5%81%9C%23&t=31&band_rank=2&Refer=top)
1. [9图了解G20知识点](https://s.weibo.com//weibo?q=%239%E5%9B%BE%E4%BA%86%E8%A7%A3G20%E7%9F%A5%E8%AF%86%E7%82%B9%23&t=31&band_rank=3&Refer=top)
1. [现在就出发5](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915&t=31&band_rank=4&Refer=top)
1. [A股调整明起实施](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E8%B0%83%E6%95%B4%E6%98%8E%E8%B5%B7%E5%AE%9E%E6%96%BD%23&t=31&band_rank=5&Refer=top)
1. [马踏飞燕被国博借走甘博将展出复制品](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E8%B8%8F%E9%A3%9E%E7%87%95%E8%A2%AB%E5%9B%BD%E5%8D%9A%E5%80%9F%E8%B5%B0%E7%94%98%E5%8D%9A%E5%B0%86%E5%B1%95%E5%87%BA%E5%A4%8D%E5%88%B6%E5%93%81%23&t=31&band_rank=6&Refer=top)
1. [理发师回应男子35元剪发付了1035元](https://s.weibo.com//weibo?q=%23%E7%90%86%E5%8F%91%E5%B8%88%E5%9B%9E%E5%BA%94%E7%94%B7%E5%AD%9035%E5%85%83%E5%89%AA%E5%8F%91%E4%BB%98%E4%BA%861035%E5%85%83%23&t=31&band_rank=7&Refer=top)
1. [丈夫边家暴边出轨妻子发声](https://s.weibo.com//weibo?q=%23%E4%B8%88%E5%A4%AB%E8%BE%B9%E5%AE%B6%E6%9A%B4%E8%BE%B9%E5%87%BA%E8%BD%A8%E5%A6%BB%E5%AD%90%E5%8F%91%E5%A3%B0%23&t=31&band_rank=8&Refer=top)
1. [现在就出发4](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914&t=31&band_rank=9&Refer=top)
1. [王艺迪4比1张本美和](https://s.weibo.com//weibo?q=%E7%8E%8B%E8%89%BA%E8%BF%AA4%E6%AF%941%E5%BC%A0%E6%9C%AC%E7%BE%8E%E5%92%8C&t=31&band_rank=10&Refer=top)
1. [现在就出发5 金晨王楚然](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915%20%E9%87%91%E6%99%A8%E7%8E%8B%E6%A5%9A%E7%84%B6&t=31&band_rank=11&Refer=top)
1. [霍启山娜然接吻霍启刚郭晶晶表情](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E6%8E%A5%E5%90%BB%E9%9C%8D%E5%90%AF%E5%88%9A%E9%83%AD%E6%99%B6%E6%99%B6%E8%A1%A8%E6%83%85%23&t=31&band_rank=12&Refer=top)
1. [何超琼是许晋亨的前妻](https://s.weibo.com//weibo?q=%23%E4%BD%95%E8%B6%85%E7%90%BC%E6%98%AF%E8%AE%B8%E6%99%8B%E4%BA%A8%E7%9A%84%E5%89%8D%E5%A6%BB%23&t=31&band_rank=13&Refer=top)
1. [小罗伯特唐尼第一个拥抱刘思慕](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E7%AC%AC%E4%B8%80%E4%B8%AA%E6%8B%A5%E6%8A%B1%E5%88%98%E6%80%9D%E6%85%95%23&t=31&band_rank=14&Refer=top)
1. [邓亚萍回应孙颖莎4比1蒯曼](https://s.weibo.com//weibo?q=%23%E9%82%93%E4%BA%9A%E8%90%8D%E5%9B%9E%E5%BA%94%E5%AD%99%E9%A2%96%E8%8E%8E4%E6%AF%941%E8%92%AF%E6%9B%BC%23&t=31&band_rank=15&Refer=top)
1. [刘奕君质疑身份被盗用](https://s.weibo.com//weibo?q=%E5%88%98%E5%A5%95%E5%90%9B%E8%B4%A8%E7%96%91%E8%BA%AB%E4%BB%BD%E8%A2%AB%E7%9B%97%E7%94%A8&t=31&band_rank=16&Refer=top)
1. [王楚钦无缘WTT决赛](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%97%A0%E7%BC%98WTT%E5%86%B3%E8%B5%9B%23&t=31&band_rank=17&Refer=top)
1. [刘晓燕回应被四六级翻译气晕了](https://s.weibo.com//weibo?q=%23%E5%88%98%E6%99%93%E7%87%95%E5%9B%9E%E5%BA%94%E8%A2%AB%E5%9B%9B%E5%85%AD%E7%BA%A7%E7%BF%BB%E8%AF%91%E6%B0%94%E6%99%95%E4%BA%86%23&t=31&band_rank=18&Refer=top)
1. [星光大赏](https://s.weibo.com//weibo?q=%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F&t=31&band_rank=19&Refer=top)
1. [马斯克给前女友抚养费锐减至2万美元](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E6%96%AF%E5%85%8B%E7%BB%99%E5%89%8D%E5%A5%B3%E5%8F%8B%E6%8A%9A%E5%85%BB%E8%B4%B9%E9%94%90%E5%87%8F%E8%87%B32%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=20&Refer=top)
1. [霍启山娜然新婚伴手礼](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E6%96%B0%E5%A9%9A%E4%BC%B4%E6%89%8B%E7%A4%BC%23&t=31&band_rank=21&Refer=top)
1. [南京大屠杀](https://s.weibo.com//weibo?q=%E5%8D%97%E4%BA%AC%E5%A4%A7%E5%B1%A0%E6%9D%80&t=31&band_rank=22&Refer=top)
1. [曝芒果新综艺友且仅友](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%8A%92%E6%9E%9C%E6%96%B0%E7%BB%BC%E8%89%BA%E5%8F%8B%E4%B8%94%E4%BB%85%E5%8F%8B%23&t=31&band_rank=23&Refer=top)
1. [女主是真人男主是AI](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E4%B8%BB%E6%98%AF%E7%9C%9F%E4%BA%BA%E7%94%B7%E4%B8%BB%E6%98%AFAI%23&t=31&band_rank=24&Refer=top)
1. [肠道最喜欢的水果](https://s.weibo.com//weibo?q=%23%E8%82%A0%E9%81%93%E6%9C%80%E5%96%9C%E6%AC%A2%E7%9A%84%E6%B0%B4%E6%9E%9C%23&t=31&band_rank=25&Refer=top)
1. [曝朱旺旺分手了](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9C%B1%E6%97%BA%E6%97%BA%E5%88%86%E6%89%8B%E4%BA%86%23&t=31&band_rank=26&Refer=top)
1. [王安宇好细腻的文笔](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AE%89%E5%AE%87%E5%A5%BD%E7%BB%86%E8%85%BB%E7%9A%84%E6%96%87%E7%AC%94%23&t=31&band_rank=27&Refer=top)
1. [许飞 厉娜](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%20%E5%8E%89%E5%A8%9C&t=31&band_rank=28&Refer=top)
1. [塞尔维亚军工厂爆炸或存蓄意破坏可能](https://s.weibo.com//weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E5%86%9B%E5%B7%A5%E5%8E%82%E7%88%86%E7%82%B8%E6%88%96%E5%AD%98%E8%93%84%E6%84%8F%E7%A0%B4%E5%9D%8F%E5%8F%AF%E8%83%BD%23&t=31&band_rank=29&Refer=top)
1. [孙颖莎一秒逗笑观众](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E4%B8%80%E7%A7%92%E9%80%97%E7%AC%91%E8%A7%82%E4%BC%97%23&t=31&band_rank=30&Refer=top)
1. [Lisa泳池合照被传泡温泉](https://s.weibo.com//weibo?q=Lisa%E6%B3%B3%E6%B1%A0%E5%90%88%E7%85%A7%E8%A2%AB%E4%BC%A0%E6%B3%A1%E6%B8%A9%E6%B3%89&t=31&band_rank=31&Refer=top)
1. [青稚杂志](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E6%9D%82%E5%BF%97&t=31&band_rank=32&Refer=top)
1. [王楚钦发球29.17度合规](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%8F%91%E7%90%8329.17%E5%BA%A6%E5%90%88%E8%A7%84&t=31&band_rank=33&Refer=top)
1. [全球记录最长寿老人离世享年117岁](https://s.weibo.com//weibo?q=%23%E5%85%A8%E7%90%83%E8%AE%B0%E5%BD%95%E6%9C%80%E9%95%BF%E5%AF%BF%E8%80%81%E4%BA%BA%E7%A6%BB%E4%B8%96%E4%BA%AB%E5%B9%B4117%E5%B2%81%23&t=31&band_rank=34&Refer=top)
1. [郭晶晶上楼梯时甚至还跑了起来](https://s.weibo.com//weibo?q=%23%E9%83%AD%E6%99%B6%E6%99%B6%E4%B8%8A%E6%A5%BC%E6%A2%AF%E6%97%B6%E7%94%9A%E8%87%B3%E8%BF%98%E8%B7%91%E4%BA%86%E8%B5%B7%E6%9D%A5%23&t=31&band_rank=35&Refer=top)
1. [王楚钦鹰眼挑战失败](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%B9%B0%E7%9C%BC%E6%8C%91%E6%88%98%E5%A4%B1%E8%B4%A5&t=31&band_rank=36&Refer=top)
1. [王嘉尔近些年身体状态](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E8%BF%91%E4%BA%9B%E5%B9%B4%E8%BA%AB%E4%BD%93%E7%8A%B6%E6%80%81%23&t=31&band_rank=37&Refer=top)
1. [孙恩盛 贝儿](https://s.weibo.com//weibo?q=%E5%AD%99%E6%81%A9%E7%9B%9B%20%E8%B4%9D%E5%84%BF&t=31&band_rank=38&Refer=top)
1. [被家暴13年女子丈夫人前人后两张皮](https://s.weibo.com//weibo?q=%23%E8%A2%AB%E5%AE%B6%E6%9A%B413%E5%B9%B4%E5%A5%B3%E5%AD%90%E4%B8%88%E5%A4%AB%E4%BA%BA%E5%89%8D%E4%BA%BA%E5%90%8E%E4%B8%A4%E5%BC%A0%E7%9A%AE%23&t=31&band_rank=39&Refer=top)
1. [王一博套圈超车](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%B8%80%E5%8D%9A%E5%A5%97%E5%9C%88%E8%B6%85%E8%BD%A6%23&t=31&band_rank=40&Refer=top)
1. [港圈顶级修罗场](https://s.weibo.com//weibo?q=%23%E6%B8%AF%E5%9C%88%E9%A1%B6%E7%BA%A7%E4%BF%AE%E7%BD%97%E5%9C%BA%23&t=31&band_rank=41&Refer=top)
1. [居然在一只羊驼身上看到了高贵气质](https://s.weibo.com//weibo?q=%23%E5%B1%85%E7%84%B6%E5%9C%A8%E4%B8%80%E5%8F%AA%E7%BE%8A%E9%A9%BC%E8%BA%AB%E4%B8%8A%E7%9C%8B%E5%88%B0%E4%BA%86%E9%AB%98%E8%B4%B5%E6%B0%94%E8%B4%A8%23&t=31&band_rank=42&Refer=top)
1. [这样早睡伤害不比熬夜少](https://s.weibo.com//weibo?q=%23%E8%BF%99%E6%A0%B7%E6%97%A9%E7%9D%A1%E4%BC%A4%E5%AE%B3%E4%B8%8D%E6%AF%94%E7%86%AC%E5%A4%9C%E5%B0%91%23&t=31&band_rank=43&Refer=top)
1. [网友调侃霍启山像嫁进豪门](https://s.weibo.com//weibo?q=%23%E7%BD%91%E5%8F%8B%E8%B0%83%E4%BE%83%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%83%8F%E5%AB%81%E8%BF%9B%E8%B1%AA%E9%97%A8%23&t=31&band_rank=44&Refer=top)
1. [王嘉尔留医观察](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E7%95%99%E5%8C%BB%E8%A7%82%E5%AF%9F%23&t=31&band_rank=45&Refer=top)
1. [霍启刚合影提醒郭晶晶挽自己的手](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%88%9A%E5%90%88%E5%BD%B1%E6%8F%90%E9%86%92%E9%83%AD%E6%99%B6%E6%99%B6%E6%8C%BD%E8%87%AA%E5%B7%B1%E7%9A%84%E6%89%8B%23&t=31&band_rank=46&Refer=top)
1. [孙颖莎鹰眼挑战成功](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E9%B9%B0%E7%9C%BC%E6%8C%91%E6%88%98%E6%88%90%E5%8A%9F&t=31&band_rank=47&Refer=top)
1. [今年国家公祭仪式没有幸存者到场](https://s.weibo.com//weibo?q=%23%E4%BB%8A%E5%B9%B4%E5%9B%BD%E5%AE%B6%E5%85%AC%E7%A5%AD%E4%BB%AA%E5%BC%8F%E6%B2%A1%E6%9C%89%E5%B9%B8%E5%AD%98%E8%80%85%E5%88%B0%E5%9C%BA%23&t=31&band_rank=48&Refer=top)
1. [亲爱的热爱的豆瓣6.7分](https://s.weibo.com//weibo?q=%23%E4%BA%B2%E7%88%B1%E7%9A%84%E7%83%AD%E7%88%B1%E7%9A%84%E8%B1%86%E7%93%A36.7%E5%88%86%23&t=31&band_rank=49&Refer=top)
1. [数码闲聊站称小米18补货中](https://s.weibo.com//weibo?q=%23%E6%95%B0%E7%A0%81%E9%97%B2%E8%81%8A%E7%AB%99%E7%A7%B0%E5%B0%8F%E7%B1%B318%E8%A1%A5%E8%B4%A7%E4%B8%AD%23&t=31&band_rank=50&Refer=top)
1. [大家都好世界才能更美好](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E5%AE%B6%E9%83%BD%E5%A5%BD%E4%B8%96%E7%95%8C%E6%89%8D%E8%83%BD%E6%9B%B4%E7%BE%8E%E5%A5%BD%23&Refer=new_time)
1. [花两万买衣服后悔多年突然和解了](https://s.weibo.com//weibo?q=%E8%8A%B1%E4%B8%A4%E4%B8%87%E4%B9%B0%E8%A1%A3%E6%9C%8D%E5%90%8E%E6%82%94%E5%A4%9A%E5%B9%B4%E7%AA%81%E7%84%B6%E5%92%8C%E8%A7%A3%E4%BA%86&t=31&band_rank=1&Refer=top)
1. [坐飞机带充电宝要求再升级](https://s.weibo.com//weibo?q=%23%E5%9D%90%E9%A3%9E%E6%9C%BA%E5%B8%A6%E5%85%85%E7%94%B5%E5%AE%9D%E8%A6%81%E6%B1%82%E5%86%8D%E5%8D%87%E7%BA%A7%23&t=31&band_rank=2&Refer=top)
1. [粮食产量连续3年1.4万亿斤以上](https://s.weibo.com//weibo?q=%23%E7%B2%AE%E9%A3%9F%E4%BA%A7%E9%87%8F%E8%BF%9E%E7%BB%AD3%E5%B9%B41.4%E4%B8%87%E4%BA%BF%E6%96%A4%E4%BB%A5%E4%B8%8A%23&t=31&band_rank=3&Refer=top)
1. [王嘉尔演唱会取消](https://s.weibo.com//weibo?q=%E7%8E%8B%E5%98%89%E5%B0%94%E6%BC%94%E5%94%B1%E4%BC%9A%E5%8F%96%E6%B6%88&t=31&band_rank=4&Refer=top)
1. [深圳野猪闯入肯德基被击毙](https://s.weibo.com//weibo?q=%E6%B7%B1%E5%9C%B3%E9%87%8E%E7%8C%AA%E9%97%AF%E5%85%A5%E8%82%AF%E5%BE%B7%E5%9F%BA%E8%A2%AB%E5%87%BB%E6%AF%99&t=31&band_rank=5&Refer=top)
1. [霍启山娜然接吻霍启刚郭晶晶表情](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E6%8E%A5%E5%90%BB%E9%9C%8D%E5%90%AF%E5%88%9A%E9%83%AD%E6%99%B6%E6%99%B6%E8%A1%A8%E6%83%85%23&t=31&band_rank=6&Refer=top)
1. [小英线下完全认不出来了](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E8%8B%B1%E7%BA%BF%E4%B8%8B%E5%AE%8C%E5%85%A8%E8%AE%A4%E4%B8%8D%E5%87%BA%E6%9D%A5%E4%BA%86%23&t=31&band_rank=7&Refer=top)
1. [发现大家入冬后的保暖思路好清晰](https://s.weibo.com//weibo?q=%E5%8F%91%E7%8E%B0%E5%A4%A7%E5%AE%B6%E5%85%A5%E5%86%AC%E5%90%8E%E7%9A%84%E4%BF%9D%E6%9A%96%E6%80%9D%E8%B7%AF%E5%A5%BD%E6%B8%85%E6%99%B0&t=31&band_rank=8&Refer=top)
1. [十年真爆剧没有现偶](https://s.weibo.com//weibo?q=%23%E5%8D%81%E5%B9%B4%E7%9C%9F%E7%88%86%E5%89%A7%E6%B2%A1%E6%9C%89%E7%8E%B0%E5%81%B6%23&t=31&band_rank=9&Refer=top)
1. [霍家三个不同国籍的儿媳同框](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%AE%B6%E4%B8%89%E4%B8%AA%E4%B8%8D%E5%90%8C%E5%9B%BD%E7%B1%8D%E7%9A%84%E5%84%BF%E5%AA%B3%E5%90%8C%E6%A1%86%23&t=31&band_rank=10&Refer=top)
1. [霍启山娜然给霍启刚郭晶晶敬茶](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E7%BB%99%E9%9C%8D%E5%90%AF%E5%88%9A%E9%83%AD%E6%99%B6%E6%99%B6%E6%95%AC%E8%8C%B6%23&t=31&band_rank=11&Refer=top)
1. [何超琼陪着霍家站在酒店门口迎接宾客](https://s.weibo.com//weibo?q=%23%E4%BD%95%E8%B6%85%E7%90%BC%E9%99%AA%E7%9D%80%E9%9C%8D%E5%AE%B6%E7%AB%99%E5%9C%A8%E9%85%92%E5%BA%97%E9%97%A8%E5%8F%A3%E8%BF%8E%E6%8E%A5%E5%AE%BE%E5%AE%A2%23&t=31&band_rank=12&Refer=top)
1. [充电宝 新国标](https://s.weibo.com//weibo?q=%E5%85%85%E7%94%B5%E5%AE%9D%20%E6%96%B0%E5%9B%BD%E6%A0%87&t=31&band_rank=13&Refer=top)
1. [王子璇吃瓜吃懵了](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%90%83%E7%93%9C%E5%90%83%E6%87%B5%E4%BA%86%23&t=31&band_rank=14&Refer=top)
1. [王嘉尔团队鞠躬道歉](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E5%9B%A2%E9%98%9F%E9%9E%A0%E8%BA%AC%E9%81%93%E6%AD%89%23&t=31&band_rank=15&Refer=top)
1. [王楚钦孙颖莎颁奖笑料不断](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%AD%99%E9%A2%96%E8%8E%8E%E9%A2%81%E5%A5%96%E7%AC%91%E6%96%99%E4%B8%8D%E6%96%AD%23&t=31&band_rank=16&Refer=top)
1. [霍启仁老婆腹部隆起疑怀孕](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E4%BB%81%E8%80%81%E5%A9%86%E8%85%B9%E9%83%A8%E9%9A%86%E8%B5%B7%E7%96%91%E6%80%80%E5%AD%95%23&t=31&band_rank=17&Refer=top)
1. [六级答案](https://s.weibo.com//weibo?q=%E5%85%AD%E7%BA%A7%E7%AD%94%E6%A1%88&t=31&band_rank=18&Refer=top)
1. [塞尔维亚爆炸已超1000人受伤](https://s.weibo.com//weibo?q=%23%E5%A1%9E%E5%B0%94%E7%BB%B4%E4%BA%9A%E7%88%86%E7%82%B8%E5%B7%B2%E8%B6%851000%E4%BA%BA%E5%8F%97%E4%BC%A4%23&t=31&band_rank=19&Refer=top)
1. [互扇事件教师对学校公布其姓名不适](https://s.weibo.com//weibo?q=%23%E4%BA%92%E6%89%87%E4%BA%8B%E4%BB%B6%E6%95%99%E5%B8%88%E5%AF%B9%E5%AD%A6%E6%A0%A1%E5%85%AC%E5%B8%83%E5%85%B6%E5%A7%93%E5%90%8D%E4%B8%8D%E9%80%82%23&t=31&band_rank=20&Refer=top)
1. [是谁在为病猪上桌开绿灯](https://s.weibo.com//weibo?q=%23%E6%98%AF%E8%B0%81%E5%9C%A8%E4%B8%BA%E7%97%85%E7%8C%AA%E4%B8%8A%E6%A1%8C%E5%BC%80%E7%BB%BF%E7%81%AF%23&t=31&band_rank=21&Refer=top)
1. [田曦薇最被低估的一部剧](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9C%80%E8%A2%AB%E4%BD%8E%E4%BC%B0%E7%9A%84%E4%B8%80%E9%83%A8%E5%89%A7%23&t=31&band_rank=22&Refer=top)
1. [虞书欣云初令9744险胜云之羽](https://s.weibo.com//weibo?q=%E8%99%9E%E4%B9%A6%E6%AC%A3%E4%BA%91%E5%88%9D%E4%BB%A49744%E9%99%A9%E8%83%9C%E4%BA%91%E4%B9%8B%E7%BE%BD&t=31&band_rank=23&Refer=top)
1. [别再被23点入睡骗了](https://s.weibo.com//weibo?q=%23%E5%88%AB%E5%86%8D%E8%A2%AB23%E7%82%B9%E5%85%A5%E7%9D%A1%E9%AA%97%E4%BA%86%23&t=31&band_rank=24&Refer=top)
1. [大麦 侯明昊](https://s.weibo.com//weibo?q=%E5%A4%A7%E9%BA%A6%20%E4%BE%AF%E6%98%8E%E6%98%8A&t=31&band_rank=25&Refer=top)
1. [徐直军称算力是未来十年最大机会](https://s.weibo.com//weibo?q=%E5%BE%90%E7%9B%B4%E5%86%9B%E7%A7%B0%E7%AE%97%E5%8A%9B%E6%98%AF%E6%9C%AA%E6%9D%A5%E5%8D%81%E5%B9%B4%E6%9C%80%E5%A4%A7%E6%9C%BA%E4%BC%9A&t=31&band_rank=26&Refer=top)
1. [钟意发文告别AG](https://s.weibo.com//weibo?q=%23%E9%92%9F%E6%84%8F%E5%8F%91%E6%96%87%E5%91%8A%E5%88%ABAG%23&t=31&band_rank=27&Refer=top)
1. [喜人3玩梗防弹少年团引争议](https://s.weibo.com//weibo?q=%23%E5%96%9C%E4%BA%BA3%E7%8E%A9%E6%A2%97%E9%98%B2%E5%BC%B9%E5%B0%91%E5%B9%B4%E5%9B%A2%E5%BC%95%E4%BA%89%E8%AE%AE%23&t=31&band_rank=28&Refer=top)
1. [AG世界赛强势追分](https://s.weibo.com//weibo?q=%23AG%E4%B8%96%E7%95%8C%E8%B5%9B%E5%BC%BA%E5%8A%BF%E8%BF%BD%E5%88%86%23&t=31&band_rank=29&Refer=top)
1. [刘诗雯谈王楚钦孙颖莎混双夺冠](https://s.weibo.com//weibo?q=%23%E5%88%98%E8%AF%97%E9%9B%AF%E8%B0%88%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%AD%99%E9%A2%96%E8%8E%8E%E6%B7%B7%E5%8F%8C%E5%A4%BA%E5%86%A0%23&t=31&band_rank=30&Refer=top)
1. [白小纯粉丝这下真拿到大结果了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E7%B2%89%E4%B8%9D%E8%BF%99%E4%B8%8B%E7%9C%9F%E6%8B%BF%E5%88%B0%E5%A4%A7%E7%BB%93%E6%9E%9C%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [杨洋看到了救火女孩新闻](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E6%B4%8B%E7%9C%8B%E5%88%B0%E4%BA%86%E6%95%91%E7%81%AB%E5%A5%B3%E5%AD%A9%E6%96%B0%E9%97%BB%23&t=31&band_rank=32&Refer=top)
1. [马嘉祺贺峻霖的关系](https://s.weibo.com//weibo?q=%23%E9%A9%AC%E5%98%89%E7%A5%BA%E8%B4%BA%E5%B3%BB%E9%9C%96%E7%9A%84%E5%85%B3%E7%B3%BB%23&t=31&band_rank=33&Refer=top)
1. [云初令热度超云之羽](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E7%83%AD%E5%BA%A6%E8%B6%85%E4%BA%91%E4%B9%8B%E7%BE%BD%23&t=31&band_rank=34&Refer=top)
1. [陈思罕的小狗辣条去世了](https://s.weibo.com//weibo?q=%E9%99%88%E6%80%9D%E7%BD%95%E7%9A%84%E5%B0%8F%E7%8B%97%E8%BE%A3%E6%9D%A1%E5%8E%BB%E4%B8%96%E4%BA%86&t=31&band_rank=35&Refer=top)
1. [吉尼斯确认新的在世最长寿老人](https://s.weibo.com//weibo?q=%23%E5%90%89%E5%B0%BC%E6%96%AF%E7%A1%AE%E8%AE%A4%E6%96%B0%E7%9A%84%E5%9C%A8%E4%B8%96%E6%9C%80%E9%95%BF%E5%AF%BF%E8%80%81%E4%BA%BA%23&t=31&band_rank=36&Refer=top)
1. [王俊凯演唱会电影票房破纪录](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E4%BF%8A%E5%87%AF%E6%BC%94%E5%94%B1%E4%BC%9A%E7%94%B5%E5%BD%B1%E7%A5%A8%E6%88%BF%E7%A0%B4%E7%BA%AA%E5%BD%95%23&t=31&band_rank=37&Refer=top)
1. [霍启山婚礼状态像热恋少年](https://s.weibo.com//weibo?q=%23%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A9%9A%E7%A4%BC%E7%8A%B6%E6%80%81%E5%83%8F%E7%83%AD%E6%81%8B%E5%B0%91%E5%B9%B4%23&t=31&band_rank=38&Refer=top)
1. [孙颖莎 WTT](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%20WTT&t=31&band_rank=39&Refer=top)
1. [陈法蓉回应参加霍启山娜然婚礼](https://s.weibo.com//weibo?q=%23%E9%99%88%E6%B3%95%E8%93%89%E5%9B%9E%E5%BA%94%E5%8F%82%E5%8A%A0%E9%9C%8D%E5%90%AF%E5%B1%B1%E5%A8%9C%E7%84%B6%E5%A9%9A%E7%A4%BC%23&t=31&band_rank=40&Refer=top)
1. [45岁男子在公厕去世65小时后被发现](https://s.weibo.com//weibo?q=%2345%E5%B2%81%E7%94%B7%E5%AD%90%E5%9C%A8%E5%85%AC%E5%8E%95%E5%8E%BB%E4%B8%9665%E5%B0%8F%E6%97%B6%E5%90%8E%E8%A2%AB%E5%8F%91%E7%8E%B0%23&t=31&band_rank=41&Refer=top)
1. [Viper冲击S赛第三冠](https://s.weibo.com//weibo?q=%23Viper%E5%86%B2%E5%87%BBS%E8%B5%9B%E7%AC%AC%E4%B8%89%E5%86%A0%23&t=31&band_rank=42&Refer=top)
1. [现在就出发5豆瓣阵容](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%915%E8%B1%86%E7%93%A3%E9%98%B5%E5%AE%B9%23&t=31&band_rank=43&Refer=top)
1. [王楚钦总决赛第四冠](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E6%80%BB%E5%86%B3%E8%B5%9B%E7%AC%AC%E5%9B%9B%E5%86%A0%23&t=31&band_rank=44&Refer=top)
1. [现发4不收官](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%8F%914%E4%B8%8D%E6%94%B6%E5%AE%98%23&t=31&band_rank=45&Refer=top)
1. [孙颖莎王楚钦冠军奖杯自拍](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E7%8E%8B%E6%A5%9A%E9%92%A6%E5%86%A0%E5%86%9B%E5%A5%96%E6%9D%AF%E8%87%AA%E6%8B%8D%23&t=31&band_rank=46&Refer=top)
1. [吒宝说suk来晚了拉表都没你](https://s.weibo.com//weibo?q=%23%E5%90%92%E5%AE%9D%E8%AF%B4suk%E6%9D%A5%E6%99%9A%E4%BA%86%E6%8B%89%E8%A1%A8%E9%83%BD%E6%B2%A1%E4%BD%A0%23&t=31&band_rank=47&Refer=top)
1. [莎头夺冠场内球迷用灯海庆祝](https://s.weibo.com//weibo?q=%23%E8%8E%8E%E5%A4%B4%E5%A4%BA%E5%86%A0%E5%9C%BA%E5%86%85%E7%90%83%E8%BF%B7%E7%94%A8%E7%81%AF%E6%B5%B7%E5%BA%86%E7%A5%9D%23&t=31&band_rank=48&Refer=top)
1. [喜人3最好笑的谐音梗出现了](https://s.weibo.com//weibo?q=%23%E5%96%9C%E4%BA%BA3%E6%9C%80%E5%A5%BD%E7%AC%91%E7%9A%84%E8%B0%90%E9%9F%B3%E6%A2%97%E5%87%BA%E7%8E%B0%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [河南暴雪多名主播一头扎进菜地](https://s.weibo.com//weibo?q=%23%E6%B2%B3%E5%8D%97%E6%9A%B4%E9%9B%AA%E5%A4%9A%E5%90%8D%E4%B8%BB%E6%92%AD%E4%B8%80%E5%A4%B4%E6%89%8E%E8%BF%9B%E8%8F%9C%E5%9C%B0%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
