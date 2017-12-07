Linux命令行终端的快捷键，需要readline库支持，参考man readline
注：如果使用图形环境的伪终端（如gnome-terminal），有可能和窗口程序的一部分快捷键产生冲突。

## 常用的快捷键
`Ctrl+r`		显示：号提示，根据用户输入查找相关历史命令（reverse-i-search）
      		注：.bashrc中变量HISTFILESIZE的值，表示历史记录条数

`Ctrl+d`		删除一个字符，相当于通常的Delete键（命令行若无任何字符，则相当于exit）

`Ctrl+c`		取消当前行输入的命令，相当于Ctrl+Break

`Ctrl+l`		清屏，相当于执行clear命令

`Ctrl+a`		光标移动到行首（Ahead of line），相当于通常的Home键

`Ctrl+e`		光标移动到行尾（End of line），相当于End键

`Ctrl+xx`		光标在当前位置和上次停留位置之间跳转

`Ctrl+u`		剪切光标之前到行首的字符（不包括自身），密码输入错误的时候比较有用

`Ctrl+k`		剪切光标之前到行尾的字符（包括自身）

`Ctrl+y`		粘贴最后一次被剪切的内容

`Shift+PgUp`	向上滚屏

`Shift+PgDn`	向下滚屏

`Ctrl+v`		插入特殊字符，如Ctrl+v+Tab加入Tab字符

`Ctrl+xu`		按住Ctrl的同时再先后按x和u，撤销刚才的操作

## 有时方向键，退格键失效：

`Ctrl+h`		退格删除一个字符，相当于通常的Backspace键

`Ctrl+f`		光标向前(Forward)移动一个字符位置

`Ctrl+b`		光标往回(Backward)移动一个字符位置

`Ctrl+p`		调出命令历史中的前一条（Previous）命令，相当于通常的上箭头

`Ctrl+n`		调出命令历史中的下一条（Next）命令，相当于通常的上箭头

## 单词操作快捷键：

`Alt+f`		光标向前（Forward）移动到下一个单词

`Alt+b`		光标往回（Backward）移动到前一个单词

`Esc+b`		移动到当前单词的开头

`Esc+f`		移动到当前单词的结尾

`Ctrl+w`		剪切从光标位置前到当前所处单词（Word）的开头

`Alt+d`		剪切从光标位置到当前所处单词的末尾

`Alt+t`		交换当前与以前单词的位置

`Alt+u`		把当前词转化为大写

`Alt+l`		把当前词转化为小写

`Alt+c`		把当前词变成首字符大写

## 终端的快捷命令

`history	n`	显示命令历史列表，显示最近的n条命令，省略则显示最近的HISTSIZE条
         	注：HISTSIZE可在.bashrc中修改

`!num`		执行命令历史列表的第num条命令

`!!`   		执行上一条命令