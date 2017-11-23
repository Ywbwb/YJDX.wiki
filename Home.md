Welcome to the YJDX wiki!
# @import vs #import
   
#import相较于#include，避免了重复导入的问题，@import出现在iOS7后，相较于#import，#import执行的只是复制粘贴操作，把整个头文件复制粘贴到当前文件，@import优化了此点，现在的代码内的#import会被默认为@import，不需要做更改


# 17.11.23 
## find . -name "*.m" -or -name "*.h" -or -name "*.xib" -or -name "*.c" |xargs wc -l  
可查看代码总行数
## static inline内联函数
在c中用来替代表达式形式的宏定义，预编译器实现，没有参数压栈，提高了效率