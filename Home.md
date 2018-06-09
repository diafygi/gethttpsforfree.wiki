# Windows申请证书给IIS网站用
> 一不小心点了一下wiki，空的！然后点了一下创建，完美的创建了一个页面，空空的，就放点东西进来吧

# 使用Get HTTPS for free申请证书
地址[https://gethttpsforfree.com/](https://gethttpsforfree.com/)
这个页面使用起来很方便，因为该提示的地方都有提示，按照提示做没有压力，顺利申请到了两个域名合在一起的证书。

> 主要要手动做的事情：
> 1. 创建两个密钥，一个账户密钥，一个域名证书密钥（2048位，这个网站写4096位感觉有点大，百度和Let’s Encrypt都是2048位）
> 2. 创建证书申请请求
> 3. 多次进行文本内容签名（用账户密钥）
> 
> *. 申请好的证书制作成pfx文件导入IIS (我用IIS是要这一步的)

这些步骤都可以用脚本去处理，点一下->复制粘贴，手动也不比自动差（其实也没有便捷的全自动，dns验证还是要手动写入TXT记录）

# 使用到的脚本

下面这些文件全部是在同一个文件夹里面：
`1.创建密钥.cmd`,`2.生成请求.ini`,`2.生成请求.cmd`,`3.签名.cmd`,`3.签名.txt`,`4.导出.cmd`

文件名：`1.创建密钥.cmd`
```
@echo off

set /p isSet=创建密钥会覆盖现有密钥，确定要创建吗？(y)
if not "%isSet%"=="y" goto end

echo 创建账户密钥
openssl genrsa -out key.account.private 2048
openssl rsa -in key.account.private -pubout -out key.account.public

echo 创建证书密钥
openssl genrsa -out key.domain.key 2048

:end
echo 结束
pause
```

文件名：`2.生成请求.ini`
这个文件是OpenSSL安装目录中的配置文件，copy过来改一下名字就行了，然后在文件结尾添加下面内容，域名自己加（泛解析的要把一级域名加上，不加他们会不会自动加不知道，目测不会自动加）
```
[ ext ]
subjectAltName = @dns

[ dns ]
DNS.1 = baidu1.com
DNS.2 = *.baidu1.com
DNS.3 = baidu2.com
DNS.4 = *.baidu2.com
```


文件名：`2.生成请求.cmd`
```
@echo off

set /p isSet=需要先配置域名列表"2.生成请求.ini"，配置好了吗？(y)
if not "%isSet%"=="y" goto end

echo 生成请求
openssl req -new -sha256 -key key.domain.key -out domain.csr -subj "/" -reqexts ext -config 2.生成请求.ini

:end
echo 结束
pause
```

文件名：`3.签名.cmd`
```
@echo off

set /p isSet=需要先写入"3.签名.txt"，写好了吗？(y)
if not "%isSet%"=="y" goto end

openssl dgst -sha256 -hex -sign key.account.private 3.签名.txt

:end
echo 结束
pause
```

文件名：`3.签名.txt`
这个文件是一个空文件，到时候有需要签名的数据复制进来运行一下签名.cmd就能快速获得签名。

文件名：`4.导出.cmd`
```
@echo off

echo 导出pfx,请输入密码1
pause
openssl pkcs12 -export -out domain.pfx -inkey key.domain.key -in domain.crt

:end
echo 结束
pause
```

# 申请制作过程

1. 所有文件准备好后（尤其是`2.生成请求.ini`把域名配置好），直接运行`1.创建密钥.cmd`，然后直接运行`2.生成请求.cmd`。
2. 把生成的`key.account.public`填入网页`Account Public Key`中。
3. 把生成的`domain.csr`填入网页`Certificate Signing Request`中。
4. 根据网页提示签名请求，每次签名的时候：把文本复制到`3.签名.txt`（只要引号里面的文本内容，其他内容删除），然后运行`3.签名.cmd`得到签名，把`RSA-SHA256(3.签名.txt)= XXXXX`复制到网页对应位置。
5. 根据提示设置域名dns TXT解析，并完成验证。
6. 把最后一步生成的证书内容全部复制到新建的文件`domain.crt`中，域名证书就获取成功啦。
7. 额外的生成IIS用的pfx文件，运行一下`4.导出.cmd`设置一下密码就行了，我提示输入1作为密码，是因为我懒(滑稽。
