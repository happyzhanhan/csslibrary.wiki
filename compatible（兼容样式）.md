[csshack.css](https://github.com/happyzhanhan/csslibrary/blob/master/Compatible/csshack.css)(css hack)
当你需要兼容IE6.7.8等低配的时候可以愉快的使用这个小技巧

#### 1.仅IE6识别 _
```
_background-color:#1e0bd1;
```
#### 2.仅IE7识别 * +
```
* +html .bb{background-color:#a200ff;}
```
#### 3.仅火狐识别 @-moz-document url-prefix(){}
```
@-moz-document url-prefix(){.bb{background-color:#00ff00;}}
```
#### 4.IE6,7识别 +
```
+background-color:#a200ff;
```
#### 5.IE6,7,8识别 \9
```
.background-color:#00deff\9;
```

##### 附：
* [1.css各浏览器兼容表](http://code.ciaoca.com/style/css-cheat-sheet/) 
* [2.csshack百度详解](https://baike.baidu.com/item/css%20hack?fr=aladdin)
* [3.兼容性汇总](http://www.h-ui.net/bug.shtml)



