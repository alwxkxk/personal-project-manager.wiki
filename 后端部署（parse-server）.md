# 后端
使用[parse server](https://github.com/parse-community/parse-server)提供后端服务，用于云端同步数据（包括用于区分用户的Github授权登陆功能）。

![数据储存方案.png](https://i.loli.net/2019/08/03/1EuazL9tHx5gVWC.png)

## 部署
```json
{
  "appId": "{your_app_id}",
  "masterKey": "{your_master_key}",
  "appName": "personal-project-manager",
  "databaseURI": "mongodb://127.0.0.1:27017/parse-server",
  "auth":{
    "github": {
     "id": "", 
     "access_token": ""
   }
  }
}
```
安装parse-server后，修改`config.json`填写`appId`,`masterKey`(可自行生成或填自己习惯用的)，数据库地址`databaseURI`，`auth`里配置了支持github作为第三方认证登陆。

## Github 授权登陆

## Cloud Code



## 云端同步


