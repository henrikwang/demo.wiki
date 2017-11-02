**在模块化应用中用parent和dependencyManagement简化maven配置**

Parent（工程pom）：
1. 在工程的根pom中配置dependencyManagement和pluginManagement，处理好版本号和排重，根pom的packaging必须是pom。
2. 在parent的pom中给deploy的build指定skip=false（为了简化部署，即不想将全部子模块都deploy上去，而仅仅将parent的pom部署）

子模块：
1. 在具体的模块中用parent引用根pom，然后在dependencies和plugins中无需指定版本号（由于parent的引入，间接使用了根pom中定义的版本号）。
2. 在所有的子模块的pom中，将deploy的build指定skip=true（为了简化部署，即不想将全部子模块都deploy上去，而仅仅将parent的pom部署）