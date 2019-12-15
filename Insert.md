### elasticsearch中的index
>> 暂不支持插入nested对象和array对象
```sql
-- 不指定[_id] elasticsearch将自动生成
insert into students(name,age,numList,_id) values('iamazy','23',[1,2,3,'4'],'123')
```