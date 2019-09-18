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
* **POST** [`/api/files`](#post-apifiles) 上传文件。上传用户指定的文件，文件最大限制为100M。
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

接口说明：
1. password用md5或者sha256加密，加密结果采用十六进制或base64编码，比如，用户输入的密码是123456，而接口传输的密码是

```shell
# Request 
curl -X POST http://localhost:12666/api/register -d '{"user_name":"AAAAAAAAA", "password":"asdfasf23f23", "public_key":"308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293", "secret_priv_key": "asdf241va"}' -H 'content-type: application/json'

# Response
{"user":{"id":"9fe2dd4f-37ab-4f01-8499-2e4f80d5b93b","user_name":"AAAAAAAAA","password":"asdfasf23f23","public_key":"308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293","secret_priv_key":"asdf241va"}}
```

### POST /api/login

```shell
# Request 
curl -X POST http://localhost:12666/api/login -d '{"user_name":"AAAAAAAAA", "password":"asdfasf23f23"}' -H 'content-type: application/json'


# Response
{"access_token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1NjgyNzA5NzMsImlzcyI6IkJ1ZGRpbmcgVGVjaG5vbG9neSIsInN1YiI6IkJhc2ljIFByb2R1Y3QiLCJ1c3IiOiJBQUFBQUFBQUEifQ.kcz38v_k2eDwx5P3vqnec7snpS9zswRyEzk_7UQRe3Q","user":{"id":"9fe2dd4f-37ab-4f01-8499-2e4f80d5b93b","user_name":"AAAAAAAAA","password":"asdfasf23f23","public_key":"308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293","secret_priv_key":"asdf241va"}}
```

### POST /api/logout

`暂不开放`

### POST /api/files

```shell
# Request 
curl -X POST http://localhost:12666/api/files -F "file=@/home/rabbit/DigbyShadows.png" -H "Content-Type: multipart/form-data"

# Response
{"file_id":"4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311"}
```

### POST /api/files/:file_id

```shell
# Request 
# Enter in the browser:
http://localhost:12666/api/files/4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311

# Response
# download a file in browser named 4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311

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

