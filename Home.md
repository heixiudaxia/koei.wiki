## 入库链路ConsoWarehouseInboundJob
### 对应的StatusEnum 121
* ConsoServiceEnum可能存在的业务切换，通过warehouseId返回正确的业务枚举
* 限重校验，超重不能入库（大件，特货，普货）
* 包裹履行记录数据处理（调价费、长宽高）
* 事务处理（包裹履行记录、节点记录、日志记录）（线下拆包的情况处理）
* 发出notify消息，包裹入库
* 发出事件TradeWarehouseEntryEvent，tcTag处理
* 入库成功或失败都会发出事件TradeWarehouseEntrySendMessageEvent，发送旺旺消息，发送手淘消息（包包计划单独处理，入库成功不会发送消息，入库失败发送gTouch消息）
* 发布ISS任务：包裹在仓库超期的定时通知任务(15 30 50 58 60 滞留期满销毁处理)；包裹销毁的定时通知任务
* job完成，接下来走notify通用处理消息的逻辑


### 新增、修改涉及到的表
* ctp_sub_package（拆包入库）
* ctp_package_fulfil（包裹履行表）
* ctp_package_fulfil_node（履行节点表）
* ctp_package_fulfil_log（履行日志表）

### CtpFulfilNotifyListener通用的消息处理方法（一段）
#### AccountNotifyHandler#processPackgeMsg（结算点、灰度逻辑、调用其他服务）
#### CustomersHandler#processPackgeMsg（打lc标、如果是4PL自营集运(已经没了)给控制塔发消息）
#### FirstHandToGsdpHandler#processPackgeMsg（一段发货交接gsdp，调用client接口、虚假签收业务、有开关）
#### LdHandler#processPackgeMsg（没有处理逻辑）
#### OutboundConsignHandler#processPackgeMsg（没有处理逻辑、出库属于二段）
#### PerceptionCenterLogHandler#processPackgeMsg（感知中心日志、有开关）
#### RealNameAuthHandler#processPackgeMsg（没有处理逻辑、实名制、属于二段）
#### Sdd2ConsoAbstractHandler#processPackgeMsg（直送转集运处理、部分节点支持、出库通知|仓库出库|仓库入库、）
#### TcTagHandler#processPackgeMsg（打交易标tcTag、有灰度开关）