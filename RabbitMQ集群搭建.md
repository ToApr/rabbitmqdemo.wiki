# RabbitMq 集群
  三台机子 - rabbit1，rabbit2， rabbit3
 ### 1.第一步，配置各个节点的hosts 文件，让各个节点都能互相
识别对方的存在。比如在LÏnux 系统中可以编辑/etc/hosts 文件，在其上添加E 地址与节点
Windows Host 位置    C:\Windows\System32\drivers\etc  
名称的映射信息:  

|ip|机器名|
|---|---|
|192 . 168.0 .2 |rabbit1|
|192.168.0 .3 | rabbit2|
|192.168.0 . 4 |rabbit3|

### 2. 集群形成通过