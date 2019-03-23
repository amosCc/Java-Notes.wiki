# A001_Hello

## code

### 无注释
```java
package a000_basic;

public class A001_Hello {

	public static void main(String[] args) {
		// TODO 自动生成的方法存根
		System.out.println("Hello World");
		
		System.out.print("Hello");
		System.out.println("World");
	}

}
/* 以上是：不带注释版本:
 */
```

### 解释版本
```java
package a000_basic;//包的名称【包：package】
	/*
	 * -z-包是什么？就是创建Java项目之后会生成一个src文件夹,在这个文件下再创建的文件夹就是包了
	 * (并且这个文件夹内创建的是.java文件的)就是包.右键直接创建文件夹也可以,一般还是创建包
	 */

/* 这是第一个Java程序
  *它将打印Hello World，第一行是没有注释的代码，代码
  * 这是一个多行注释的示例
  */
	// 这是单行注释的示例
/* 这个也是单行注释的示例 */

public class A001_Hello {//开始一个类, public class + 类名
	//public:公开给其他类存取;表示的这个程序的访问权限,表明任何的场合可以被引用,这样java虚拟机就可以找到main()方法,从而来运行程序
	//class:类声明;类的名称:-z- 也就是你创建的那个文件的名字(后缀是.java)

//---

	public static void main(String[] args) {//方法的左括号(main)
		//main区分大小写,写成Main则出错
		// static:静态,表明方法是静态的,不依赖类的对象的,是属于类的,在类加载的时候main()方法也随着加载到内存中去
		//public static 表示公共的静态方法; void:没有返回值(返回值是什么?--看文件A004)
		//(如果不理解先不管,刚开始主要是知道怎么运行就行了...)

//---

		System.out.println("Hello World");
	//打印到标准输出上(默认为命令行) -z- 也就是说会在控制台的输出的地方显示
	// 直接输入sysout 之后按快捷键ALT+/就可以了
	//"Hello World":要输出的字符串
 
//---

		System.out.print("Hello");
		System.out.println("World");
	// 注意区别:System.out.println是输出之后换行,System.out.print,输出了不换行
	// 可以试着运行一下就知道了
		
		//试着总结:
		System.out.println("此处输入你想运行之后 需要显示的文字(字符串)");
		//快捷输入:输入 [syso]之后，使用 [Alt] + [/]
		
	}//方法的括号,方法结束了

} //类的括号,类结束了.


```

## note

```java
/* 解释开始
 * ---
 * 语法:每一行语句必须有分号结尾.
 * 必须是英文的符号,中文的符号比如:【，。、；‘：“”】都无效
 */

/*
 * 这个是多行注释,输入"/*"之后再回车就可以出现了
 */

//单行注释:"//"
//单行注释随意就行，但是不能插入到语句中间，只能插入到一行语句的最后。
```

### 命名的规则约定:【+个人】
* 包名小写字母开头
* 类名应该是大写字母开头才行

* 【个人笔记备注】
* 每一个知识点之后加上"//---"表示分割线...
* 备注:本项目的文件夹命名a000_名称,文件命名:A001_名称,这样是方便排序,表明学习顺序,实际名称可以去掉"A000_"类似的前缀
	* **文件命名序号不代表系统学习时的顺序**


## output

```
Hello World
HelloWorld
此处输入你想运行之后 需要显示的文字(字符串)
```



