# 编写iOS开发者代码规范
(一)命名风格 <br>
1. 代码中命名均以英文26字母开头，不能以特殊字符、数字、下划线、汉字等开头。<br>
     反例：文件名为 2Runtime号.h  -> 文件内部 为  _user_.h   _user_.m  导致不能实现oop。 <br>
     <br>
2. 代码中的命名严禁使用拼音与英文混合方式，更不允许直接使用中文的方式。 <br>
     国际通用的名字，可视同英文。 <br>
     反例：beijing   <br>
     正例：Beijing   <br>
     <br>
3. 禁止在项目中的任何地方，包括文件名、目录名、逻辑目录名、项目名等地方使用空格或中文字符。<br>
     <br>
4. 项目中的类名，均已 GHS 为前缀。ViewController不可以写为VC。 <br>
     <br>
5. 类中定义控件命名，前面为功能英文，后面是控件拼写。注意不要写带有歧义的命名。 <br>
     反例：text、label、view、loginBtn等  <br>
     正例：descriptLabel、backgroundView、loginButton <br>
     <br>
