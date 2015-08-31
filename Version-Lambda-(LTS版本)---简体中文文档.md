欢迎使用Version Lambda，DGStorage的一个长期支持分支。对于该版本的支持将于2015年12月31日结束。

#产品生命周期
* 功能性支持：至2015年9月30日
* 安全性支持：至2015年12月31日

#补丁和可靠性信息
* KB32:https://github.com/DGStorage/KB32

#Python3版本的使用
##快速入门
要使用最基本DGStorage功能，请首先下载DGStorage.py文件，之后在您的程序代码中书写import DGStorage来引用我们的库
```Python
 import DGStorage #引用DGStorage库，这样您就可以使用库中的功能了
 a=DGStorage.DGStorage() #变量名a可以任意修改，这一步将a创建为一个新的DGStorage对象，在继续操作时，您只需要使用a.方法名()即可
 a.create('db') #这一步我们将创建一个数据集合，名为db。如果您已经拥有一个数据集合，可以将这一步跳过
 a.select('db') #这一步我们将令a使用我们的名为db的数据集合
 a.add('nihao','hello') #添加一条键值为```nihao```，内容为```hello```的对象
 a.get('nihao') #获得键值为```nihao```的对象，使用```print()```函数来显示结果
```

##首选项
DGStorage提供了一系列的可供设置的选项，使用文本编辑器打开 ```DGStorage.py``` ，您可以看到以下设置项：
* ```DGSTORAGE_CHARSET``` :该项目指定了DGStorage使用的字符集的名称。默认值为 ```utf8``` 。
* ```DGSTORAGE_SINGLECOLLECTIONLIMIT``` :该项目指定了在一个数据分块中，DGStorage能够存储多少数据对象。一般来说，对于较大的数据来说，选择一个大的容量。默认值为 ```1024```。
* ```DGSTORAGE_SEARCHRANGE``` :该项目指定了在添加数据时，会检索已经存在的几个数据集，来优先填满未饱和的数据集。而不是另外创建新的。使用较小的值可能导致数据分块的浪费，但能够加快数据的添加速度。默认值为 ```3``` 。
* ```DGSTORAGE_SEARCHINDEXLIMIT``` :该项目指定了DGStorage能够为多少关键字创建索引。一个较大的值会提升数据查询的速度，但可能占用更多空间。默认值为 ```64``` 。
* ```DGSTORAGE_SEARCHCACHELIMIT``` :该项目指定了DGStorage能够为多少关键字的搜索创建缓存。一个较大的值会提升数据查询的速度，但可能占用更多空间。默认值为 ```32``` 。
* ```DGSTORAGE_PROPCACHELIMIT``` :该项目指定了DGStorage能够为多少属性的排序操作( ```sort()``` )创建索引。一个较大的值会提升数据查询的速度，但可能占用更多空间。默认值为 ```16``` 。
* ```DGSTORAGE_SAFETY``` :该项目指定了DGStorage是否执行安全模式，在安全模式下，DGStorage对于数据集合的访问被限制在工作目录下。 ```/\``` 等字符会被转义。

##create(name) - 创建一个数据集合
要使用DGStorage存储一些数据，首先需要创建一个数据集合。数据集合是基于文件系统的一些文件和文件夹的总称。它们被DGStorage使用来管理数据。
```python
import DGStorage
a=DGStorage.DGStorage()
a.create('collecionname')
```
该方法在创建成功后会返回布尔值 ```True``` 。失败时会返回布尔值 ```False``` 。
在安全设置开启时，包含 ```/\``` 等字符会被转义，不能够在除工作目录的其他位置创建数据集合。

##select(name) - 选择一个数据集合
要开始操作DGStorage，需要为DGStorage示例选择一个数据集合进行操作。
```python
import DGStorage
a=DGStorage.DGStorage()
a.select('collecionname')
```
该方法在创建成功后会返回数据分块的数量（整数），如 ```2``` 。
在安全设置开启时，包含 ```/\``` 等字符会被转义，不能够在除工作目录的其他位置创建数据集合。

##add(key,content,prop={}) - 向数据集合添加一个对象
使用 ```add``` 方法来向数据集合中添加内容，假设创建的 ```DGStorage``` 对象叫 ```db``` 。正如：
```python
db.add('hello','world') #创建一个键值为hello,内容为world的对象
db.add('bart','simpson',{"age":10}) #创建一个键值为bart,内容为simpson的对象。含有属性age，值为10
```
其中```Prop``` 字段是可选的。

要注意，```key```字段的键值可以不是唯一的。

##search(keyword,cache=False) - 根据内容获取对象
获取一个对象有很多种方式，如果您需要根据对象的内容是否含有某个关键字来进行决策，请使用```search()```方法。
```python
db.add('homer','simpson',{"age":35})
print(db.search('ho'))
#将返回{ 0 : {"uid":xxxxxx-xxxx-xxxx-xxxx-xxxxxx,"key":"homer","content":"simpson","prop": {"age":35} } }
```
其中，可选参数```cache```指定DGStorage是否可以对搜索结果进行缓存，以供下一次使用。

##get(key,limit=-1,skip=0) - 根据键值获取对象
如果您需要根据键值来进行操作，请使用```get()```方法。
```python
db.add('homer','simpson',{"age":35})
print(db.get('homer'))
#将返回{ 0 : {"uid":xxxxxx-xxxx-xxxx-xxxx-xxxxxx,"key":"homer","content":"simpson","prop": {"age":35} } }
```
可选参数```limit```指定最多可以返回多少条结果，默认值```-1```代表返回所有结果

可选参数```skip```指定结果的偏移量，比如您使用：
```python
db.get('hello',5,2)
```
将返回键值为```hello```的第3至7条结果。如果结果不足7条，则返回尽可能多的结果。

##fetch(limit=5,skip=0) - 遍历地获取对象
如果您需要对整个数据集合进行遍历，请使用```fetch()```方法。
```python
db.fetch(20,4)
#将按照数据的入库顺序返回第5至24条结果，如果数据总量不足24条，则返回尽可能多的结果。
```

##uid(uid) - 根据数据唯一标识符获取对象
如果您需要根据数据唯一标识符获取对象，请使用```uid()```方法。
```python
db.uid('xxxxxx-xxxx-xxxx-xxxx-xxxxxx');
```
Python版本的数据集合驱动程序使用```uuid.uuid1()```的方法生成数据对象的唯一标识符。

##pervious(uid) - 返回上一条结果
如果您希望返回该数据的上一条结果，请使用该方法。这对于分页的应用来说尤其重要。

##following(uid) - 返回下一条结果
如果您希望返回该数据的下一条结果，请使用该方法。这对于分页的应用来说尤其重要。

##sort(propItem,order="WORD",limit=5,skip=0) - 将全部数据依据特定属性进行全排列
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

##put(uid,content) - 修改对象的内容
该方法容许您对于指定对象的内容进行修改。```content```中的内容会**覆盖原对象的内容**。
```python
db.add('hello','world')
db.put(db.get('hello')[0]["uid"],'tom') #注意，这里首先使用了get方法，获得了对象的uid后再进行put操作
```

##setprop(uid,propItem,propValue) - 添加或修改对象属性
该方法能够添加或者修改对象属性，对于面向可变对象的需求来说尤其有用
```python
db.add('homer','simpson')
db.put(db.get('homer')[0]["uid"],'age',35) #该行能够将键值为homer的对象的age属性设置为35
```

##removeprop(uid,propItem) - 删除对象属性
该方法能够删除对象属性。对于面向可变对象的需求来说尤其有用
```python
db.add('homer','simpson',{'sex','g'})
db.put(db.get('homer')[0]["uid"],'sex')
```

##remove(uid) - 删除一个对象
该方法能够删除一整个对象，包括对象的内容和属性
**重要提示**：在该方法和```fetch()```方法配合使用时，由于删除对象后索引序列发生了改变，所以继续进行遍历可能无法完全遍历到每一个元素。多次重复遍历即可。

##zip(zipName="DGStorage") - 打包一个数据集合
该方法能够将整个数据集合打包为一个十进制文件，便于进行明文分享

##unzip(self,zipName="DGStorage") - 拆包一个数据集合
该方法能够将一个打包好的文件拆开为一个完整的数据集合。数据集合的唯一标识符不变。

如果已经存在重名的数据集合，则该操作不会进行