Welcome to the YJDX wiki!
# @import vs #import
   
#import相较于#include，避免了重复导入的问题，@import出现在iOS7后，相较于#import，#import执行的只是复制粘贴操作，把整个头文件复制粘贴到当前文件，@import优化了此点，现在的代码内的#import会被默认为@import，不需要做更改


# 17.11.23 
## find . -name "*.m" -or -name "*.h" -or -name "*.xib" -or -name "*.c" |xargs wc -l  
可查看代码总行数
## static inline内联函数
在c中用来替代表达式形式的宏定义，预编译器实现，没有参数压栈，提高了效率
## static
1. 对于全局变量，防止其他文件中使用extern引用
2. 对于局部变量，局部变量存在栈区，方法执行完毕就会被释放，使用static修饰，会保存至程序结束才会被释放