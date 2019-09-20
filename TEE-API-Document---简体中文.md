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

接口说明：服务探测
1. 若服务器返回pong，则说明与服务器通讯成功，能正常提供服务。

```shell
# Request 
curl http://localhost:12666/api/ping

# Response
pong
```

### POST /api/register

接口说明：用户注册
1. `password`出于安全考虑，**建议**使用之前先用sha256或md5散列后，采用hex或base64编码。比如，用户输入的密码是'123456'，而经过sha256散列并hex编码后的密码是'8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92'；
2. 公私钥对采用NIST P-256标准生成，也即secp256r1或p256。`public_key`为公钥的hex编码，`secret_priv_key`**建议**为加密的私钥的hex编码（客户端可自己考量，主要是客户端自己使用，这里不做要求），具体过程为：先导出私钥的hex编码，然后采用aes加密，密钥为用户的源密码（比如'123456'），加密后的结果采用hex或base64编码。
3. 将公钥和加密的私钥存入服务器，是为了不必让客户还额外的找地方导出存储公私钥，只需要记住用户名和密码即可。

```shell
# Request 
curl -X POST http://localhost:12666/api/register -d '{
	"user_name": "AAAAAAAAA",
	"password": "8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92",
	"public_key": "308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293",
	"secret_priv_key": "asdf241va"
}' -H 'content-type: application/json'

# Response
{
	"user": {
		"id": "9ff7bdf6-7905-4b0a-80ba-efc321463d04",
		"user_name": "AAAAAAAAA",
		"password": "8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92",
		"public_key": "308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293",
		"secret_priv_key": "asdf241va"
	}
}
```

### POST /api/login

接口说明：用户登录
1. token目前服务端是关闭校验模式，客户端可以暂时不必将token令牌放入请求头中。
2. user用户信息（主要是公私钥对）需要保存在浏览器cookie，后续接口需要利用公私钥签名或做密钥交换等。

```shell
# Request 
curl -X POST http://localhost:12666/api/login -d '{
	"user_name": "AAAAAAAAA",
	"password": "8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92"
}' -H 'content-type: application/json'


# Response
{
	"access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1Njg4NjQyNjEsImlzcyI6IkJ1ZGRpbmcgVGVjaG5vbG9neSIsInN1YiI6IkJhc2ljIFByb2R1Y3QiLCJ1c3IiOiJBQUFBQUFBQUEifQ.EtuqP7wbxBJojBAnGAraB9bH9FvoaCfx_qdd2954EkI",
	"user": {
		"id": "cdd748d2-27da-4ef3-ace6-82b569dfe021",
		"user_name": "AAAAAAAAA",
		"password": "8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92",
		"public_key": "308187020100301306072a8648ce3d020106082a8648ce3d030107046d306b02010104202d130ea6dac76fcae718fbd20bf146643aa66fe6e5902975d2c5ed6ab3bcb5e2a144034200048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293",
		"secret_priv_key": "asdf241va"
	}
}
```

### POST /api/logout

接口说明：用户注销
1. `暂不开放`

### POST /api/files

接口说明：上传文件
1. 暂时不开放将用户存储的数据放入用户空间功能，现功能是将用户存储的数据放入临时空间。临时空间最大为4GB。

```shell
# Request 
curl -X POST http://localhost:12666/api/files -F "file=@/home/rabbit/DigbyShadows.png" -H "Content-Type: multipart/form-data"

# Response
{"file_id":"4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311"}
```

### POST /api/files/:file_id

接口说明：下载文件
1. 返回结果是一个文件的二进制流，客户端可以保存在文件中，或者在代码中直接处理。

```shell
# Request 
# Enter in the browser:
http://localhost:12666/api/files/4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311

# Response
# download a file in browser named 4f8f8dc55cacc240514d0d6cc8a03b080ac5ec76a0eb2ace5288ff0a0d3e4311

```

### POST /v1/tee/

接口说明：上传共享数据
1. 必输字段：hash，decription，owner。hash是源数据的sha256哈希并hex编码结果，decription是用户对数据的描述，owner是登录接口返回的public_key。
2. 非必输字段：data，signatures。data是一段加密密文，用户密码经过aes加密某段数据并hex编码后的结果。signatures是用户（们）对hash做的签名，暂不开放。
3. 结果中的result是数据id，即数据在链上的id。

```shell
# Request 
curl -sX POST "http://localhost:12666/api/tee/data" -H  "accept: application/json" -H  "content-type: application/x-www-form-urlencoded" -d '{
	"data": "A.secret",
	"hash": "7db880f9b7ebf56ae271497ca98edc4743efec62f7228e77644940cc95d95263",
	"description": "A_个人简历",
	"owner": "04afa7fd538c18fbfa23aa9d2c010af17e8d6b1c1c7f6e9e33bea03a5841d7455a5f112a64dc63266a99c381e3887e22035c2bcb10f8d3510291bb8bbc19bb31b3"
}' 

# Response
{
	"data": {
		"id": "419a778361f986114f74839902e09f675244d35a4cae855556f098f21f76e5b2",
		"data": "A.secret",
		"hash": "7db880f9b7ebf56ae271497ca98edc4743efec62f7228e77644940cc95d95263",
		"description": "A_个人简历",
		"owner": "04afa7fd538c18fbfa23aa9d2c010af17e8d6b1c1c7f6e9e33bea03a5841d7455a5f112a64dc63266a99c381e3887e22035c2bcb10f8d3510291bb8bbc19bb31b3",
		"create_seconds": 1568957303,
		"update_seconds": 1568957303
	}
}
```

### PUT /v1/tee/authorize/

接口请求：数据授权
1. 必输字段：id,status,message。id是数据请求的id，在任务信息中的data_notifications中可以找到，每个数据都有自己对应的请求id。status是授权结果，1-同意，2-拒绝。message，授权信息，若同意授权，则是用户数据加密文件的地址，若拒绝授权，则是拒绝理由。encryptedType，数据文件加密类型，0-不加密，1-仅加密地址，2-仅加密数据，3-全加密。
2. 非必输字段：dataStoreType，signatures。dataStoreType是数据存储地址，0-服务器，1-微软云，目前仅开放0-服务器。signatures是用户（们）对summary做的签名，暂不开放。

```shell
# Request 
curl -sX PUT "http://localhost:8060/v1/tee/authorize/" -H  "accept: application/json" -H  "content-type: application/x-www-form-urlencoded" -d "id=5b27a50d9d9b629c54233e5ff5a03a32bedf4dcf083a27901c81aa622031a38d&status=1&message=A_data_address&encryptedType=1"

# Response
{"code":"000000","message":"","result":"Authorized successfully","success":true}
```

### GET /v1/tee/:id
接口说明：根据数据id查询共享数据
1. 地址中的id即上传时接口返回的id。

```shell
# Request 
curl "http://localhost:8060/v1/tee/6ac2a7ff76ac29130afa8e837a0b530f845c358f61081dfab12bdd69db626304"

# Response
{"code":"000000","message":"","result":{"id":"2a42c54a04115354d2b77a2b89fac2079b548075fe96ae91faae74df3c9b93d3","ciphertext":"'A.secret'","summary":"'A.summary'","description":"'B_description'","owner":"'A_public_key'","createSeconds":1568861463,"uploadSeconds":1568861463,"signatures":[""]},"success":true}
```

### POST /v1/task/

接口说明：创建可信计算任务
1. 必输字段：data_id[],algorithm_id。data_id[]是参与计算任务的数据id，用逗号拼接。algorithm_id是算法在链上的id。
2. 非必输字段：result_address，signatures。result_address是在容器中计算tee结果的地址。默认是/tmp/teedata。signatures是用户（们）对summary做的签名，暂不开放。
3. 返回的result是任务id。

```shell
# Request 
curl -sX POST "http://localhost:8060/v1/task/" -H  "accept: application/json" -H  "content-type: application/x-www-form-urlencoded" -d "data_id[]=$A_result_id,$B_result_id,$C_result_id&algorithm_id=$resume_result_id"

# Response
{"code":"000000","message":"","result":"4000b112dc92888e83b3cc9eaa414bb365599e7a689f7f66cc902c5cba6d6168","success":true}
```

### PUT /v1/task/

接口说明：执行可信计算任务
1. 必输字段：task_id，executor。task_id是任务id，创建任务时返回。executor是任务执行者，为用户的公钥public_key。
2. 非必输字段：container_type，signatures。container_type是可信执行环境的选择，0-docker 1-subdocker，默认为0。signatures是用户（们）对summary做的签名，暂不开放。
3. 返回的result是执行id，用来下载用户加密的执行日志。

```shell
# Request 
curl -sX PUT "http://localhost:8060/v1/task/" -F "task_id=$task_id" -F "executor=$A_owner" -F "container_type=1"

# Response
{"code":"000000","message":"","result":"662cb7ad704fd826e5ec20fd51f859e6506e9b99ccb15949d208a85b403ed5fe","success":true}
```

### GET /v1/task/:id

接口说明：根据任务id查询可信计算任务
1. 地址中的id即创建任务时接口返回的id。

```shell
# Request 
curl -sX GET "http://localhost:8060/v1/task/101dab5aa886f30aa625db89fc9508220135f149b714b34b69d5e3dbc0dbea39" -H  "accept: application/json"

# Response
{
	"code": "000000",
	"message": "",
	"result": {
		"id": "101dab5aa886f30aa625db89fc9508220135f149b714b34b69d5e3dbc0dbea39",
		"dataIDs": ["e8fb37aa4a5f31dfa51c42a91e3890e4f155ced5d0242eb9ec3786a908ff3fe1", "068c0519adc7ff7197d0f261e23c4e34eacd1c49bc76f8d16656e5e71e5d8eaf", "645d987d4f834be439c5eed78ab099b5b66bac9e2d8c3aaf5dd2d8b385ffc6e8"],
		"algorithmID": "6ac2a7ff76ac29130afa8e837a0b530f845c358f61081dfab12bdd69db626304",
		"containerType": 0,
		"resultAddress": "/home/rabbit/teetest/101dab5aa886f30aa625db89fc9508220135f149b714b34b69d5e3dbc0dbea39",
		"dataNotifications": {
			"068c0519adc7ff7197d0f261e23c4e34eacd1c49bc76f8d16656e5e71e5d8eaf": "5b27a50d9d9b629c54233e5ff5a03a32bedf4dcf083a27901c81aa622031a38d",
			"645d987d4f834be439c5eed78ab099b5b66bac9e2d8c3aaf5dd2d8b385ffc6e8": "bb6bce2c5c44df218f691591af4cdb0ede60a5c21692880984a3c3991131e774",
			"e8fb37aa4a5f31dfa51c42a91e3890e4f155ced5d0242eb9ec3786a908ff3fe1": "a2066e28a0e0ae4f002abccb37d45b3bd8ee587f62acb6a282781344c80e20c9"
		},
		"createSeconds": 1568961157,
		"uploadSeconds": 1568961157,
		"evidenceHash": {
			"data": ["0x7db880f9b7ebf56ae271497ca98edc4743efec62f7228e77644940cc95d95263", "0x2a53c08f85fe16de91716207755ec0948d220723b19f8d3c4b2fd347ff534ba4", "0x31adc43ec3d66f481f471f9dd93bdf2dba8d375ac996e29da0fbff57a0a2370f"],
			"algorithm": "b12e96d23654fceb321c812fcf39df13b64ee6984140ecfb08e4bf4548206441",
			"result": "",
			"log": ""
		},
		"requester": "048f03f8321b00a4466f4bf4be51c91898cd50d8cc64c6ecf53e73443e348d5925a16f88c8952b78ebac2dc277a2cc54c77b4c3c07830f49629b689edf63086293",
		"partners": {
			"0x04afa7fd538c18fbfa23aa9d2c010af17e8d6b1c1c7f6e9e33bea03a5841d7455a5f112a64dc63266a99c381e3887e22035c2bcb10f8d3510291bb8bbc19bb31b3": {},
			"0x04e2a507e470889fbc843a0d14c3ec246d44f73e165510f64e7df64f8aba137f51e5c8f8a95a802849b431bc7b69919f8adcb7b83a61d3523805a9ab58be517dee": {},
			"0x04e5545b8bee8095dc29c4f6e855265ddef7afb43235dc8f46c3039f7d8921439194503012cac954e01117f09ee4fa41a88f17a44e259d4dcccdad535141d99997": {}
		},
		"executor": ""
	},
	"success": true
}
```

## 修改记录
### 20190906
- 可信计算平台服务器初始版本
- 增补数据共享和可信计算模块

## 未解决的问题

- 暂无
