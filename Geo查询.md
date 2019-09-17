### 目前支持的Geo查询`geo_bounding_box`,`geo_distance`,`geo_polygon`

### 示例
```sql
select * from student where location.coordinate between [30,70] and [20,50]   --geo_bounding_box
select * from student where location.coordinate in [[30.132,50],[40,60],[50,212]]  --geo_polygon
select * from student where location.coordinate=[40,30] and distance='100km'  --geo_distance
```