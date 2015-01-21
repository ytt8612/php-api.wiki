



乐享WIKI 接口文档
User Tools

    Register
    Login

Site Tools

    Recent changes
    Media Manager
    Sitemap

Trace: • iphone_android乐享v1_版本接口文档
iphone_android乐享v1_版本接口文档
Table of Contents

    接口地址
    接口访问说明
        公共参数
        资源类接口
            图片广告接口source_banner
        登录注册认证
            获取验证码接口security_authcode
            手机绑定接口security_verifyauthcode
            用户注册接口security_reg
            登录接口security_login
            第三方登录接口
            退出登录接口security_logout
            验证码重置密码接口security_resetpwd
        用户相关
            用户修改密码接口user_editpwd
            用户列表接口 user_list
            用户详情接口 user_detail
            用户查询接口 user_search
            用户上传头像接口user_uploadavatar
            用户上架图书列表接口user_booklist
        好友相关
            用户好友接口 friend_list
            添加好友接口 friend_add
            删除好友接口 friend_del
        标签相关
            标签列表接口tag_list
        图书相关
            图书信息采集接口book_info
            图书上传接口book_upload
            图书下架接口book_shelf
            上架图书详情接口book_detail
            上架图书列表接口book_list
            上架图书搜索接口book_search
            生成借阅订单接口book_order
            图书借阅接口book_loan
            图书借阅预约接口book_reserve
            图书评论接口book_comment
            图书评论列表 book_commentlist
    用户地址
            添加地址接口address_add
            删除地址接口address_del
            设置默认地址接口address_active
            地址列表接口address_list
        圈子相关
            新建圈子接口circle_add
            加入圈子接口circle_join
            退出圈子接口circle_quit
            圈子详情接口circle_detail
            圈子列表接口circle_list
            查询附近的圈子 circle_nearby
            圈子图书列表接口circle_booklist
        消息相关
            发私信接口 message_send
            加好友申请 message_applyfriend
            处理加好友邀请 message_managefriendreq
            用户私信列表 message_contacts
            私信对话列表 message_chat
            借书申请消息详情 message_loanbook
    订单相关
        订单列表接口 order_list
        订单详情 order_detail
        借书申请书主确认 order_confirm
        订单修改接口 order_modify
        确认收到书接口order_receiptbook
        发起还书申请接口order_launchbook
        确认还书接口 order_confirmationbook
            订单评论接口order_comment
    乐享豆相关
            乐享豆转出接口 pay_rollout
            乐享豆日志接口 pay_logs
    动态相关
            添加动态接口 feed_add
            动态详情feed_detail
            动态列表feed_list
            删除动态接口 feed_del
            动态评论接口 feed_addcomment
            删除动态评论接口 feed_delcomment
            版本检测接口 site_version

接口地址

开发服： 内网 http://112.124.69.33/api/ApiTest/index_dev.php 外网

预服服：

正服： http://www.loopool.cn/api/ApiTest/index_dev.php 外网
接口访问说明

*接口访问方式

所有请求JSON字符串前都必须加上 ?json={JSON请求}&sig=md5(JSON请求字符串) 并对json 进行urlencode

例如：url请求参数 = 'json=' . urlencode(json_encode(请求参数)).'&sig='.md5(json_encode(请求参数));

登陆 JSON请求字符串：

json={“do”:“securitry_login”,”token”:””,”ct”:“3”,”v”:“1.0.0”,”data”:{“username”:“example1”,”password”:“21@campus”}}

http://112.124.69.33/ApiTest/ApiTest/index_dev.php?json={“do”:“security_login”,”ct”:“3”,”v”:“1.0.0”,”token”:””,”data”:{“username”:“example1”,”password”:“21@campus”}}&sig=3e471205daa33d584464180e0907b5e6
公共参数

所有返回参数以及请求参数请都统一为string类型

请求：

do	 方法名
sessID	 Session key
ct	 客户端类型：1: ios，2: android
rv	 渠道号
v	 客户端版本号
apn	 客户端网络接入点
identify	 手机imei号
data    请求数据

返回：

response	请求应答code。具体内容见表ResponseCode
message	返回提示信息
sessID	        最新sessID
data	        数据

例：{response:"100", message:"请求成功", sessID:"123456", data:{user:{userid:"123", nickName:"测试"}}}

ResponseCode：

code	描述
100	成功
101	失败
105	请求参数不合法
106	sessID过期
140	被防刷的提示
180	非法客户端类型
201	提示用户下载新的客户端
202	强制用户需要更新客户端版本，否则无法使用
203	非法的客户端版本号

资源类接口
图片广告接口source_banner

*do

source_banner 

*请求

"data":{}

*参数说明

*返回数据

"data":{"banner":[...]}

*数据说明

banner 动态列表，数据参见banner
登录注册认证
获取验证码接口security_authcode

*do

security_authcode

*请求

"data":{"phone":"138888888888","type":0}

*参数说明

phone : 手机号码

type: 验证码类型 0 手机绑定验证码 1 修改密码 2 重置密码

*返回数据

"data":{"send":"1"}

*数据说明

send ： 是否成功发送验证码，0否1是

手机绑定接口security_verifyauthcode

*do

security_verifyauthcode 

*请求

"data":{"phone":"138888888888","authcode":"132322"}

*参数说明

phone : 手机号码
authcode : 验证码

*返回数据

"data":{"verifyed":"1"}

*数据说明

verifyed ： 是否绑定手机成功，0否1是

用户注册接口security_reg

*do

security_reg

*请求

"data":{"username":"hahaha","nick":"昵称","password":"xxxxxxxxx"}

*参数说明

username : 用户名
nick:昵称
password : 用户密码

*返回数据

"data":{"user_id":"用户ID"}

*数据说明

user_id :用户ID
登录接口security_login

*do

security_login

*请求

"data":{"username":"hahaha","password":"xxxxxxxxx"}

*参数说明

username : 用户名
password : 用户密码

registration_id : Jpush 推送registration ID

*返回数据

"data":{"user":{...}}

*数据说明

user ：个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
第三方登录接口

豆瓣授权登录地址:http://www.loopool.cn/api/ApiTest/douban.php

*返回数据

"data":{"user":{...}}

*数据说明

user ：个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
退出登录接口security_logout

*do

security_logout 

*请求

"data":""

*参数说明

此接口需要带上sessID,通过sessID是否是合法登录

*返回数据

"data":{"result":1}

*数据说明

result : 1 退出登录成功 0 退出登录失败
验证码重置密码接口security_resetpwd

*do

security_resetpwd 

*请求

"data":{"phone":"15026641450","authcode":"11221","password":"11ww22"}

*参数说明

15026641450 : 电话号码
authcode : 认证码
password : 用户新密码

*返回数据

"data":{"password":"1"}

*数据说明

password ： 重置成功标示

用户相关
用户修改密码接口user_editpwd

*do

user_resetpwd 

*请求

"data":{"oldpwd":"11221","newpwd":"11ww22"}

*参数说明

oldpwd: 老密码

newpwd : 用户新密码

*返回数据

"data":{"password":"1"}

*数据说明

password ： 重置成功标示

用户列表接口 user_list

*do

 user_list

*请求

"data":{}

*参数说明

*返回数据

"data":{"user_list":[user]}

*数据说明

user_list ： user 个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
用户详情接口 user_detail

*do

 user_detail

*请求

"data":{"user_id":"1"}

*参数说明

user_id : 用户名ID

*返回数据

"data":{"user":{...}}

*数据说明

user ：个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
用户查询接口 user_search

*do

 user_search

*请求

"data":{"username":"test"}

*参数说明

username: 用户名

*返回数据

"data":{"user_list":[user]}

*数据说明

user_list :用户列表

user ：个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
用户上传头像接口user_uploadavatar

*do

user_uploadavatar

*请求

"data":{"index":"1"}

*参数说明

index : 照片索引 0第一张照片1第二张2第三张

*返回数据

"data":{"pic":"http:\/\/10.21.118.32\/clientphoto\/23747\/avatar_150_1.jpg"}

*数据说明

pic ： 图片地址
用户上架图书列表接口user_booklist

*do

user_booklist

*请求

"data":{"user_id":"1","kind":"1","page":"1","num":"20"}

*参数说明

user_id: 用户ID

lent_way: 1 做客 2 旅行

loan_status: 图书状态 0 不可借 1 可借 2 借阅中 选填

page:页数

num:条数

*返回数据

"data":{"havenext":"0","book_list":{...}}

*数据说明

havenext: 是否有下一页

book_list ： 图书列表，具体字段如下

pub_id: 图书发布ID

useri_id: 用户ID

username：用户名

title: 书名

author: 作者

image: 封面照片

publisher:出版社

lent_way: 借阅方式  1 当面借阅 2 押金借阅,

deposit 押金 

loan_period 借阅期限 

loan_status 借阅状态

public_time：发布时间

circle_id: 圈子ID

circle_name：圈子名

好友相关
用户好友接口 friend_list

*do

 friend_list

*请求

"data":{"user_id":"1"}

*参数说明

user_id : 用户名ID 

*返回数据

"data":{"user_list":[user]}

*数据说明

user_list ： user 个人数据结构，参照一下数据：

user中新增：

user_id :用户ID

username: 用户名

realname:真名

nick: 用户昵称

email: 邮箱

phone_num:手机号码

pic: 用户头像

sex: 0 男 1 女

coin: 乐享豆

sskey:密钥
添加好友接口 friend_add

*do

 friend_add

*请求

"data":{"user_id":"1"}

*参数说明

user_id : 用户名ID 

*返回数据

"data":{"result":1}

*数据说明

result: 操作成功标示 1 成功 0 失败
删除好友接口 friend_del

*do

 friend_del

*请求

"data":{"user_id":"1"}

*参数说明

user_id : 用户名ID 

*返回数据

"data":{"result":1}

*数据说明

result: 操作成功标示
标签相关
标签列表接口tag_list

*do

tag_list

*请求

"data":{cate:"1"}

*参数说明

cate:标签分类 0 系统，1 图书,2玩具

*返回数据

"data":{"tags":{...}}

*数据说明

tags： 标签数组字段如下

tag_id: 标签ID

tag: 标签名

count:书的数目  

图书相关
图书信息采集接口book_info

*do

book_info

*请求

"data":{"isbn":"9787308083256"}

*参数说明

isbn: 图书二维码

*返回数据

"data":{"book":{...}}

*数据说明

book ： 图片信息，具体字段如下

id: 图书ID

isbn10: 10位二维码

isbn13：13位二维码

title: 书名

summary: 内容简介

image: 封面照片

pages: 页数

price:价格

publisher:出版社

pubdate: 出版日期

tags: 标签数组

图书上传接口book_upload

*do

book_upload

*请求

"data":{"book_id":"1",“circle_id”:"1","tag_id":"1","lent_way":"1","deposit_type":"1","deposit":"0","loan_period":"0","public":"1","sskey":"",lat:"",lng:"","address":"","remark":""}

*参数说明

 book_id: 图书ID
 
 circle_ids:圈子IDs , 用‘,’拼接的圈子ID串 ，如：1,2,3
 
 tag_ids: 图书分类id(从tag_list 接口获取) ,选填  用‘,’拼接的ID串 如： 1,2

 lent_way: 借出方式  1 做客 2 旅行 

 deposit_type 押金方式 0 免费 1 乐享豆 2 密钥 3 现金
 
 deposit 押金 
 
 rent:租金
 
 loan_period 借阅期限 
 
 public 1 公开 0 不公开发布到圈子
 
 remark:备注
 
 lat 经度
 
 lng 维度
 
 address 地址 
 
 sskey 图书密钥

*返回数据

"data":{"pub_id":"1"}

*数据说明

pub_id: 图书发布ID

图书下架接口book_shelf

*do

book_shelf 

*请求

"data":{"pub_id":"1"}

*参数说明

pub_id: 订单ID

*返回数据

"data":{"status":"1"}

*数据说明

status: 图书下架操作成功标示

上架图书详情接口book_detail

*do

book_detail

*请求

"data":{"pub_id":"1"}

*参数说明

pub_id: 图书发布ID

*返回数据

"data":{"book_detail":{...}}

*数据说明

book_detail ： 上架图片信息，具体字段如下

pub_id: 图书发布ID

useri_id: 用户ID

username：用户名

title: 书名

author: 作者

author_into: 作者简介
 
summary: 内容简介

image: 封面照片

pages: 页数

price:价格

publisher:出版社

pubdate: 出版日期

lent_way: 借阅方式  1 当面借阅 2 押金借阅,

deposit 押金 

rent:租金

loan_period 借阅期限 

loan_status 借阅状态

tags: 标签数组

key_words:关键字

circles: 圈子列表，参照圈子详情
上架图书列表接口book_list

*do

book_list

*请求

"data":{"tag_id":"1"，"page":"1","num":"20"}

*参数说明

tag_id: 分类ID 全部是可不填

page:页数

num:条数

*返回数据

"data":{"havenext":"0","book_list":{...}}

*数据说明

havenext: 是否有下一页
book_list ： 图书列表，具体字段如下

pub_id: 图书发布ID

useri_id: 用户ID

username：用户名

title: 书名

author: 作者

image: 封面照片

publisher:出版社

lent_way: 借阅方式  1 当面借阅 2 押金借阅,

deposit 押金 

rent:租金

loan_period 借阅期限 

loan_status 借阅状态

public_time：发布时间
 
circles:  圈子列表，字段如下

  circle_id:圈子id
  circle_name:圈子名

 

上架图书搜索接口book_search

*do

book_search

*请求

"data":{"key_word":"html","kind":"1","tag_id":"1","circle_id":"5","loan_status":"1","loan_way":"1","page":"1","num":"20"}

*参数说明

key_word : 模糊检索书名

kind: 1 圈子图书 2 好友图书

tag_id: 分类ID

circle_id: 圈子ID 选填

loan_status: 图书状态 1 可借 0 不可借

loan_way: 借阅方式 1 旅行 2 做客

page: 页数

num:条数

*返回数据

"data":{"havenext":"0","book_list":{...}}

*数据说明

havenext: 是否有下一页
book_list ： 图书列表，具体字段如下

pub_id: 图书发布ID

useri_id: 用户ID

username：用户名

title: 书名

author: 作者

image: 封面照片

publisher:出版社

lent_way: 借阅方式  1 当面借阅 2 押金借阅,

deposit 押金 

rent:租金

loan_period 借阅期限 

loan_status 借阅状态

public_time：发布时间

circles:  圈子列表，字段如下

  circle_id:圈子id
  circle_name:圈子名

生成借阅订单接口book_order

*do

book_order

*请求

"data":{"pub_id":"1"}

*参数说明

pub_id: 图书发布ID

*返回数据

"data":{"order_id":"1"}

*数据说明

order_id: 订单id

图书借阅接口book_loan

*do

book_loan 

*请求

"data":{"order_id":"1","content":"借阅图书啊","loan_time":"2014-02-12"，“address”:""}

*参数说明

order_id: 订单ID

content: 附加信息

loan_time: 借阅时间

address:地址

*返回数据

"data":{"order_id":"1"}

*数据说明

order_id: 订单id

图书借阅预约接口book_reserve

*do

book_reserve

*请求

"data":{"pub_id":"1","content":"预定图书啊"}

*参数说明

pub_id: 图书发布ID

content: 附加信息

*返回数据

"data":{"result":"1"}

*数据说明

result: 是否预约 成功

图书评论接口book_comment

*do

book_comment

*请求

"data":{"pub_id":"1","content":"好评啊","points":"5"}

*参数说明

pub_id: 图书发布ID

content: 评论内容

points: 评论打分 5颗星

*返回数据

"data":{"commentid":"1"}

*数据说明

commentid: 评论ID

图书评论列表 book_commentlist

*do

book_commentlist

*请求

"data":{"pub_id":"1","page":"好评啊","num":"5"}

*参数说明

pub_id: 图书发布ID

page: 页数

num: 条数

*返回数据

"data":{"havenext":"0","comment_list":{[comment]}}

*数据说明

havenext: 是否有下一页 1 有 0 否

comment_list: 评论内容列表，comment具体数据接口如下

comment_id:评论ID

pub_id:图书发布ID

user_id:用户ID

username:用户名

user_pic:用户图像

content:评论内容

points:得分

time:评论时间

用户地址
添加地址接口address_add

*do

address_add

*请求

"data":{"address":"上海市国康路100号","lat":"","lng":""}

*参数说明

address:地理位置

lat:经度坐标

lng:维度坐标

*返回数据

"data":{"address_id":"1"}

*数据说明

address_id: 地址ID

删除地址接口address_del

*do

address_del

*请求

"data":{"address_id":"1"}

*参数说明

address_id:地址ID

*返回数据

"data":{"result":"1"}

*数据说明

result: 设置成功标示

设置默认地址接口address_active

*do

address_active

*请求

"data":{"address_id":"1"}

*参数说明

address_id:地址ID

*返回数据

"data":{"result":"1"}

*数据说明

result: 设置成功标示

地址列表接口address_list

*do

address_list

*请求

"data":{"userid":"1"}

*参数说明

userid: 用户ID

*返回数据

"data":{"address":[address]}

*数据说明

address:地址列表 ，包括以下字段

address_id: 地址ID

address:地理位置

lat:经度坐标

lng:维度坐标

active:是否是默认地址

圈子相关
新建圈子接口circle_add

*do

circle_add

*请求

"data":{circle_name":"XXX小区","address":"上海市国康路100号","lat":"","lng":"","kind":"1"}

*参数说明

circle_name”:圈子名称

address:地理位置

lat:经度坐标

lng:维度坐标

kind: 圈子类型 1 生活圈 2 朋友圈

*返回数据

"data":{"commentid":"1"}

*数据说明

circle_id: 圈子ID

加入圈子接口circle_join

*do

circle_join

*请求

"data":{circle_id":"1"}

*参数说明

circle_id”:圈子ID

*返回数据

"data":{"result":"1"}

*数据说明

result: 加入圈子成功标示

退出圈子接口circle_quit

*do

circle_quit

*请求

"data":{circle_id":"1"}

*参数说明

circle_id”:圈子ID

*返回数据

"data":{"result":"1"}

*数据说明

result: 退出圈子成功标示

圈子详情接口circle_detail

*do

circle_detail

*请求

"data":{circle_id":"1"}

*参数说明

circle_id:圈子id

*返回数据

"data":{"circle":"{circle}","members":{[member]}}

*数据说明

circle: 圈子详情，数据结构如下参照圈子详情

membership：圈子成员列表，字段如下：

 user_id: 用户id
 
 nick:昵称
 
 pic: 图像

圈子列表接口circle_list

*do

circle_list

*请求

"data":{page":"1","num":"5","type":"1","lat":"32.5344","lng":"121.3333"}

*参数说明

page":页数

num: 条数

lat:经度坐标

lng:维度坐标

type: 1 我加入的圈子（不分页） 2 已有圈子列表

*返回数据

"data":{"havenext":"0","list":"{[circle]}"}

*数据说明

havenext: 是否有下一页

list: 圈子列表，数据结构如下参照圈子详情
查询附近的圈子 circle_nearby

*do

circle_nearby

*请求

"data":{"lng":"116.480629","lat":"39.959832","num":"5","page":"1","range":"1"}

*参数说明

 lng:坐标经度（若用户没有打开坐标定位，则请求参数为-1，视为无效参数）
 lat:坐标纬度（同上）
 num:返回记录数（默认5条）
 page:当前页码（默认第1页）
 range:查询范围（默认1[km]）

*返回数据

"data":{"circle_list":"{[list]}","havenext":"1"}

*数据说明

havenext : 是否有下一页

circle_list: 圈子列表，数据结构如下参照圈子详情
圈子图书列表接口circle_booklist

*do

circle_booklist 

*请求

"data":{"circle_id":"1","page":"1","num":"20"}

*参数说明

circle_id: 圈子ID

page:页数

num:条数

*返回数据

"data":{"havenext":"0","book_list":{...}}

*数据说明

havenext: 是否有下一页

book_list ： 图书列表，具体字段如下

pub_id: 图书发布ID

useri_id: 用户ID

username：用户名

title: 书名

author: 作者

image: 封面照片

publisher:出版社

lent_way: 借阅方式  1 当面借阅 2 押金借阅,

deposit 押金 

loan_period 借阅期限 

loan_status 借阅状态

public_time：发布时间

circle_id: 圈子ID

circle_name：圈子名

消息相关

==== 消息列表接口 message_list ====

*do

message_list

*请求

"data":{"page":"1","num":"10"}

*参数说明

page:页数

num:条数

*返回数据

"data":{"msg_list":{[msg]},"havenext":1}

*数据说明

havenext:是否有下一页

msg_list:消息列表
  
  msg_id: 消息id
  
  kind: 消息的分类  1 借书预约 2 申请加好友 3 同意加好友
  
  content:消息内容
  
  time:时间
  
  result:处理结果 0 未处理 1 同意 2 拒绝 
  
  order_id:订单id
  
  user:用户信息
  

  

发私信接口 message_send

*do

message_send

*请求

"data":{userid":"1","content":"这是一条私信","type":"1","mid":"0"}

*参数说明

userid”:用户ID

content:私信内容

type:私信类型 : 1 ⇒ 私信对话， 2 ⇒ 借书私信,3⇒乐享豆交易

mid:私信关联的消息ID 默认为0 type

orderid: 订单ID type 为 2 的时候需传借书订单ID

*返回数据

"data":{"msg_id":"1"}

*数据说明

msg_id: 对话ID

加好友申请 message_applyfriend

*do

 message_applyfriend

*请求

"data":{ids":"1,2","content":"我是XXX"}

*参数说明

ids”:用户IDs ,用‘,’连接

content:附加内容

*返回数据

"data":{"apply":"1"}

*数据说明

apply: 申请成功标准
处理加好友邀请 message_managefriendreq

*do

 message_managefriendreq

*请求

"data":{mid":"1","type":"1"}

*参数说明

mid”:消息ID

type: 处理类型 1 同意 2 拒绝

*返回数据

"data":{"result":"1"}

*数据说明

result: 操作成功标示
用户私信列表 message_contacts

*do

 message_contacts

*请求

"data":{userid":"1","page":"1","num":"10"}

*参数说明

 userid :用户ID

page:页数

 num：条数

*返回数据

"data":{"havenext":"1","arr":"[{...}]"}

*数据说明

havenext: 操作成功标示 

arr: 私信列表，数据结构如下

 id : 对话id
 
 contact_id:联系id
 
 content:私信内容
 
 time:时间
 
 unread_count:未读数
 
 user: 用户数组，对应结构如下
  user_id:用户id
  username:用户名
  pic:图像

私信对话列表 message_chat

*do

 message_chat

*请求

"data":{userid":"1","page":"1","num":"10","last_id":"0"}

*参数说明

 userid :用户ID
 
 kind： 1 普通私信 2 订单私信 

page:页数

 num：条数
 
 last_id:本页最后一条id

*返回数据

"data":{"havenext":"1","arr":"[{...}]"}

*数据说明

havenext: 操作成功标示 

arr: 私信列表，数据结构如下

 id : 对话id
 
 user_id:用户id
 
 user_pic:用户图像
 
 content:私信内容
 
 time:时间
 

借书申请消息详情 message_loanbook

*do

 message_loanbook

*请求

"data":{msg_id":"2"}

*参数说明

msg_id: 借书申请消息ID

*返回数据

"data":{"msg":{...}}

*数据说明

msg: 申请消息详情，具体字段如下：

msg_id: 消息ID
order_id:订单id
msg_content:消息内容
userid:申请用户ID
username:申请用户名
pub_id:图书发布ID
book_name:书名
book_author:作者
book_image:封面图
loan_time:借阅时间
time:申请时间
result: 消息处理结果  0 待确定 1 等待处理 2 书主同意 3 书主拒绝 4 收到书 5确认还书 6订单结束 

订单相关
订单列表接口 order_list

*do

 order_list

*请求

"data":{user_id:"1",kind":"1",page:"1",num:"20"}

*参数说明

user_id:用户id 可不传，默认为当前登陆者订单

order_status: 订单状态， 不传默认返回全部状态订单

order_type: 订单类型 1 普通订单 2漂流订单默认返回普通订单

kind: 1 借入图书的订单 2 借出图书的订单

page:页数

num:条数

*返回数据

"data":{"havenext":"1","order_list":[order]}

*数据说明

havenext:是否有下一页

order_list:订单数组，具体字段如下：

order 参照订单详情订单详情
订单详情 order_detail

*do

 order_detail

*请求

"data":{order_id":"2"}

*参数说明

order_id: 订单ID

*返回数据

"data":{"order":{...},"charts":{chart}}

*数据说明

order 参照订单详情订单详情

charts:订单相关私信对话列表

id : 对话id

user_id:用户id

user_pic:用户图像

content:私信内容

time:时间
借书申请书主确认 order_confirm

*do

 order_cpnfirm

*请求

"data":{order_id":"2",type:"1"}

*参数说明

order_id: 借书申请消息ID

type: 1 同意 2 拒绝

*返回数据

"data":{"result":"1"}

*数据说明

result :操作成功标示

订单修改接口 order_modify

*do

 order_modify

*请求

"data":{order_id":"2",address:"上海市国康路100号"，coin："10"}

*参数说明

order_id: 订单ID

address: 地址

coin:乐享豆

loan_time:借阅时间

*返回数据

"data":{"result":"1"}

*数据说明

result :操作成功标示

确认收到书接口order_receiptbook

*do

 order_receiptbook

*请求

"data":{order_id":"1"}

*参数说明

order_id: 状态id

*返回数据

"data":{"result"：1}

*数据说明

result:操作成功标示 1 成功 0 失败

发起还书申请接口order_launchbook

*do

 order_launchbook

*请求

"data":{order_id":"1"}

*参数说明

order_id: 状态id

*返回数据

"data":{"result"：1}

*数据说明

result:操作成功标示 1 成功 0 失败

确认还书接口 order_confirmationbook

*do

 order_confirmationbook

*请求

"data":{order_id":"1"}

*参数说明

order_id: 状态id

*返回数据

"data":{"result"：1}

*数据说明

result:操作成功标示 1 成功 0 失败

订单评论接口order_comment

*do

order_comment

*请求

"data":{"order_id":"1","content":"好评啊","points":"5"}

*参数说明

order_id: 订单ID

content: 评论内容

points: 评论打分 5颗星

*返回数据

"data":{"commentid":"1"}

*数据说明

commentid: 评论ID

乐享豆相关
乐享豆转出接口 pay_rollout

*do

 pay_rollout

*请求

"data":{userid":"1","coin":"10","content":"XX注释"}

*参数说明

userid”:用户ID

coin: 乐享豆数目

content:备注信息

*返回数据

"data":{"result":"1"}

*数据说明

result: 操作成功标示
乐享豆日志接口 pay_logs

*do

 pay_logs

*请求

"data":{userid":"1"}

*参数说明

userid”:用户ID 可不传

*返回数据

"data":{"arr":{[...]}}

*数据说明

arr:乐享豆日志列表，数据结构如下：

id:操作id
code:行为标识码
content:描述
coin:乐享豆数目
time:时间
         
         

动态相关
添加动态接口 feed_add

*do

 feed_add

*请求

"data":{conetnt":"这是动态"，address:"上海市"，lng:"",lat:""}

*参数说明

content:动态内容

address:地理位置

lng:经度

lat:维度

*返回数据

"data":{"feed_id":"1"}

*数据说明

feed_id: 动态id

动态详情feed_detail

*do

 feed_detail

*请求

"data":{"feed_id":"1"}

*参数说明

feed_id:动态id

*返回数据

"data":{"feed":{feed}}

*数据说明

feed 动态详情
动态列表feed_list

*do

 feed_list

*请求

"data":{num":"10","last_id":"0"}

*参数说明

num:条数

last_id:当前页最后一条id 第一页不传

*返回数据

"data":{"feed_list":{[feed]}}

*数据说明

feed_list:动态列表，动态数据参照数据字典

feed 动态详情
删除动态接口 feed_del

*do

 feed_del

*请求

"data":{feed_id:1}

*参数说明

feed_id:动态id

*返回数据

"data":{"status":"1"}

*数据说明

status: 删除成功标示

动态评论接口 feed_addcomment

*do

 feed_addcomment

*请求

"data":{feed_id:1,content:"评论内容"}

*参数说明

feed_id:动态id

content:评论内容

*返回数据

"data":{"status":"1"}

*数据说明

status: 评论成功标示

删除动态评论接口 feed_delcomment

*do

 feed_delcomment

*请求

"data":{comment_id:1}

*参数说明

comment_id:评论id

*返回数据

"data":{"status":"1"}

*数据说明

status: 删除成功标示

版本检测接口 site_version

*do

 site_version

*请求

"data":{}

*参数说明

*返回数据

“data”:{"version"："{...}"}

  

*数据说明

version : 最新的版本内容，参见version
iphone_android乐享v1_版本接口文档.txt · Last modified: 2014/07/30 13:16 by admin
Page Tools

    Show pagesource
    Old revisions
    Backlinks
    Back to top

Except where otherwise noted, content on this wiki is licensed under the following license: CC Attribution-Share Alike 3.0 Unported
CC Attribution-Share Alike 3.0 Unported Donate Powered by PHP Valid HTML5 Valid CSS Driven by DokuWiki

