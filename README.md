# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-07 16:16:42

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
<!-- 最后更新时间 Mon Dec 07 2026 10:51:42 GMT+0800 (China Standard Time) -->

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
1. [海军发言人回应现在有多少艘万吨大驱](https://so.toutiao.com/search?keyword=海军发言人回应现在有多少艘万吨大驱)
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
<!-- 最后更新时间 Mon Dec 07 2026 16:16:42 GMT+0800 (China Standard Time) -->

1. [华人厨师在纽约地铁遇袭身亡后，特朗普喊话称可帮助纽约摆脱犯罪，释放了什么信号？这是在避重就轻吗？](https://www.zhihu.com/question/2113205883715055900)
1. [3 元苹果裹糖衣卖 20 元成网红爆款，这类网红甜品为何多是一阵风？](https://www.zhihu.com/question/2111614666438881500)
1. [量子纠缠现象太神奇了，两个粒子能瞬间相互影响，哪怕离得超级远，这背后的原理是什么呢？](https://www.zhihu.com/question/1896276750821995000)
1. [为什么家财万贯的奇异博士，只是因为遭遇了一场小车祸导致手骨折了，就彻底返贫了呢？](https://www.zhihu.com/question/1986437554686431200)
1. [姚安娜有什么品牌号召力，为什么那么多企业找她代言？](https://www.zhihu.com/question/2109702846753121500)
1. [内塔尼亚胡将下台，对手已成功组阁，意味着什么？以色列政局将发生哪些变化？](https://www.zhihu.com/question/2113185922208626000)
1. [iPhone18 全球首发 9G 内存，苹果推出 9G 这种特殊内存规格有哪些考量？](https://www.zhihu.com/question/2111015419473565400)
1. [顺丰回应子公司被暂停军采资格，已成立专项工作组，如实配合核查，此事对顺丰影响有多大？](https://www.zhihu.com/question/2112167218247229700)
1. [杨鸣称中国篮球逐渐足球化失去造血能力，换什么教练都意义不大，该观点是否点中男篮现存核心问题？](https://www.zhihu.com/question/2113080754032924400)
1. [一个跟你关系不好的同事对你说「你是垃圾袋吗？这么能装」，该怎么回怼她？](https://www.zhihu.com/question/9777050257)
1. [工行 2025 年总资产达 53.48 万亿，成全球首家突破 50 万亿的银行，怎样解读这一业绩？](https://www.zhihu.com/question/2021335803838685200)
1. [美股「通宵交易」倒计时，超四分之三的美国买方交易员反对，亚洲资金成争夺焦点，对全球资产定价有何影响？](https://www.zhihu.com/question/2112662080553862400)
1. [如何看待食贫道新上线的纪录片《何以当归2》？从片中我们能窥见台湾青年怎样的精神状态？](https://www.zhihu.com/question/2108304081697633300)
1. [为什么Kimi K3总是用英语思考？](https://www.zhihu.com/question/2063683312636392400)
1. [莫斯科再遭 484 架无人机大规模袭击，其中大部分在远距离被摧毁，将对战争局势造成哪些影响？](https://www.zhihu.com/question/2113176677236990200)
1. [娃哈哈下沙基地被曝多产线停摆，员工待岗收入锐减，部分或按0.6N签离职，大桶水出现缺货，具体情况如何？](https://www.zhihu.com/question/2112694103788017000)
1. [如何向孩子解释住在雪屋里的人冷不冷？生火的话冰屋会融化吗？](https://www.zhihu.com/question/565186960)
1. [靠 Vibe Coding 完成整个项目，却看不懂大部分代码，这样的路能走多远？](https://www.zhihu.com/question/2063023032499704300)
1. [《欢迎来龙餐馆》里的托尼王为什么一再强调自己是一等兵？](https://www.zhihu.com/question/2075597769159591400)
1. [甲亢哥抵达上海，在外滩打太极、跳闪身步，他这次亚洲之行有哪些看点？](https://www.zhihu.com/question/2112621340259907300)
1. [如何看待媒体称「国家队入市不是为了赚钱，而是带着打破市场极度悲观情绪循环的使命入市的」？](https://www.zhihu.com/question/2113229406198162200)
1. [以后「帮人清理 AI 烂摊子」会成为一门生意吗？](https://www.zhihu.com/question/2111523113225512400)
1. [2627赛季NBA常规赛湖人 117:113 雷霆，如何评价这场比赛？](https://www.zhihu.com/question/2113184274962827300)
1. [福特全球召回近 80 万辆车，催化器裂纹或致废气入舱，已有死亡案例，风险有多严重？](https://www.zhihu.com/question/2112110563501274000)
1. [如何评价《道诡异仙》动画版《火旺》?](https://www.zhihu.com/question/1943323015950599000)
1. [《白银之城》公测在即，对此你有什么期待？](https://www.zhihu.com/question/2112194120584384800)
1. [为什么当妈的总是把自己的焦虑投射到孩子身上搞得整个家都很压抑？](https://www.zhihu.com/question/2111297110201128700)
1. [为了一口「好吃的」，你最远去过哪里打卡？](https://www.zhihu.com/question/1892672623722332200)
1. [为什么古人只要从文写字就很漂亮？](https://www.zhihu.com/question/403730788)
1. [吴彦祖入行 30 年拍 70 多部电影，称无作品真正代表自己，如何看待这份自我要求？](https://www.zhihu.com/question/2111430604893984500)
1. [「天使女孩」蓝妮妮账号停更数月，家人称孩子大了不愿被拍，但没收入焦虑孩子未来，这种困境有啥办法解决吗？](https://www.zhihu.com/question/2112164665505731300)
1. [美航逼华人女子从头等舱降舱给白人让座，事后仅额外补偿300美元旅行抵用金，这合理吗？当事人该如何维权？](https://www.zhihu.com/question/2112651933676861000)
1. [网友拆快递手脚脸被玻璃纤维扎伤，商家赔600元，合理吗？暴露了背后哪些问题？被玻璃纤维扎伤后应怎么办？](https://www.zhihu.com/question/2111855711206630100)
1. [神舟二十三号返回舱落地后为何01号航天员连喊好几遍“发"？](https://www.zhihu.com/question/2110792657110880800)
1. [一个人的发型会影响整体颜值吗？](https://www.zhihu.com/question/2074463021548806700)
1. [教育部宣布中小学幼儿园全面设置公安机关护学岗，这一政策落地有哪些难点？警力是否足够支撑？](https://www.zhihu.com/question/2112344261580670200)
1. [怎么看谷歌 DeepMind 正在用 AI 大规模审核人类数学论文，发现错误并构造反例？](https://www.zhihu.com/question/2112841219906736400)
1. [吴彦祖自曝因没有专业学过表演自卑，患「冒充者综合征」，什么是冒充者综合征？会有哪些表现？](https://www.zhihu.com/question/2112546575939659000)
1. [怎么看抖音 CLI 上线 12 小时后，功能被大幅度削减，核心能力几乎被砍光？](https://www.zhihu.com/question/2112618749786329300)
1. [杨超越凭《今天是太阳雨》演技口碑逆袭，算角色适配还是演技真的实现了突破？](https://www.zhihu.com/question/2105914711619397600)
1. [经常熬夜的人身体损失了什么？](https://www.zhihu.com/question/57235424)
1. [东北娃发烧对黄桃罐头有「执念」，这反映了东北地区怎样的饮食文化？](https://www.zhihu.com/question/1990984882067890400)
1. [新华社发文《国际「油荒」下，中国为何不慌？》，中国是如何抵御全球能源价格波动的？](https://www.zhihu.com/question/2112467866675172600)
1. [槟榔破坏口腔黏膜，康复新液修复口腔黏膜，那为啥这么多年过去槟榔公司还没推出康复新液版槟榔？](https://www.zhihu.com/question/2111883353607763500)
1. [沈海高速吉坑隧道车祸，货车车轮起火引燃车载编织袋，造成大量浓烟，轮胎起火可能原因是啥？暴露出哪些问题？](https://www.zhihu.com/question/2112573170251330000)
1. [为啥 AI 剧里的人脸长得都很像？是训练素材或模型局限只能生成这样的，还是工作人员偷懒只生成这样的？](https://www.zhihu.com/question/2110839680786875000)
1. [大衣怎么就突然卖不动了，你认为人们不买大衣的原因是什么？](https://www.zhihu.com/question/2111215123067048400)
1. [特种兵每天训练那么严重，会给身体留下后遗症吗？](https://www.zhihu.com/question/2010024709601894400)
1. [成都混团世界杯决赛，中国队以 8:1 战胜劲敌日本队，收获四连冠，如何评价这场对决？](https://www.zhihu.com/question/2112834756408767200)
1. [比尔盖茨炮轰马斯克，双方互指「不是好人」，如何看待这场公开争执？两人有何恩怨？](https://www.zhihu.com/question/2112570788415017700)
1. [一身神装的张无忌，打个“速成班”周芷若，咋就那么费劲呢？](https://www.zhihu.com/question/1992976297853462300)
1. [如何看待《复仇者联盟 5》预售首日不到 12 小时票房突破 6000 万，已经拿下 12 月票房冠军？](https://www.zhihu.com/question/2112271493606536700)
1. [英伟达推迟提交10‑Q季报，称内控存在重大缺陷，股价下跌近8%，影响有多大？英伟达可能会做哪些调整？](https://www.zhihu.com/question/2112321945593181700)
1. [同样拥有租界历史，为何武汉没有形成像上海、天津那样有影响力的本土化西餐传统?](https://www.zhihu.com/question/2110301779854415600)
1. [白月光烂掉是什么感觉？](https://www.zhihu.com/question/1897126780223067600)
1. [为什么倚天中，张三丰一生心血创出的武功太极拳剑不如九阴中最下乘的武学？](https://www.zhihu.com/question/2000248993305892400)
1. [日本的地铁车站和民宅这么近距离是如何处理噪音和震动等问题的？](https://www.zhihu.com/question/9311150998)
1. [想学量子力学，线性代数需要学成什么水平？](https://www.zhihu.com/question/1997816840999682600)
1. [张雪峰离世后，武亮称压力很大，峰学蔚来或将更多拥抱 AI，公司能摆脱对张雪峰个人 IP 的依赖吗？](https://www.zhihu.com/question/2111721410225894700)
1. [除了熟知的那些关于明朝的谣言，还有哪些被大众接受，但实际上是造谣的呢？](https://www.zhihu.com/question/2096596334224712000)
1. [怎么可以做到上班不烦躁？](https://www.zhihu.com/question/1956688852690408000)
1. [现在还有正经写传统科幻的作者或作品吗？](https://www.zhihu.com/question/2083987871225091000)
1. [中国什么时间能迎来科幻片大爆发？](https://www.zhihu.com/question/2111846080329544000)
1. [北京城区迎来今冬首场降雪，短时内遍地银装，你那里雪大吗？拍到了哪些好看的雪景？](https://www.zhihu.com/question/2112887395834263300)
1. [为什么机加工国标误差定的那么严格啊？](https://www.zhihu.com/question/13241430560)
1. [巴菲特在投资之外，有哪些真正值得普通人借鉴的人生经验？](https://www.zhihu.com/question/2111362805760619300)
1. [张雪宣布新厂将开工，投资超 9 亿元，年产能 50 万台，这对机车行业来说意味着什么？](https://www.zhihu.com/question/2111131872831062300)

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
<!-- 最后更新时间 Mon Dec 07 2026 17:58:34 GMT+0800 (China Standard Time) -->

1. [习近平主持党外人士座谈会](https://s.weibo.com//weibo?q=%23%E4%B9%A0%E8%BF%91%E5%B9%B3%E4%B8%BB%E6%8C%81%E5%85%9A%E5%A4%96%E4%BA%BA%E5%A3%AB%E5%BA%A7%E8%B0%88%E4%BC%9A%23&Refer=new_time)
1. [大连公交雪天打滑全车人一起蹦](https://s.weibo.com//weibo?q=%E5%A4%A7%E8%BF%9E%E5%85%AC%E4%BA%A4%E9%9B%AA%E5%A4%A9%E6%89%93%E6%BB%91%E5%85%A8%E8%BD%A6%E4%BA%BA%E4%B8%80%E8%B5%B7%E8%B9%A6&t=31&band_rank=1&Refer=top)
1. [女子被捂死扔下楼男友从无罪改判死缓](https://s.weibo.com//weibo?q=%23%E5%A5%B3%E5%AD%90%E8%A2%AB%E6%8D%82%E6%AD%BB%E6%89%94%E4%B8%8B%E6%A5%BC%E7%94%B7%E5%8F%8B%E4%BB%8E%E6%97%A0%E7%BD%AA%E6%94%B9%E5%88%A4%E6%AD%BB%E7%BC%93%23&t=31&band_rank=2&Refer=top)
1. [珠海航展这一幕让人热血沸腾](https://s.weibo.com//weibo?q=%23%E7%8F%A0%E6%B5%B7%E8%88%AA%E5%B1%95%E8%BF%99%E4%B8%80%E5%B9%95%E8%AE%A9%E4%BA%BA%E7%83%AD%E8%A1%80%E6%B2%B8%E8%85%BE%23&t=31&band_rank=3&Refer=top)
1. [赵丽颖说这波热度送姐妹](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E8%AF%B4%E8%BF%99%E6%B3%A2%E7%83%AD%E5%BA%A6%E9%80%81%E5%A7%90%E5%A6%B9%23&t=31&band_rank=4&Refer=top)
1. [两名试飞员牺牲前说再做一遍一二三](https://s.weibo.com//weibo?q=%E4%B8%A4%E5%90%8D%E8%AF%95%E9%A3%9E%E5%91%98%E7%89%BA%E7%89%B2%E5%89%8D%E8%AF%B4%E5%86%8D%E5%81%9A%E4%B8%80%E9%81%8D%E4%B8%80%E4%BA%8C%E4%B8%89&t=31&band_rank=5&Refer=top)
1. [田曦薇坐主桌争议](https://s.weibo.com//weibo?q=%E7%94%B0%E6%9B%A6%E8%96%87%E5%9D%90%E4%B8%BB%E6%A1%8C%E4%BA%89%E8%AE%AE&t=31&band_rank=6&Refer=top)
1. [WTT香港总决赛男女单签表](https://s.weibo.com//weibo?q=%23WTT%E9%A6%99%E6%B8%AF%E6%80%BB%E5%86%B3%E8%B5%9B%E7%94%B7%E5%A5%B3%E5%8D%95%E7%AD%BE%E8%A1%A8%23&t=31&band_rank=7&Refer=top)
1. [小米18](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%B1%B318&t=31&band_rank=8&Refer=top)
1. [遇害厨师75岁母亲11岁儿子仍在中国](https://s.weibo.com//weibo?q=%E9%81%87%E5%AE%B3%E5%8E%A8%E5%B8%8875%E5%B2%81%E6%AF%8D%E4%BA%B211%E5%B2%81%E5%84%BF%E5%AD%90%E4%BB%8D%E5%9C%A8%E4%B8%AD%E5%9B%BD&t=31&band_rank=9&Refer=top)
1. [TEC试训](https://s.weibo.com//weibo?q=%23TEC%E8%AF%95%E8%AE%AD%23&t=31&band_rank=10&Refer=top)
1. [SM发声明](https://s.weibo.com//weibo?q=SM%E5%8F%91%E5%A3%B0%E6%98%8E&t=31&band_rank=11&Refer=top)
1. [体坛](https://s.weibo.com//weibo?q=%E4%BD%93%E5%9D%9B&t=31&band_rank=12&Refer=top)
1. [特朗普批准为遇害华人厨师家属发签证](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E6%89%B9%E5%87%86%E4%B8%BA%E9%81%87%E5%AE%B3%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E5%AE%B6%E5%B1%9E%E5%8F%91%E7%AD%BE%E8%AF%81%23&t=31&band_rank=13&Refer=top)
1. [努力稳住房地产市场](https://s.weibo.com//weibo?q=%E5%8A%AA%E5%8A%9B%E7%A8%B3%E4%BD%8F%E6%88%BF%E5%9C%B0%E4%BA%A7%E5%B8%82%E5%9C%BA&t=31&band_rank=14&Refer=top)
1. [年前出考研成绩](https://s.weibo.com//weibo?q=%E5%B9%B4%E5%89%8D%E5%87%BA%E8%80%83%E7%A0%94%E6%88%90%E7%BB%A9&t=31&band_rank=15&Refer=top)
1. [SM回应jayjay和yuha恋情](https://s.weibo.com//weibo?q=SM%E5%9B%9E%E5%BA%94jayjay%E5%92%8Cyuha%E6%81%8B%E6%83%85&t=31&band_rank=16&Refer=top)
1. [陈赫录制五哈第七次受伤](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E5%BD%95%E5%88%B6%E4%BA%94%E5%93%88%E7%AC%AC%E4%B8%83%E6%AC%A1%E5%8F%97%E4%BC%A4%23&t=31&band_rank=17&Refer=top)
1. [袁记云饺卖的其实不是饺子](https://s.weibo.com//weibo?q=%23%E8%A2%81%E8%AE%B0%E4%BA%91%E9%A5%BA%E5%8D%96%E7%9A%84%E5%85%B6%E5%AE%9E%E4%B8%8D%E6%98%AF%E9%A5%BA%E5%AD%90%23&t=31&band_rank=18&Refer=top)
1. [许飞上boss给自己找英语老师](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E4%B8%8Aboss%E7%BB%99%E8%87%AA%E5%B7%B1%E6%89%BE%E8%8B%B1%E8%AF%AD%E8%80%81%E5%B8%88%23&t=31&band_rank=19&Refer=top)
1. [英伟达80天回本华为200天](https://s.weibo.com//weibo?q=%E8%8B%B1%E4%BC%9F%E8%BE%BE80%E5%A4%A9%E5%9B%9E%E6%9C%AC%E5%8D%8E%E4%B8%BA200%E5%A4%A9&t=31&band_rank=20&Refer=top)
1. [原来物业最怕的是精准投诉](https://s.weibo.com//weibo?q=%E5%8E%9F%E6%9D%A5%E7%89%A9%E4%B8%9A%E6%9C%80%E6%80%95%E7%9A%84%E6%98%AF%E7%B2%BE%E5%87%86%E6%8A%95%E8%AF%89&t=31&band_rank=21&Refer=top)
1. [甲亢哥中国行直播](https://s.weibo.com//weibo?q=%E7%94%B2%E4%BA%A2%E5%93%A5%E4%B8%AD%E5%9B%BD%E8%A1%8C%E7%9B%B4%E6%92%AD&t=31&band_rank=22&Refer=top)
1. [陈赫瘦成刀郎了](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E7%98%A6%E6%88%90%E5%88%80%E9%83%8E%E4%BA%86%23&t=31&band_rank=23&Refer=top)
1. [歼35A表演瞬间拉出马赫环](https://s.weibo.com//weibo?q=%23%E6%AD%BC35A%E8%A1%A8%E6%BC%94%E7%9E%AC%E9%97%B4%E6%8B%89%E5%87%BA%E9%A9%AC%E8%B5%AB%E7%8E%AF%23&t=31&band_rank=24&Refer=top)
1. [华为险胜苹果拿下第一](https://s.weibo.com//weibo?q=%E5%8D%8E%E4%B8%BA%E9%99%A9%E8%83%9C%E8%8B%B9%E6%9E%9C%E6%8B%BF%E4%B8%8B%E7%AC%AC%E4%B8%80&t=31&band_rank=25&Refer=top)
1. [特朗普回应华人厨师被殴打后身亡](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E6%89%93%E5%90%8E%E8%BA%AB%E4%BA%A1%23&t=31&band_rank=26&Refer=top)
1. [甲亢哥中国手机掉海里又收到一个](https://s.weibo.com//weibo?q=%23%E7%94%B2%E4%BA%A2%E5%93%A5%E4%B8%AD%E5%9B%BD%E6%89%8B%E6%9C%BA%E6%8E%89%E6%B5%B7%E9%87%8C%E5%8F%88%E6%94%B6%E5%88%B0%E4%B8%80%E4%B8%AA%23&t=31&band_rank=27&Refer=top)
1. [赵丽颖现在的经纪人是闺蜜刘珂](https://s.weibo.com//weibo?q=%23%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%8E%B0%E5%9C%A8%E7%9A%84%E7%BB%8F%E7%BA%AA%E4%BA%BA%E6%98%AF%E9%97%BA%E8%9C%9C%E5%88%98%E7%8F%82%23&t=31&band_rank=28&Refer=top)
1. [王牌10阵容](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E7%89%8C10%E9%98%B5%E5%AE%B9%23&t=31&band_rank=29&Refer=top)
1. [现在就出发4大爆综](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914%E5%A4%A7%E7%88%86%E7%BB%BC%23&t=31&band_rank=30&Refer=top)
1. [吴宣仪回应脸肿么了](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%A3%E4%BB%AA%E5%9B%9E%E5%BA%94%E8%84%B8%E8%82%BF%E4%B9%88%E4%BA%86%23&t=31&band_rank=31&Refer=top)
1. [李昀锐闪购步出现人传人现象](https://s.weibo.com//weibo?q=%23%E6%9D%8E%E6%98%80%E9%94%90%E9%97%AA%E8%B4%AD%E6%AD%A5%E5%87%BA%E7%8E%B0%E4%BA%BA%E4%BC%A0%E4%BA%BA%E7%8E%B0%E8%B1%A1%23&t=31&band_rank=32&Refer=top)
1. [公司发小狗离职要上交](https://s.weibo.com//weibo?q=%E5%85%AC%E5%8F%B8%E5%8F%91%E5%B0%8F%E7%8B%97%E7%A6%BB%E8%81%8C%E8%A6%81%E4%B8%8A%E4%BA%A4&t=31&band_rank=33&Refer=top)
1. [舟山马拉松选手喷吐志愿者被禁赛](https://s.weibo.com//weibo?q=%E8%88%9F%E5%B1%B1%E9%A9%AC%E6%8B%89%E6%9D%BE%E9%80%89%E6%89%8B%E5%96%B7%E5%90%90%E5%BF%97%E6%84%BF%E8%80%85%E8%A2%AB%E7%A6%81%E8%B5%9B&t=31&band_rank=34&Refer=top)
1. [杨紫刘诗诗共同经纪人](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E7%B4%AB%E5%88%98%E8%AF%97%E8%AF%97%E5%85%B1%E5%90%8C%E7%BB%8F%E7%BA%AA%E4%BA%BA%23&t=31&band_rank=35&Refer=top)
1. [众星为纽约遇害华人厨师发声](https://s.weibo.com//weibo?q=%23%E4%BC%97%E6%98%9F%E4%B8%BA%E7%BA%BD%E7%BA%A6%E9%81%87%E5%AE%B3%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E5%8F%91%E5%A3%B0%23&t=31&band_rank=36&Refer=top)
1. [教育部发布2027届毕业生就业通知](https://s.weibo.com//weibo?q=%E6%95%99%E8%82%B2%E9%83%A8%E5%8F%91%E5%B8%832027%E5%B1%8A%E6%AF%95%E4%B8%9A%E7%94%9F%E5%B0%B1%E4%B8%9A%E9%80%9A%E7%9F%A5&t=31&band_rank=37&Refer=top)
1. [美股见证历史](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E8%82%A1%E8%A7%81%E8%AF%81%E5%8E%86%E5%8F%B2%23&t=31&band_rank=38&Refer=top)
1. [厉娜一赚到钱就去给自己买衣服](https://s.weibo.com//weibo?q=%23%E5%8E%89%E5%A8%9C%E4%B8%80%E8%B5%9A%E5%88%B0%E9%92%B1%E5%B0%B1%E5%8E%BB%E7%BB%99%E8%87%AA%E5%B7%B1%E4%B9%B0%E8%A1%A3%E6%9C%8D%23&t=31&band_rank=39&Refer=top)
1. [许飞没工作最关心的人是刘耀文](https://s.weibo.com//weibo?q=%23%E8%AE%B8%E9%A3%9E%E6%B2%A1%E5%B7%A5%E4%BD%9C%E6%9C%80%E5%85%B3%E5%BF%83%E7%9A%84%E4%BA%BA%E6%98%AF%E5%88%98%E8%80%80%E6%96%87%23&t=31&band_rank=40&Refer=top)
1. [增程车翻红能持续多久](https://s.weibo.com//weibo?q=%23%E5%A2%9E%E7%A8%8B%E8%BD%A6%E7%BF%BB%E7%BA%A2%E8%83%BD%E6%8C%81%E7%BB%AD%E5%A4%9A%E4%B9%85%23&t=31&band_rank=41&Refer=top)
1. [韩国男星kenjeong为梁杰才捐款第一](https://s.weibo.com//weibo?q=%23%E9%9F%A9%E5%9B%BD%E7%94%B7%E6%98%9Fkenjeong%E4%B8%BA%E6%A2%81%E6%9D%B0%E6%89%8D%E6%8D%90%E6%AC%BE%E7%AC%AC%E4%B8%80%23&t=31&band_rank=42&Refer=top)
1. [张凌赫 天算](https://s.weibo.com//weibo?q=%E5%BC%A0%E5%87%8C%E8%B5%AB%20%E5%A4%A9%E7%AE%97&t=31&band_rank=43&Refer=top)
1. [曝AL围绕Hope重组](https://s.weibo.com//weibo?q=%23%E6%9B%9DAL%E5%9B%B4%E7%BB%95Hope%E9%87%8D%E7%BB%84%23&t=31&band_rank=44&Refer=top)
1. [美国男子地铁被刺身亡视频曝光](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E5%9B%BD%E7%94%B7%E5%AD%90%E5%9C%B0%E9%93%81%E8%A2%AB%E5%88%BA%E8%BA%AB%E4%BA%A1%E8%A7%86%E9%A2%91%E6%9B%9D%E5%85%89%23&t=31&band_rank=45&Refer=top)
1. [孔令美回复谭松韵](https://s.weibo.com//weibo?q=%23%E5%AD%94%E4%BB%A4%E7%BE%8E%E5%9B%9E%E5%A4%8D%E8%B0%AD%E6%9D%BE%E9%9F%B5%23&t=31&band_rank=46&Refer=top)
1. [孙颖莎陈幸同香港总决赛首轮内战](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E9%99%88%E5%B9%B8%E5%90%8C%E9%A6%99%E6%B8%AF%E6%80%BB%E5%86%B3%E8%B5%9B%E9%A6%96%E8%BD%AE%E5%86%85%E6%88%98%23&t=31&band_rank=47&Refer=top)
1. [微信最后七分钱换支付宝一毛](https://s.weibo.com//weibo?q=%E5%BE%AE%E4%BF%A1%E6%9C%80%E5%90%8E%E4%B8%83%E5%88%86%E9%92%B1%E6%8D%A2%E6%94%AF%E4%BB%98%E5%AE%9D%E4%B8%80%E6%AF%9B&t=31&band_rank=48&Refer=top)
1. [马拉松 喷水](https://s.weibo.com//weibo?q=%E9%A9%AC%E6%8B%89%E6%9D%BE%20%E5%96%B7%E6%B0%B4&t=31&band_rank=49&Refer=top)
1. [小米AI眼镜Pro价格](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E7%B1%B3AI%E7%9C%BC%E9%95%9CPro%E4%BB%B7%E6%A0%BC%23&t=31&band_rank=50&Refer=top)
1. [人民文艺为人民](https://s.weibo.com//weibo?q=%23%E4%BA%BA%E6%B0%91%E6%96%87%E8%89%BA%E4%B8%BA%E4%BA%BA%E6%B0%91%23&Refer=new_time)
1. [曝后会友期第二季选人](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E7%AC%AC%E4%BA%8C%E5%AD%A3%E9%80%89%E4%BA%BA%23&t=31&band_rank=1&Refer=top)
1. [12岁男孩踩死华人厨师最多只关18个月](https://s.weibo.com//weibo?q=%2312%E5%B2%81%E7%94%B7%E5%AD%A9%E8%B8%A9%E6%AD%BB%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E6%9C%80%E5%A4%9A%E5%8F%AA%E5%85%B318%E4%B8%AA%E6%9C%88%23&t=31&band_rank=2&Refer=top)
1. [探访海南热带雨林国家公园](https://s.weibo.com//weibo?q=%23%E6%8E%A2%E8%AE%BF%E6%B5%B7%E5%8D%97%E7%83%AD%E5%B8%A6%E9%9B%A8%E6%9E%97%E5%9B%BD%E5%AE%B6%E5%85%AC%E5%9B%AD%23&t=31&band_rank=3&Refer=top)
1. [逐玉年度剧王争议](https://s.weibo.com//weibo?q=%23%E9%80%90%E7%8E%89%E5%B9%B4%E5%BA%A6%E5%89%A7%E7%8E%8B%E4%BA%89%E8%AE%AE%23&t=31&band_rank=4&Refer=top)
1. [大雪](https://s.weibo.com//weibo?q=%E5%A4%A7%E9%9B%AA&t=31&band_rank=5&Refer=top)
1. [现在就出发](https://s.weibo.com//weibo?q=%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91&t=31&band_rank=6&Refer=top)
1. [中小幼学生上下学都要有警察在场](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%B0%8F%E5%B9%BC%E5%AD%A6%E7%94%9F%E4%B8%8A%E4%B8%8B%E5%AD%A6%E9%83%BD%E8%A6%81%E6%9C%89%E8%AD%A6%E5%AF%9F%E5%9C%A8%E5%9C%BA%23&t=31&band_rank=7&Refer=top)
1. [孙颖莎把张本美和打到快哭了](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8A%8A%E5%BC%A0%E6%9C%AC%E7%BE%8E%E5%92%8C%E6%89%93%E5%88%B0%E5%BF%AB%E5%93%AD%E4%BA%86&t=31&band_rank=8&Refer=top)
1. [北京积雪厚到盖住实拍相机](https://s.weibo.com//weibo?q=%23%E5%8C%97%E4%BA%AC%E7%A7%AF%E9%9B%AA%E5%8E%9A%E5%88%B0%E7%9B%96%E4%BD%8F%E5%AE%9E%E6%8B%8D%E7%9B%B8%E6%9C%BA%23&t=31&band_rank=9&Refer=top)
1. [字节腾讯等算力饥渴](https://s.weibo.com//weibo?q=%E5%AD%97%E8%8A%82%E8%85%BE%E8%AE%AF%E7%AD%89%E7%AE%97%E5%8A%9B%E9%A5%A5%E6%B8%B4&t=31&band_rank=10&Refer=top)
1. [赵丽颖当年被问儿子暖还是羊绒暖](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%E5%BD%93%E5%B9%B4%E8%A2%AB%E9%97%AE%E5%84%BF%E5%AD%90%E6%9A%96%E8%BF%98%E6%98%AF%E7%BE%8A%E7%BB%92%E6%9A%96&t=31&band_rank=11&Refer=top)
1. [浪琴致歉](https://s.weibo.com//weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%23&t=31&band_rank=12&Refer=top)
1. [黑人博主哭诉美国到底怎么了](https://s.weibo.com//weibo?q=%23%E9%BB%91%E4%BA%BA%E5%8D%9A%E4%B8%BB%E5%93%AD%E8%AF%89%E7%BE%8E%E5%9B%BD%E5%88%B0%E5%BA%95%E6%80%8E%E4%B9%88%E4%BA%86%23&t=31&band_rank=13&Refer=top)
1. [曝吃播邓炫疯假吃](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%83%E6%92%AD%E9%82%93%E7%82%AB%E7%96%AF%E5%81%87%E5%90%83%23&t=31&band_rank=14&Refer=top)
1. [肖战2019阅文盛典 防爆](https://s.weibo.com//weibo?q=%E8%82%96%E6%88%982019%E9%98%85%E6%96%87%E7%9B%9B%E5%85%B8%20%E9%98%B2%E7%88%86&t=31&band_rank=15&Refer=top)
1. [浪琴 公关能力](https://s.weibo.com//weibo?q=%E6%B5%AA%E7%90%B4%20%E5%85%AC%E5%85%B3%E8%83%BD%E5%8A%9B&t=31&band_rank=16&Refer=top)
1. [美股交易将与A股重合3.5小时](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E8%82%A1%E4%BA%A4%E6%98%93%E5%B0%86%E4%B8%8EA%E8%82%A1%E9%87%8D%E5%90%883.5%E5%B0%8F%E6%97%B6%23&t=31&band_rank=17&Refer=top)
1. [iPhoneDuo销量表现引热议](https://s.weibo.com//weibo?q=iPhoneDuo%E9%94%80%E9%87%8F%E8%A1%A8%E7%8E%B0%E5%BC%95%E7%83%AD%E8%AE%AE&t=31&band_rank=18&Refer=top)
1. [特鲁姆普说吴宜泽天赋惊人](https://s.weibo.com//weibo?q=%23%E7%89%B9%E9%B2%81%E5%A7%86%E6%99%AE%E8%AF%B4%E5%90%B4%E5%AE%9C%E6%B3%BD%E5%A4%A9%E8%B5%8B%E6%83%8A%E4%BA%BA%23&t=31&band_rank=19&Refer=top)
1. [保洁阿姨两小时50平台收98](https://s.weibo.com//weibo?q=%E4%BF%9D%E6%B4%81%E9%98%BF%E5%A7%A8%E4%B8%A4%E5%B0%8F%E6%97%B650%E5%B9%B3%E5%8F%B0%E6%94%B698&t=31&band_rank=20&Refer=top)
1. [男的不是不爱吃是没吃过](https://s.weibo.com//weibo?q=%E7%94%B7%E7%9A%84%E4%B8%8D%E6%98%AF%E4%B8%8D%E7%88%B1%E5%90%83%E6%98%AF%E6%B2%A1%E5%90%83%E8%BF%87&t=31&band_rank=21&Refer=top)
1. [王晨正说晋妈李勒优不敢和好](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%99%A8%E6%AD%A3%E8%AF%B4%E6%99%8B%E5%A6%88%E6%9D%8E%E5%8B%92%E4%BC%98%E4%B8%8D%E6%95%A2%E5%92%8C%E5%A5%BD%23&t=31&band_rank=22&Refer=top)
1. [陈赫一家人的鞋子全都摆在一起](https://s.weibo.com//weibo?q=%23%E9%99%88%E8%B5%AB%E4%B8%80%E5%AE%B6%E4%BA%BA%E7%9A%84%E9%9E%8B%E5%AD%90%E5%85%A8%E9%83%BD%E6%91%86%E5%9C%A8%E4%B8%80%E8%B5%B7%23&t=31&band_rank=23&Refer=top)
1. [闺蜜八年不吃辣新男友做到了](https://s.weibo.com//weibo?q=%E9%97%BA%E8%9C%9C%E5%85%AB%E5%B9%B4%E4%B8%8D%E5%90%83%E8%BE%A3%E6%96%B0%E7%94%B7%E5%8F%8B%E5%81%9A%E5%88%B0%E4%BA%86&t=31&band_rank=24&Refer=top)
1. [奥迪中国裁员](https://s.weibo.com//weibo?q=%E5%A5%A5%E8%BF%AA%E4%B8%AD%E5%9B%BD%E8%A3%81%E5%91%98&t=31&band_rank=25&Refer=top)
1. [36岁妈妈满头白发去墓地看望孩子](https://s.weibo.com//weibo?q=%2336%E5%B2%81%E5%A6%88%E5%A6%88%E6%BB%A1%E5%A4%B4%E7%99%BD%E5%8F%91%E5%8E%BB%E5%A2%93%E5%9C%B0%E7%9C%8B%E6%9C%9B%E5%AD%A9%E5%AD%90%23&t=31&band_rank=26&Refer=top)
1. [肖战去交通茶馆的原因](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E5%8E%BB%E4%BA%A4%E9%80%9A%E8%8C%B6%E9%A6%86%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=27&Refer=top)
1. [影视寒冬寒到徐冬冬](https://s.weibo.com//weibo?q=%E5%BD%B1%E8%A7%86%E5%AF%92%E5%86%AC%E5%AF%92%E5%88%B0%E5%BE%90%E5%86%AC%E5%86%AC&t=31&band_rank=28&Refer=top)
1. [王楚然丞磊合影](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E7%84%B6%E4%B8%9E%E7%A3%8A%E5%90%88%E5%BD%B1%23&t=31&band_rank=29&Refer=top)
1. [刘宇宁男艺人热度断层第一](https://s.weibo.com//weibo?q=%E5%88%98%E5%AE%87%E5%AE%81%E7%94%B7%E8%89%BA%E4%BA%BA%E7%83%AD%E5%BA%A6%E6%96%AD%E5%B1%82%E7%AC%AC%E4%B8%80&t=31&band_rank=30&Refer=top)
1. [小猫脚受伤看病被大狗插队](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%8C%AB%E8%84%9A%E5%8F%97%E4%BC%A4%E7%9C%8B%E7%97%85%E8%A2%AB%E5%A4%A7%E7%8B%97%E6%8F%92%E9%98%9F&t=31&band_rank=31&Refer=top)
1. [田曦薇李一桐真的回不去了吗](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%8E%E4%B8%80%E6%A1%90%E7%9C%9F%E7%9A%84%E5%9B%9E%E4%B8%8D%E5%8E%BB%E4%BA%86%E5%90%97%23&t=31&band_rank=32&Refer=top)
1. [现在就出发被芒果的后会友期截了](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%91%E8%A2%AB%E8%8A%92%E6%9E%9C%E7%9A%84%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%88%AA%E4%BA%86%23&t=31&band_rank=33&Refer=top)
1. [马雪阳承认投李茂退团票](https://s.weibo.com//weibo?q=%E9%A9%AC%E9%9B%AA%E9%98%B3%E6%89%BF%E8%AE%A4%E6%8A%95%E6%9D%8E%E8%8C%82%E9%80%80%E5%9B%A2%E7%A5%A8&t=31&band_rank=34&Refer=top)
1. [王楚钦顺走熊猫玩偶](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E6%A5%9A%E9%92%A6%E9%A1%BA%E8%B5%B0%E7%86%8A%E7%8C%AB%E7%8E%A9%E5%81%B6%23&t=31&band_rank=35&Refer=top)
1. [浪琴未官宣杨紫代言](https://s.weibo.com//weibo?q=%E6%B5%AA%E7%90%B4%E6%9C%AA%E5%AE%98%E5%AE%A3%E6%9D%A8%E7%B4%AB%E4%BB%A3%E8%A8%80&t=31&band_rank=36&Refer=top)
1. [F1阿布扎比收官战](https://s.weibo.com//weibo?q=F1%E9%98%BF%E5%B8%83%E6%89%8E%E6%AF%94%E6%94%B6%E5%AE%98%E6%88%98&t=31&band_rank=37&Refer=top)
1. [二年级女孩回家像拍科幻片](https://s.weibo.com//weibo?q=%E4%BA%8C%E5%B9%B4%E7%BA%A7%E5%A5%B3%E5%AD%A9%E5%9B%9E%E5%AE%B6%E5%83%8F%E6%8B%8D%E7%A7%91%E5%B9%BB%E7%89%87&t=31&band_rank=38&Refer=top)
1. [长鑫存储HBM3e量产](https://s.weibo.com//weibo?q=%E9%95%BF%E9%91%AB%E5%AD%98%E5%82%A8HBM3e%E9%87%8F%E4%BA%A7&t=31&band_rank=39&Refer=top)
1. [张馨予170被何捷拍成小矮人](https://s.weibo.com//weibo?q=%E5%BC%A0%E9%A6%A8%E4%BA%88170%E8%A2%AB%E4%BD%95%E6%8D%B7%E6%8B%8D%E6%88%90%E5%B0%8F%E7%9F%AE%E4%BA%BA&t=31&band_rank=40&Refer=top)
1. [陆毅女儿口碑](https://s.weibo.com//weibo?q=%23%E9%99%86%E6%AF%85%E5%A5%B3%E5%84%BF%E5%8F%A3%E7%A2%91%23&t=31&band_rank=41&Refer=top)
1. [低收入家庭上普拉提课](https://s.weibo.com//weibo?q=%E4%BD%8E%E6%94%B6%E5%85%A5%E5%AE%B6%E5%BA%AD%E4%B8%8A%E6%99%AE%E6%8B%89%E6%8F%90%E8%AF%BE&t=31&band_rank=42&Refer=top)
1. [吴宣仪的脸肿么了](https://s.weibo.com//weibo?q=%23%E5%90%B4%E5%AE%A3%E4%BB%AA%E7%9A%84%E8%84%B8%E8%82%BF%E4%B9%88%E4%BA%86%23&t=31&band_rank=43&Refer=top)
1. [莫斯科再遭大规模无人机袭击](https://s.weibo.com//weibo?q=%E8%8E%AB%E6%96%AF%E7%A7%91%E5%86%8D%E9%81%AD%E5%A4%A7%E8%A7%84%E6%A8%A1%E6%97%A0%E4%BA%BA%E6%9C%BA%E8%A2%AD%E5%87%BB&t=31&band_rank=44&Refer=top)
1. [厉娜低血糖把士力架全给许飞](https://s.weibo.com//weibo?q=%E5%8E%89%E5%A8%9C%E4%BD%8E%E8%A1%80%E7%B3%96%E6%8A%8A%E5%A3%AB%E5%8A%9B%E6%9E%B6%E5%85%A8%E7%BB%99%E8%AE%B8%E9%A3%9E&t=31&band_rank=45&Refer=top)
1. [浪琴致歉不能只停留在口头安抚](https://s.weibo.com//weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%E4%B8%8D%E8%83%BD%E5%8F%AA%E5%81%9C%E7%95%99%E5%9C%A8%E5%8F%A3%E5%A4%B4%E5%AE%89%E6%8A%9A%23&t=31&band_rank=46&Refer=top)
1. [Suk点赞粉丝](https://s.weibo.com//weibo?q=%23Suk%E7%82%B9%E8%B5%9E%E7%B2%89%E4%B8%9D%23&t=31&band_rank=47&Refer=top)
1. [黄仁勋无犯罪证据](https://s.weibo.com//weibo?q=%23%E9%BB%84%E4%BB%81%E5%8B%8B%E6%97%A0%E7%8A%AF%E7%BD%AA%E8%AF%81%E6%8D%AE%23&t=31&band_rank=48&Refer=top)
1. [何与ins晒和丞磊敖瑞鹏合照](https://s.weibo.com//weibo?q=%23%E4%BD%95%E4%B8%8Eins%E6%99%92%E5%92%8C%E4%B8%9E%E7%A3%8A%E6%95%96%E7%91%9E%E9%B9%8F%E5%90%88%E7%85%A7%23&t=31&band_rank=49&Refer=top)
1. [TOP登陆少年最贴合头像的一集](https://s.weibo.com//weibo?q=%23TOP%E7%99%BB%E9%99%86%E5%B0%91%E5%B9%B4%E6%9C%80%E8%B4%B4%E5%90%88%E5%A4%B4%E5%83%8F%E7%9A%84%E4%B8%80%E9%9B%86%23&t=31&band_rank=50&Refer=top)
1. [赘婿出冠名权娶上亿千金](https://s.weibo.com//weibo?q=%E8%B5%98%E5%A9%BF%E5%87%BA%E5%86%A0%E5%90%8D%E6%9D%83%E5%A8%B6%E4%B8%8A%E4%BA%BF%E5%8D%83%E9%87%91&t=31&band_rank=1&Refer=top)
1. [九大海军参展机型抢先看](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E5%A4%A7%E6%B5%B7%E5%86%9B%E5%8F%82%E5%B1%95%E6%9C%BA%E5%9E%8B%E6%8A%A2%E5%85%88%E7%9C%8B%23&t=31&band_rank=3&Refer=top)
1. [田曦薇李一桐真的回不去了吗](https://s.weibo.com//weibo?q=%23%E7%94%B0%E6%9B%A6%E8%96%87%E6%9D%8E%E4%B8%80%E6%A1%90%E7%9C%9F%E7%9A%84%E5%9B%9E%E4%B8%8D%E5%8E%BB%E4%BA%86%E5%90%97%23&t=31&band_rank=4&Refer=top)
1. [孙颖莎把张本美和打到快哭了](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8A%8A%E5%BC%A0%E6%9C%AC%E7%BE%8E%E5%92%8C%E6%89%93%E5%88%B0%E5%BF%AB%E5%93%AD%E4%BA%86&t=31&band_rank=5&Refer=top)
1. [曝吃播邓炫疯假吃](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E5%90%83%E6%92%AD%E9%82%93%E7%82%AB%E7%96%AF%E5%81%87%E5%90%83%23&t=31&band_rank=6&Refer=top)
1. [浪琴致歉](https://s.weibo.com//weibo?q=%23%E6%B5%AA%E7%90%B4%E8%87%B4%E6%AD%89%23&t=31&band_rank=7&Refer=top)
1. [陆毅女儿长相酷似张家齐](https://s.weibo.com//weibo?q=%23%E9%99%86%E6%AF%85%E5%A5%B3%E5%84%BF%E9%95%BF%E7%9B%B8%E9%85%B7%E4%BC%BC%E5%BC%A0%E5%AE%B6%E9%BD%90%23&t=31&band_rank=8&Refer=top)
1. [赵丽颖粉丝不买账浪琴道歉](https://s.weibo.com//weibo?q=%E8%B5%B5%E4%B8%BD%E9%A2%96%E7%B2%89%E4%B8%9D%E4%B8%8D%E4%B9%B0%E8%B4%A6%E6%B5%AA%E7%90%B4%E9%81%93%E6%AD%89&t=31&band_rank=9&Refer=top)
1. [被理发师贴嘴唇卡里还有九百块](https://s.weibo.com//weibo?q=%E8%A2%AB%E7%90%86%E5%8F%91%E5%B8%88%E8%B4%B4%E5%98%B4%E5%94%87%E5%8D%A1%E9%87%8C%E8%BF%98%E6%9C%89%E4%B9%9D%E7%99%BE%E5%9D%97&t=31&band_rank=10&Refer=top)
1. [曝柳河岚jayjay通话记录](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E6%9F%B3%E6%B2%B3%E5%B2%9Ajayjay%E9%80%9A%E8%AF%9D%E8%AE%B0%E5%BD%95%23&t=31&band_rank=11&Refer=top)
1. [国家电网考试](https://s.weibo.com//weibo?q=%E5%9B%BD%E5%AE%B6%E7%94%B5%E7%BD%91%E8%80%83%E8%AF%95&t=31&band_rank=12&Refer=top)
1. [高迪 大美](https://s.weibo.com//weibo?q=%E9%AB%98%E8%BF%AA%20%E5%A4%A7%E7%BE%8E&t=31&band_rank=13&Refer=top)
1. [青稚回复粉丝引争议](https://s.weibo.com//weibo?q=%E9%9D%92%E7%A8%9A%E5%9B%9E%E5%A4%8D%E7%B2%89%E4%B8%9D%E5%BC%95%E4%BA%89%E8%AE%AE&t=31&band_rank=14&Refer=top)
1. [英超公布曼城违规完整裁决](https://s.weibo.com//weibo?q=%23%E8%8B%B1%E8%B6%85%E5%85%AC%E5%B8%83%E6%9B%BC%E5%9F%8E%E8%BF%9D%E8%A7%84%E5%AE%8C%E6%95%B4%E8%A3%81%E5%86%B3%23&t=31&band_rank=15&Refer=top)
1. [王楚钦vs张本智和](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6vs%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C&t=31&band_rank=16&Refer=top)
1. [jayjay李河民粉丝现状](https://s.weibo.com//weibo?q=%23jayjay%E6%9D%8E%E6%B2%B3%E6%B0%91%E7%B2%89%E4%B8%9D%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=17&Refer=top)
1. [suk涨粉](https://s.weibo.com//weibo?q=%23suk%E6%B6%A8%E7%B2%89%23&t=31&band_rank=18&Refer=top)
1. [国乒混团夺冠与五星红旗合影](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E4%B9%92%E6%B7%B7%E5%9B%A2%E5%A4%BA%E5%86%A0%E4%B8%8E%E4%BA%94%E6%98%9F%E7%BA%A2%E6%97%97%E5%90%88%E5%BD%B1%23&t=31&band_rank=19&Refer=top)
1. [张凌赫白鹿好浓的be宿命感](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E5%87%8C%E8%B5%AB%E7%99%BD%E9%B9%BF%E5%A5%BD%E6%B5%93%E7%9A%84be%E5%AE%BF%E5%91%BD%E6%84%9F%23&t=31&band_rank=20&Refer=top)
1. [闺蜜八年不吃辣新男友做到了](https://s.weibo.com//weibo?q=%E9%97%BA%E8%9C%9C%E5%85%AB%E5%B9%B4%E4%B8%8D%E5%90%83%E8%BE%A3%E6%96%B0%E7%94%B7%E5%8F%8B%E5%81%9A%E5%88%B0%E4%BA%86&t=31&band_rank=22&Refer=top)
1. [手机外放把情侣逼分房睡](https://s.weibo.com//weibo?q=%E6%89%8B%E6%9C%BA%E5%A4%96%E6%94%BE%E6%8A%8A%E6%83%85%E4%BE%A3%E9%80%BC%E5%88%86%E6%88%BF%E7%9D%A1&t=31&band_rank=23&Refer=top)
1. [现在就出发4热度新高](https://s.weibo.com//weibo?q=%23%E7%8E%B0%E5%9C%A8%E5%B0%B1%E5%87%BA%E5%8F%914%E7%83%AD%E5%BA%A6%E6%96%B0%E9%AB%98%23&t=31&band_rank=24&Refer=top)
1. [PEL](https://s.weibo.com//weibo?q=PEL&t=31&band_rank=25&Refer=top)
1. [白小纯原话被层层加码](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%8E%9F%E8%AF%9D%E8%A2%AB%E5%B1%82%E5%B1%82%E5%8A%A0%E7%A0%81%23&t=31&band_rank=26&Refer=top)
1. [王楚钦赛后感谢混双队友](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E8%B5%9B%E5%90%8E%E6%84%9F%E8%B0%A2%E6%B7%B7%E5%8F%8C%E9%98%9F%E5%8F%8B&t=31&band_rank=27&Refer=top)
1. [孙颖莎说没想到能这样赢日本](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%E8%AF%B4%E6%B2%A1%E6%83%B3%E5%88%B0%E8%83%BD%E8%BF%99%E6%A0%B7%E8%B5%A2%E6%97%A5%E6%9C%AC&t=31&band_rank=28&Refer=top)
1. [肖战去交通茶馆拓印](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E5%8E%BB%E4%BA%A4%E9%80%9A%E8%8C%B6%E9%A6%86%E6%8B%93%E5%8D%B0%23&t=31&band_rank=29&Refer=top)
1. [米粒影业宣布倒闭](https://s.weibo.com//weibo?q=%23%E7%B1%B3%E7%B2%92%E5%BD%B1%E4%B8%9A%E5%AE%A3%E5%B8%83%E5%80%92%E9%97%AD%23&t=31&band_rank=30&Refer=top)
1. [Suk点赞粉丝](https://s.weibo.com//weibo?q=%23Suk%E7%82%B9%E8%B5%9E%E7%B2%89%E4%B8%9D%23&t=31&band_rank=31&Refer=top)
1. [舍友以为椰子就是椰奶味](https://s.weibo.com//weibo?q=%E8%88%8D%E5%8F%8B%E4%BB%A5%E4%B8%BA%E6%A4%B0%E5%AD%90%E5%B0%B1%E6%98%AF%E6%A4%B0%E5%A5%B6%E5%91%B3&t=31&band_rank=32&Refer=top)
1. [青稚一个人都能进](https://s.weibo.com//weibo?q=%23%E9%9D%92%E7%A8%9A%E4%B8%80%E4%B8%AA%E4%BA%BA%E9%83%BD%E8%83%BD%E8%BF%9B%23&t=31&band_rank=33&Refer=top)
1. [小猫脚受伤看病被大狗插队](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%8C%AB%E8%84%9A%E5%8F%97%E4%BC%A4%E7%9C%8B%E7%97%85%E8%A2%AB%E5%A4%A7%E7%8B%97%E6%8F%92%E9%98%9F&t=31&band_rank=34&Refer=top)
1. [张极瘦得能看见肋骨了](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9E%81%E7%98%A6%E5%BE%97%E8%83%BD%E7%9C%8B%E8%A7%81%E8%82%8B%E9%AA%A8%E4%BA%86%23&t=31&band_rank=35&Refer=top)
1. [WBG躺进胜者组](https://s.weibo.com//weibo?q=WBG%E8%BA%BA%E8%BF%9B%E8%83%9C%E8%80%85%E7%BB%84&t=31&band_rank=36&Refer=top)
1. [热刺1比1阿森纳](https://s.weibo.com//weibo?q=%E7%83%AD%E5%88%BA1%E6%AF%941%E9%98%BF%E6%A3%AE%E7%BA%B3&t=31&band_rank=37&Refer=top)
1. [毕尔巴鄂竞技vs皇马](https://s.weibo.com//weibo?q=%23%E6%AF%95%E5%B0%94%E5%B7%B4%E9%84%82%E7%AB%9E%E6%8A%80vs%E7%9A%87%E9%A9%AC%23&t=31&band_rank=38&Refer=top)
1. [国产旗舰总和不及iPhone18](https://s.weibo.com//weibo?q=%E5%9B%BD%E4%BA%A7%E6%97%97%E8%88%B0%E6%80%BB%E5%92%8C%E4%B8%8D%E5%8F%8AiPhone18&t=31&band_rank=39&Refer=top)
1. [伞兵杯总冠军](https://s.weibo.com//weibo?q=%23%E4%BC%9E%E5%85%B5%E6%9D%AF%E6%80%BB%E5%86%A0%E5%86%9B%23&t=31&band_rank=40&Refer=top)
1. [纽约华人集会声援遇害厨师](https://s.weibo.com//weibo?q=%E7%BA%BD%E7%BA%A6%E5%8D%8E%E4%BA%BA%E9%9B%86%E4%BC%9A%E5%A3%B0%E6%8F%B4%E9%81%87%E5%AE%B3%E5%8E%A8%E5%B8%88&t=31&band_rank=41&Refer=top)
1. [孙颖莎挨个和陪练击掌](https://s.weibo.com//weibo?q=%23%E5%AD%99%E9%A2%96%E8%8E%8E%E6%8C%A8%E4%B8%AA%E5%92%8C%E9%99%AA%E7%BB%83%E5%87%BB%E6%8E%8C%23&t=31&band_rank=42&Refer=top)
1. [国乒与奖杯大合照](https://s.weibo.com//weibo?q=%E5%9B%BD%E4%B9%92%E4%B8%8E%E5%A5%96%E6%9D%AF%E5%A4%A7%E5%90%88%E7%85%A7&t=31&band_rank=43&Refer=top)
1. [无限暖暖](https://s.weibo.com//weibo?q=%E6%97%A0%E9%99%90%E6%9A%96%E6%9A%96&t=31&band_rank=44&Refer=top)
1. [郭京飞下沉口碑](https://s.weibo.com//weibo?q=%23%E9%83%AD%E4%BA%AC%E9%A3%9E%E4%B8%8B%E6%B2%89%E5%8F%A3%E7%A2%91%23&t=31&band_rank=45&Refer=top)
1. [浪琴未官宣杨紫代言](https://s.weibo.com//weibo?q=%E6%B5%AA%E7%90%B4%E6%9C%AA%E5%AE%98%E5%AE%A3%E6%9D%A8%E7%B4%AB%E4%BB%A3%E8%A8%80&t=31&band_rank=46&Refer=top)
1. [徐冬冬现状](https://s.weibo.com//weibo?q=%23%E5%BE%90%E5%86%AC%E5%86%AC%E7%8E%B0%E7%8A%B6%23&t=31&band_rank=47&Refer=top)
1. [汪顺在Interlace闭幕走秀](https://s.weibo.com//weibo?q=%23%E6%B1%AA%E9%A1%BA%E5%9C%A8Interlace%E9%97%AD%E5%B9%95%E8%B5%B0%E7%A7%80%23&t=31&band_rank=48&Refer=top)
1. [F1](https://s.weibo.com//weibo?q=F1&t=31&band_rank=49&Refer=top)
1. [女方父亲称彩礼已花完](https://s.weibo.com//weibo?q=%E5%A5%B3%E6%96%B9%E7%88%B6%E4%BA%B2%E7%A7%B0%E5%BD%A9%E7%A4%BC%E5%B7%B2%E8%8A%B1%E5%AE%8C&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
