# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-08 05:58:49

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
<!-- 最后更新时间 Mon Dec 07 2026 22:08:01 GMT+0800 (China Standard Time) -->

1. [中国厨师遇害案15岁女嫌犯曾8次被捕](https://so.toutiao.com/search?keyword=中国厨师遇害案15岁女嫌犯曾8次被捕)
1. [C919大飞机签下合计210架订单](https://so.toutiao.com/search?keyword=C919大飞机签下合计210架订单)
1. [全球唯一！月球正背面月壤同框航展](https://so.toutiao.com/search?keyword=全球唯一！月球正背面月壤同框航展)
1. [解放军挎包挂“一定要解放台湾”徽章](https://so.toutiao.com/search?keyword=解放军挎包挂“一定要解放台湾”徽章)
1. [50万亿存款将到期钱会流向哪里](https://so.toutiao.com/search?keyword=50万亿存款将到期钱会流向哪里)
1. [官方证实：梁杰财是中国公民](https://so.toutiao.com/search?keyword=官方证实：梁杰财是中国公民)
1. [高层会议1个月三提稳市](https://so.toutiao.com/search?keyword=高层会议1个月三提稳市)
1. [甲亢哥看许昕表演高空接球](https://so.toutiao.com/search?keyword=甲亢哥看许昕表演高空接球)
1. [中国军人风雪中坚守岗位](https://so.toutiao.com/search?keyword=中国军人风雪中坚守岗位)
1. [俄罗斯勇士飞行表演队震撼登场](https://so.toutiao.com/search?keyword=俄罗斯勇士飞行表演队震撼登场)
1. [张国清兼任上海市委书记](https://so.toutiao.com/search?keyword=张国清兼任上海市委书记)
1. [国家数据集团：网传文件印章系伪造](https://so.toutiao.com/search?keyword=国家数据集团：网传文件印章系伪造)
1. [特朗普批准为遇害华人厨师家属发签证](https://so.toutiao.com/search?keyword=特朗普批准为遇害华人厨师家属发签证)
1. [男子捂死女友扔下楼 几经反复改判死缓](https://so.toutiao.com/search?keyword=男子捂死女友扔下楼%20几经反复改判死缓)
1. [贾玲账号已停更10个月](https://so.toutiao.com/search?keyword=贾玲账号已停更10个月)
1. [甲亢哥与卤鹅哥再见面激动相拥](https://so.toutiao.com/search?keyword=甲亢哥与卤鹅哥再见面激动相拥)
1. [大雪后上班族找不到自己的车了](https://so.toutiao.com/search?keyword=大雪后上班族找不到自己的车了)
1. [中央政治局：完善资本市场稳市机制](https://so.toutiao.com/search?keyword=中央政治局：完善资本市场稳市机制)
1. [航展中东榜一大哥开启买买买模式](https://so.toutiao.com/search?keyword=航展中东榜一大哥开启买买买模式)
1. [外交部回应中国公民在纽约遇袭身亡](https://so.toutiao.com/search?keyword=外交部回应中国公民在纽约遇袭身亡)
1. [2027年降准降息概率几何](https://so.toutiao.com/search?keyword=2027年降准降息概率几何)
1. [A股尾盘异动明天怎么看](https://so.toutiao.com/search?keyword=A股尾盘异动明天怎么看)
1. [台媒紧盯珠海航展](https://so.toutiao.com/search?keyword=台媒紧盯珠海航展)
1. [大妈擅骑20万摩托致损赔1千拉黑车主](https://so.toutiao.com/search?keyword=大妈擅骑20万摩托致损赔1千拉黑车主)
1. [A股三大指数集体下跌](https://so.toutiao.com/search?keyword=A股三大指数集体下跌)
1. [歼-35A马赫环太炫了](https://so.toutiao.com/search?keyword=歼-35A马赫环太炫了)
1. [比亚迪去年社保缴费超200亿](https://so.toutiao.com/search?keyword=比亚迪去年社保缴费超200亿)
1. [楼市政策将有哪些变化](https://so.toutiao.com/search?keyword=楼市政策将有哪些变化)
1. [初雪下清华学子唱响《我爱你中国》](https://so.toutiao.com/search?keyword=初雪下清华学子唱响《我爱你中国》)
1. [车主一觉醒来发现车被冻成“冰雕”](https://so.toutiao.com/search?keyword=车主一觉醒来发现车被冻成“冰雕”)
1. [海军发言人回应现在有多少艘万吨大驱](https://so.toutiao.com/search?keyword=海军发言人回应现在有多少艘万吨大驱)
1. [全球交易所纷纷加时散户还熬得住吗](https://so.toutiao.com/search?keyword=全球交易所纷纷加时散户还熬得住吗)
1. [中俄阿三国飞行表演队将共舞蓝天](https://so.toutiao.com/search?keyword=中俄阿三国飞行表演队将共舞蓝天)
1. [小猫穿羽绒服出门赏雪](https://so.toutiao.com/search?keyword=小猫穿羽绒服出门赏雪)
1. [神秘美国政府飞机夜间降落莫斯科](https://so.toutiao.com/search?keyword=神秘美国政府飞机夜间降落莫斯科)
1. [大漠叔叔体验空军招飞](https://so.toutiao.com/search?keyword=大漠叔叔体验空军招飞)
1. [男子单打世界排名王楚钦升至第三](https://so.toutiao.com/search?keyword=男子单打世界排名王楚钦升至第三)
1. [国产新一代智能枪械有何特点](https://so.toutiao.com/search?keyword=国产新一代智能枪械有何特点)
1. [于东来发文自剖：35岁前心眼小爱计较](https://so.toutiao.com/search?keyword=于东来发文自剖：35岁前心眼小爱计较)
1. [广东局地最低3℃伴强对流天气](https://so.toutiao.com/search?keyword=广东局地最低3℃伴强对流天气)
1. [珠海航展南天门计划上新了哪些东西](https://so.toutiao.com/search?keyword=珠海航展南天门计划上新了哪些东西)
1. [特朗普回应华人厨师被殴打后身亡](https://so.toutiao.com/search?keyword=特朗普回应华人厨师被殴打后身亡)
1. [俞敏洪发文谈疝气手术感悟](https://so.toutiao.com/search?keyword=俞敏洪发文谈疝气手术感悟)
1. [博主：俄乌战场已成绞肉机](https://so.toutiao.com/search?keyword=博主：俄乌战场已成绞肉机)
1. [中方强烈谴责巴基斯坦恐袭事件](https://so.toutiao.com/search?keyword=中方强烈谴责巴基斯坦恐袭事件)
1. [女子雪夜赶去公司给流浪狗搭窝保温](https://so.toutiao.com/search?keyword=女子雪夜赶去公司给流浪狗搭窝保温)
1. [北方风雪后大学生艰难赶早八](https://so.toutiao.com/search?keyword=北方风雪后大学生艰难赶早八)
1. [歼15T搭载海太行发动机有何意义](https://so.toutiao.com/search?keyword=歼15T搭载海太行发动机有何意义)
1. [张雨霏谈与年轻队员沟通心得](https://so.toutiao.com/search?keyword=张雨霏谈与年轻队员沟通心得)
1. [俄中将盯中国武器40分钟](https://so.toutiao.com/search?keyword=俄中将盯中国武器40分钟)
1. [媒体：华人厨师之死暴露美国治安顽疾](https://so.toutiao.com/search?keyword=媒体：华人厨师之死暴露美国治安顽疾)
1. [王楚钦打崩张本智和](https://so.toutiao.com/search?keyword=王楚钦打崩张本智和)
1. [服务业扩能提质 拓展经济增长新空间](https://so.toutiao.com/search?keyword=服务业扩能提质%20拓展经济增长新空间)
1. [今日大雪](https://so.toutiao.com/search?keyword=今日大雪)
1. [内塔尼亚胡即将下台](https://so.toutiao.com/search?keyword=内塔尼亚胡即将下台)
1. [直击珠海航展战机飞行表演](https://so.toutiao.com/search?keyword=直击珠海航展战机飞行表演)
1. [王楚钦赛后采访顺走熊猫玩偶](https://so.toutiao.com/search?keyword=王楚钦赛后采访顺走熊猫玩偶)
1. [同行6.5万入手张雪机车放公司展厅](https://so.toutiao.com/search?keyword=同行6.5万入手张雪机车放公司展厅)
1. [沙特代表团称赞中国战机very good](https://so.toutiao.com/search?keyword=沙特代表团称赞中国战机very%20good)
1. [兰州70/80/90/00后退休时间表](https://so.toutiao.com/search?keyword=兰州70/80/90/00后退休时间表)
1. [中国科协：香蕉将会灭绝系谣言](https://so.toutiao.com/search?keyword=中国科协：香蕉将会灭绝系谣言)
1. [朝鲜电视台回顾金正恩访华](https://so.toutiao.com/search?keyword=朝鲜电视台回顾金正恩访华)
1. [孙颖莎最后一球王曼昱紧盯赛点](https://so.toutiao.com/search?keyword=孙颖莎最后一球王曼昱紧盯赛点)
1. [纽约市长回应华人厨师被殴身亡](https://so.toutiao.com/search?keyword=纽约市长回应华人厨师被殴身亡)
1. [美股23小时交易制度意味什么](https://so.toutiao.com/search?keyword=美股23小时交易制度意味什么)
1. [大雪节气的五个反常识](https://so.toutiao.com/search?keyword=大雪节气的五个反常识)
1. [老兵喊话有志青年：想参军我们都欢迎](https://so.toutiao.com/search?keyword=老兵喊话有志青年：想参军我们都欢迎)
1. [刘亦菲穿黑色蝴蝶吊带裙看赛车比赛](https://so.toutiao.com/search?keyword=刘亦菲穿黑色蝴蝶吊带裙看赛车比赛)
1. [到底是橘子还是桔子](https://so.toutiao.com/search?keyword=到底是橘子还是桔子)
1. [珠海发布致全体市民的倡议书](https://so.toutiao.com/search?keyword=珠海发布致全体市民的倡议书)
1. [观众登上4万吨级巨舰电梯哇声一片](https://so.toutiao.com/search?keyword=观众登上4万吨级巨舰电梯哇声一片)
1. [湖人险胜雷霆取两连胜](https://so.toutiao.com/search?keyword=湖人险胜雷霆取两连胜)
1. [吴宜泽不敌特鲁姆普无缘英锦赛冠军](https://so.toutiao.com/search?keyword=吴宜泽不敌特鲁姆普无缘英锦赛冠军)
1. [店员称不喊欢迎光临会被扣钱甚至辞退](https://so.toutiao.com/search?keyword=店员称不喊欢迎光临会被扣钱甚至辞退)
1. [孙颖莎：国乒有优势但非绝对优势](https://so.toutiao.com/search?keyword=孙颖莎：国乒有优势但非绝对优势)
1. [南北极端冷暖反差是怎么回事](https://so.toutiao.com/search?keyword=南北极端冷暖反差是怎么回事)
1. [安踏宣布张展硕成为品牌代言人](https://so.toutiao.com/search?keyword=安踏宣布张展硕成为品牌代言人)
1. [邓亚萍：林诗栋蒯曼配合越来越好](https://so.toutiao.com/search?keyword=邓亚萍：林诗栋蒯曼配合越来越好)
1. [00后女舰员称珠海舰大到迷路](https://so.toutiao.com/search?keyword=00后女舰员称珠海舰大到迷路)
1. [近距离观察歼-35A真机](https://so.toutiao.com/search?keyword=近距离观察歼-35A真机)
1. [比亚迪在日销量11月为何暴增](https://so.toutiao.com/search?keyword=比亚迪在日销量11月为何暴增)
1. [山东作家笔下的雪](https://so.toutiao.com/search?keyword=山东作家笔下的雪)
1. [美国证券交易所开启“23/5”交易模式](https://so.toutiao.com/search?keyword=美国证券交易所开启“23/5”交易模式)
1. [物业究竟有没有权管业主](https://so.toutiao.com/search?keyword=物业究竟有没有权管业主)
1. [成都高新办混团世界杯武侯区亏不亏](https://so.toutiao.com/search?keyword=成都高新办混团世界杯武侯区亏不亏)
1. [波黑展商驻足歼-35A前接连拍照称赞](https://so.toutiao.com/search?keyword=波黑展商驻足歼-35A前接连拍照称赞)
1. [36岁满头白发母亲坟前看望去世孩子](https://so.toutiao.com/search?keyword=36岁满头白发母亲坟前看望去世孩子)
1. [孙颖莎说特别感谢国乒男孩们](https://so.toutiao.com/search?keyword=孙颖莎说特别感谢国乒男孩们)
1. [唐斯突破造浓眉二加一](https://so.toutiao.com/search?keyword=唐斯突破造浓眉二加一)
1. [舰载机飞行员：有幸出生在中国](https://so.toutiao.com/search?keyword=舰载机飞行员：有幸出生在中国)
1. [孙颖莎王楚钦分享夺冠喜悦](https://so.toutiao.com/search?keyword=孙颖莎王楚钦分享夺冠喜悦)
1. [医生提醒大雪节气忌盲目“大补”](https://so.toutiao.com/search?keyword=医生提醒大雪节气忌盲目“大补”)
1. [北方大范围降雪严寒 南方高温转移](https://so.toutiao.com/search?keyword=北方大范围降雪严寒%20南方高温转移)
1. [视频还原华人厨师地铁遭袭经过](https://so.toutiao.com/search?keyword=视频还原华人厨师地铁遭袭经过)
1. [陆毅女儿陆雨萱登央视完成出道首秀](https://so.toutiao.com/search?keyword=陆毅女儿陆雨萱登央视完成出道首秀)
1. [北京交通部门高频循环除雪](https://so.toutiao.com/search?keyword=北京交通部门高频循环除雪)
1. [冬日美景邂逅诗意吕梁](https://so.toutiao.com/search?keyword=冬日美景邂逅诗意吕梁)
1. [珠海航展海陆空天重磅成果上新](https://so.toutiao.com/search?keyword=珠海航展海陆空天重磅成果上新)
1. [掌握这些日常细节轻松度过寒冬](https://so.toutiao.com/search?keyword=掌握这些日常细节轻松度过寒冬)
1. [梅德韦杰夫再次当选统俄党主席](https://so.toutiao.com/search?keyword=梅德韦杰夫再次当选统俄党主席)
1. [读懂中国经济发展中的“政策耐心”](https://so.toutiao.com/search?keyword=读懂中国经济发展中的“政策耐心”)
1. [唐国强时隔32年再演诸葛亮](https://so.toutiao.com/search?keyword=唐国强时隔32年再演诸葛亮)
1. [国乒混团世界杯四连冠](https://so.toutiao.com/search?keyword=国乒混团世界杯四连冠)
1. [牛弹琴：42岁华人厨师的命震醒无数人](https://so.toutiao.com/search?keyword=牛弹琴：42岁华人厨师的命震醒无数人)
1. [中纪委网站：沈晓明被查表明有腐必反](https://so.toutiao.com/search?keyword=中纪委网站：沈晓明被查表明有腐必反)
1. [女孩退婚未退20万彩礼反诉男方强奸](https://so.toutiao.com/search?keyword=女孩退婚未退20万彩礼反诉男方强奸)
1. [天安门武警雪中站成最美风景](https://so.toutiao.com/search?keyword=天安门武警雪中站成最美风景)
1. [高铁一等座女乘客脱鞋翘脚上桌板](https://so.toutiao.com/search?keyword=高铁一等座女乘客脱鞋翘脚上桌板)
1. [科学家发现月球地下的神秘热源](https://so.toutiao.com/search?keyword=科学家发现月球地下的神秘热源)
1. [刘宇宁在健身房遭私生饭偷拍](https://so.toutiao.com/search?keyword=刘宇宁在健身房遭私生饭偷拍)
1. [橘子还是桔子 到底哪个才规范](https://so.toutiao.com/search?keyword=橘子还是桔子%20到底哪个才规范)
1. [男子腹痛进ICU体内抽出黑色液体](https://so.toutiao.com/search?keyword=男子腹痛进ICU体内抽出黑色液体)
1. [白银为什么暴跌](https://so.toutiao.com/search?keyword=白银为什么暴跌)
1. [男子毕业22年后偶遇老师被喊出名字](https://so.toutiao.com/search?keyword=男子毕业22年后偶遇老师被喊出名字)
1. [专家：AI来了不止外语专业会消失](https://so.toutiao.com/search?keyword=专家：AI来了不止外语专业会消失)
1. [宝来与CC为何倒在同一个月](https://so.toutiao.com/search?keyword=宝来与CC为何倒在同一个月)
1. [媒体评选手多次向志愿者喷吐饮料](https://so.toutiao.com/search?keyword=媒体评选手多次向志愿者喷吐饮料)
1. [南京零元面馆沿街店铺均关店](https://so.toutiao.com/search?keyword=南京零元面馆沿街店铺均关店)
1. [12月10日油价涨不涨](https://so.toutiao.com/search?keyword=12月10日油价涨不涨)
1. [黄金会重演2020年一幕吗](https://so.toutiao.com/search?keyword=黄金会重演2020年一幕吗)
1. [中纪委机关刊：必须着力解决潜规则](https://so.toutiao.com/search?keyword=中纪委机关刊：必须着力解决潜规则)
1. [珠海航展为何不怕泄密](https://so.toutiao.com/search?keyword=珠海航展为何不怕泄密)
1. [吉利星越L PLUS正式上市](https://so.toutiao.com/search?keyword=吉利星越L%20PLUS正式上市)
1. [徐冬冬宣布明年退出演员行业](https://so.toutiao.com/search?keyword=徐冬冬宣布明年退出演员行业)
1. [辽宁鞍山全市中小学幼儿园停课一天](https://so.toutiao.com/search?keyword=辽宁鞍山全市中小学幼儿园停课一天)
1. [中国亮出无人机蜂群硬核攻防体系](https://so.toutiao.com/search?keyword=中国亮出无人机蜂群硬核攻防体系)
1. [司机停车礼让 人民子弟兵在雪中回礼](https://so.toutiao.com/search?keyword=司机停车礼让%20人民子弟兵在雪中回礼)
1. [多家中小银行为何下调存款利率](https://so.toutiao.com/search?keyword=多家中小银行为何下调存款利率)
1. [斯诺克要成我们新国球了吗](https://so.toutiao.com/search?keyword=斯诺克要成我们新国球了吗)
1. [四川舰做好入列准备意味着什么](https://so.toutiao.com/search?keyword=四川舰做好入列准备意味着什么)
1. [王自如说iPhone Duo仍是社交货币](https://so.toutiao.com/search?keyword=王自如说iPhone%20Duo仍是社交货币)
1. [安徽南北冰火两重天](https://so.toutiao.com/search?keyword=安徽南北冰火两重天)
1. [AI还没动手比特币为什么先崩了](https://so.toutiao.com/search?keyword=AI还没动手比特币为什么先崩了)
1. [男子小腿发胀发麻确诊肺栓塞](https://so.toutiao.com/search?keyword=男子小腿发胀发麻确诊肺栓塞)
1. [莫斯科再遭大规模无人机袭击](https://so.toutiao.com/search?keyword=莫斯科再遭大规模无人机袭击)
1. [工业废渣竟流入住宅小区掺进路基](https://so.toutiao.com/search?keyword=工业废渣竟流入住宅小区掺进路基)
1. [欧盟为何不敢坐实“针对中国”](https://so.toutiao.com/search?keyword=欧盟为何不敢坐实“针对中国”)
1. [国乒混团世界杯11连胜夺冠](https://so.toutiao.com/search?keyword=国乒混团世界杯11连胜夺冠)
1. [何为优质晚年](https://so.toutiao.com/search?keyword=何为优质晚年)
1. [北京降雪中轴线上添冬韵](https://so.toutiao.com/search?keyword=北京降雪中轴线上添冬韵)
1. [混团世界杯俄罗斯8-7绝杀法国](https://so.toutiao.com/search?keyword=混团世界杯俄罗斯8-7绝杀法国)
1. [山西大同漫天飞雪落上古寺城墙](https://so.toutiao.com/search?keyword=山西大同漫天飞雪落上古寺城墙)
1. [北京本月或有多次雨雪](https://so.toutiao.com/search?keyword=北京本月或有多次雨雪)
1. [欧盟为何执着于干预俄乌冲突](https://so.toutiao.com/search?keyword=欧盟为何执着于干预俄乌冲突)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Mon Dec 07 2026 19:27:58 GMT+0800 (China Standard Time) -->

1. [小林制药毒保健品已致数百人死亡](https://www.zhihu.com/search?q=%E5%B0%8F%E6%9E%97%E5%88%B6%E8%8D%AF%E6%AF%92%E4%BF%9D%E5%81%A5%E5%93%81%E5%B7%B2%E8%87%B4%E6%95%B0%E7%99%BE%E4%BA%BA%E6%AD%BB%E4%BA%A1)
1. [福建隧道火灾致26死](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB)
1. [27天女婴候诊插队无果夭折](https://www.zhihu.com/search?q=27%E5%A4%A9%E5%A5%B3%E5%A9%B4%E5%80%99%E8%AF%8A%E6%8F%92%E9%98%9F%E6%97%A0%E6%9E%9C%E5%A4%AD%E6%8A%98)
1. [美航逼华人女子降舱给白人让座](https://www.zhihu.com/search?q=%E7%BE%8E%E8%88%AA%E9%80%BC%E5%8D%8E%E4%BA%BA%E5%A5%B3%E5%AD%90%E9%99%8D%E8%88%B1%E7%BB%99%E7%99%BD%E4%BA%BA%E8%AE%A9%E5%BA%A7)
1. [江西萍乡一烟花爆竹厂发生爆炸](https://www.zhihu.com/search?q=%E6%B1%9F%E8%A5%BF%E8%90%8D%E4%B9%A1%E4%B8%80%E7%83%9F%E8%8A%B1%E7%88%86%E7%AB%B9%E5%8E%82%E5%8F%91%E7%94%9F%E7%88%86%E7%82%B8)
1. [黄仁勋被问觉得猫王还活着吗](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E8%A2%AB%E9%97%AE%E8%A7%89%E5%BE%97%E7%8C%AB%E7%8E%8B%E8%BF%98%E6%B4%BB%E7%9D%80%E5%90%97)
1. [黄仁勋安全许可已被撤销](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80)
1. [特朗普回应华人厨师被殴身亡](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E8%BA%AB%E4%BA%A1)
1. [黄仁勋离职概率再飙升](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E7%A6%BB%E8%81%8C%E6%A6%82%E7%8E%87%E5%86%8D%E9%A3%99%E5%8D%87)
1. [吴彦祖自曝患冒充者综合征](https://www.zhihu.com/search?q=%E5%90%B4%E5%BD%A6%E7%A5%96%E8%87%AA%E6%9B%9D%E6%82%A3%E5%86%92%E5%85%85%E8%80%85%E7%BB%BC%E5%90%88%E5%BE%81)
1. [比特币跌破4.1万美元](https://www.zhihu.com/search?q=%E6%AF%94%E7%89%B9%E5%B8%81%E8%B7%8C%E7%A0%B44.1%E4%B8%87%E7%BE%8E%E5%85%83)
1. [饶毅个人公众号被禁止关注](https://www.zhihu.com/search?q=%E9%A5%B6%E6%AF%85%E4%B8%AA%E4%BA%BA%E5%85%AC%E4%BC%97%E5%8F%B7%E8%A2%AB%E7%A6%81%E6%AD%A2%E5%85%B3%E6%B3%A8)
1. [珠海航展](https://www.zhihu.com/search?q=%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95)
1. [北方多地下雪](https://www.zhihu.com/search?q=%E5%8C%97%E6%96%B9%E5%A4%9A%E5%9C%B0%E4%B8%8B%E9%9B%AA)
1. [沈海高速隧道事故5人被控制](https://www.zhihu.com/search?q=%E6%B2%88%E6%B5%B7%E9%AB%98%E9%80%9F%E9%9A%A7%E9%81%93%E4%BA%8B%E6%95%855%E4%BA%BA%E8%A2%AB%E6%8E%A7%E5%88%B6)
1. [美股交易将与A股重合3.5小时](https://www.zhihu.com/search?q=%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E5%B0%86%E4%B8%8EA%E8%82%A1%E9%87%8D%E5%90%883.5%E5%B0%8F%E6%97%B6)
1. [河北秦皇岛昌黎发生3.3级地震](https://www.zhihu.com/search?q=%E6%B2%B3%E5%8C%97%E7%A7%A6%E7%9A%87%E5%B2%9B%E6%98%8C%E9%BB%8E%E5%8F%91%E7%94%9F3.3%E7%BA%A7%E5%9C%B0%E9%9C%87)
1. [国乒混团4连冠](https://www.zhihu.com/search?q=%E5%9B%BD%E4%B9%92%E6%B7%B7%E5%9B%A24%E8%BF%9E%E5%86%A0)
1. [2026珠海航展](https://www.zhihu.com/search?q=2026%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95)
1. [VOGUE编辑挂求职邮件](https://www.zhihu.com/search?q=VOGUE%E7%BC%96%E8%BE%91%E6%8C%82%E6%B1%82%E8%81%8C%E9%82%AE%E4%BB%B6)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Tue Dec 08 2026 05:58:49 GMT+0800 (China Standard Time) -->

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
1. [儿子今年初二，最近我发现他偷偷吸烟，告诉他太小不能吸，他说朋友都吸，我该怎么制止他？](https://www.zhihu.com/question/2112914618263905800)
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
<!-- 最后更新时间 Tue Dec 08 2026 07:53:34 GMT+0800 (China Standard Time) -->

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
