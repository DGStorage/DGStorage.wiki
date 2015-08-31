Welcome to use Version Lambda, a long term service edition of DGStorage. we will no longer support it until Dec.31st,2015. 

#Lifecycle
* functional supporting：to Sep.30th,2015
* security supporting: to Dec.31st,2015.

#Package information
* KB32:https://github.com/DGStorage/KB32

#Python3 edition usage
##quick guide
To use DGStorage, please download the source code for DGStorage. Then write ```import DGStorage``` for using.
```Python
 import DGStorage
 a=DGStorage.DGStorage()
 a.create('db') 
 a.select('db') 
 a.add('nihao','hello')
 a.get('nihao') 
```

##Opinions
DGStorage privade a serious of settings. Using your editor open ```DGStorage.py``` , you'll see these configs:
* ```DGSTORAGE_CHARSET``` :Define the charset DGStorage used .The default value is  ```utf8``` 。
* ```DGSTORAGE_SINGLECOLLECTIONLIMIT``` Define how many data can storage in one data collection. Normally, for regular usage, set a big number. The default value is  ```1024```。
* ```DGSTORAGE_SEARCHRANGE``` :该项目指定了在添加数据时，会检索已经存在的几个数据集，来优先填满未饱和的数据集。而不是另外创建新的。使用较小的值可能导致数据分块的浪费，但能够加快数据的添加速度。The default value is  ```3``` 。
* ```DGSTORAGE_SEARCHINDEXLIMIT``` :该项目指定了DGStorage能够为多少关键字创建索引。一个较大的值会提升数据查询的速度，但可能占用更多空间。The default value is  ```64``` 。
* ```DGSTORAGE_SEARCHCACHELIMIT``` :该项目指定了DGStorage能够为多少关键字的搜索创建缓存。一个较大的值会提升数据查询的速度，但可能占用更多空间。The default value is  ```32``` 。
* ```DGSTORAGE_PROPCACHELIMIT``` :该项目指定了DGStorage能够为多少属性的排序操作( ```sort()``` )创建索引。一个较大的值会提升数据查询的速度，但可能占用更多空间。The default value is  ```16``` 。
* ```DGSTORAGE_SAFETY``` :该项目指定了DGStorage是否执行安全模式，在安全模式下，DGStorage对于数据集合的访问被限制在工作目录下。 ```/\``` 等字符会被转义。

##create(name) - Create a data collection
To use DGStorage. First we need create a data collection. Data collection refers a dir with datas.
```python
import DGStorage
a=DGStorage.DGStorage()
a.create('collecionname')
```
It will return ```True``` when success. Return ```False``` when failed.
When ```Security``` settings is enabled, 包含 ```/\``` 等字符会被转义，不能够在除工作目录的其他位置创建数据集合。

##select(name) - Select a data collection
To use DGStorage, you should select a data collection for DGStorage.
```python
import DGStorage
a=DGStorage.DGStorage()
a.select('collecionname')
```
该方法在创建成功后会返回数据分块的数量（整数），如 ```2``` 。
When ```Security``` settings is enabled, 包含 ```/\``` 等字符会被转义，不能够在除工作目录的其他位置创建数据集合。

##add(key,content,prop={}) - Add an object to data collection
Using ```add``` 方法来向数据集合中添加内容，假设创建的 ```DGStorage``` 对象叫 ```db``` 。正如：
```python
db.add('hello','world') #创建一个键值为hello,内容为world的对象
db.add('bart','simpson',{"age":10}) #创建一个键值为bart,内容为simpson的对象。含有属性age，值为10
```
```Prop``` parameter is optional.

Notice，```key```字段的键值可以不是唯一的。

##search(keyword,cache=False) - Get object via content keyword
获取一个对象有很多种方式，如果您需要根据对象的内容是否含有某个关键字来进行决策，请使用```search()```方法。
```python
db.add('homer','simpson',{"age":35})
print(db.search('ho'))
#Will Return { 0 : {"uid":xxxxxx-xxxx-xxxx-xxxx-xxxxxx,"key":"homer","content":"simpson","prop": {"age":35} } }
```
其中，可选参数```cache```指定DGStorage是否可以对搜索结果进行缓存，以供下一次使用。

##get(key,limit=-1,skip=0) - Get object via key
如果您需要根据键值来进行操作，请使用```get()```方法。
```python
db.add('homer','simpson',{"age":35})
print(db.get('homer'))
#Will Return { 0 : {"uid":xxxxxx-xxxx-xxxx-xxxx-xxxxxx,"key":"homer","content":"simpson","prop": {"age":35} } }
```
可选参数```limit```指定最多可以返回多少条结果，默认值```-1```代表返回所有结果

可选参数```skip```指定结果的偏移量，比如您使用：
```python
db.get('hello',5,2)
```
将返回键值为```hello```的第3至7条结果。如果结果不足7条，则返回尽可能多的结果。

##fetch(limit=5,skip=0) - Get object traverse
如果您需要对整个数据集合进行遍历，请使用```fetch()```方法。
```python
db.fetch(20,4)
#将按照数据的入库顺序返回第5至24条结果，如果数据总量不足24条，则返回尽可能多的结果。
```

##uid(uid) - Get object via uid
如果您需要根据数据唯一标识符获取对象，请使用```uid()```方法。
```python
db.uid('xxxxxx-xxxx-xxxx-xxxx-xxxxxx');
```
Python版本的数据集合驱动程序使用```uuid.uuid1()```的方法生成数据对象的唯一标识符。

##pervious(uid) - Return pervious result
如果您希望返回该数据的上一条结果，请使用该方法。这对于分页的应用来说尤其重要。

##following(uid) - Return next result
如果您希望返回该数据的下一条结果，请使用该方法。这对于分页的应用来说尤其重要。

##sort(propItem,order="WORD",limit=5,skip=0) - Sort all objects by prop order
该方法容许您对于一个特定的属性依据值的大小进行全排列。并返回指定数量的数据。
其中：
* ```propItem```:指明了您希望进行排序的属性名称
* ```order```:指明了您希望排序的方法。可能的取值为```WORD```，```ASC```和```DESC```。
```
 WORD:使用字符串的顺序进行排序
 ASC:使用数字正序的方式进行排序
 DESC:使用数字倒序的方式进行排序
```
* ```limit```:指定最多可以返回多少条结果，默认值```-1```代表返回所有结果
* ```skip```:指定结果的偏移量

##put(uid,content) - Change content for object
该方法容许您对于指定对象的内容进行修改。```content```中的内容会**覆盖原对象的内容**。
```python
db.add('hello','world')
db.put(db.get('hello')[0]["uid"],'tom') #注意，这里首先使用了get方法，获得了对象的uid后再进行put操作
```

##setprop(uid,propItem,propValue) - Add or change object's prop
该方法能够添加或者修改对象属性，对于面向可变对象的需求来说尤其有用
```python
db.add('homer','simpson')
db.put(db.get('homer')[0]["uid"],'age',35) #该行能够将键值为homer的对象的age属性设置为35
```

##removeprop(uid,propItem) - Remove object's prop
该方法能够删除对象属性。对于面向可变对象的需求来说尤其有用
```python
db.add('homer','simpson',{'sex','g'})
db.put(db.get('homer')[0]["uid"],'sex')
```

##remove(uid) - Drop an object
该方法能够删除一整个对象，包括对象的内容和属性
**重要提示**：在该方法和```fetch()```方法配合使用时，由于删除对象后索引序列发生了改变，所以继续进行遍历可能无法完全遍历到每一个元素。多次重复遍历即可。

##zip(zipName="DGStorage") - Zip a data collection
该方法能够将整个数据集合打包为一个十进制文件，便于进行明文分享

##unzip(self,zipName="DGStorage") - Unzip a data collection
该方法能够将一个打包好的文件拆开为一个完整的数据集合。数据集合的唯一标识符不变。

如果已经存在重名的数据集合，则该操作不会进行