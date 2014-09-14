> **aligns** -- _AlignString_

将字符串向左侧或右侧对齐。如果字符串的长度小于期望长度则将在空位处补上指定的字符串，如果源字符串的长度超过期望的长度则将超出部分截断

#### 输入 _(String)_

待对齐的字符串

#### 输出 _(String)_

对齐之后的字符串

#### 后缀 _(Complex)_

* align _(String)_ <br/>
对齐方式，可选项为'l'或'r'，分别表示向左对齐还是向右对齐


* padding _(String)_ <br/>
用于填补空位的字符串


* len _(Int)_ <br/>
期望的最终字符串长度

#### 示例

* align='r', padding=' ', len=5<br/>

给定的字符串为abc，则结果为 abc

* align='r', padding='xy',len=8<br/>

给定的字符串为123，则结果为xyxyx123

* align='l', padding='a', len=2<br/>

给定的字符串为qwerty，则结果为qw

#### 相关链接

_回到[[全部表达式列表]]_