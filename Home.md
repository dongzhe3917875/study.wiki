
####bower的配置####
在项目的根目录下创建.bowerrc
```
vim .bowerrc
//***** 内容*******//
{
    "directory": "public/bower_components"
}

//***** 内容*******//
```
在项目的根目录下
```
bower init
```
生成 bower.json
最后安装包
```
bower install jquery --allow-root  --save
```
在jade模板中引入
```
script(src="bower_components/jquery/dist/jquery.min.js")
```