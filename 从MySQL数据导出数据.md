## 1. 查看导入数据模块的说明书
```shell
statstools export_data -h
```
## 2. 使用示例
`sql_query_1_2.sql` 文件可以在 主文件夹下的 `example/sql` 下可以找到。
```shell

statstools export_data -uri mysql://xiehb:weallfly@10.0.16.103:3306/LPE -q sql_query_1_2.sql -on windowa -n 16 -o ./query.parquet
```