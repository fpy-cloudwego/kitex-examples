## 简介

### 如何根据hello.thrift生成项目文件

#### 当项目在$GOPATH下，生成client 代码 or 更新 kitex_gen 代码
kitex hello.thrift

#### 当项目不在$GOPATH下（常见情况），生成client 代码 or 更新 kitex_gen 代码
kitex -module "github.com/cloudwego/kitex-examples" hello.thrift

#### 生成服务代码
kitex -module "github.com/cloudwego/kitex-examples" -service hello hello.thrift