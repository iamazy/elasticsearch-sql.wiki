### 1. elasticsearch中的delete_by_query
```sql
# 不指定limit，默认删除条数为15条
delete from students where grade <60 limit 10; 
```