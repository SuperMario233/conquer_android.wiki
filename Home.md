Welcome to the conquer_android wiki!
# 数据库设计
## 用户数据库
ID 账户（邮箱） 密码 分组 昵称
## 贡献值数据库
ID 用户ID 时间 地点 贡献值（个人） 分组
## 站点数据库
ID 地点 贡献值（总和） 分组 时间

# 接口规范
## 用户接口
### 注册：
地址：/user/signup.php  
{  
'account':邮箱  
'password':  
'group':  
'nickname':  
}  
返回：  
{  
'status':'0' 0:成功 1：已经注册  
'error':'' 错误信息  
}  
  
### 登录：  
地址：/user/signin.php  
{  
'account':  
'password':  
}  

返回：  
{  
'status':'0' 0:成功 1：用户名不存在 2：密码错误  
'userid':''  
'group':''  
'nickname':''  
'token': session_id  
}  
  
## 贡献值接口：  
所有操作都需要传递'token':"string"  
没有token返回3,token错误或者登录状态消失返回4  
### 上传贡献值：  
地址：/score/updatescore.php  
{  
'userid':''  
'location':''  
'group':''  
'score':''  
}  
返回：  
{  
'status':'0' 0:成功  
'score':'' 'new'/'update' #score表内容是新的上传还是已经有上传过  
'rank':''  'new'/'update' #rank表内容是新的上传还是已经有上传过  
}  
### 查询地图  
地址：/score/highestgroup.php  
{}  
返回：  
{
        'result': [{'loaction':'', 'group':'', 'totalscore':'': '', 'updatetime':''},{}]  
	相同的分数全部返回  
	'status':'' 0  
}  
### 特定地点排名：  
地址：/score/localranklist.php  
{  
'location':''  
}  
返回  
{  
	'result': [{'group':'','score':''},{'':''}]  
	'status':'' 0, 1错误，没有给location  
}  