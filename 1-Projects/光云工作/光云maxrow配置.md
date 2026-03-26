## **配置位置**

- [Diamond配置中心](Diamond)
- `groupId：kmerp ｜dataId：sql_manage`

---

## **关键参数说明**

|参数值|作用|问题点|
|---|---|---|
|`applicationNameEndStr`|项目名后缀|all可以全部项目，校验通过环境加后缀，如gray_erp_items，需要配置_erp_items|
|`profileStr`|环境|填all即可|
|`companyIdStr`|公司id|填all即可|
|`statementNameStr`|sql名|留空即可|
|`tableNameStartStr`|表名|一般不可加分表号，如dmj_item|
|`maxRowLimit`|最大返回条目||
|`excludeResultClassStr`|排除返回值|**为xml中 resultClass的值，比如List<Long>实际为Long**|

---

## **常见报错与处理**

- **现象**：日志出现 OOM Alert。
- **动作**：去 Diamond 调大 oomMaxRowLimit。