# 可信计算平台API文档

## 目录

*  [API模块列表](#API模块列表)
*  [API接口调用示例列表](#API接口调用示例列表)
*  [修改记录](#修改记录)
*  [未解决的问题](#未解决的问题)

## API模块列表

### 公共模块

* **GET** [`/api/ping`](#get-apiping) 服务探测。ping可信计算平台服务器，如果测试成功则返回pong。通常用来测试与服务器的网络连接是否正常。

### 用户模块

* **POST** [`/api/register`](#post-apiregister) 用户注册。如果用户已存在，则注册失败。
* **POST** [`/api/login`](#post-apilogin) 用户登录。如果用户不存在或密码错误，则登录失败。
* **POST** [`/api/logout`](#post-apilogout) 用户注销。注销登录的用户，接口暂不开放。
* **POST** [`/api/files`](#get-apifiles) 上传文件。上传用户指定的文件，文件最大限制为100M。
* **GET** [`/api/files/:file_id`](#get-apifilesfile_id) 下载文件。根据文件id下载文件，文件最大限制为100M。

### 数据共享模块

* **POST** [`/v1/tee/`](#post-v1tee) 上传共享数据。可选的，可以对请求做签名。签名后，服务端会对请求做签名验证，如果不匹配签名，则上传失败。上传成功后会返回数据id。
* **PUT** [`/v1/tee/authorize/`](#put-v1teeauthorize) 数据授权。根据数据请求信息，可以授权同意或拒绝，同意之前，需要将源数据加密存储，同时将存储地址加密发往服务器。
* **GET** [`/v1/tee/:id`](#get-v1teeid) 根据数据id查询共享数据。

### 可信计算模块
* **POST** [`/v1/task/`](#post-v1task) 创建可信计算任务。如果输入的数据id和算法id不存在，则创建失败。创建成功后会返回任务id。
* **PUT** [`/v1/task/`](#put-v1task) 执行可信计算任务。
* **GET** [`/v1/task/:id`](#get-v1taskid) 根据任务id查询可信计算任务。


## API接口调用示例列表
### GET /api/ping

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /api/register

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /api/login

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```


### POST /api/logout

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /api/files

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### GET /api/files/:file_id

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /v1/tee/

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### PUT /v1/tee/authorize/

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### GET /v1/tee/:id

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /v1/task/

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### PUT /v1/task/

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### GET /v1/task/:id

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

## 修改记录
### 20190906
- 可信计算平台服务器初始版本


## 未解决的问题

