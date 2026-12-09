# trending-in-one

> 本仓库基于上游项目 [huqi-pr/trending-in-one](https://github.com/huqi-pr/trending-in-one)
> 及其持续更新分支整理，补全了历史归档数据；内容由 GitHub Actions 自动抓取、归档并维护。

[![ci](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml/badge.svg)](https://github.com/nateafish/trending-in-one/actions/workflows/ci.yml)
[![license](https://img.shields.io/github/license/izukuuuu/trending-in-one)](https://github.com/nateafish/trending-in-one/blob/main/LICENSE)

今日头条热搜、知乎热搜榜、知乎热门话题、微博热搜榜；记录从 2020-11-29
日开始的热搜。每小时抓取一次数据，按天[归档](./archives)。知乎视频热榜已下线（2025-05
起停更），不再抓取，仅保留历史数据。

<!-- BEGIN ZHIHUCOOKIE -->

**知乎热榜 Cookie**：✅ 有效 ｜ 最近刷新：2026-08-07 13:14 ｜ 最近检测：2026-12-09 13:49:48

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
<!-- 最后更新时间 Wed Dec 09 2026 13:49:48 GMT+0800 (China Standard Time) -->

1. [中国厨师遇害后纽约再现袭华人事件，在美华人应该如何保护自己免受不法侵害？](https://www.zhihu.com/question/2113633130120795000)
1. [12月7日中央政治局会议释放了哪些信号？对普通人有何影响？](https://www.zhihu.com/question/2113292723277120300)
1. [在美遇害的中国公民梁杰财已获捐 630 多万美元，杨紫琼吴彦祖相继发声，怎么看待海外华人的集体声援？](https://www.zhihu.com/question/2113667863542352000)
1. [明知道100℃开水几十秒不能杀菌，人们饭前还是坚持用开水烫碗筷的原因是什么？](https://www.zhihu.com/question/2112213200116650000)
1. [如何评价《流浪地球 3》首支片段？](https://www.zhihu.com/question/2113935981166475000)
1. [台积电、三星暂停部分中国大陆客户先进制程车规芯片项目，哪些车企受到的影响最大？买智能电车要等等吗？](https://www.zhihu.com/question/2113639528821019400)
1. [大连一公交雪天打滑，司机指挥全车人一起蹦让车往前出溜，为什么这样会有用？除了全车蹦迪还有其它好办法吗？](https://www.zhihu.com/question/2113331145144394000)
1. [教育部提出将扩大 2027 届硕士研究生招生规模，哪些专业和领域有望成为扩招重点？此举将带来哪些影响？](https://www.zhihu.com/question/2113625920615608800)
1. [牛吃草的时候，会不会把毛毛虫吃下去？](https://www.zhihu.com/question/1959707083281773600)
1. [《流浪地球3》为什么分上、下部而不是把上部叫3，下部叫4？](https://www.zhihu.com/question/2112487632051749600)
1. [如何看待微软AI CEO 表示「我们是故意落后OpenAI和Anthropic的」？](https://www.zhihu.com/question/2113749979558954500)
1. [如何看待谷爱凌声援梁杰财，称这是一起令人憎恶的暴力行径？](https://www.zhihu.com/question/2113763259467822000)
1. [如何看待小罗伯特·唐尼《复联 5》首映礼故意忽视华裔演员刘思慕？此前曾忽视关继威被批，他为何要这样做？](https://www.zhihu.com/question/2113630392792246300)
1. [植物为什么进化出一堆叶子，而不是进化成光伏板那样的一大片叶子？](https://www.zhihu.com/question/664216024)
1. [为什么有无人机这种机器，却没有人类可穿戴的自由飞行装备呢？](https://www.zhihu.com/question/448523330)
1. [歼-35A在珠海航展表演中拉出马赫环，演练实战动作，实战动作中哪些细节值得关注？其机动作战能力有多强？](https://www.zhihu.com/question/2113270688517842200)
1. [网友称不要给 AI 乱传文件，容易泄露隐私并被拿去训练，真有这么严重吗？用AI时需要注意哪些隐私安全？](https://www.zhihu.com/question/2063358431243630600)
1. [腾讯音乐被曝流失 6400 万月活，是真的吗？为啥用户流失了这么多？](https://www.zhihu.com/question/2113732610417504800)
1. [孩子学吉他学得很一般，甚至有点差，但是兴趣很浓，要继续给他学下去吗？](https://www.zhihu.com/question/2059940823131756000)
1. [西门子冰箱严重质量问题，3-5年变频器海量故障，售后推诿不作为，坚称五年损坏是正常现象，如何看待？](https://www.zhihu.com/question/2109561195971753700)
1. [数码博主王自如称头等舱第一排几乎人手一台 iPhoneDuo，该观察参考价值有多大？](https://www.zhihu.com/question/2112631423416940000)
1. [美籍华裔演员因为梁杰财遇害一案发声被指种族歧视而丢掉工作，为何反种族歧视的发声会反被定义为种族歧视？](https://www.zhihu.com/question/2113720511301804500)
1. [如何证明 1/1+1/3+1/5+…+1/999 ＞ 4 ？](https://www.zhihu.com/question/2091064590247503600)
1. [政治局会议强调为股市、房地产和就业提供新的支持，2027 年哪些政策值得期待？](https://www.zhihu.com/question/2113574736160744700)
1. [《给阿嬷的情书》首日票房 377 万，排片只有 1.6%，最后卖了 20 亿，是谁把它推上去的？](https://www.zhihu.com/question/2111053813280925000)
1. [2627 欧冠联赛第 6 轮，巴塞罗那 2-1 曼城，如何评价这场比赛？](https://www.zhihu.com/question/2113873461684729600)
1. [如何看待追梦格林与乔丹普尔上演世纪拥抱，他俩和好了么，普尔未来会重回勇士吗？](https://www.zhihu.com/question/2113609528956810200)
1. [毕马威报告估算国内不良资产已超10万亿元，且出现了「银行不愿贱卖、AMC不敢高买」的僵局，如何解读？](https://www.zhihu.com/question/2113936530322617300)
1. [首个国际数学奥林匹克竞赛（IMO）金牌水平的端侧模型诞生，意味着什么？](https://www.zhihu.com/question/2113713065829070600)
1. [妻儿因木桥断裂坠河离世，丈夫称木桥存在管理过失，当地表示已履行警示职责，政府无责，这个说法站得住脚吗？](https://www.zhihu.com/question/2111866023108526000)
1. [超4万人请愿更换「梁杰财」案主审法官，其当庭安慰少年嫌犯，称这只是指控而已，该做法是否符合司法规范？](https://www.zhihu.com/question/2113374636914364400)
1. [Key社发布麻枝准讣告，如何评价他的一生？](https://www.zhihu.com/question/2113670377872422400)
1. [如何看待新华社的文章：《长期喝无糖饮料，更容易得糖尿病》？](https://www.zhihu.com/question/2112164288102142500)
1. [Key 社核心创作者麻枝准去世，你对他有哪些回忆？此前罹患咽喉癌放弃积极治疗，这种病有多凶险？](https://www.zhihu.com/question/2113675576871614200)
1. [老鼠闯入沙特足球场乱窜被球员踢飞，裁判将球员红牌罚下，这判罚合理吗？](https://www.zhihu.com/question/2113208876904486000)
1. [华裔店主商店遭暴力袭击，袭击者大喊种族主义口号，纽约连续数天发生针对华裔暴力事件，问题出在哪？](https://www.zhihu.com/question/2113625135760668200)
1. [中国前 11 个月贸易顺差达 1.16 万亿美元，进口激增下顺差为何还在扩大？](https://www.zhihu.com/question/2113584817434580500)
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
<!-- 最后更新时间 Wed Dec 09 2026 15:45:04 GMT+0800 (China Standard Time) -->

1. [不断开创文艺事业繁荣发展新局面](https://s.weibo.com//weibo?q=%23%E4%B8%8D%E6%96%AD%E5%BC%80%E5%88%9B%E6%96%87%E8%89%BA%E4%BA%8B%E4%B8%9A%E7%B9%81%E8%8D%A3%E5%8F%91%E5%B1%95%E6%96%B0%E5%B1%80%E9%9D%A2%23&Refer=new_time)
1. [顺丰被曝明知骗局仍配合发货](https://s.weibo.com//weibo?q=%23%E9%A1%BA%E4%B8%B0%E8%A2%AB%E6%9B%9D%E6%98%8E%E7%9F%A5%E9%AA%97%E5%B1%80%E4%BB%8D%E9%85%8D%E5%90%88%E5%8F%91%E8%B4%A7%23&t=31&band_rank=1&Refer=top)
1. [国防部回应解放军2027年攻台](https://s.weibo.com//weibo?q=%23%E5%9B%BD%E9%98%B2%E9%83%A8%E5%9B%9E%E5%BA%94%E8%A7%A3%E6%94%BE%E5%86%9B2027%E5%B9%B4%E6%94%BB%E5%8F%B0%23&t=31&band_rank=2&Refer=top)
1. [中国航展观众齐唱歌唱祖国](https://s.weibo.com//weibo?q=%23%E4%B8%AD%E5%9B%BD%E8%88%AA%E5%B1%95%E8%A7%82%E4%BC%97%E9%BD%90%E5%94%B1%E6%AD%8C%E5%94%B1%E7%A5%96%E5%9B%BD%23&t=31&band_rank=3&Refer=top)
1. [苏醒回应被后会友期换掉](https://s.weibo.com//weibo?q=%23%E8%8B%8F%E9%86%92%E5%9B%9E%E5%BA%94%E8%A2%AB%E5%90%8E%E4%BC%9A%E5%8F%8B%E6%9C%9F%E6%8D%A2%E6%8E%89%23&t=31&band_rank=4&Refer=top)
1. [字节内部全员信](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%82%E5%86%85%E9%83%A8%E5%85%A8%E5%91%98%E4%BF%A1%23&t=31&band_rank=5&Refer=top)
1. [流浪地球3新角色](https://s.weibo.com//weibo?q=%23%E6%B5%81%E6%B5%AA%E5%9C%B0%E7%90%833%E6%96%B0%E8%A7%92%E8%89%B2%23&t=31&band_rank=6&Refer=top)
1. [王子璇当了6天领队留下1100块钱](https://s.weibo.com//weibo?q=%23%E7%8E%8B%E5%AD%90%E7%92%87%E5%BD%93%E4%BA%866%E5%A4%A9%E9%A2%86%E9%98%9F%E7%95%99%E4%B8%8B1100%E5%9D%97%E9%92%B1%23&t=31&band_rank=7&Refer=top)
1. [大众理想小米三足鼎立](https://s.weibo.com//weibo?q=%23%E5%A4%A7%E4%BC%97%E7%90%86%E6%83%B3%E5%B0%8F%E7%B1%B3%E4%B8%89%E8%B6%B3%E9%BC%8E%E7%AB%8B%23&t=31&band_rank=8&Refer=top)
1. [为什么能力越强的人越会使用AI](https://s.weibo.com//weibo?q=%E4%B8%BA%E4%BB%80%E4%B9%88%E8%83%BD%E5%8A%9B%E8%B6%8A%E5%BC%BA%E7%9A%84%E4%BA%BA%E8%B6%8A%E4%BC%9A%E4%BD%BF%E7%94%A8AI&t=31&band_rank=9&Refer=top)
1. [农村自建房已经进化到这种程度了吗](https://s.weibo.com//weibo?q=%23%E5%86%9C%E6%9D%91%E8%87%AA%E5%BB%BA%E6%88%BF%E5%B7%B2%E7%BB%8F%E8%BF%9B%E5%8C%96%E5%88%B0%E8%BF%99%E7%A7%8D%E7%A8%8B%E5%BA%A6%E4%BA%86%E5%90%97%23&t=31&band_rank=10&Refer=top)
1. [许飞 厉娜](https://s.weibo.com//weibo?q=%E8%AE%B8%E9%A3%9E%20%E5%8E%89%E5%A8%9C&t=31&band_rank=11&Refer=top)
1. [钢铁侠演员外网被大规模声讨](https://s.weibo.com//weibo?q=%23%E9%92%A2%E9%93%81%E4%BE%A0%E6%BC%94%E5%91%98%E5%A4%96%E7%BD%91%E8%A2%AB%E5%A4%A7%E8%A7%84%E6%A8%A1%E5%A3%B0%E8%AE%A8%23&t=31&band_rank=12&Refer=top)
1. [谢娜十年没联系张卫健](https://s.weibo.com//weibo?q=%23%E8%B0%A2%E5%A8%9C%E5%8D%81%E5%B9%B4%E6%B2%A1%E8%81%94%E7%B3%BB%E5%BC%A0%E5%8D%AB%E5%81%A5%23&t=31&band_rank=13&Refer=top)
1. [曝400多万红果粉丝顶流罢工](https://s.weibo.com//weibo?q=%23%E6%9B%9D400%E5%A4%9A%E4%B8%87%E7%BA%A2%E6%9E%9C%E7%B2%89%E4%B8%9D%E9%A1%B6%E6%B5%81%E7%BD%A2%E5%B7%A5%23&t=31&band_rank=14&Refer=top)
1. [特朗普称梁杰财遇害案不需要调查](https://s.weibo.com//weibo?q=%23%E7%89%B9%E6%9C%97%E6%99%AE%E7%A7%B0%E6%A2%81%E6%9D%B0%E8%B4%A2%E9%81%87%E5%AE%B3%E6%A1%88%E4%B8%8D%E9%9C%80%E8%A6%81%E8%B0%83%E6%9F%A5%23&t=31&band_rank=15&Refer=top)
1. [曝虞书欣秉灯游男主各家都在争](https://s.weibo.com//weibo?q=%23%E6%9B%9D%E8%99%9E%E4%B9%A6%E6%AC%A3%E7%A7%89%E7%81%AF%E6%B8%B8%E7%94%B7%E4%B8%BB%E5%90%84%E5%AE%B6%E9%83%BD%E5%9C%A8%E4%BA%89%23&t=31&band_rank=16&Refer=top)
1. [原来谷爱凌一直是黑色头发啊](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E8%B0%B7%E7%88%B1%E5%87%8C%E4%B8%80%E7%9B%B4%E6%98%AF%E9%BB%91%E8%89%B2%E5%A4%B4%E5%8F%91%E5%95%8A%23&t=31&band_rank=17&Refer=top)
1. [黄多多声援梁杰财](https://s.weibo.com//weibo?q=%23%E9%BB%84%E5%A4%9A%E5%A4%9A%E5%A3%B0%E6%8F%B4%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=18&Refer=top)
1. [宁艺卓ins为梁杰财发声](https://s.weibo.com//weibo?q=%23%E5%AE%81%E8%89%BA%E5%8D%93ins%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=19&Refer=top)
1. [林诗栋1比4不敌户上隼辅](https://s.weibo.com//weibo?q=%E6%9E%97%E8%AF%97%E6%A0%8B1%E6%AF%944%E4%B8%8D%E6%95%8C%E6%88%B7%E4%B8%8A%E9%9A%BC%E8%BE%85&t=31&band_rank=20&Refer=top)
1. [九成美与若若的判决结果](https://s.weibo.com//weibo?q=%E4%B9%9D%E6%88%90%E7%BE%8E%E4%B8%8E%E8%8B%A5%E8%8B%A5%E7%9A%84%E5%88%A4%E5%86%B3%E7%BB%93%E6%9E%9C&t=31&band_rank=21&Refer=top)
1. [韩国网友称更该尊敬梁杰财](https://s.weibo.com//weibo?q=%E9%9F%A9%E5%9B%BD%E7%BD%91%E5%8F%8B%E7%A7%B0%E6%9B%B4%E8%AF%A5%E5%B0%8A%E6%95%AC%E6%A2%81%E6%9D%B0%E8%B4%A2&t=31&band_rank=22&Refer=top)
1. [9岁男孩被老人溺爱患肾衰晚期](https://s.weibo.com//weibo?q=%239%E5%B2%81%E7%94%B7%E5%AD%A9%E8%A2%AB%E8%80%81%E4%BA%BA%E6%BA%BA%E7%88%B1%E6%82%A3%E8%82%BE%E8%A1%B0%E6%99%9A%E6%9C%9F%23&t=31&band_rank=23&Refer=top)
1. [屋顶上的韩国人亲历者将悼念梁杰财](https://s.weibo.com//weibo?q=%23%E5%B1%8B%E9%A1%B6%E4%B8%8A%E7%9A%84%E9%9F%A9%E5%9B%BD%E4%BA%BA%E4%BA%B2%E5%8E%86%E8%80%85%E5%B0%86%E6%82%BC%E5%BF%B5%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=24&Refer=top)
1. [林诗栋全年WTT单打0冠](https://s.weibo.com//weibo?q=%23%E6%9E%97%E8%AF%97%E6%A0%8B%E5%85%A8%E5%B9%B4WTT%E5%8D%95%E6%89%930%E5%86%A0%23&t=31&band_rank=25&Refer=top)
1. [前联想副总裁手搓网页为梁杰财发声](https://s.weibo.com//weibo?q=%23%E5%89%8D%E8%81%94%E6%83%B3%E5%89%AF%E6%80%BB%E8%A3%81%E6%89%8B%E6%90%93%E7%BD%91%E9%A1%B5%E4%B8%BA%E6%A2%81%E6%9D%B0%E8%B4%A2%E5%8F%91%E5%A3%B0%23&t=31&band_rank=26&Refer=top)
1. [双胞胎记号弄丢分不清大小](https://s.weibo.com//weibo?q=%E5%8F%8C%E8%83%9E%E8%83%8E%E8%AE%B0%E5%8F%B7%E5%BC%84%E4%B8%A2%E5%88%86%E4%B8%8D%E6%B8%85%E5%A4%A7%E5%B0%8F&t=31&band_rank=27&Refer=top)
1. [白小纯所有读不清的字都在里面](https://s.weibo.com//weibo?q=%23%E7%99%BD%E5%B0%8F%E7%BA%AF%E6%89%80%E6%9C%89%E8%AF%BB%E4%B8%8D%E6%B8%85%E7%9A%84%E5%AD%97%E9%83%BD%E5%9C%A8%E9%87%8C%E9%9D%A2%23&t=31&band_rank=28&Refer=top)
1. [短剧演员岳雨婷直播带货](https://s.weibo.com//weibo?q=%23%E7%9F%AD%E5%89%A7%E6%BC%94%E5%91%98%E5%B2%B3%E9%9B%A8%E5%A9%B7%E7%9B%B4%E6%92%AD%E5%B8%A6%E8%B4%A7%23&t=31&band_rank=29&Refer=top)
1. [印度少女吞下手机36小时](https://s.weibo.com//weibo?q=%23%E5%8D%B0%E5%BA%A6%E5%B0%91%E5%A5%B3%E5%90%9E%E4%B8%8B%E6%89%8B%E6%9C%BA36%E5%B0%8F%E6%97%B6%23&t=31&band_rank=30&Refer=top)
1. [虞书欣回复杨超越](https://s.weibo.com//weibo?q=%23%E8%99%9E%E4%B9%A6%E6%AC%A3%E5%9B%9E%E5%A4%8D%E6%9D%A8%E8%B6%85%E8%B6%8A%23&t=31&band_rank=31&Refer=top)
1. [梁杰财案13岁嫌犯母亲酗酒开派对](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8813%E5%B2%81%E5%AB%8C%E7%8A%AF%E6%AF%8D%E4%BA%B2%E9%85%97%E9%85%92%E5%BC%80%E6%B4%BE%E5%AF%B9%23&t=31&band_rank=32&Refer=top)
1. [小英cos张元英](https://s.weibo.com//weibo?q=%23%E5%B0%8F%E8%8B%B1cos%E5%BC%A0%E5%85%83%E8%8B%B1%23&t=31&band_rank=33&Refer=top)
1. [法拉盛华人女工被捅约77刀身亡](https://s.weibo.com//weibo?q=%E6%B3%95%E6%8B%89%E7%9B%9B%E5%8D%8E%E4%BA%BA%E5%A5%B3%E5%B7%A5%E8%A2%AB%E6%8D%85%E7%BA%A677%E5%88%80%E8%BA%AB%E4%BA%A1&t=31&band_rank=34&Refer=top)
1. [十年前喜茶40一杯排队两小时](https://s.weibo.com//weibo?q=%E5%8D%81%E5%B9%B4%E5%89%8D%E5%96%9C%E8%8C%B640%E4%B8%80%E6%9D%AF%E6%8E%92%E9%98%9F%E4%B8%A4%E5%B0%8F%E6%97%B6&t=31&band_rank=35&Refer=top)
1. [梁杰财案12岁黑人罪犯的家长露面了](https://s.weibo.com//weibo?q=%23%E6%A2%81%E6%9D%B0%E8%B4%A2%E6%A1%8812%E5%B2%81%E9%BB%91%E4%BA%BA%E7%BD%AA%E7%8A%AF%E7%9A%84%E5%AE%B6%E9%95%BF%E9%9C%B2%E9%9D%A2%E4%BA%86%23&t=31&band_rank=36&Refer=top)
1. [华人区众筹近十万雇白人保安](https://s.weibo.com//weibo?q=%E5%8D%8E%E4%BA%BA%E5%8C%BA%E4%BC%97%E7%AD%B9%E8%BF%91%E5%8D%81%E4%B8%87%E9%9B%87%E7%99%BD%E4%BA%BA%E4%BF%9D%E5%AE%89&t=31&band_rank=37&Refer=top)
1. [九成美和田栩宁方的案子不是同一个](https://s.weibo.com//weibo?q=%23%E4%B9%9D%E6%88%90%E7%BE%8E%E5%92%8C%E7%94%B0%E6%A0%A9%E5%AE%81%E6%96%B9%E7%9A%84%E6%A1%88%E5%AD%90%E4%B8%8D%E6%98%AF%E5%90%8C%E4%B8%80%E4%B8%AA%23&t=31&band_rank=38&Refer=top)
1. [成东日女儿这么大了](https://s.weibo.com//weibo?q=%23%E6%88%90%E4%B8%9C%E6%97%A5%E5%A5%B3%E5%84%BF%E8%BF%99%E4%B9%88%E5%A4%A7%E4%BA%86%23&t=31&band_rank=39&Refer=top)
1. [印度少女吞下手机后腹痛自行服药](https://s.weibo.com//weibo?q=%23%E5%8D%B0%E5%BA%A6%E5%B0%91%E5%A5%B3%E5%90%9E%E4%B8%8B%E6%89%8B%E6%9C%BA%E5%90%8E%E8%85%B9%E7%97%9B%E8%87%AA%E8%A1%8C%E6%9C%8D%E8%8D%AF%23&t=31&band_rank=40&Refer=top)
1. [宋威龙出差也要住双床房吗](https://s.weibo.com//weibo?q=%23%E5%AE%8B%E5%A8%81%E9%BE%99%E5%87%BA%E5%B7%AE%E4%B9%9F%E8%A6%81%E4%BD%8F%E5%8F%8C%E5%BA%8A%E6%88%BF%E5%90%97%23&t=31&band_rank=41&Refer=top)
1. [眉姐姐和温太医都不背人了](https://s.weibo.com//weibo?q=%23%E7%9C%89%E5%A7%90%E5%A7%90%E5%92%8C%E6%B8%A9%E5%A4%AA%E5%8C%BB%E9%83%BD%E4%B8%8D%E8%83%8C%E4%BA%BA%E4%BA%86%23&t=31&band_rank=42&Refer=top)
1. [旧金山市议会悼念梁杰财](https://s.weibo.com//weibo?q=%23%E6%97%A7%E9%87%91%E5%B1%B1%E5%B8%82%E8%AE%AE%E4%BC%9A%E6%82%BC%E5%BF%B5%E6%A2%81%E6%9D%B0%E8%B4%A2%23&t=31&band_rank=43&Refer=top)
1. [字节办公椅开始员工回购](https://s.weibo.com//weibo?q=%23%E5%AD%97%E8%8A%82%E5%8A%9E%E5%85%AC%E6%A4%85%E5%BC%80%E5%A7%8B%E5%91%98%E5%B7%A5%E5%9B%9E%E8%B4%AD%23&t=31&band_rank=44&Refer=top)
1. [原来过期的食品都是这样处理的](https://s.weibo.com//weibo?q=%23%E5%8E%9F%E6%9D%A5%E8%BF%87%E6%9C%9F%E7%9A%84%E9%A3%9F%E5%93%81%E9%83%BD%E6%98%AF%E8%BF%99%E6%A0%B7%E5%A4%84%E7%90%86%E7%9A%84%23&t=31&band_rank=45&Refer=top)
1. [孙老奶回应谷爱凌](https://s.weibo.com//weibo?q=%23%E5%AD%99%E8%80%81%E5%A5%B6%E5%9B%9E%E5%BA%94%E8%B0%B7%E7%88%B1%E5%87%8C%23&t=31&band_rank=46&Refer=top)
1. [元旦可以请4休9](https://s.weibo.com//weibo?q=%23%E5%85%83%E6%97%A6%E5%8F%AF%E4%BB%A5%E8%AF%B74%E4%BC%919%23&t=31&band_rank=47&Refer=top)
1. [下雪天穿什么香](https://s.weibo.com//weibo?q=%23%E4%B8%8B%E9%9B%AA%E5%A4%A9%E7%A9%BF%E4%BB%80%E4%B9%88%E9%A6%99%23&t=31&band_rank=48&Refer=top)
1. [全哥回复青稚的商务低端](https://s.weibo.com//weibo?q=%23%E5%85%A8%E5%93%A5%E5%9B%9E%E5%A4%8D%E9%9D%92%E7%A8%9A%E7%9A%84%E5%95%86%E5%8A%A1%E4%BD%8E%E7%AB%AF%23&t=31&band_rank=49&Refer=top)
1. [户上隼辅回应首轮淘汰林诗栋](https://s.weibo.com//weibo?q=%23%E6%88%B7%E4%B8%8A%E9%9A%BC%E8%BE%85%E5%9B%9E%E5%BA%94%E9%A6%96%E8%BD%AE%E6%B7%98%E6%B1%B0%E6%9E%97%E8%AF%97%E6%A0%8B%23&t=31&band_rank=50&Refer=top)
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
