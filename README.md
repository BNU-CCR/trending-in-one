# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-21 02:25:09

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
<!-- 最后更新时间 Sun Dec 20 2026 21:42:45 GMT+0800 (China Standard Time) -->

1. [60人涉宰销病猪被采取强制措施](https://so.toutiao.com/search?keyword=60人涉宰销病猪被采取强制措施)
1. [男子肝癌治好6年却因一颗鸡蛋出事](https://so.toutiao.com/search?keyword=男子肝癌治好6年却因一颗鸡蛋出事)
1. [外媒关注中国持续筑牢“三农”发展基础](https://so.toutiao.com/search?keyword=外媒关注中国持续筑牢“三农”发展基础)
1. [黑龙江提级调查宰销濒死病猪问题](https://so.toutiao.com/search?keyword=黑龙江提级调查宰销濒死病猪问题)
1. [养老金明年将适当提高](https://so.toutiao.com/search?keyword=养老金明年将适当提高)
1. [研考笔试结束 考生满面阳光](https://so.toutiao.com/search?keyword=研考笔试结束%20考生满面阳光)
1. [专家说立春除夕春节连一起不罕见](https://so.toutiao.com/search?keyword=专家说立春除夕春节连一起不罕见)
1. [媒体：别把路边车位当“印钞机”](https://so.toutiao.com/search?keyword=媒体：别把路边车位当“印钞机”)
1. [台舆论称特朗普提中国台湾并非口误](https://so.toutiao.com/search?keyword=台舆论称特朗普提中国台湾并非口误)
1. [吉林一号给澳门拍了太空写真](https://so.toutiao.com/search?keyword=吉林一号给澳门拍了太空写真)
1. [官方辟谣“长葛市要划给郑州”](https://so.toutiao.com/search?keyword=官方辟谣“长葛市要划给郑州”)
1. [沈腾看台本像老人看报纸](https://so.toutiao.com/search?keyword=沈腾看台本像老人看报纸)
1. [王楚然嘟嘟嘴可爱值拉满](https://so.toutiao.com/search?keyword=王楚然嘟嘟嘴可爱值拉满)
1. [刘德华演唱会女儿现身捧场](https://so.toutiao.com/search?keyword=刘德华演唱会女儿现身捧场)
1. [挣2.7亿发1.8亿老板：我来了就发钱](https://so.toutiao.com/search?keyword=挣2.7亿发1.8亿老板：我来了就发钱)
1. [秦海璐宋佳温柔护着小演员](https://so.toutiao.com/search?keyword=秦海璐宋佳温柔护着小演员)
1. [吴镇宇儿子看完《复联5》气得睡不着](https://so.toutiao.com/search?keyword=吴镇宇儿子看完《复联5》气得睡不着)
1. [奥司他韦或增危重流感患者死亡风险](https://so.toutiao.com/search?keyword=奥司他韦或增危重流感患者死亡风险)
1. [武汉暴雪外卖骑手摔跟头也舍不得歇](https://so.toutiao.com/search?keyword=武汉暴雪外卖骑手摔跟头也舍不得歇)
1. [钟汉良广马3小时55分完赛](https://so.toutiao.com/search?keyword=钟汉良广马3小时55分完赛)
1. [金饰克价年内大跌35%](https://so.toutiao.com/search?keyword=金饰克价年内大跌35%)
1. [低密度脂蛋白高于多少有危险](https://so.toutiao.com/search?keyword=低密度脂蛋白高于多少有危险)
1. [女歌手伍佳丽病逝年仅40岁](https://so.toutiao.com/search?keyword=女歌手伍佳丽病逝年仅40岁)
1. [《主角》剧组星光大赏走红毯](https://so.toutiao.com/search?keyword=《主角》剧组星光大赏走红毯)
1. [算力产业让乌兰察布有了杭州的感觉](https://so.toutiao.com/search?keyword=算力产业让乌兰察布有了杭州的感觉)
1. [胡冰曾在国家信访局工作多年](https://so.toutiao.com/search?keyword=胡冰曾在国家信访局工作多年)
1. [秦海璐斩获年度影响力剧集演员](https://so.toutiao.com/search?keyword=秦海璐斩获年度影响力剧集演员)
1. [外国网友看游客爬黄山直呼腿软](https://so.toutiao.com/search?keyword=外国网友看游客爬黄山直呼腿软)
1. [红薯应该怎么吃](https://so.toutiao.com/search?keyword=红薯应该怎么吃)
1. [电车冬天电耗为什么这么高](https://so.toutiao.com/search?keyword=电车冬天电耗为什么这么高)
1. [冬至正午阳光全年最短](https://so.toutiao.com/search?keyword=冬至正午阳光全年最短)
1. [《心诉》：冤冤相报到底冤不冤](https://so.toutiao.com/search?keyword=《心诉》：冤冤相报到底冤不冤)
1. [周深红毯解锁捕捉镜头挑战](https://so.toutiao.com/search?keyword=周深红毯解锁捕捉镜头挑战)
1. [今年最后一次油价调价有望迎大跌](https://so.toutiao.com/search?keyword=今年最后一次油价调价有望迎大跌)
1. [评论员：日本为扩张打击能力寻找理由](https://so.toutiao.com/search?keyword=评论员：日本为扩张打击能力寻找理由)
1. [浙江积雪最深38厘米](https://so.toutiao.com/search?keyword=浙江积雪最深38厘米)
1. [俄方称乌方再次袭击克里米亚大桥](https://so.toutiao.com/search?keyword=俄方称乌方再次袭击克里米亚大桥)
1. [银河证券：短期行情更偏向震荡轮动](https://so.toutiao.com/search?keyword=银河证券：短期行情更偏向震荡轮动)
1. [成都一河道众人扎堆挖宝？当地回应](https://so.toutiao.com/search?keyword=成都一河道众人扎堆挖宝？当地回应)
1. [《复联5》：世界观越大价值观越小](https://so.toutiao.com/search?keyword=《复联5》：世界观越大价值观越小)
1. [日本将在冲绳新建雷达基地](https://so.toutiao.com/search?keyword=日本将在冲绳新建雷达基地)
1. [谁在分走网约车司机的钱](https://so.toutiao.com/search?keyword=谁在分走网约车司机的钱)
1. [台湾老人怒怼“青鸟”：整天说谎造谣](https://so.toutiao.com/search?keyword=台湾老人怒怼“青鸟”：整天说谎造谣)
1. [95后扎堆奔赴深圳背后的三笔账](https://so.toutiao.com/search?keyword=95后扎堆奔赴深圳背后的三笔账)
1. [驻村书记拍视频帮乡亲卖粉条](https://so.toutiao.com/search?keyword=驻村书记拍视频帮乡亲卖粉条)
1. [想让心脏健康多吃4样食物](https://so.toutiao.com/search?keyword=想让心脏健康多吃4样食物)
1. [徐志胜红毯预算提高了](https://so.toutiao.com/search?keyword=徐志胜红毯预算提高了)
1. [日本扩军的钱到底从哪来](https://so.toutiao.com/search?keyword=日本扩军的钱到底从哪来)
1. [脑瘫女孩被帅小伙倒追已结婚怀孕](https://so.toutiao.com/search?keyword=脑瘫女孩被帅小伙倒追已结婚怀孕)
1. [刀郎演唱会大合唱《手心里的温柔》](https://so.toutiao.com/search?keyword=刀郎演唱会大合唱《手心里的温柔》)
1. [一组数据感受中国经济稳健前行的底气](https://so.toutiao.com/search?keyword=一组数据感受中国经济稳健前行的底气)
1. [全网最爱发钱老板回应避税质疑](https://so.toutiao.com/search?keyword=全网最爱发钱老板回应避税质疑)
1. [以爆发大规模示威 内塔尼亚胡喊话](https://so.toutiao.com/search?keyword=以爆发大规模示威%20内塔尼亚胡喊话)
1. [广马选手裹保温毯直呼太冷](https://so.toutiao.com/search?keyword=广马选手裹保温毯直呼太冷)
1. [A股行情展望：向上突破概率偏大](https://so.toutiao.com/search?keyword=A股行情展望：向上突破概率偏大)
1. [女子坐绿皮车劝阻吸烟被列车长驳回](https://so.toutiao.com/search?keyword=女子坐绿皮车劝阻吸烟被列车长驳回)
1. [张智霖与19岁儿子同框表演](https://so.toutiao.com/search?keyword=张智霖与19岁儿子同框表演)
1. [特朗普戳破民进党幻想](https://so.toutiao.com/search?keyword=特朗普戳破民进党幻想)
1. [蔚来车主家宴露露过期一年多](https://so.toutiao.com/search?keyword=蔚来车主家宴露露过期一年多)
1. [博主骑行12万公里抵南极大陆](https://so.toutiao.com/search?keyword=博主骑行12万公里抵南极大陆)
1. [医生：孩子早餐一定要有碳水](https://so.toutiao.com/search?keyword=医生：孩子早餐一定要有碳水)
1. [广州有地砖冷到裂开](https://so.toutiao.com/search?keyword=广州有地砖冷到裂开)
1. [胖东来许昌生活广场店延迟关闭](https://so.toutiao.com/search?keyword=胖东来许昌生活广场店延迟关闭)
1. [多地鼓励一周休2.5天](https://so.toutiao.com/search?keyword=多地鼓励一周休2.5天)
1. [冬吃萝卜好处多 几类人要谨慎食用](https://so.toutiao.com/search?keyword=冬吃萝卜好处多%20几类人要谨慎食用)
1. [这可能是史上最冷的一届广马](https://so.toutiao.com/search?keyword=这可能是史上最冷的一届广马)
1. [4.25%之后美联储还需要连续加息吗](https://so.toutiao.com/search?keyword=4.25%之后美联储还需要连续加息吗)
1. [考研数学教师张宇：不要对答案](https://so.toutiao.com/search?keyword=考研数学教师张宇：不要对答案)
1. [高市早苗满面笑容持特朗普签名照](https://so.toutiao.com/search?keyword=高市早苗满面笑容持特朗普签名照)
1. [美国人工智能监管的政治风向正转向](https://so.toutiao.com/search?keyword=美国人工智能监管的政治风向正转向)
1. [王嘉尔工作室呼吁尊重艺人私人空间](https://so.toutiao.com/search?keyword=王嘉尔工作室呼吁尊重艺人私人空间)
1. [广马赛跑和市民过马路两不误](https://so.toutiao.com/search?keyword=广马赛跑和市民过马路两不误)
1. [坦桑尼亚部长体验AI吉他](https://so.toutiao.com/search?keyword=坦桑尼亚部长体验AI吉他)
1. [法院瞒着当事人到村委会宣读道歉](https://so.toutiao.com/search?keyword=法院瞒着当事人到村委会宣读道歉)
1. [朝鲜选手包揽广马女子前三](https://so.toutiao.com/search?keyword=朝鲜选手包揽广马女子前三)
1. [专家：人工智能治理尤其需要国际合作](https://so.toutiao.com/search?keyword=专家：人工智能治理尤其需要国际合作)
1. [美国向中国销售次一级芯片有何意图](https://so.toutiao.com/search?keyword=美国向中国销售次一级芯片有何意图)
1. [男子将烟气吹进瓶中11天瓶内挂满油垢](https://so.toutiao.com/search?keyword=男子将烟气吹进瓶中11天瓶内挂满油垢)
1. [俄军伤亡如何](https://so.toutiao.com/search?keyword=俄军伤亡如何)
1. [凯斯勒：身披紫金球衣太爽了](https://so.toutiao.com/search?keyword=凯斯勒：身披紫金球衣太爽了)
1. [河南爱发钱老板称退休后把企业分员工](https://so.toutiao.com/search?keyword=河南爱发钱老板称退休后把企业分员工)
1. [广马十三年：一场赛事如何长进一座城](https://so.toutiao.com/search?keyword=广马十三年：一场赛事如何长进一座城)
1. [哈尔滨街头清雪鞋刷已就位](https://so.toutiao.com/search?keyword=哈尔滨街头清雪鞋刷已就位)
1. [陈法拉现身红馆支持刘德华演唱会](https://so.toutiao.com/search?keyword=陈法拉现身红馆支持刘德华演唱会)
1. [多数985高校已出现本研倒挂现象](https://so.toutiao.com/search?keyword=多数985高校已出现本研倒挂现象)
1. [上海市出租汽车新规今起正式实施](https://so.toutiao.com/search?keyword=上海市出租汽车新规今起正式实施)
1. [涉企重大政策调整要充分听取企业意见](https://so.toutiao.com/search?keyword=涉企重大政策调整要充分听取企业意见)
1. [油价会冲破100美元吗](https://so.toutiao.com/search?keyword=油价会冲破100美元吗)
1. [为什么刘德华始终在香港娱乐圈中心](https://so.toutiao.com/search?keyword=为什么刘德华始终在香港娱乐圈中心)
1. [新能源车有辐射吗](https://so.toutiao.com/search?keyword=新能源车有辐射吗)
1. [多吃西红柿有助降血压](https://so.toutiao.com/search?keyword=多吃西红柿有助降血压)
1. [巴勒斯坦15岁女孩参加婚礼后遇袭身亡](https://so.toutiao.com/search?keyword=巴勒斯坦15岁女孩参加婚礼后遇袭身亡)
1. [官方：扎实有序化解地方政府债务风险](https://so.toutiao.com/search?keyword=官方：扎实有序化解地方政府债务风险)
1. [广东还要冷多久](https://so.toutiao.com/search?keyword=广东还要冷多久)
1. [章莹颖遇害10年男友至今未成家](https://so.toutiao.com/search?keyword=章莹颖遇害10年男友至今未成家)
1. [“三农”发展新图景](https://so.toutiao.com/search?keyword=“三农”发展新图景)
1. [清华博士用AI攻破数学难题为何被封号](https://so.toutiao.com/search?keyword=清华博士用AI攻破数学难题为何被封号)
1. [李斌穿妻子旗下服饰出席活动](https://so.toutiao.com/search?keyword=李斌穿妻子旗下服饰出席活动)
1. [吴宜泽晋级苏格兰赛决赛](https://so.toutiao.com/search?keyword=吴宜泽晋级苏格兰赛决赛)
1. [远程导弹六连射 日本为何肆无忌惮](https://so.toutiao.com/search?keyword=远程导弹六连射%20日本为何肆无忌惮)
1. [泽连斯基感谢日本追加35亿美元援助](https://so.toutiao.com/search?keyword=泽连斯基感谢日本追加35亿美元援助)
1. [二手车市场彻底崩盘了吗](https://so.toutiao.com/search?keyword=二手车市场彻底崩盘了吗)
1. [5个辐射谣言别信](https://so.toutiao.com/search?keyword=5个辐射谣言别信)
1. [萧敬腾“雨神”的含金量还在上升](https://so.toutiao.com/search?keyword=萧敬腾“雨神”的含金量还在上升)
1. [梁朝伟刘嘉玲都去看刘德华演唱会](https://so.toutiao.com/search?keyword=梁朝伟刘嘉玲都去看刘德华演唱会)
1. [有考生被考研英语一难哭](https://so.toutiao.com/search?keyword=有考生被考研英语一难哭)
1. [广东室友第一次见到大雪不愿进屋](https://so.toutiao.com/search?keyword=广东室友第一次见到大雪不愿进屋)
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
<!-- 最后更新时间 Mon Dec 21 2026 00:06:30 GMT+0800 (China Standard Time) -->

1. [警方通报西安赛格商场坠亡事件](https://www.zhihu.com/search?q=%E8%AD%A6%E6%96%B9%E9%80%9A%E6%8A%A5%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E5%95%86%E5%9C%BA%E5%9D%A0%E4%BA%A1%E4%BA%8B%E4%BB%B6)
1. [尊界V800事件调查结果发布](https://www.zhihu.com/search?q=%E5%B0%8A%E7%95%8CV800%E4%BA%8B%E4%BB%B6%E8%B0%83%E6%9F%A5%E7%BB%93%E6%9E%9C%E5%8F%91%E5%B8%83)
1. [清华戴琼海院士团队论文被质疑学术造假](https://www.zhihu.com/search?q=%E6%B8%85%E5%8D%8E%E6%88%B4%E7%90%BC%E6%B5%B7%E9%99%A2%E5%A3%AB%E5%9B%A2%E9%98%9F%E8%AE%BA%E6%96%87%E8%A2%AB%E8%B4%A8%E7%96%91%E5%AD%A6%E6%9C%AF%E9%80%A0%E5%81%87)
1. [安卓版微信被攻破](https://www.zhihu.com/search?q=%E5%AE%89%E5%8D%93%E7%89%88%E5%BE%AE%E4%BF%A1%E8%A2%AB%E6%94%BB%E7%A0%B4)
1. [演员荣梓杉涉嫌强奸罪被刑拘](https://www.zhihu.com/search?q=%E6%BC%94%E5%91%98%E8%8D%A3%E6%A2%93%E6%9D%89%E6%B6%89%E5%AB%8C%E5%BC%BA%E5%A5%B8%E7%BD%AA%E8%A2%AB%E5%88%91%E6%8B%98)
1. [网传西安赛格某店长因罚款跳楼](https://www.zhihu.com/search?q=%E7%BD%91%E4%BC%A0%E8%A5%BF%E5%AE%89%E8%B5%9B%E6%A0%BC%E6%9F%90%E5%BA%97%E9%95%BF%E5%9B%A0%E7%BD%9A%E6%AC%BE%E8%B7%B3%E6%A5%BC)
1. [OpenAI宣称攻克BSD猜想](https://www.zhihu.com/search?q=OpenAI%E5%AE%A3%E7%A7%B0%E6%94%BB%E5%85%8BBSD%E7%8C%9C%E6%83%B3)
1. [四部门就病猪一事约谈哈尔滨政府负责人](https://www.zhihu.com/search?q=%E5%9B%9B%E9%83%A8%E9%97%A8%E5%B0%B1%E7%97%85%E7%8C%AA%E4%B8%80%E4%BA%8B%E7%BA%A6%E8%B0%88%E5%93%88%E5%B0%94%E6%BB%A8%E6%94%BF%E5%BA%9C%E8%B4%9F%E8%B4%A3%E4%BA%BA)
1. [《沙丘3》中国首映礼及相关活动取消](https://www.zhihu.com/search?q=%E3%80%8A%E6%B2%99%E4%B8%983%E3%80%8B%E4%B8%AD%E5%9B%BD%E9%A6%96%E6%98%A0%E7%A4%BC%E5%8F%8A%E7%9B%B8%E5%85%B3%E6%B4%BB%E5%8A%A8%E5%8F%96%E6%B6%88)
1. [国家文物局原副局长胡冰被查](https://www.zhihu.com/search?q=%E5%9B%BD%E5%AE%B6%E6%96%87%E7%89%A9%E5%B1%80%E5%8E%9F%E5%89%AF%E5%B1%80%E9%95%BF%E8%83%A1%E5%86%B0%E8%A2%AB%E6%9F%A5)
1. [濒死病猪事件60人被采取刑事强制措施](https://www.zhihu.com/search?q=%E6%BF%92%E6%AD%BB%E7%97%85%E7%8C%AA%E4%BA%8B%E4%BB%B660%E4%BA%BA%E8%A2%AB%E9%87%87%E5%8F%96%E5%88%91%E4%BA%8B%E5%BC%BA%E5%88%B6%E6%8E%AA%E6%96%BD)
1. [交大「本质哥」全网求见梁文锋](https://www.zhihu.com/search?q=%E4%BA%A4%E5%A4%A7%E3%80%8C%E6%9C%AC%E8%B4%A8%E5%93%A5%E3%80%8D%E5%85%A8%E7%BD%91%E6%B1%82%E8%A7%81%E6%A2%81%E6%96%87%E9%94%8B)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Mon Dec 21 2026 02:25:09 GMT+0800 (China Standard Time) -->

1. [哈尔滨病猪事件 60 人被采取刑事强制措施，后续将如何调查？涉事者面临哪些责任？](https://www.zhihu.com/question/2118024555562399700)
1. [如何看待 Blacklight 对中国工程院院士、清华信息科学技术学院院长戴琼海团队论文的造假质疑？](https://www.zhihu.com/question/2117593105037894000)
1. [DeepSeek 3FS 出来了，大伙咋评价？](https://www.zhihu.com/question/2117401071240991000)
1. [现在怎么没有C919的消息了？](https://www.zhihu.com/question/2116273621509337600)
1. [郭帆透露《流浪地球 3》还在赶工，此前发布的为正片片段，最晚上映前 11 天必须交片，这么赶吗？](https://www.zhihu.com/question/2117440171943663000)
1. [有没有大佬能预测一下3年后的AI？](https://www.zhihu.com/question/2103450588117726700)
1. [日本上空出现大量乌鸦，网友惊叹宛如末日，可能是受前几日北海道地震影响吗？乌鸦聚群可能还出于哪些原因？](https://www.zhihu.com/question/2117885096623727900)
1. [如何评价托比版蜘蛛侠在《复仇者联盟5》中的谢幕？是否有复活的可能？](https://www.zhihu.com/question/2116950676517414000)
1. [如何评价智谱预计将在12月推出约3万亿参数的GLM-5.5？](https://www.zhihu.com/question/2108247722511943400)
1. [即将年满42岁的詹姆斯在76人还能高效砍下21+7+6，他靠什么保持这种竞技状态？](https://www.zhihu.com/question/2117340632666657000)
1. [卢特尼克在国会接受质询后英伟达股价大涨，后续还将面临哪些监管与调查约束？](https://www.zhihu.com/question/2117507541655611000)
1. [高校要求学生直播带货到晚 10 点，这种「教学改革」真能学到知识吗？会带来哪些问题？](https://www.zhihu.com/question/2117712232524014000)
1. [歼-20A 完成无战机实现过的垂直环形机动，该动作实战价值体现在哪些方面？](https://www.zhihu.com/question/2116598015242913500)
1. [AI视频对日本动漫的冲击到底有多大？](https://www.zhihu.com/question/2117269577369391400)
1. [《三十而已》第二十九集中小镇上的小张主任和王漫妮在现实相亲界中谁更吃香？](https://www.zhihu.com/question/411277374)
1. [国内电影圈是不是已经迎来它的“雅达利大崩溃”了？](https://www.zhihu.com/question/2105570906672308500)
1. [你觉得青稚和白小纯应该和好吗？](https://www.zhihu.com/question/2102546875958170600)
1. [古代杀死一名重甲兵有多难？](https://www.zhihu.com/question/2089053210657006800)
1. [男子被录用后辞掉 23 万年薪工作，入职时被新公司拉黑，法院判赔 8.9 万余元，这赔偿能弥补损失吗？](https://www.zhihu.com/question/2116222293143720700)
1. [ddr4内存条大概还能用多久？](https://www.zhihu.com/question/307309443)
1. [如果太阳熄灭 1 秒钟的话，地球上会在8分20秒后黑一秒钟吗？](https://www.zhihu.com/question/2116914100223604200)
1. [如何看待甘肃省博物馆“马踏飞燕”将被国博借走半年？](https://www.zhihu.com/question/2115152161889961000)
1. [给古代军队每人每天一瓶550 毫升的矿泉水、一罐红牛、一桶泡面，三选一哪项能对军队的加成更大？](https://www.zhihu.com/question/2095250067158464000)
1. [漫威的成功之道是什么？为什么漫威能搭建起庞大成熟的电影宇宙，而 DC 始终没能做到？](https://www.zhihu.com/question/2111185022249951200)
1. [为什么有些人存款已经有50万了，买一杯20元的奶茶还是要犹豫半天？](https://www.zhihu.com/question/2113663642373837300)
1. [作为过来人，你对高中生有什么忠告？](https://www.zhihu.com/question/2067607125015139300)
1. [AI 时代下，还让子女从小去学习绘画究竟有没有意义？](https://www.zhihu.com/question/2027401498053592300)
1. [为什么现在的人都没有好奇心和探索的欲望？](https://www.zhihu.com/question/57209112)
1. [为什么比起明确的拒绝，悬而未决的等待更容易让人焦虑？](https://www.zhihu.com/question/2064465999970281200)
1. [如何评价 2027 考研计算机 408 的试题难度？真的像大家说的「史上最难」吗？](https://www.zhihu.com/question/2118036115684979700)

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
<!-- 最后更新时间 Mon Dec 21 2026 02:36:35 GMT+0800 (China Standard Time) -->

1. [一个负责任大国自信站在世界舞台中央](https://s.weibo.com//weibo?q=%23%E4%B8%80%E4%B8%AA%E8%B4%9F%E8%B4%A3%E4%BB%BB%E5%A4%A7%E5%9B%BD%E8%87%AA%E4%BF%A1%E7%AB%99%E5%9C%A8%E4%B8%96%E7%95%8C%E8%88%9E%E5%8F%B0%E4%B8%AD%E5%A4%AE%23&Refer=new_time)
1. [PEL 领域](https://s.weibo.com//weibo?q=PEL%20%E9%A2%86%E5%9F%9F&t=31&band_rank=1&Refer=top)
1. [佘诗曼母亲去世](https://s.weibo.com//weibo?q=%23%E4%BD%98%E8%AF%97%E6%9B%BC%E6%AF%8D%E4%BA%B2%E5%8E%BB%E4%B8%96%23&t=31&band_rank=2&Refer=top)
1. [持续筑牢农业农村发展基础](https://s.weibo.com//weibo?q=%23%E6%8C%81%E7%BB%AD%E7%AD%91%E7%89%A2%E5%86%9C%E4%B8%9A%E5%86%9C%E6%9D%91%E5%8F%91%E5%B1%95%E5%9F%BA%E7%A1%80%23&t=31&band_rank=3&Refer=top)
1. [沈腾黄景瑜知道自己闯祸了吗](https://s.weibo.com//weibo?q=%E6%B2%88%E8%85%BE%E9%BB%84%E6%99%AF%E7%91%9C%E7%9F%A5%E9%81%93%E8%87%AA%E5%B7%B1%E9%97%AF%E7%A5%B8%E4%BA%86%E5%90%97&t=31&band_rank=4&Refer=top)
1. [张凌赫绷不住了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%BB%B7%E4%B8%8D%E4%BD%8F%E4%BA%86%23&t=31&band_rank=5&Refer=top)
1. [87版红楼梦晴雯扮演者去世](https://s.weibo.com//weibo?q=%2387%E7%89%88%E7%BA%A2%E6%A5%BC%E6%A2%A6%E6%99%B4%E9%9B%AF%E6%89%AE%E6%BC%94%E8%80%85%E5%8E%BB%E4%B8%96%23&t=31&band_rank=6&Refer=top)
1. [十日终焉](https://s.weibo.com//weibo?q=%E5%8D%81%E6%97%A5%E7%BB%88%E7%84%89&t=31&band_rank=7&Refer=top)
1. [过得好本身就得罪人](https://s.weibo.com//weibo?q=%E8%BF%87%E5%BE%97%E5%A5%BD%E6%9C%AC%E8%BA%AB%E5%B0%B1%E5%BE%97%E7%BD%AA%E4%BA%BA&t=31&band_rank=8&Refer=top)
1. [特朗普夫人发G20合影高市只露头发](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%A4%AB%E4%BA%BA%E5%8F%91G20%E5%90%88%E5%BD%B1%E9%AB%98%E5%B8%82%E5%8F%AA%E9%9C%B2%E5%A4%B4%E5%8F%91%23&t=31&band_rank=9&Refer=top)
1. [考研](https://s.weibo.com//weibo?q=%E8%80%83%E7%A0%94&t=31&band_rank=10&Refer=top)
1. [2026星光大赏VIP之星](https://s.weibo.com//weibo?q=2026%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8FVIP%E4%B9%8B%E6%98%9F&t=31&band_rank=11&Refer=top)
1. [林允摔倒台下艺人的反应](https://s.weibo.com//weibo?q=%23%E6%9E%97%E5%85%81%E6%91%94%E5%80%92%E5%8F%B0%E4%B8%8B%E8%89%BA%E4%BA%BA%E7%9A%84%E5%8F%8D%E5%BA%94%23&t=31&band_rank=12&Refer=top)
1. [PEL按闹分配处罚太傲慢](https://s.weibo.com//weibo?q=PEL%E6%8C%89%E9%97%B9%E5%88%86%E9%85%8D%E5%A4%84%E7%BD%9A%E5%A4%AA%E5%82%B2%E6%85%A2&t=31&band_rank=13&Refer=top)
1. [胡先煦截爆星光小赏](https://s.weibo.com//weibo?q=%E8%83%A1%E5%85%88%E7%85%A6%E6%88%AA%E7%88%86%E6%98%9F%E5%85%89%E5%B0%8F%E8%B5%8F&t=31&band_rank=14&Refer=top)
1. [曼联](https://s.weibo.com//weibo?q=%E6%9B%BC%E8%81%94&t=31&band_rank=15&Refer=top)
1. [孙千走得太好看了](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E8%B5%B0%E5%BE%97%E5%A4%AA%E5%A5%BD%E7%9C%8B%E4%BA%86%23&t=31&band_rank=16&Refer=top)
1. [花3万多装的楼梯像满地掉头发](https://s.weibo.com//weibo?q=%E8%8A%B13%E4%B8%87%E5%A4%9A%E8%A3%85%E7%9A%84%E6%A5%BC%E6%A2%AF%E5%83%8F%E6%BB%A1%E5%9C%B0%E6%8E%89%E5%A4%B4%E5%8F%91&t=31&band_rank=17&Refer=top)
1. [自闭症儿子偷玩手机看做饭修驴蹄](https://s.weibo.com//weibo?q=%23%E8%87%AA%E9%97%AD%E7%97%87%E5%84%BF%E5%AD%90%E5%81%B7%E7%8E%A9%E6%89%8B%E6%9C%BA%E7%9C%8B%E5%81%9A%E9%A5%AD%E4%BF%AE%E9%A9%B4%E8%B9%84%23&t=31&band_rank=18&Refer=top)
1. [AG领域道歉](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E9%81%93%E6%AD%89%23&t=31&band_rank=19&Refer=top)
1. [把试管婴儿当缺陷非蠢即坏](https://s.weibo.com//weibo?q=%23%E6%8A%8A%E8%AF%95%E7%AE%A1%E5%A9%B4%E5%84%BF%E5%BD%93%E7%BC%BA%E9%99%B7%E9%9D%9E%E8%A0%A2%E5%8D%B3%E5%9D%8F%23&t=31&band_rank=20&Refer=top)
1. [明星们看王楚然黄景瑜的表情](https://s.weibo.com//weibo?q=%23%E6%98%8E%E6%98%9F%E4%BB%AC%E7%9C%8B%E7%8E%8B%E6%A5%9A%E7%84%B6%E9%BB%84%E6%99%AF%E7%91%9C%E7%9A%84%E8%A1%A8%E6%83%85%23&t=31&band_rank=21&Refer=top)
1. [田曦薇 星光演员](https://s.weibo.com//weibo?q=%E7%94%B0%E6%9B%A6%E8%96%87%20%E6%98%9F%E5%85%89%E6%BC%94%E5%91%98&t=31&band_rank=22&Refer=top)
1. [花稚](https://s.weibo.com//weibo?q=%E8%8A%B1%E7%A8%9A&t=31&band_rank=23&Refer=top)
1. [宫百万](https://s.weibo.com//weibo?q=%E5%AE%AB%E7%99%BE%E4%B8%87&t=31&band_rank=24&Refer=top)
1. [知识到不了的地方病毒也到不了](https://s.weibo.com//weibo?q=%E7%9F%A5%E8%AF%86%E5%88%B0%E4%B8%8D%E4%BA%86%E7%9A%84%E5%9C%B0%E6%96%B9%E7%97%85%E6%AF%92%E4%B9%9F%E5%88%B0%E4%B8%8D%E4%BA%86&t=31&band_rank=25&Refer=top)
1. [青稚伞兵单挑](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%BC%9E%E5%85%B5%E5%8D%95%E6%8C%91%23&t=31&band_rank=26&Refer=top)
1. [AG领域强硬回应念ID](https://s.weibo.com//weibo?q=AG%E9%A2%86%E5%9F%9F%E5%BC%BA%E7%A1%AC%E5%9B%9E%E5%BA%94%E5%BF%B5ID&t=31&band_rank=27&Refer=top)
1. [张萌看了白小纯客串告别信](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E8%90%8C%E7%9C%8B%E4%BA%86%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%AE%A2%E4%B8%B2%E5%91%8A%E5%88%AB%E4%BF%A1%23&t=31&band_rank=28&Refer=top)
1. [穿袜子和不穿袜子哪种睡觉更香](https://s.weibo.com//weibo?q=%23%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%92%8C%E4%B8%8D%E7%A9%BF%E8%A2%9C%E5%AD%90%E5%93%AA%E7%A7%8D%E7%9D%A1%E8%A7%89%E6%9B%B4%E9%A6%99%23&t=31&band_rank=29&Refer=top)
1. [吴小姐韩代发文](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%B0%8F%E5%A7%90%E9%9F%A9%E4%BB%A3%E5%8F%91%E6%96%87%23&t=31&band_rank=30&Refer=top)
1. [现在KTV已经不满足于给你放MV了](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8KTV%E5%B7%B2%E7%BB%8F%E4%B8%8D%E6%BB%A1%E8%B6%B3%E4%BA%8E%E7%BB%99%E4%BD%A0%E6%94%BEMV%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [AG领域被禁赛](https://s.weibo.com//weibo?q=%23AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23&t=31&band_rank=32&Refer=top)
1. [领域28岁了还能有多少年职业生涯](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F28%E5%B2%81%E4%BA%86%E8%BF%98%E8%83%BD%E6%9C%89%E5%A4%9A%E5%B0%91%E5%B9%B4%E8%81%8C%E4%B8%9A%E7%94%9F%E6%B6%AF%23&t=31&band_rank=33&Refer=top)
1. [白小纯进组了](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E8%BF%9B%E7%BB%84%E4%BA%86%23&t=31&band_rank=34&Refer=top)
1. [樊振东率队德甲11连胜](https://s.weibo.com//weibo?q=%23%E6%A8%8A%E6%8C%AF%E4%B8%9C%E7%8E%87%E9%98%9F%E5%BE%B7%E7%94%B211%E8%BF%9E%E8%83%9C%23&t=31&band_rank=35&Refer=top)
1. [关晓彤星光大赏坐第二排](https://s.weibo.com//weibo?q=%E5%85%B3%E6%99%93%E5%BD%A4%E6%98%9F%E5%85%89%E5%A4%A7%E8%B5%8F%E5%9D%90%E7%AC%AC%E4%BA%8C%E6%8E%92&t=31&band_rank=36&Refer=top)
1. [谁让王楚然林一唱歌的](https://s.weibo.com//weibo?q=%23%E8%B0%81%E8%AE%A9%E7%8E%8B%E6%A5%9A%E7%84%B6%E6%9E%97%E4%B8%80%E5%94%B1%E6%AD%8C%E7%9A%84%23&t=31&band_rank=37&Refer=top)
1. [婴儿心脏手术被做肺组织剥离后病逝](https://s.weibo.com//weibo?q=%23%E5%A9%B4%E5%84%BF%E5%BF%83%E8%84%8F%E6%89%8B%E6%9C%AF%E8%A2%AB%E5%81%9A%E8%82%BA%E7%BB%84%E7%BB%87%E5%89%A5%E7%A6%BB%E5%90%8E%E7%97%85%E9%80%9D%23&t=31&band_rank=38&Refer=top)
1. [领域粉丝群回应](https://s.weibo.com//weibo?q=%23%E9%A2%86%E5%9F%9F%E7%B2%89%E4%B8%9D%E7%BE%A4%E5%9B%9E%E5%BA%94%23&t=31&band_rank=39&Refer=top)
1. [伞兵说青稚要毁了我啊](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E8%AF%B4%E9%9D%92%E7%A8%9A%E8%A6%81%E6%AF%81%E4%BA%86%E6%88%91%E5%95%8A%23&t=31&band_rank=40&Refer=top)
1. [秦牛正威回应冠夫姓](https://s.weibo.com//weibo?q=%23%E7%A7%A6%E7%89%9B%E6%AD%A3%E5%A8%81%E5%9B%9E%E5%BA%94%E5%86%A0%E5%A4%AB%E5%A7%93%23&t=31&band_rank=41&Refer=top)
1. [年轻人发朋友圈幸福者退让](https://s.weibo.com//weibo?q=%E5%B9%B4%E8%BD%BB%E4%BA%BA%E5%8F%91%E6%9C%8B%E5%8F%8B%E5%9C%88%E5%B9%B8%E7%A6%8F%E8%80%85%E9%80%80%E8%AE%A9&t=31&band_rank=42&Refer=top)
1. [律师谈AG领域被禁赛](https://s.weibo.com//weibo?q=%23%E5%BE%8B%E5%B8%88%E8%B0%88AG%E9%A2%86%E5%9F%9F%E8%A2%AB%E7%A6%81%E8%B5%9B%23&t=31&band_rank=43&Refer=top)
1. [王嘉尔直播晒1116万未读消息](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%98%89%E5%B0%94%E7%9B%B4%E6%92%AD%E6%99%921116%E4%B8%87%E6%9C%AA%E8%AF%BB%E6%B6%88%E6%81%AF%23&t=31&band_rank=44&Refer=top)
1. [章莹颖案凶手女友冒死窃听](https://s.weibo.com//weibo?q=%E7%AB%A0%E8%8E%B9%E9%A2%96%E6%A1%88%E5%87%B6%E6%89%8B%E5%A5%B3%E5%8F%8B%E5%86%92%E6%AD%BB%E7%AA%83%E5%90%AC&t=31&band_rank=45&Refer=top)
1. [伞稚](https://s.weibo.com//weibo?q=%E4%BC%9E%E7%A8%9A&t=31&band_rank=46&Refer=top)
1. [纯稚](https://s.weibo.com//weibo?q=%E7%BA%AF%E7%A8%9A&t=31&band_rank=47&Refer=top)
1. [北京人 黑色羽绒服](https://s.weibo.com//weibo?q=%E5%8C%97%E4%BA%AC%E4%BA%BA%20%E9%BB%91%E8%89%B2%E7%BE%BD%E7%BB%92%E6%9C%8D&t=31&band_rank=48&Refer=top)
1. [许飞不是第一次因为不结尾款被告](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%8D%E6%98%AF%E7%AC%AC%E4%B8%80%E6%AC%A1%E5%9B%A0%E4%B8%BA%E4%B8%8D%E7%BB%93%E5%B0%BE%E6%AC%BE%E8%A2%AB%E5%91%8A%23&t=31&band_rank=49&Refer=top)
1. [黑龙江省纪委监委已对5人采取留置措施](https://s.weibo.com//weibo?q=%23%E9%BB%91%E9%BE%99%E6%B1%9F%E7%9C%81%E7%BA%AA%E5%A7%94%E7%9B%91%E5%A7%94%E5%B7%B2%E5%AF%B95%E4%BA%BA%E9%87%87%E5%8F%96%E7%95%99%E7%BD%AE%E6%8E%AA%E6%96%BD%23&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
