通过mysql慢查询日志查找对应的sql语句。

美团开源的SQLAdvisor。它基于MySQL原生态词法解析，结合分析SQL中的where条件、聚合条件、多表Join关系给出索引优化建议。
去哪儿开源的Inception。侧重于根据内置的规则，对SQL进行审核。
阿里的Cloud DBA。根据官方文档介绍，其也是提供SQL优化建议和改写。


在uis中，有个TBL_STORAGE_VOLUME表，它的联合索引是 key 'STORAGE_VOLUME_Index' ('HOST_ID','DOMAIN_ID')
HOST_ID的选择性为0.0702，DOMAIN_ID的选择性为0.9825。
将联合索引修改为key 'STORAGE_VOLUME_Index' ('DOMAIN_ID','HOST_ID')。