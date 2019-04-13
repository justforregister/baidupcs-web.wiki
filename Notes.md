https://mp.weixin.qq.com/s?__biz=Mzg2MDA4NjU2Mg==&mid=100000023&idx=1&sn=f214af0b9f1b257b6a3222bc5d8ee303&chksm=4e2a895a795d004cd29901fa571f79cd5e0e8fe572af76c3542c4939bd31001ab1fd1a1506ef#rd

遇到错误, 远端服务器返回错误, 代码: 31326, 消息: user is not authrized, hitcode:123




目前百度是针对账号进行限速，当一个非会员账号下载量达到一定阈值就会触发限速。账号被限速之后容易出现下载错误、掉连接数等问题，需要过几天或者开通会员才会恢复

https://github.com/liuzhuoling2011/baidupcs-web/issues/59



这个问题目前没有完美的解决方案，上面这个链接可以看到目前最新的进展。下面转述一个除了等待和充会员外的另一种选择

打开百度云官方网页端，登录后点下面的链接：  http://pcs.baidu.com/rest/2.0/pcs/file?app_id=265486&method=list&path=%2F  会出现下述错误，是正常的  {"error_code":31064,"error_msg":"file is not authorized","request_id":***************}    把想要下载的文件移动到/apps/baidu_shurufa/   然后baidu-pcs-web的设置里 把应用id设置为265486 工作目录设置为/apps/baidu_shurufa

Github