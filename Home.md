# 抓取微博用户数据(WeiboSpider)
1. 获取微博登录cookies  
浏览器地址栏输入<https://passport.weibo.cn/signin/login>,打开浏览器开发者工具(Chrome快捷键F12),切换到Network,勾选Preserve log,点击登录按钮,获取cookies,用于模拟登录  
![获取登录cookies](1.png)  
将Cookie和User-Agent复制粘贴到headers变量中
2. 获取微博用户id  
登录后，浏览器地址栏输入<https://weibo.cn>,搜索微博用户，获取相应id  
![获取用户id](2.png)  
地址栏u/后面的那串数字就是user_id,复制粘贴到user_id变量中  
3. 程序中可能会出现的问题  
* 报错requests.exceptions.SSLError: HTTPSConnectionPool(host='weibo.cn', port=443): Max retries exceeded with url: /1192329893/info (Caused by SSLError(SSLEOFError(8, 'EOF occurred in violation of protocol (_ssl.c:833)'),))  
通常只需要隔一会儿再重新启动程序即可
* 微博拒绝访问和网页获取失败  
此程序大体分为6步进行,其中最易出错的就是get_weibo_info()和get_weibo_num()。如果你要抓取的微博用户微博数过多(>1000)可以考虑两个函数分两次运行(第一次运行先注释掉self.get_weibo_num,另外注释掉write_txt()中"#将微博发布数写入文件"的代码和analyse()中"#发布数统计——条形图"的代码;第二次运行先删掉第一次的注释,再注释掉self.get_weibo_info,另外注释掉write_txt()中"# 将微博内容写入文件"的代码和analyse()中"# 词汇统计——词云"的代码)

