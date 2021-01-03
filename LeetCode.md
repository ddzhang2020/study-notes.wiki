### java中遍历字符串的三种方法
1).length(),charAt()   
2).length(),substring(i,i+1)   
3).toCharArray()      
![](https://github.com/ddzhang2020/image/blob/main/three_string.png)   
    
### 检测字符串是否以指定的前缀开始
startsWith()  
public boolean startsWith(String prefix, int toffset)  
public boolean startsWith(String prefix)   
prefix -- 前缀。  
toffset -- 字符串中开始查找的位置。 

### java ListNode 链表
添加构造方法方便初始化：  
```
   
class ListNode {           /*类名 ：Java类就是一种自定义的数据结构 */       
    int val;               /*数据 ：节点数据 */            
    ListNode next;        /*对象 ：引用下一个节点对象。在Java中没有指针的概念，Java中的引用和C语言的指针类似 */  
              
    ListNode(int val){     /*构造方法 ：构造方法和类名相同 */           
        this.val=val;       /*把接收的参数赋值给当前类的val变量*/          
    }            
}   
    
```          
   
范型写法：使用范型可以兼容不同的数据类型          
```
   
class ListNode<E>{                   //类名 ：Java类就是一种自定义的数据结构     
    E val;                           //数据 ：节点数据       
    ListNode<E> next;                //对象 ：引用下一个节点对象。在Java中没有指针的概念，Java中的引用和C语言的指针类似
        
    ListNode(E val){                 //构造方法 ：构造方法和类名相同       
        this.val=val;                //把接收的参数赋值给当前类的val变量     
    }     
}    
   
```    

