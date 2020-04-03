# OM-DashboardUI新增Ad Network流程

---

### 数据录入
表名： om_adnetwork
在该表新加入要添加的Ad Network基础信息
重点列说明

|  属性   |  说明  |
|  ----  | ----  |
| id  | 唯一标识 |
| name  | 名称 |
| class_name  | 样式别名，前端使用该值来渲染logo，logo重命名为"class_name.svg",文件存放到/publisher/logo/目录下即可 |
| ios_adtype  | iOS支持的广告类型,二进制的位置[Interstitial,RewardVideo,Native,Banner] |
| android_adtype  | Android支持的广告类型,二进制的位置[Interstitial,RewardVideo,Native,Banner] |

### 涉及前端文件改动

#### Ad Network创建和编辑 
表单信息组件： /src/views/mediation/modules/createNetworkApp.vue

```
<div v-else-if="id===2">
    <!-- AdMob -->
    <om-form label="App ID" field="adnAppKey" tip="..." />
    <om-form label="Publisher ID" field="reportAppId" tip="..." />
    <om-form label="Client ID" field="clientId" tip="..." />
    <om-form label="Client Secrect" field="clientSecret" tip="..." />
</div>

```
id是引用createNetworkApp.vue组件时传递过来，这里需要增加一段配置，代码如上：</br>
om-form是二次封装的input输入组件，支持label定义、绑定的field名称、tip（输入框后的提示信息），同时还支持是否必填参数，必填参数会有默认的校验，默认文案“label can not be empty.”</br>
这里需要与数据库作一一对应，network需要录入的信息定义好后与om_adnetwork_app表作关联</br>
如AdMob需要的四个参数分别对应到了om_adnetwork_app表中的adn_app_key、report_app_id、client_id、client_secret，这部分可以自定义。</br>




