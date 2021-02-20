**使用说明**

**实现原理**
    
    响应数据加密:
    基于ResponseBodyAdvice+@ControllerAdvice实现(目前仅支持响应数据为@ResponseBody)
    
    请求输参数解密:
    1.针对@RequestBody的请求参数是基于RequestBodyAdvice+@ControllerAdvice实现
    2.针对@PathVariable的请求是基于HandlerInterceptor的拦截处理
    其他方式的请求可以根据后续需求进行扩展，目前仅是为满足当前需求
    
    基于这种实现方式,主要是为满足当前需求而且速度快,可基于servlet实现更通用

**一:快速入门**

1.引入依赖

    <dependency>
        <groupId>com.ggzj.encryption</groupId>
        <artifactId>encryption-spring-boot-starter</artifactId>
        <version>${最新版本}</version>
    </dependency>
    
2.配置加密时使用的秘钥  

    例:ggzj.encrypt.secret-key=hgbergurhe
    说明:秘钥的长度根据具体的加密算法确认，默认为AES加密算法加密模式ECB采用UF8编码
    若使用默认加密算法(AES),秘钥长度要求为16位,若也未配置秘钥,则会使用默认的秘钥生成规则
    当前时间戳/10000 +"ptggzja"

3.添加需要加密/解密的注解到controller层的具体方法上
    
    (1) 加密注解@Encryption,解密注解@Decryption
    (2) 在properties中添加响应加密、请求解密的url 
    例:
    响应加密url     
    ggzj.encrypt.response-encryption-uri[0]='www.baidu.com'
    ggzj.encrypt.response-encryption-uri[1]='www.tianMao.com'
    ggzj.encrypt.response-encryption-uri[2]='www.toutiao.com'
    
    请求解密url
    ggzj.encrypt.request-decryption-uri[0]='www.taobao.com'
    ggzj.encrypt.request-decryption-uri[1]='www.jd.com'
    ggzj.encrypt.request-decryption-uri[2]='www.douyin.com'
    注意: 目前仅执行全匹配，不支持统配形式;建议使用注解方式

以上三步配置好久可以实现默认的数据加密解密

**二:自定义扩展部分**
    
1.实现自定义加密解密算法
       目前仅支持加密/解密为相同的算法,暂不支持加密/解密使用不同的算法
       步骤一:  实现EncryptAlgorithm类,并且实现加密/解密/默认KEY规则
       步骤二:  将自定义的算法类注入到spring的容器中
       注:spring容器中仅支持存在一个EncryptAlgorithm加密类
       推荐使用: @Bean+@ConditionalOnMissingBean(EncryptAlgorithm.class)
       
2.实现自定义加密数据的处理
       由于各项目均有对返回值的统一封装,各种实现也不一致,所以支持对返回值以及需要加密的数据进行自定义
       步骤一: 实现ResultHandler类,并且实现获取加密数据/封装返回值对象的方法
       步骤二: 将自定义的类注入到spring容器中 
       注:spring容器中仅支持存在一个ResultHandler返回值处理类
       推荐使用:@Bean+@ConditionalOnMissingBean(ResultHandler.class)


       
       
        
    
