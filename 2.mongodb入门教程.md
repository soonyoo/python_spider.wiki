### 1.官网地址：
`http://www.mongodb.org/`
>下载地址：

`https://www.mongodb.com/download-center/community`

### 2.入门教程
`http://www.runoob.com/mongodb/mongodb-tutorial.html`

### 3.python操作mongoDB
#### 3.1 连接mongodb
> 安装pymongo
```shell
$ conda install pymongo
```

```python
# -*- coding:utf-8 -*-

from pymongo import MongoClient

conn = MongoClient('192.168.0.113', 27017)
db = conn.mydb  #连接mydb数据库，没有则自动创建
my_set = db.test_set　　#使用test_set集合，没有则自动创建
```

#### 3.2 插入数据
```python
#插入数据单条数据
student={
    '_id':1,
    'name':'python',
    'age':200,
}
result=collection.insert(student)
print(result)  #返回一个InsertOneResult实例

#插入多条数据
suudentany=[
    {'_id':2,'name':'java','age':300},
    {'_id':3,'name':'javascript','age':400},
    {'_id':4,'name':'c++','age':500}
]
result=collection.insert_many(suudentany)
print(result)
print(result.inserted_ids) #显示插入数据id列表
```
#### 3.3 查询数据
```python
result=collection.find_one({'name':'python'}) #查询单条数据
print(type(result))  #返回字典类型
print(result)
#查询多条数据，需要迭代读取
resultall=collection.find()
for i in resultall:
    print(i)
```
>过滤查询匹配的文档
```python
resultfiter=collection.find({'age':{'$gt':300}})  #查询age大于300的文档
for i in resultfiter:
    print(i)
```

{'_id': 3, 'name': 'javascript', 'age': 400}
{'_id': 4, 'name': 'c++', 'age': 500}

>比较符号还有：$lt小于、$gt大于、$lte小于等于、$gte大于等于、$ne不等于、$in在范围内、$nin不在范围内


| 符号 | 含义 | 示例 |
| --- | --- | --- |
|$lt	|小于	    |{'age': {'$lt': 20}}|
|$gt	|大于	    |{'age': {'$gt': 20}}|
|$lte	|小于等于   |{'age': {'$lte': 20}}|
|$gte	|大于等于   |{'age': {'$gte': 20}}|
|$ne	|不等于	    |{'age': {'$ne': 20}}|
|$in	|在范围内	|{'age': {'$in': [20, 23]}}|
|$nin	|不在范围内	|{'age': {'$nin': [20, 23]}}|


>另外还可以用正则匹配$regex
``` python
result=collection.find({'name':{'$regex':'^p.*'}}) #匹配以P开头的name
```
>其他功能符号：$exists属性是否存在、$type类型判断、$mod数字余数、$text文本查询、$shere条件查询
>更多详细用法可以在MongoDB官网找到：https://docs.mongodb.com/manual/reference/operator/query/

|符号 |含义	  |示例	|示例含义|
| --- | --- | --- | --- |
|$regex	|匹配正则	|{'name': {'$regex': '^M.*'}}	|name以M开头|
|$exists|	属性是否存在 |	{'name': {'$exists': True}}	|name属性存在|
|$type	|类型判断	|{'age': {'$type': 'int'}}	|age的类型为int|
|$mod	|数字模操作	|{'age': {'$mod': [5, 0]}}	|年龄模5余0|
|$text	|文本查询	|{'$text': {'$search': 'Mike'}}	|text类型的属性中包含Mike字符串|
|$where	|高级条件查询|	{'$where': 'obj.fans_count == obj.follows_count'}	|自身粉丝数等于关注数|

#### 3.4 计数
>要统计查询结果有多少条数据，可以调用count()方法
```python
count=collection.find().count()
#或者统计符合条件的数据
count=collection.find({'age':20}).count()
```

#### 3.5 排序

>排序时，直接调用sort()方法，并在其中传入排序的字段及升降序标志即可
>pymongo.ASCENDING为升序，pymongo.DESCENDING为降序

```python

results=collection.find().sort('name',pymongo.ASCENDING)
```
#### 3.6 偏移
>如只想去某几个元素，可以利用skip()方法偏移位置来忽略前面的元素

`results=collection.find().sort('name',pymongo.ASCENDING).skip(2) #只取第三个及后面的元素`

>另外还可以使用limit()方法指定要取的结果个数

`results=collection.find().sort('name',pymongo.ASCENDING).skip(2).limit(2)  #只取两个结果`
#### 3.7 更新
>可以使用update()方法来更新数据，但此方法不够安全可以使用$set它只 更新存在文档内存在的字段

```python

result=collection.update({'name':'python'},{'date':8})
#上面方法不安全，它会将除了_id和要更新的数据外的其他字段会被删除
#使用$set会比较安全
result=collection.update({'name':'python'},{'$set':{'date':12}})
```
>官方推荐使用update_one()和update_many()方法，来严格控制影响的字段，它需要使用$类型的操作字符来作为字典的键名

```python
result=collection.update_one({'_id':3},{'$set':{'name':'javascript'}})
print(result)
print(result.matched_count,result.modified_count) #打印匹配的数据条数和影响的数据条数

#updata_many()会将所有符合条件的数据都更新
result=collection.update_many({'date':{'$gt':2}},{'$inc':{'data':10}})  #将所有date值大于2的文档加上10
```
#### 3.8 删除
>删除可以使用的方法有remove()符合条件的数据都会被删除，
>delete_one()值删除符合条件的第一条和delete_many()删除所有符合条件的
```python
result=collection.delete_one({'name':'java'})  
result1=collection.delete_many({'data':{'$gt':20}})
```
#### 3.9 其他操作
>pyMongo还提供了一些组合方法：
``` python
find_one_and_delete()   查找后删除
find_one_and_replace()  查找后替换
find_one_and_update()  查找后更新
create_index()   在集合上创建索引
create_indexes()  在集合上创建一个或多个索引
drop_index()  删除此集合上的索引
更多集合操作方法：http://api.mongodb.com/python/current/api/pymongo/collection.html
 pymongo的API文档：http://api.mongodb.com/python/current/api/pymongo/index.html
```