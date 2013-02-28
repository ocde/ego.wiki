Emacs在windows下编辑linux文档出现中文乱码的解决方法 
ian | Emacs | 2011/02/21


        今天在win7下装上了emacs，然后编辑以前的一些文档，突然发现里面的中文都变乱码了，一开始以为是配置文件出了问题，后来想到linux和windows的默认编码不兼容才导致这个问题。原来Ubuntu下文本的编码是utf8， 而windows下是GBK，所以虽然配置文件是正确的，但是windows下以GBK的编码打开了utf8编码的文件，所以中文编程乱码了。         因为经常需要在两个系统间切换，所以也不能每次保存文件时都存一份utf再存一份gbk，这样太麻烦了，后来发现一条命令可以搞定：

        C+x ret r  utf-8 ret

         这条命令的功能是以utf8编码重新打开当前缓冲区，当然也可以指定为gbk等其他编码，这样就方便在不同的编码环境下切换了。不过在使用的时候发现，还是会有部分中文字符无法正常显示，而且中文字体和配置文件中设置的也不符，还需要寻找更好的解决方案。
http://www.icodelogic.com/?p=27


2. 设置文件的编码

打开一个文件，一般emacs会自动识别文件的编码，如果没有识别正确，可以用下面命令对文件的编码进行修改：
M-x revert-buffer-with-coding-system
然后输入对应编码，如：utf-8 或者 chinese-gbk。这样，这个文件就能在emacs中正确显示和处理了。

在保存的时候还可以指定文件的保存编码，这样文件就可以存成你希望的字符集了，命令如下：
M-x set-buffer-file-coding-system

http://hi.baidu.com/skyyjl/item/05ad8f627a18e12569105bcc

1. 根据终端的编码配置emacs显示时的编码

这样emacs才能正确显示内容。根据具体环境，在.emacs中加入下面的配置：
1) 如果终端是GBK编码：
;; GBK settings:
(set-language-environment 'Chinese-gbk)
(set-terminal-coding-system 'chinese-gbk)
(set-selection-coding-system 'chinese-gbk)
(set-keyboard-coding-system 'chinese-gbk)
(set-clipboard-coding-system 'chinese-gbk)
(set-buffer-file-coding-system 'chinese-gbk)
(modify-coding-system-alist 'process "*" 'chinese-gbk)

2) 如果终端是UTF-8编码：
;; UTF-8 settings
(set-language-environment "UTF-8")
(set-terminal-coding-system 'utf-8)
(set-keyboard-coding-system 'utf-8)
(set-clipboard-coding-system 'utf-8)
(set-buffer-file-coding-system 'utf-8)
(set-selection-coding-system 'utf-8)
(modify-coding-system-alist 'process "*" 'utf-8)

有了上面的配置以后emacs就可以在终端中正确的现实中文了，下面就是如何处理不同字符集的中文文件了：
