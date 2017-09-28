# 使用safari调试iphone上的app
`注意：改调试方案无需借助XCode`

### 调试前环境准备
1. Apple开发者账号及证书
1. Mac及safari浏览器
1. 真机（iphone）一台
1. 真迹数据线，用于连接真机和Mac

### 调试过程
基于safari对真机调试过程大致分为如下步骤：
              
1. 制作自己的证书
1. 上传自己的证书
1. 使用自己的证书进行云打包
1. 安装打包好的app至iphone
1. iphone连接mac，使用safari进行调试

### 开发者账号和证书的说明
一个开发团队（组织或个人）应有自己的开发者账号和开发者证书             
为什么需要有自己的账号和证书？                     
因为开发出来的app这能保证顺利上架AppStore并属于你的资产。                        
关于开发者账号和证书建议你先看看[这篇文章](http://www.jianshu.com/p/01e2b977f177)                 

### 如何制作证书及上传证书
    
如何制作证书参看[这里](http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=2c948d0858947d5c01589aa78aea000c.md)                   

iuapmobile云编译及证书上传参看[这里](http://mobile.yyuap.com/UAPMobile/new/static/instruction.html?cid=18&url=2c948d0857f959960157f9647c170002.md)   
        
### 真机调试
#### 先说一下真机调试的坑（特别注意）
只有使用自己的开发者证书打出来打app，安装到手机后，才可以借助safari进行调试。    
这里需要说明的是：    
mac上的safari的版本和手机iphone的ios版本是有关系的，具体的这里就不详细赘述了，总之一句话，不要让mac上的safari版本和iphone上的ios版本差的太大，例如iPhone的ios版本为`11.x.x`，mac上safari版本为`9.0.x`，亲测就不行，safari在［开发］找不到iphone，无法调试，但是iphone的ios为`10.x.x`或`9.x.x`的话，就可以正常调试。

#### 真机调试的具体步骤
其实，真机调试的具体步骤，网上还是有不少文章的。例如:[这篇文章](http://www.jianshu.com/p/01e2b977f177)   



