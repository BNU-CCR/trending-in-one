# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-10 05:03:09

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
<!-- 最后更新时间 Wed Dec 09 2026 23:24:15 GMT+0800 (China Standard Time) -->

1. [中纪委连打三“虎”](https://so.toutiao.com/search?keyword=中纪委连打三“虎”)
1. [“22亿巨贪”杨有林被执行死刑](https://so.toutiao.com/search?keyword=“22亿巨贪”杨有林被执行死刑)
1. [科技向新 动能更新](https://so.toutiao.com/search?keyword=科技向新%20动能更新)
1. [顺丰回应货到付款事件](https://so.toutiao.com/search?keyword=顺丰回应货到付款事件)
1. [评论员：中国已拿回钓鱼岛实际控制权](https://so.toutiao.com/search?keyword=评论员：中国已拿回钓鱼岛实际控制权)
1. [教育局通报学生盛2碗饭被批重大违纪](https://so.toutiao.com/search?keyword=教育局通报学生盛2碗饭被批重大违纪)
1. [曝高市主动约见普京反被问有何目的](https://so.toutiao.com/search?keyword=曝高市主动约见普京反被问有何目的)
1. [俄罗斯会对乌克兰正式宣战吗](https://so.toutiao.com/search?keyword=俄罗斯会对乌克兰正式宣战吗)
1. [西交大一副教授有不正当关系？多方回应](https://so.toutiao.com/search?keyword=西交大一副教授有不正当关系？多方回应)
1. [明星为梁杰财发声募捐为何引热议](https://so.toutiao.com/search?keyword=明星为梁杰财发声募捐为何引热议)
1. [茶楼伤人案致9死警情通报系伪造](https://so.toutiao.com/search?keyword=茶楼伤人案致9死警情通报系伪造)
1. [纽约被捅77刀女工儿子不相信妈妈去世](https://so.toutiao.com/search?keyword=纽约被捅77刀女工儿子不相信妈妈去世)
1. [谁在悄悄抄底中国股票](https://so.toutiao.com/search?keyword=谁在悄悄抄底中国股票)
1. [“卖导弹的小姐姐”又来中国航展了](https://so.toutiao.com/search?keyword=“卖导弹的小姐姐”又来中国航展了)
1. [纽约强奸犯假释期间刺死华人女工](https://so.toutiao.com/search?keyword=纽约强奸犯假释期间刺死华人女工)
1. [莎头组合把对手打笑了](https://so.toutiao.com/search?keyword=莎头组合把对手打笑了)
1. [媒体：对巨贪适用死刑击碎腐败侥幸](https://so.toutiao.com/search?keyword=媒体：对巨贪适用死刑击碎腐败侥幸)
1. [全红婵滑雪刹不住直冲过来被女子抱住](https://so.toutiao.com/search?keyword=全红婵滑雪刹不住直冲过来被女子抱住)
1. [男子6年给生猪打肾上腺素获刑15年](https://so.toutiao.com/search?keyword=男子6年给生猪打肾上腺素获刑15年)
1. [流浪地球3发布首支片段](https://so.toutiao.com/search?keyword=流浪地球3发布首支片段)
1. [大漠叔叔说航展逛了4天都没看完](https://so.toutiao.com/search?keyword=大漠叔叔说航展逛了4天都没看完)
1. [医生：35岁以后建议每年1次颈动脉超声](https://so.toutiao.com/search?keyword=医生：35岁以后建议每年1次颈动脉超声)
1. [为什么猪肉越来越便宜了](https://so.toutiao.com/search?keyword=为什么猪肉越来越便宜了)
1. [游客出山路上偶遇野狼捕猎小鹿](https://so.toutiao.com/search?keyword=游客出山路上偶遇野狼捕猎小鹿)
1. [黑龙江漠河-40℃冻冒烟了](https://so.toutiao.com/search?keyword=黑龙江漠河-40℃冻冒烟了)
1. [多家中小银行取消午休备战开门红](https://so.toutiao.com/search?keyword=多家中小银行取消午休备战开门红)
1. [美博主怒喷中国厨师遇害案凶手家长](https://so.toutiao.com/search?keyword=美博主怒喷中国厨师遇害案凶手家长)
1. [蔚来孙宁：ES8热销并非爽文式逆转](https://so.toutiao.com/search?keyword=蔚来孙宁：ES8热销并非爽文式逆转)
1. [《云初令》好看吗](https://so.toutiao.com/search?keyword=《云初令》好看吗)
1. [女孩丢了95元生活费到派出所求助](https://so.toutiao.com/search?keyword=女孩丢了95元生活费到派出所求助)
1. [美媒评中国厨师遇害案](https://so.toutiao.com/search?keyword=美媒评中国厨师遇害案)
1. [上海久事男篮主场战胜山西队](https://so.toutiao.com/search?keyword=上海久事男篮主场战胜山西队)
1. [特朗普的“相扑手”宣布走人](https://so.toutiao.com/search?keyword=特朗普的“相扑手”宣布走人)
1. [印度关注中国亮出“无人机终结者”](https://so.toutiao.com/search?keyword=印度关注中国亮出“无人机终结者”)
1. [小伤口为何把人送进ICU](https://so.toutiao.com/search?keyword=小伤口为何把人送进ICU)
1. [《甄嬛传》胧月公主扮演者近照曝光](https://so.toutiao.com/search?keyword=《甄嬛传》胧月公主扮演者近照曝光)
1. [美联储正在重演1996年那一幕](https://so.toutiao.com/search?keyword=美联储正在重演1996年那一幕)
1. [珠海舰舰员：敌人在哪我们就能打到哪](https://so.toutiao.com/search?keyword=珠海舰舰员：敌人在哪我们就能打到哪)
1. [女儿让孙俪表演甄嬛眼神](https://so.toutiao.com/search?keyword=女儿让孙俪表演甄嬛眼神)
1. [28岁网约车司机起床时突发脑梗](https://so.toutiao.com/search?keyword=28岁网约车司机起床时突发脑梗)
1. [中国变压器产能全球第一有何意义](https://so.toutiao.com/search?keyword=中国变压器产能全球第一有何意义)
1. [几十元一台“小太阳”能放心买吗](https://so.toutiao.com/search?keyword=几十元一台“小太阳”能放心买吗)
1. [“美国队长”克里斯·埃文斯抵达上海](https://so.toutiao.com/search?keyword=“美国队长”克里斯·埃文斯抵达上海)
1. [93岁抗美援朝老兵握新式步枪](https://so.toutiao.com/search?keyword=93岁抗美援朝老兵握新式步枪)
1. [孙颖莎说后三局在掌控中](https://so.toutiao.com/search?keyword=孙颖莎说后三局在掌控中)
1. [多地公积金能交物业费了](https://so.toutiao.com/search?keyword=多地公积金能交物业费了)
1. [中国航展海军展区设置招飞宣传板块](https://so.toutiao.com/search?keyword=中国航展海军展区设置招飞宣传板块)
1. [CBA：广州主场77比88不敌新疆](https://so.toutiao.com/search?keyword=CBA：广州主场77比88不敌新疆)
1. [院士：氘氘聚变才是人类的终极能源](https://so.toutiao.com/search?keyword=院士：氘氘聚变才是人类的终极能源)
1. [张雪：中国制造直道超车关键是教育](https://so.toutiao.com/search?keyword=张雪：中国制造直道超车关键是教育)
1. [人民日报就梁杰财遇袭身亡发文](https://so.toutiao.com/search?keyword=人民日报就梁杰财遇袭身亡发文)
1. [牛弹琴：美国媒体无处不在的双标](https://so.toutiao.com/search?keyword=牛弹琴：美国媒体无处不在的双标)
1. [我国部署服务业发展促就业行动](https://so.toutiao.com/search?keyword=我国部署服务业发展促就业行动)
1. [孙宇晨向梁杰财家属捐款15万美元](https://so.toutiao.com/search?keyword=孙宇晨向梁杰财家属捐款15万美元)
1. [人民日报：厘清房市三大错误认识](https://so.toutiao.com/search?keyword=人民日报：厘清房市三大错误认识)
1. [冬月怕初一到底怕什么](https://so.toutiao.com/search?keyword=冬月怕初一到底怕什么)
1. [梁杰财案嫌疑人指控升级意味着什么](https://so.toutiao.com/search?keyword=梁杰财案嫌疑人指控升级意味着什么)
1. [陆军特战队员说中国陆军最帅](https://so.toutiao.com/search?keyword=陆军特战队员说中国陆军最帅)
1. [老人半年签收107个到付快递被骗4万](https://so.toutiao.com/search?keyword=老人半年签收107个到付快递被骗4万)
1. [“养了128个人”不是霸座的理由](https://so.toutiao.com/search?keyword=“养了128个人”不是霸座的理由)
1. [为什么说2027年日子会明显好起来](https://so.toutiao.com/search?keyword=为什么说2027年日子会明显好起来)
1. [珠海原市长被开除党籍：使用假身份证](https://so.toutiao.com/search?keyword=珠海原市长被开除党籍：使用假身份证)
1. [警惕虚假天气信息、事故谣言](https://so.toutiao.com/search?keyword=警惕虚假天气信息、事故谣言)
1. [焦点访谈调查山东阳谷供暖延误](https://so.toutiao.com/search?keyword=焦点访谈调查山东阳谷供暖延误)
1. [海军舰艇心愿墙写收复台湾祖国统一](https://so.toutiao.com/search?keyword=海军舰艇心愿墙写收复台湾祖国统一)
1. [俄强烈抗议日本计划在北海道部署导弹](https://so.toutiao.com/search?keyword=俄强烈抗议日本计划在北海道部署导弹)
1. [珠海航展提醒适当调整参展参观安排](https://so.toutiao.com/search?keyword=珠海航展提醒适当调整参展参观安排)
1. [苹果糖怎么突然火了](https://so.toutiao.com/search?keyword=苹果糖怎么突然火了)
1. [冬天怎么穿最保暖](https://so.toutiao.com/search?keyword=冬天怎么穿最保暖)
1. [成为试飞员前最后一步看哭了](https://so.toutiao.com/search?keyword=成为试飞员前最后一步看哭了)
1. [美财长：伊朗石油收入年底或将归零](https://so.toutiao.com/search?keyword=美财长：伊朗石油收入年底或将归零)
1. [黑龙江靠冰雪经济赚了多少钱](https://so.toutiao.com/search?keyword=黑龙江靠冰雪经济赚了多少钱)
1. [黑车雪后路面蛇形走位](https://so.toutiao.com/search?keyword=黑车雪后路面蛇形走位)
1. [男子陪妻儿散步时下河救人不幸离世](https://so.toutiao.com/search?keyword=男子陪妻儿散步时下河救人不幸离世)
1. [以军前总参谋长能取代内塔尼亚胡吗](https://so.toutiao.com/search?keyword=以军前总参谋长能取代内塔尼亚胡吗)
1. [中国女性在日本遭殴打至严重颅脑损伤](https://so.toutiao.com/search?keyword=中国女性在日本遭殴打至严重颅脑损伤)
1. [珠海横琴香洲金湾斗门今日停课](https://so.toutiao.com/search?keyword=珠海横琴香洲金湾斗门今日停课)
1. [美联储今年最后一次利率决议将至](https://so.toutiao.com/search?keyword=美联储今年最后一次利率决议将至)
1. [评论员：中国航展向综合性防务展拓展](https://so.toutiao.com/search?keyword=评论员：中国航展向综合性防务展拓展)
1. [光刻机引发美国荷兰外交暗战](https://so.toutiao.com/search?keyword=光刻机引发美国荷兰外交暗战)
1. [威廉王子与贝克汉姆现身维拉公园](https://so.toutiao.com/search?keyword=威廉王子与贝克汉姆现身维拉公园)
1. [攻击-12双构型亮相珠海航展有何意义](https://so.toutiao.com/search?keyword=攻击-12双构型亮相珠海航展有何意义)
1. [也门政府谴责胡塞袭击沙特天然气设施](https://so.toutiao.com/search?keyword=也门政府谴责胡塞袭击沙特天然气设施)
1. [成毅兑现给林更新的承诺](https://so.toutiao.com/search?keyword=成毅兑现给林更新的承诺)
1. [美股三大指数V型收涨 英伟达五连跌](https://so.toutiao.com/search?keyword=美股三大指数V型收涨%20英伟达五连跌)
1. [湖北舰上男童被海军叔叔抱起](https://so.toutiao.com/search?keyword=湖北舰上男童被海军叔叔抱起)
1. [今天是戍边烈士陈祥榕25岁生日](https://so.toutiao.com/search?keyword=今天是戍边烈士陈祥榕25岁生日)
1. [女子列车上霸座自称养128个人](https://so.toutiao.com/search?keyword=女子列车上霸座自称养128个人)
1. [北京大雪“温太医”拎包暴走](https://so.toutiao.com/search?keyword=北京大雪“温太医”拎包暴走)
1. [市场稳不稳关乎千家万户切身利益](https://so.toutiao.com/search?keyword=市场稳不稳关乎千家万户切身利益)
1. [菲外交部强硬回应“换外长”言论](https://so.toutiao.com/search?keyword=菲外交部强硬回应“换外长”言论)
1. [欧冠最新积分榜出炉](https://so.toutiao.com/search?keyword=欧冠最新积分榜出炉)
1. [久坐族如何放松下肢](https://so.toutiao.com/search?keyword=久坐族如何放松下肢)
1. [为啥吃得“健康”体重还是超标](https://so.toutiao.com/search?keyword=为啥吃得“健康”体重还是超标)
1. [鸠山由纪夫：日本理应正视历史](https://so.toutiao.com/search?keyword=鸠山由纪夫：日本理应正视历史)
1. [这届中国航展在释放什么信号](https://so.toutiao.com/search?keyword=这届中国航展在释放什么信号)
1. [纽约又有2名亚裔遇袭](https://so.toutiao.com/search?keyword=纽约又有2名亚裔遇袭)
1. [扩大内需和就业优先战略并列有何深意](https://so.toutiao.com/search?keyword=扩大内需和就业优先战略并列有何深意)
1. [中国航展为什么不再只追明星机](https://so.toutiao.com/search?keyword=中国航展为什么不再只追明星机)
1. [拜仁欧冠主场翻车狂丢5球](https://so.toutiao.com/search?keyword=拜仁欧冠主场翻车狂丢5球)

<!-- END TOUTIAO -->

历史归档 [./archives/toutiao-search](./archives/toutiao-search)

## 知乎热搜榜

<!-- BEGIN ZHIHUSEARCH -->
<!-- 最后更新时间 Wed Dec 09 2026 19:10:27 GMT+0800 (China Standard Time) -->

1. [特朗普回应华人厨师被殴身亡](https://www.zhihu.com/search?q=%E7%89%B9%E6%9C%97%E6%99%AE%E5%9B%9E%E5%BA%94%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E8%A2%AB%E6%AE%B4%E8%BA%AB%E4%BA%A1)
1. [官方回应学生盛2碗米饭被批违纪](https://www.zhihu.com/search?q=%E5%AE%98%E6%96%B9%E5%9B%9E%E5%BA%94%E5%AD%A6%E7%94%9F%E7%9B%9B2%E7%A2%97%E7%B1%B3%E9%A5%AD%E8%A2%AB%E6%89%B9%E8%BF%9D%E7%BA%AA)
1. [多部门介入顺丰货到付款乱象](https://www.zhihu.com/search?q=%E5%A4%9A%E9%83%A8%E9%97%A8%E4%BB%8B%E5%85%A5%E9%A1%BA%E4%B8%B0%E8%B4%A7%E5%88%B0%E4%BB%98%E6%AC%BE%E4%B9%B1%E8%B1%A1)
1. [福建隧道火灾致26死](https://www.zhihu.com/search?q=%E7%A6%8F%E5%BB%BA%E9%9A%A7%E9%81%93%E7%81%AB%E7%81%BE%E8%87%B426%E6%AD%BB)
1. [黄仁勋安全许可已被撤销](https://www.zhihu.com/search?q=%E9%BB%84%E4%BB%81%E5%8B%8B%E5%AE%89%E5%85%A8%E8%AE%B8%E5%8F%AF%E5%B7%B2%E8%A2%AB%E6%92%A4%E9%94%80)
1. [华人厨师在美遇袭两名嫌犯被控谋杀罪](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%8E%A8%E5%B8%88%E5%9C%A8%E7%BE%8E%E9%81%87%E8%A2%AD%E4%B8%A4%E5%90%8D%E5%AB%8C%E7%8A%AF%E8%A2%AB%E6%8E%A7%E8%B0%8B%E6%9D%80%E7%BD%AA)
1. [艾滋感染者健身房赤膊拍照被退卡](https://www.zhihu.com/search?q=%E8%89%BE%E6%BB%8B%E6%84%9F%E6%9F%93%E8%80%85%E5%81%A5%E8%BA%AB%E6%88%BF%E8%B5%A4%E8%86%8A%E6%8B%8D%E7%85%A7%E8%A2%AB%E9%80%80%E5%8D%A1)
1. [腾讯音乐被曝流失6400万月活](https://www.zhihu.com/search?q=%E8%85%BE%E8%AE%AF%E9%9F%B3%E4%B9%90%E8%A2%AB%E6%9B%9D%E6%B5%81%E5%A4%B16400%E4%B8%87%E6%9C%88%E6%B4%BB)
1. [小罗伯特唐尼无视华裔演员刘思慕](https://www.zhihu.com/search?q=%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E6%97%A0%E8%A7%86%E5%8D%8E%E8%A3%94%E6%BC%94%E5%91%98%E5%88%98%E6%80%9D%E6%85%95)
1. [顺丰被曝明知骗局仍配合发货](https://www.zhihu.com/search?q=%E9%A1%BA%E4%B8%B0%E8%A2%AB%E6%9B%9D%E6%98%8E%E7%9F%A5%E9%AA%97%E5%B1%80%E4%BB%8D%E9%85%8D%E5%90%88%E5%8F%91%E8%B4%A7)
1. [华裔演员为梁杰财发声被解雇](https://www.zhihu.com/search?q=%E5%8D%8E%E8%A3%94%E6%BC%94%E5%91%98%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%E8%A2%AB%E8%A7%A3%E9%9B%87)
1. [华人在纽约地铁遭殴打致死](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%9C%A8%E7%BA%BD%E7%BA%A6%E5%9C%B0%E9%93%81%E9%81%AD%E6%AE%B4%E6%89%93%E8%87%B4%E6%AD%BB)
1. [饶毅个人公众号被禁止关注](https://www.zhihu.com/search?q=%E9%A5%B6%E6%AF%85%E4%B8%AA%E4%BA%BA%E5%85%AC%E4%BC%97%E5%8F%B7%E8%A2%AB%E7%A6%81%E6%AD%A2%E5%85%B3%E6%B3%A8)
1. [中科院通报中国天眼付费参观](https://www.zhihu.com/search?q=%E4%B8%AD%E7%A7%91%E9%99%A2%E9%80%9A%E6%8A%A5%E4%B8%AD%E5%9B%BD%E5%A4%A9%E7%9C%BC%E4%BB%98%E8%B4%B9%E5%8F%82%E8%A7%82)
1. [饶毅：问题更大的院士没有五百也有一百](https://www.zhihu.com/search?q=%E9%A5%B6%E6%AF%85%EF%BC%9A%E9%97%AE%E9%A2%98%E6%9B%B4%E5%A4%A7%E7%9A%84%E9%99%A2%E5%A3%AB%E6%B2%A1%E6%9C%89%E4%BA%94%E7%99%BE%E4%B9%9F%E6%9C%89%E4%B8%80%E7%99%BE)
1. [Key社创作者麻枝准离世](https://www.zhihu.com/search?q=Key%E7%A4%BE%E5%88%9B%E4%BD%9C%E8%80%85%E9%BA%BB%E6%9E%9D%E5%87%86%E7%A6%BB%E4%B8%96)
1. [华人在日本遭尾随殴打致重伤](https://www.zhihu.com/search?q=%E5%8D%8E%E4%BA%BA%E5%9C%A8%E6%97%A5%E6%9C%AC%E9%81%AD%E5%B0%BE%E9%9A%8F%E6%AE%B4%E6%89%93%E8%87%B4%E9%87%8D%E4%BC%A4)
1. [比特币暴涨重回4.5万美元](https://www.zhihu.com/search?q=%E6%AF%94%E7%89%B9%E5%B8%81%E6%9A%B4%E6%B6%A8%E9%87%8D%E5%9B%9E4.5%E4%B8%87%E7%BE%8E%E5%85%83)

<!-- END ZHIHUSEARCH -->

历史归档 [./archives/zhihu-search](./archives/zhihu-search)

## 知乎热门话题

<!-- BEGIN ZHIHUQUESTIONS -->
<!-- 最后更新时间 Thu Dec 10 2026 05:03:09 GMT+0800 (China Standard Time) -->

1. [如何看待虎牙因提供含有危害社会公德内容的网络表演，被没收违法所得587.5元、并处罚款2万元？](https://www.zhihu.com/question/2113330070840525600)
1. [河南滑县学生多盛一碗饭被指重大违纪，教育局通报系教师表述不当，涉事教师已调离，如何看待此次处理结果？](https://www.zhihu.com/question/2113782904920740000)
1. [女子购「2 大 1 小」自助餐套餐被告知限 0.6 米以下儿童，这合理吗？这算文字游戏吗？](https://www.zhihu.com/question/2113638702958244400)
1. [中戏演员称自己能十分钟脱稿表演、反季节穿甲拍戏，但片酬一天600实在没法接，这个价格是高了还是低了？](https://www.zhihu.com/question/2112142056915329000)
1. [12月7日中央政治局会议释放了哪些信号？对普通人有何影响？](https://www.zhihu.com/question/2113292723277120300)
1. [湖南一男子凌晨躺卧小区，保洁两次询问遭拒，男子后因自身疾病离世，家属索赔34万被法院驳回，如何解读？](https://www.zhihu.com/question/2112229342038325000)
1. [中国电信发布星辰大模型 Xing4.1-Preview，全栈国产化训练有哪些亮点？](https://www.zhihu.com/question/2113239430312076800)
1. [如何评价 2026 年 12 月 9 日电影《流浪地球3》主创团队发布首支片段【蚂蚁】？](https://www.zhihu.com/question/2113943134354806500)
1. [闹天空时，神仙打不过孙悟空；取经路上，孙悟空打不过妖怪。到底是神仙放水了？还是孙悟空放水了?](https://www.zhihu.com/question/1922202699388138800)
1. [公司聚餐，大家一起给领导敬酒，悄悄把酒杯里的酒倒了被领导看见，影响大吗？](https://www.zhihu.com/question/10733111722)
1. [特朗普称梁杰财遇害案有录像为证，不需要什么调查，有道理吗？本案调查的流程是怎样的？](https://www.zhihu.com/question/2113972215268107500)
1. [受珠海华发影响，城投债发行规模跌至近 10 年最低，如何看待珠海华发的近况？](https://www.zhihu.com/question/2113935086961948000)
1. [小米任命原特斯拉高管孔艳双负责零售运营，意味着啥？加上此前加入的宋钢，小米为何持续引进特斯拉核心高管？](https://www.zhihu.com/question/2113927611986605300)
1. [于东来称「35岁前心眼小，35岁后为自己、国家和社会努力」，为啥前后这么大改变？35岁真是分水岭吗？](https://www.zhihu.com/question/2113304877782849000)
1. [腾讯音乐被曝流失 6400 万月活，是真的吗？为啥用户流失了这么多？](https://www.zhihu.com/question/2113732610417504800)
1. [如何看待《富爸爸穷爸爸》作者罗伯特·清崎发出警告称「英伟达恐成首个倒下的 AI 巨头」？](https://www.zhihu.com/question/2113933189555283700)
1. [明明手机很无聊，却还是忍不住刷来刷去，这是为什么？](https://www.zhihu.com/question/53362344)
1. [曝iPhone 18系列销量约为5个国产旗舰系列总和的3.1倍，榜单有参考性吗？背后的原因是什么？](https://www.zhihu.com/question/2113098347644973800)
1. [卫健委称福建三明医改后医生平均薪资翻倍，是真的吗？医生年薪制这么香吗？](https://www.zhihu.com/question/2113197241129346600)
1. [乌克兰即使赢了能得到什么？](https://www.zhihu.com/question/2113995332346451700)
1. [数码博主王自如称头等舱第一排几乎人手一台 iPhoneDuo，该观察参考价值有多大？](https://www.zhihu.com/question/2112631423416940000)
1. [中国黄金储备跃居全球第三，黄金占总储备比例仅 8%，后续继续增持的考量是什么？](https://www.zhihu.com/question/2113653755526829800)
1. [剧版《哈利·波特》发布终极预告 12 月 25 日开播，你看好这部剧集的故事还原度吗？](https://www.zhihu.com/question/2113853471518615000)
1. [如何看待数学领域被 AI 攻克？](https://www.zhihu.com/question/2112863561722632000)
1. [妻儿因木桥断裂坠河离世，丈夫称木桥存在管理过失，当地表示已履行警示职责，政府无责，这个说法站得住脚吗？](https://www.zhihu.com/question/2111866023108526000)
1. [明知道100℃开水几十秒不能杀菌，人们饭前还是坚持用开水烫碗筷的原因是什么？](https://www.zhihu.com/question/2112213200116650000)
1. [为什么大家会抗拒AI写出来的文章？](https://www.zhihu.com/question/2097099946616944400)
1. [Corrádi–Kátai 猜想被发起「哥猜项目」的答主们一起形式化证明，如何理解这种协作的意义？](https://www.zhihu.com/question/2113745664840679700)
1. [有哪些小众蔬菜，是好吃的？](https://www.zhihu.com/question/2112262895417545000)
1. [华人厨师梁杰财的去世能推动美国社会正视长久以来在美华裔的生存境遇问题吗？](https://www.zhihu.com/question/2113686834001863400)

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
<!-- 最后更新时间 Thu Dec 10 2026 07:32:05 GMT+0800 (China Standard Time) -->

1. [总书记这样勉励文艺工作者](https://s.weibo.com//weibo?q=%23%E6%80%BB%E4%B9%A6%E8%AE%B0%E8%BF%99%E6%A0%B7%E5%8B%89%E5%8A%B1%E6%96%87%E8%89%BA%E5%B7%A5%E4%BD%9C%E8%80%85%23&Refer=new_time)
1. [闻到这8种气味请立刻离开](https://s.weibo.com//weibo?q=%E9%97%BB%E5%88%B0%E8%BF%998%E7%A7%8D%E6%B0%94%E5%91%B3%E8%AF%B7%E7%AB%8B%E5%88%BB%E7%A6%BB%E5%BC%80&t=31&band_rank=1&Refer=top)
1. [A股稳市政策](https://s.weibo.com//weibo?q=A%E8%82%A1%E7%A8%B3%E5%B8%82%E6%94%BF%E7%AD%96&t=31&band_rank=2&Refer=top)
1. [解码中国能源安全底气](https://s.weibo.com//weibo?q=%23%E8%A7%A3%E7%A0%81%E4%B8%AD%E5%9B%BD%E8%83%BD%E6%BA%90%E5%AE%89%E5%85%A8%E5%BA%95%E6%B0%94%23&t=31&band_rank=3&Refer=top)
1. [美联储今年第二次加息](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E8%81%94%E5%82%A8%E4%BB%8A%E5%B9%B4%E7%AC%AC%E4%BA%8C%E6%AC%A1%E5%8A%A0%E6%81%AF%23&t=31&band_rank=4&Refer=top)
1. [云初令首日热度超逐玉](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%A6%96%E6%97%A5%E7%83%AD%E5%BA%A6%E8%B6%85%E9%80%90%E7%8E%89%23&t=31&band_rank=5&Refer=top)
1. [英雄联盟](https://s.weibo.com//weibo?q=%E8%8B%B1%E9%9B%84%E8%81%94%E7%9B%9F&t=31&band_rank=6&Refer=top)
1. [美国12月利率决议](https://s.weibo.com//weibo?q=%E7%BE%8E%E5%9B%BD12%E6%9C%88%E5%88%A9%E7%8E%87%E5%86%B3%E8%AE%AE&t=31&band_rank=7&Refer=top)
1. [阿森纳2比4皇马](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B32%E6%AF%944%E7%9A%87%E9%A9%AC&t=31&band_rank=8&Refer=top)
1. [美主持人怒怼议员别管凶手想啥](https://s.weibo.com//weibo?q=%23%E7%BE%8E%E4%B8%BB%E6%8C%81%E4%BA%BA%E6%80%92%E6%80%BC%E8%AE%AE%E5%91%98%E5%88%AB%E7%AE%A1%E5%87%B6%E6%89%8B%E6%83%B3%E5%95%A5%23&t=31&band_rank=9&Refer=top)
1. [云初令首日热度的含金量](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E9%A6%96%E6%97%A5%E7%83%AD%E5%BA%A6%E7%9A%84%E5%90%AB%E9%87%91%E9%87%8F%23&t=31&band_rank=10&Refer=top)
1. [钟鸿森 Faker](https://s.weibo.com//weibo?q=%E9%92%9F%E9%B8%BF%E6%A3%AE%20Faker&t=31&band_rank=11&Refer=top)
1. [刘亦菲三次发声全是逆风局](https://s.weibo.com//weibo?q=%23%E5%88%98%E4%BA%A6%E8%8F%B2%E4%B8%89%E6%AC%A1%E5%8F%91%E5%A3%B0%E5%85%A8%E6%98%AF%E9%80%86%E9%A3%8E%E5%B1%80%23&t=31&band_rank=12&Refer=top)
1. [阿森纳vs皇家马德里](https://s.weibo.com//weibo?q=%E9%98%BF%E6%A3%AE%E7%BA%B3vs%E7%9A%87%E5%AE%B6%E9%A9%AC%E5%BE%B7%E9%87%8C&t=31&band_rank=13&Refer=top)
1. [印度人凌晨排队办中国签证](https://s.weibo.com//weibo?q=%E5%8D%B0%E5%BA%A6%E4%BA%BA%E5%87%8C%E6%99%A8%E6%8E%92%E9%98%9F%E5%8A%9E%E4%B8%AD%E5%9B%BD%E7%AD%BE%E8%AF%81&t=31&band_rank=14&Refer=top)
1. [好莱坞对梁杰财遇害集体冷漠](https://s.weibo.com//weibo?q=%E5%A5%BD%E8%8E%B1%E5%9D%9E%E5%AF%B9%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E9%9B%86%E4%BD%93%E5%86%B7%E6%BC%A0&t=31&band_rank=15&Refer=top)
1. [梁杰财的妻子没在广东](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E7%9A%84%E5%A6%BB%E5%AD%90%E6%B2%A1%E5%9C%A8%E5%B9%BF%E4%B8%9C%23&t=31&band_rank=16&Refer=top)
1. [美联储点阵图2027加息几次](https://s.weibo.com//weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E7%82%B9%E9%98%B5%E5%9B%BE2027%E5%8A%A0%E6%81%AF%E5%87%A0%E6%AC%A1&t=31&band_rank=17&Refer=top)
1. [孙颖莎 王楚钦](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%20%E7%8E%8B%E6%A5%9A%E9%92%A6&t=31&band_rank=18&Refer=top)
1. [WorkBuddy删完一天工作](https://s.weibo.com//weibo?q=WorkBuddy%E5%88%A0%E5%AE%8C%E4%B8%80%E5%A4%A9%E5%B7%A5%E4%BD%9C&t=31&band_rank=19&Refer=top)
1. [云初令拍出了虞书欣的人生镜头](https://s.weibo.com//weibo?q=%23%E4%BA%91%E5%88%9D%E4%BB%A4%E6%8B%8D%E5%87%BA%E4%BA%86%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%9A%84%E4%BA%BA%E7%94%9F%E9%95%9C%E5%A4%B4%23&t=31&band_rank=20&Refer=top)
1. [被捅77刀女工儿子不相信妈妈去世](https://s.weibo.com//weibo?q=%23%E8%A2%AB%E6%8D%8577%E5%88%80%E5%A5%B3%E5%B7%A5%E5%84%BF%E5%AD%90%E4%B8%8D%E7%9B%B8%E4%BF%A1%E5%A6%88%E5%A6%88%E5%8E%BB%E4%B8%96%23&t=31&band_rank=21&Refer=top)
1. [美联储加息落地金价跳水](https://s.weibo.com//weibo?q=%E7%BE%8E%E8%81%94%E5%82%A8%E5%8A%A0%E6%81%AF%E8%90%BD%E5%9C%B0%E9%87%91%E4%BB%B7%E8%B7%B3%E6%B0%B4&t=31&band_rank=22&Refer=top)
1. [王楚钦不适应温特防弧](https://s.weibo.com//weibo?q=%E7%8E%8B%E6%A5%9A%E9%92%A6%E4%B8%8D%E9%80%82%E5%BA%94%E6%B8%A9%E7%89%B9%E9%98%B2%E5%BC%A7&t=31&band_rank=23&Refer=top)
1. [亿万富翁继承人嫌保姆点龙虾沙拉](https://s.weibo.com//weibo?q=%E4%BA%BF%E4%B8%87%E5%AF%8C%E7%BF%81%E7%BB%A7%E6%89%BF%E4%BA%BA%E5%AB%8C%E4%BF%9D%E5%A7%86%E7%82%B9%E9%BE%99%E8%99%BE%E6%B2%99%E6%8B%89&t=31&band_rank=24&Refer=top)
1. [肖战遭AI盗脸剧方打码改名试图规避](https://s.weibo.com//weibo?q=%23%E8%82%96%E6%88%98%E9%81%ADAI%E7%9B%97%E8%84%B8%E5%89%A7%E6%96%B9%E6%89%93%E7%A0%81%E6%94%B9%E5%90%8D%E8%AF%95%E5%9B%BE%E8%A7%84%E9%81%BF%23&t=31&band_rank=25&Refer=top)
1. [孙颖莎 香港总决赛](https://s.weibo.com//weibo?q=%E5%AD%99%E9%A2%96%E8%8E%8E%20%E9%A6%99%E6%B8%AF%E6%80%BB%E5%86%B3%E8%B5%9B&t=31&band_rank=26&Refer=top)
1. [杨有林受贿22.14亿余元](https://s.weibo.com//weibo?q=%23%E6%9D%A8%E6%9C%89%E6%9E%97%E5%8F%97%E8%B4%BF22.14%E4%BA%BF%E4%BD%99%E5%85%83%23&t=31&band_rank=27&Refer=top)
1. [小罗伯特唐尼发了和刘思慕互动](https://s.weibo.com//weibo?q=%E5%B0%8F%E7%BD%97%E4%BC%AF%E7%89%B9%E5%94%90%E5%B0%BC%E5%8F%91%E4%BA%86%E5%92%8C%E5%88%98%E6%80%9D%E6%85%95%E4%BA%92%E5%8A%A8&t=31&band_rank=28&Refer=top)
1. [林一王牌对王牌](https://s.weibo.com//weibo?q=%E6%9E%97%E4%B8%80%E7%8E%8B%E7%89%8C%E5%AF%B9%E7%8E%8B%E7%89%8C&t=31&band_rank=29&Refer=top)
1. [后会友期丢掉第一的原因](https://s.weibo.com//weibo?q=%23%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E4%B8%A2%E6%8E%89%E7%AC%AC%E4%B8%80%E7%9A%84%E5%8E%9F%E5%9B%A0%23&t=31&band_rank=30&Refer=top)
1. [1999年是张卫健带谢娜上的快本](https://s.weibo.com//weibo?q=%231999%E5%B9%B4%E6%98%AF%E5%BC%A0%E5%8D%AB%E5%81%A5%E5%B8%A6%E8%B0%A2%E5%A8%9C%E4%B8%8A%E7%9A%84%E5%BF%AB%E6%9C%AC%23&t=31&band_rank=31&Refer=top)
1. [33说不是所有人都是Faker](https://s.weibo.com//weibo?q=%2333%E8%AF%B4%E4%B8%8D%E6%98%AF%E6%89%80%E6%9C%89%E4%BA%BA%E9%83%BD%E6%98%AFFaker%23&t=31&band_rank=32&Refer=top)
1. [孙千素颜美成这样还会有什么烦恼](https://s.weibo.com//weibo?q=%23%E5%AD%99%E5%8D%83%E7%B4%A0%E9%A2%9C%E7%BE%8E%E6%88%90%E8%BF%99%E6%A0%B7%E8%BF%98%E4%BC%9A%E6%9C%89%E4%BB%80%E4%B9%88%E7%83%A6%E6%81%BC%23&t=31&band_rank=33&Refer=top)
1. [终于懂为啥有人那么爱妈妈了](https://s.weibo.com//weibo?q=%E7%BB%88%E4%BA%8E%E6%87%82%E4%B8%BA%E5%95%A5%E6%9C%89%E4%BA%BA%E9%82%A3%E4%B9%88%E7%88%B1%E5%A6%88%E5%A6%88%E4%BA%86&t=31&band_rank=34&Refer=top)
1. [白小纯同款的卫生巾](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E5%90%8C%E6%AC%BE%E7%9A%84%E5%8D%AB%E7%94%9F%E5%B7%BE%23&t=31&band_rank=35&Refer=top)
1. [离职沟通会上手机突然恢复出厂设置](https://s.weibo.com//weibo?q=%23%E7%A6%BB%E8%81%8C%E6%B2%9F%E9%80%9A%E4%BC%9A%E4%B8%8A%E6%89%8B%E6%9C%BA%E7%AA%81%E7%84%B6%E6%81%A2%E5%A4%8D%E5%87%BA%E5%8E%82%E8%AE%BE%E7%BD%AE%23&t=31&band_rank=36&Refer=top)
1. [字节办公椅闲鱼炒到350](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%82%E5%8A%9E%E5%85%AC%E6%A4%85%E9%97%B2%E9%B1%BC%E7%82%92%E5%88%B0350%23&t=31&band_rank=37&Refer=top)
1. [林诗栋被日本选手打无奈了](https://s.weibo.com//weibo?q=%23%E6%9E%97%E8%AF%97%E6%A0%8B%E8%A2%AB%E6%97%A5%E6%9C%AC%E9%80%89%E6%89%8B%E6%89%93%E6%97%A0%E5%A5%88%E4%BA%86%23&t=31&band_rank=38&Refer=top)
1. [Suk说别管我是跟伞兵说的](https://s.weibo.com//weibo?q=%23Suk%E8%AF%B4%E5%88%AB%E7%AE%A1%E6%88%91%E6%98%AF%E8%B7%9F%E4%BC%9E%E5%85%B5%E8%AF%B4%E7%9A%84%23&t=31&band_rank=39&Refer=top)
1. [自助烤肉蘸料糊成高脂水泥](https://s.weibo.com//weibo?q=%E8%87%AA%E5%8A%A9%E7%83%A4%E8%82%89%E8%98%B8%E6%96%99%E7%B3%8A%E6%88%90%E9%AB%98%E8%84%82%E6%B0%B4%E6%B3%A5&t=31&band_rank=40&Refer=top)
1. [闺蜜办婚礼花50万老公只占一桌](https://s.weibo.com//weibo?q=%E9%97%BA%E8%9C%9C%E5%8A%9E%E5%A9%9A%E7%A4%BC%E8%8A%B150%E4%B8%87%E8%80%81%E5%85%AC%E5%8F%AA%E5%8D%A0%E4%B8%80%E6%A1%8C&t=31&band_rank=41&Refer=top)
1. [谷建芬起诉抖音](https://s.weibo.com//weibo?q=%23%E8%B0%B7%E5%BB%BA%E8%8A%AC%E8%B5%B7%E8%AF%89%E6%8A%96%E9%9F%B3%23&t=31&band_rank=42&Refer=top)
1. [入冬第一天27岁小伙一觉起来脑梗死](https://s.weibo.com//weibo?q=%23%E5%85%A5%E5%86%AC%E7%AC%AC%E4%B8%80%E5%A4%A927%E5%B2%81%E5%B0%8F%E4%BC%99%E4%B8%80%E8%A7%89%E8%B5%B7%E6%9D%A5%E8%84%91%E6%A2%97%E6%AD%BB%23&t=31&band_rank=43&Refer=top)
1. [张本智和赢球后瘫坐到地上](https://s.weibo.com//weibo?q=%23%E5%BC%A0%E6%9C%AC%E6%99%BA%E5%92%8C%E8%B5%A2%E7%90%83%E5%90%8E%E7%98%AB%E5%9D%90%E5%88%B0%E5%9C%B0%E4%B8%8A%23&t=31&band_rank=44&Refer=top)
1. [虞书欣张云龙云初令路人进场](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%BC%A0%E4%BA%91%E9%BE%99%E4%BA%91%E5%88%9D%E4%BB%A4%E8%B7%AF%E4%BA%BA%E8%BF%9B%E5%9C%BA%23&t=31&band_rank=45&Refer=top)
1. [梁杰财家属募款最新目标1210万美元](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%AE%B6%E5%B1%9E%E5%8B%9F%E6%AC%BE%E6%9C%80%E6%96%B0%E7%9B%AE%E6%A0%871210%E4%B8%87%E7%BE%8E%E5%85%83%23&t=31&band_rank=46&Refer=top)
1. [喜茶加盟商亏到哭](https://s.weibo.com//weibo?q=%E5%96%9C%E8%8C%B6%E5%8A%A0%E7%9B%9F%E5%95%86%E4%BA%8F%E5%88%B0%E5%93%AD&t=31&band_rank=47&Refer=top)
1. [A股突然爆出天量发生了什么](https://s.weibo.com//weibo?q=%23A%E8%82%A1%E7%AA%81%E7%84%B6%E7%88%86%E5%87%BA%E5%A4%A9%E9%87%8F%E5%8F%91%E7%94%9F%E4%BA%86%E4%BB%80%E4%B9%88%23&t=31&band_rank=48&Refer=top)
1. [敖瑞鹏王玉雯刚开机就亲上了](https://s.weibo.com//weibo?q=%23%E6%95%96%E7%91%9E%E9%B9%8F%E7%8E%8B%E7%8E%89%E9%9B%AF%E5%88%9A%E5%BC%80%E6%9C%BA%E5%B0%B1%E4%BA%B2%E4%B8%8A%E4%BA%86%23&t=31&band_rank=49&Refer=top)
1. [云初令 短剧感](https://s.weibo.com//weibo?q=%E4%BA%91%E5%88%9D%E4%BB%A4%20%E7%9F%AD%E5%89%A7%E6%84%9F&t=31&band_rank=50&Refer=top)

<!-- END WEIBO -->

历史归档 [./archives/weibo-search](./archives/weibo-search)

## License

[trending-in-one/](https://github.com/cxyfreedom/trending-in-one) 的源码使用 MIT License 发布。具体内容请查看
[LICENSE](./LICENSE) 文件。
