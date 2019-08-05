### 1. elasticsearch的routing查询
```sql
select * from apple order by lastModified routing by 'fdsfdsfdf','hsdjkdsd' limit 20,10
```

### 2. routing by railroad diagram
![routingBy](https://github.com/iamazy/elasticsql/blob/master/data/images/railroad/routing.png)