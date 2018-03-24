Welcome to the kancolle-shinkai-db wiki!
# 文件结构
以下所有文件均使用UTF-8编码存储，在不是该语言环境下，例如Windows中文版CMD的GBK环境，读取时会造成乱码。请使用合适的代码查看工具打开。
* ship.py 处理深海栖舰数据的程序
* equip.py 处理深海栖舰装备的程序
* utils.py 定义工具，辅助函数
* data/ 存放深海栖舰装备的日文、中文对应json文件
* doc/ 存放说明、帮助文档
* json/ 格式化json文件，文件名中含有“human_readable”的文件是包含空行、缩进的可读、可编辑文件；不含有“human_readable”的文件是预留给python的json模块直接读取的文件
* lua/ KcWiki上的模块，另外还包含了一个简易的测试程序test2.lua
# 生成数据
## 运行环境
1. Python3
2. 网络连接正常，可以访问https://acc.kcwiki.org/start2
3. UTF-8的语言环境
## 深海栖舰数据
### 从json生成lua
1. 直接编辑文件json/ships_human_readable.json
2. 运行ship.py
```shell
$ python3 ship.py
Load json file: json/ships_human_readable.json
```
如果没有报错，说明运行成功，再查看lua/ships.lua看是否更新成功
## 深海装备数据
### 从start2下载原始json，生成human_readable的json文件，生成lua
1. 运行equip.py，程序会自动从`https://acc.kcwiki.org/start2`下载原始数据，并保存于data/start2.json
```shell
$ python3 equip.py
Download start2 original file to data/start2.json
```
下载成功后，会提示如下选项
```shell
== Equip ==
[1] Generate Shinkai equipment Lua table
[2] Generate Shinkai equipment Json

[0] Exit
```
* 输入1并回车，生成KcWiki使用的Lua模块，lua/equips2.lua文件会被**覆盖**
* 输入2并回车，生成可读的json文件，json/equips2_human_readable.json文件会被**覆盖**
* 输入0并回车，退出

在此过程中，可能会提示没有对应的中文翻译：
```
> 1
Generate Shinkai equipments Lua table
[585] 深海16inch三連装砲改 not found in file data/ja_zh.json
Done
```
这是由于start2更新了新的装备，需要手动编辑文件data/ja_zh.json，添加日文名-中文名对应关系
```json
"深海16inch三連装砲改": "深海16英寸三联装炮改"
```
并重新运行程序，确认不再出现错误信息
# 测试
## 运行环境
1. Lua5.1及以上
2. UTF-8的语言环境
## 测试流程
直接运行
```shell
cd lua/
lua test2.lua
```
程序会模拟KcWiki，调用ships_method.lua和equips_method2.lua的函数，分析处理ships.lua和equips2.lua内的程序，输出如下字样：
```
doShipGetDataTest pass
doShipGetBasicNameTest pass
<p>深海熊猫舰战</p><p>深海地狱舰爆改</p><p>深海复仇舰攻改</p><p>深海熊猫舰战</p>
doEquipsGetDataTest pass
write equips wiki to equips_wiki.xhtml
write equips wiki to equips_wiki.mediawiki
```
并生成两个临时文件：
* equips_wiki.xhtml
* equips_wiki.mediawiki

分别是equips_method2.lua中的两个函数：
* getEquipsListHtml
* getEquipsListMediawiki

的运行结果，将文件内容粘贴至KcWiki的沙盒，可检测两个函数是否能正常工作，生成对应的深海栖舰装备列表