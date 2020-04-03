# OM-ADC新增AdNetwork流程

---

## 第一步：新增原始数据表
表名： report_xxx
在该表对应拉取回来的原始数据

## 第二步：service中新增数据拉取处理
### 1.新增RequestXxxx 使用定时任务创建任务(可继承BaseTask类)，将任务插入数据库report_adnetwork_task表中
#### 1）如继承BaseTask类，需要修改BaseTask 
##### a)getWhereSql方法增加新adnetwork的必须字段条件，如:
        case 14://Mintegral
            fileds = new String[]{"adn_api_key", "user_signature"};
            break;
##### b)buildApiInfo方法增加新adnetwork配置字段处理
        case 14://Mintegral
            map.put("adn_api_key", rs.getString("adn_api_key"));
            map.put("user_signature", rs.getString("user_signature"));
            break;
#### 2）如有特殊情况如facebook的处理无法继承BaseTask,参看ReportFacebook处理方式

### 2.新增DownloadXxxx 数据拉取任务处理(可继承AdnBaseService)
  #### 1）创建定时任务从report_adnetwork_task取出新增Adnetwork的任务放入队列中
  #### 2）创建定时任务从队列中将任务取出进行数据拉取
  #### 3）将数据处理后入库到report_xxx表
  #### 4）将report_xxx表数据采用SQL方式构造为ReportAdnData数据结构
  #### 5）调用AdnBaseService中toAdnetworkLinked方法，将数据关联到report_adnetwork_linked表
  #### 6）调用AdnBaseService中reportLinkedToStat方法将数据汇总到stat_adnetwork表



