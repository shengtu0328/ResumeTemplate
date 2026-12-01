<center>
     <h1>肖睿卿</h1>
     <div>
         <span>
             JAVA 后端开发(具备 AI Agent 全栈开发经验) | 
         </span>
         <span>
              9年工作经验 | 
         </span>
        <span>
              本科 | 
         </span>
         <span>
              男 | 
         </span>
         <span>
              1995.3.28 | 
         </span>
         <span>
              居住上海 | 
         </span>
         <span>
              一周内到岗
         </span>
    </div>
   <div>
      <br>
    </div>
     <div>
         <span>
             <img src="resume/phone.svg" width="18px">
              <img src="resume/weixin.svg" width="18px">
             15821097635
         </span>
         <span>
             <img src="resume/email.svg" width="18px">
             <a href="mailto:xiaoruiqing0328@163.com"> xiaoruiqing0328@163.com</a>
         </span>
         <span>
             <img src="resume/website.svg" width="18px">
             <a href="https://shengtu0328.github.io"> https://shengtu0328.github.io</a>
         </span>
     </div>
 </center>


## <img src="resume/skill.svg" height="20px"> 专业技能

- Java基础扎实，熟悉集合，JUC，了解内存模型，理解JVM基本原理。熟悉常用的设计模式，具有良好的编码习惯
- 掌握 Spring Boot3+MyBatis-Plus 独立开发后端项目，熟悉 Spring Cloud 微服务全家桶，能独立完成微服务项目的拆分和治理 
- 熟悉MySQL，Oracle，达梦 对数据库中的锁，索引有一定的理解，实践过分库分表、有一定的索引优化，SQL调优经验
- 熟悉 Redis 缓存中间件，实践过 Caffeine 多级缓存架构、分布式锁、缓存雪崩/穿透解决方案。熟悉 Elasticsearch，RocketMQ，RabbitMQ
- 熟悉Vue，Ant Design Vue 有实际前端开发经验
- 通过CET-6，能用英语进行沟通。对认证授权，电商，支付，爬虫，文件处理，OSS有一定的经验
- 熟悉Vibe Coding、能利用Claude Code/Codex/Trae 等AI编程工具开发全栈项目

## <img src="resume/project.svg" height="20px"> 工作和项目经历

### 中电金信软件（上海）有限公司-高级开发工程师<span class="right" style="float:right">2024.05 ~ 至今</span>

####  | 东方航空机上WiFi云平台 | 2024.05 - 至今 |

项目描述： 

- 东航空中WiFi业务云端平台，涵盖旅客上网认证、WiFi产品售卖、航班与流量监控、机组移动客舱、互联门户页、运营管理后台等业务。
- 技术栈：Java 17、Spring Cloud、Spring Security、JWT、MyBatis-Plus、Sharding-JDBC、Oracle、MySQL、达梦DM8、Redis、Caffeine、RabbitMQ、RocketMQ

我的职责：

- 国产化迁移：完成业务从 Oracle、MySQL 到达梦DM8 的迁移改造，处理分页、序列、日期函数、大字段等方言兼容问题。
     基于 AbstractRoutingDataSource + @DataSource 注解实现多数据源动态路由。
- 双写同步：自定义 @DualWrite 注解 + AOP 开启双写上下文，MyBatis 拦截器采集写操作（参数 JSON 快照）。
     事务提交后（afterCommit）经 MQ 异步投递，消费端在目标库重放，保障迁移期间双库数据一致，封装为公共组件复用。
- 分库分表：Sharding-JDBC 对用户 Token 表按 HASH_MOD 分表，扩展 ShardingSphere 适配达梦方言与元数据。
     历史业务大表按年度拆表。
- 工程质量：Checkstyle 规范检查、ArchUnit 架构约束测试、MockWebServer 模拟外部接口单元测试。

### 上海极链科技发展集团有限公司-JAVA开发 <span class="right" style="float:right">2022.01 ~ 2023.07</span>

####  | 新神眼系统 | 2022.07 - 2023.06 |

项目描述： 

- 新神眼系统是基于图像识别文本过滤的检测模型，检测视频、音频、图片、文本中敏感等风险内容的内容审核系统。

- 技术栈：SpringBoot、SpringSecurity、Nacos、ELK、RocketMQ、Redis、MyBatis、MySQL

我的职责：

- 主导设计将复杂的文件分析任务流程按RocketMQ topic解耦，单一职责方便维护。
- 负责平台的登录认证，使用SpringSecurity完成系统的认证授权。
- 负责监管内容模块开发，使用Playwright实现网站、微博的爬虫，并利用ELK存储爬虫文件元数据及其他抽取数据。
- 使用FreeMarker模板引擎转化多类型数据源的数据为标准抽取数据。
- 使用AOP切面方式实现操作日志异步输出到ELK并集成starter，实现高效搜索日志和排查问题。
- 使用FFmpeg将视频文件转成.m3u8文件实现多码流和切图。

### 上海添玑网络服务有限公司-JAVA开发 <span class="right" style="float:right">2021.01 ~  2021.12 </span>
####  | 添玑商城 |  2021.07 - 2021.12 |

项目描述： 

- 添玑商城是致力于房地产行业、提供多领域全周期数据资产交易的平台，模式类似于天猫。

- 技术栈：SpringCloud、SpringSecurityOauth2、Apollo、Elasticsearch、RabbitMQ、Redis、MySQL、SpringDataJPA

我的职责： 

- 负责研发地产文库搜索功能，使用ES的hanlp_analyzer插件对搜索内容进行词性划分，据词性计算得分，使分词结果保留更多语义提升搜索召回率，定期更新专名词典维护索引。
- 使用WebMagic爬取网站丰富文库内容。
- 使用 FFmpeg 实现课程视频的转码、加密。

#### | 易小蜂 |  2021.01 - 2021.06 |

项目描述： 

- 易小蜂是主要用于采集小区实拍照片的数据众包平台，由 App 采集端、PC 分包商端和运营平台组成。

- 技术栈：SpringBoot、SpringSecurityOauth2、RabbitMQ、Redis、PostgreSQL

我的职责： 

- 负责研发文件上传功能，调用阿里云OSS完成文件上传，水印及缩印。
- 使用metadata-extractor校验照片exif信息，并进行加密、签名，在提交任务时校验。
- 使用SpringSecurityOauth2和Zuul完成不同端的认证和授权。
- 使用QGIS导入shapefile文件，并进行坐标系转换，使用PostgreSQL和PostGIS完成小区地理信息相关的计算。

### 上海出奇信息科技有限公司-JAVA开发 <span class="right" style="float:right">2019.05 ~  2020.12 </span>
### 上海移通网络有限公司-JAVA开发 <span class="right" style="float:right">2017.08 ~  2019.03</span>



## <img src="resume/education.svg" height="20px"> 教育经历

### 上海电机学院 本科统招 / 软件工程<span class="right" style="float:right">2013.09 ~ 2017.07</span>
