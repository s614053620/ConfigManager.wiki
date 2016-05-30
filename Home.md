1.更短的loc
@Prop 和 @Props  都有loc()值，它是表示Config所在的位置，可以用如下方式：
PATH下：
   1) @Prop(loc = "myconfig.properties")
   2) @Prop(loc = "myconfig")
CLASSPATH下：
   1) @Prop(loc = "classpath:myconfig.properties")
   2) @Prop(loc = "classpath:myconfig")
   3) @Prop(loc = "cp:myconfig.properties")
   4) @Prop(loc = "cp:myconfig")

2.简单的key
  @Prop支持使用Field字段名用于property的key(默认使用Field字段名)
    1) @Prop(loc="cp:myconfig", key=METHOD_NAME)
            String myprop;
    2)@Prop(loc="cp:myconfig", key="myprop")
            String myprop;
3.默认值
  当key对应的value不存在时，需要指定一个默认值，默认为不注入
    1) @Prop(loc="cp:myconfig", key="not_exists", def="123")
            String myprop;

    2) @Prop(loc="cp:myconfig", key="not_exists")
            String myprop = "123";

    3) @Prop(loc="cp:myconfig", key="not_exists", def=EMPTY_STRING)
            String myprop;

4.Template表达式
     Template表达式是我自己设计的一个表达式，思想来源于apache的开源模板框架Velocity.
     语法如下：   

String tpl = " hello {customer}, i am {myname}.";
Map<String,Object>=new HashMap<>();
map.put("customer","Lisa");
map.put("myname","Sunkey");
String res = new Template(tpl).render(map);
System.out.println(res);

Template表达式可以用在任意一个地方。
而且支持更丰富的扩展。
系统会内置两个两个扩展：SystemFunction:locale函数；DateFunction：时间函数；
也可以自定义各种扩展。
example:
1) @Props(loc="cp:myprop_{system:locale}") 
       它的效果等同于@Props(loc="cp:myprop_{locale}") ,system函数是可以省略函数名的。
2) @Prop(loc="cp:myProp_{locale}", key="title_style_{time:yyyy}",def="width:{time:dd}")


