欢迎使用Version Lambda，DGStorage的一个长期支持分支。对于该版本的支持将于2015年12月31日结束。

#产品生命周期
* 功能性支持：至2015年9月30日
* 安全性支持：至2015年12月31日

#补丁和可靠性信息
* 对于该版本我们目前没有发布任何的补丁和可靠性信息。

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