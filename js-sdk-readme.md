js-sdk-for-UPYUN 是为UPYUN（又拍云）开发的JavaScript SDK，开发人员可以在浏览器中直接使用UPYUN（又拍云）的AP
化WebApp存储方面的工作量。

### 1.登录-login

***

**参数**：
  * bucket bucket名称
  * username 用户名
  * password 密码
  * onDone 完成时的回调函数，函数原型：onDone = function(result, message)。result为true表示成功，false表示失败。

**示例**：

```
upyun.login("www.drawapp8.com", "drawapp8", "123456", function(result, message) {
  //TODO:
})；
```

### 2.上传文件

***

**参数**：
  * path 全路径文件名
  * file 文件句柄（通过<input type=file>让用户选择获得）。
  * onDone 完成时的回调函数，函数原型：onDone = function(result, message)。result为true表示成功，false表示失败。
  * options 选项(数组)，具体请参考[接口文档](http://wiki.upyun.com/index.php?title=HTTP_REST_API%E6%8E%A5%E5%8F%A3)。

**示例**：

```
upyun.writeFile("/test.txt", file, function(result, message) {
  //TODO:
})；
```

### 3.上传数据(对于创建内容的WebApp非常有用，可以方便的把生成的数据存到UPYUN（又拍云）上)

***

**参数**：
  * path 全路径文件名
  * file 文件句柄（通过<input type=file>让用户选择获得）。
  * onDone 完成时的回调函数，函数原型：onDone = function(result, message)。result为true表示成功，false表示失败。
  * options 选项(数组)，具体请参考[接口文档](http://wiki.upyun.com/index.php?title=HTTP_REST_API%E6%8E%A5%E5%8F%A3)。

**示例**：

```
upyun.writeData("/test.txt", data, function(result, message) {
  //TODO:
})；
```

3. 下载文件
4. 下载文件
5. 获取文件信息
6. 删除文件/目录
7. 创建目录
8. 获取目录文件列表
9. 获取空间使用情况
10. 拷贝文件
11. 重命名文件
12. 移动文件
13. 用户是否登录
14. 退出