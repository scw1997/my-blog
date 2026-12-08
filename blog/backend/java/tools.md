# 常用工具类


## jwt的生成和解析


:::code-group

```java [java工具类]
package com.scw.scrowlifebackend.entity;

import io.jsonwebtoken.*;
import io.jsonwebtoken.io.Encoders;
import io.jsonwebtoken.security.Keys;
import lombok.extern.slf4j.Slf4j;

import javax.crypto.SecretKey;
import java.nio.charset.StandardCharsets;
import java.util.Date;
import java.util.Map;

/**
 * JWT 工具类
 * 采用静态工厂模式设计，私有化构造器防止实例化和继承
 */
@Slf4j
public final class Jwt {

    // 生产环境建议从配置文件或环境变量中读取复杂密钥，严禁硬编码弱密码
    private static final String SECRET = Encoders.BASE64.encode(Keys.secretKeyFor(SignatureAlgorithm.HS256).getEncoded());

    // 过期时间：24 小时（单位毫秒）
    public static final long EXPIRE_MILLIS = 1000L * 60 * 60 * 24;

    // 静态字段初始化，无需 init() 方法
    private static final SecretKey KEY =
            Keys.hmacShaKeyFor(SECRET.getBytes(StandardCharsets.UTF_8));

    private void JwtUtil() {
        // 防止实例化
        throw new UnsupportedOperationException("Utility class cannot be instantiated");
    }

    /** 生成 token */
    public static String generateToken(String subject, Map<String, Object> claims) {
        long now = System.currentTimeMillis();
        return Jwts.builder()
                .subject(subject) //主题
                .claims(claims) //自定义载荷数据
                .issuedAt(new Date(now)) //签发时间
                .expiration(new Date(now + EXPIRE_MILLIS)) //过期时间
                .signWith(KEY) //签名算法
                .compact(); //生成 token
    }

    /** 校验 token（合法返回 true，过期/篡改/格式错误返回 false） */
    public static boolean validateToken(String token) {
        try {
            parse(token);
            return true;
        } catch (Exception e) {
            return false;
        }
    }

    /** 获取 subject */
    public static String getSubject(String token) {
        return parse(token).getSubject();
    }

    /** 获取全部 claims */
    public static Claims getClaims(String token) {
        return parse(token);
    }

    /** 获取单个 claim，例如 getClaim(token, "role", String.class) */
    public static <T> T getClaim(String token, String name, Class<T> type) {
        return parse(token).get(name, type);
    }

    /** 解析并验签，涉及到解析token，如果token错误或已过期则抛出自定义异常 */
    private static Claims parse(String token) {
        try {
            return Jwts.parser()
                    .verifyWith(KEY)
                    .build()
                    .parseSignedClaims(token)
                    .getPayload();
        } catch (Exception e) {
            throw new MyException(401, "Token错误或已过期");
        }
    }
}
```
```xml [添加依赖]
<!--pom.xml-->
<!-- JWT API -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.6</version>
</dependency>
<!-- JWT 运行时实现 -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-impl</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
<!-- JSON 序列化支持 -->
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-jackson</artifactId>
    <version>0.12.6</version>
    <scope>runtime</scope>
</dependency>
```
:::

## 跨域解决

:::code-group
```java  [方案1（推荐）]
//集成 Spring Security的官方推荐方案

package com.scw.scrowlifebackend.bean;

import org.springframework.boot.web.servlet.FilterRegistrationBean;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.Ordered;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;

import java.util.List;

// 跨域过滤器设置
// 自动生效
@Configuration
public class CorsFilterConfig {

    @Bean
    public FilterRegistrationBean<CorsFilter> corsFilter() {
        CorsConfiguration config = new CorsConfiguration();
        config.setAllowedOriginPatterns(List.of( "http://localhost:*"));
        config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE", "OPTIONS"));
        config.setAllowedHeaders(List.of("*"));
        config.setAllowCredentials(true);
        config.setMaxAge(3600L);

        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
        source.registerCorsConfiguration("/**", config);

        FilterRegistrationBean<CorsFilter> bean = new FilterRegistrationBean<>(new CorsFilter(source));
        // 🔑 设置最高优先级，确保在 JWT/Security 过滤器之前执行
        bean.setOrder(Ordered.HIGHEST_PRECEDENCE);
        return bean;
    }
}

```
```java [方案二]
// WebMvcConfigurer 全局配置（MVC 层）

//注意：它的执行时机在 DispatcherServlet 内部。如果请求在进入 MVC 之前就被其他组件（如 Spring Security 的过滤器链）拦截并直接返回了响应（例如 401 未认证），那么这次响应的 CORS 头根本不会被添加，浏览器依然会报跨域错误。

// 适用场景：未集成 Spring Security 的纯 MVC 应用，需要统一配置全局跨域策略。

@Configuration
public class GlobalCorsConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**") // 对所有路径生效
                .allowedOriginPatterns("*") // 允许所有源（动态回写，兼容凭证）
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true)
                .maxAge(3600);
    }
}
```
:::
## 接口统一拦截校验

:::code-group
```java [实现WebMvcConfigurer接口]
package com.scw.codeyellservice.bean;

import lombok.RequiredArgsConstructor;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;


@Configuration
@RequiredArgsConstructor
public class WebConfig implements WebMvcConfigurer {
    //注册拦截器
    private final MyInterceptor myInterceptor;


    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(myInterceptor).addPathPatterns("/**").excludePathPatterns(
                "/web/v1/auth/**","/error"
        );
    }
}

```
```java [拦截器实现类]
package com.scw.codeyellservice.bean;

import com.scw.codeyellservice.mojo.Jwt;
import com.scw.codeyellservice.mojo.Response;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Component;
import org.springframework.web.servlet.HandlerInterceptor;
import tools.jackson.databind.ObjectMapper;


@Slf4j
@Component
public class MyInterceptor implements HandlerInterceptor {
    /**
     * 在请求处理之前进行调用（Controller方法调用之前）
     * 返回值表示是否继续处理请求
     * true：继续处理请求
     * false：中断请求处理
     */
    @Override
    public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) throws Exception {
        //对指定请求进行token校验，否则返回401状态码
        String reqUrl = request.getRequestURI();
        String token = request.getHeader("authorization");
        String formatToken = token.replace(" ", "");
        if(token == null|| token.isEmpty() || !Jwt.validateToken(formatToken)) {
            response.setStatus(HttpServletResponse.SC_OK);
            //对象转json
            response.getWriter().write(new ObjectMapper().writeValueAsString(Response.error(401, "Token is invalid or missing")));

            return false;
        }
        return  true;

    }

    /**
     * 在请求处理之后进行调用，但是在视图被渲染之前（Controller方法调用之后）
     */
    @Override
    public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler, org.springframework.web.servlet.ModelAndView modelAndView) throws Exception {
        // TODO Auto-generated method stub
    }



    //视图渲染完毕后执行，最后执行（前后端分离项目则忽略此方法）
    @Override
    public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) throws Exception {
        // TODO Auto-generated method stub
    }





}

```

:::

## 全局异常捕获

:::code-group

```java [全局异常捕获类]
package com.scw.scrowlifebackend.bean;


import com.scw.scrowlifebackend.mojo.MyException;
import com.scw.scrowlifebackend.mojo.Response;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestControllerAdvice;
import java.util.Optional;
import java.util.stream.Collectors;


@RestControllerAdvice
@Slf4j
public class GlobalExceptionHandler {

    // 处理 @Valid接口字段参数校验失败,通常默认情况下自动返回400
    @ExceptionHandler(MethodArgumentNotValidException.class)
    //这里覆盖设置依然返回200状态码
    @ResponseStatus(HttpStatus.OK)
    public Response handleValidation(
            MethodArgumentNotValidException ex) {
        String errors = ex.getBindingResult()
                .getFieldErrors()
                .stream()
                .map(e ->
                        e.getField() + " " +
                                e.getDefaultMessage() // 校验消息
                )
                //map后通过collect将stream转换成集合后再通过join连接成字符串
                .collect(Collectors.joining(", "));

        log.warn("参数校验失败: {}", errors);
        //设置报错时返回数据格式
        return Response.error(errors.toString());
    }

    // service层逻辑判断后自主抛出的异常
    @ExceptionHandler(MyException.class)
    public Response handleMyException(MyException e) {
        log.error("service层抛出异常", e);  // 完整日志进服务端
        return  Response.error(e.getCode(),e.getMessage());
    }


    // 兜底：未预期异常 → 500，不暴露堆栈
    @ExceptionHandler(Exception.class)
    public Response handleUnknown(Exception e) {
        log.error("未预期异常", e);  // 完整日志进服务端
        return  Response.error(500,e.getMessage());
    }



}
```
```java [@Valid校验实体类]
package com.scw.codeyellservice.mojo;

import jakarta.validation.constraints.*;
import lombok.AllArgsConstructor;
import lombok.Data;


@Data
@AllArgsConstructor
public class User {
    //@NotBlank只能用在字符串类型上，校验字段值不为 null 且 trim() 后长度 > 0
    @NotBlank(message = "用户名不能为空")
    @Size(min = 3, max = 20, message = "用户名长度3-20")
    private String username;

    //@NotNull用于任意类型，校验字段值不为 null
    @NotNull(message = "年龄必填")
    @Min(value = 18, message = "必须成年")
    private Integer age;

    @Email(message = "邮箱格式错误")
    private String email;

    //@NotEmpty用于字符串，集合，数组，Map,校验字段值不为 null 且长度 > 0
    @NotEmpty(message = "角色不能为空")
    private List<String> roles;
}
```
```java [service手动抛出异常实体类]
package com.scw.scrowlifebackend.mojo;

import lombok.Data;
import lombok.RequiredArgsConstructor;

@Data
@RequiredArgsConstructor
public class MyException extends RuntimeException {
    private final Integer code;      // 业务码
    private final String message;
}

```
```java [controller层]

//在Controller中添加@Valid进行校验，校验失败自动返回 400（可通过定义全局异常捕获类GlobalExceptionHandler来统一响应格式）
 public Response register(@RequestBody @Valid User user ) {
    //走到这里说明@Valid校验通过
    log.info("校验通过");
}
```
```xml [所需依赖]
<!--pom.xml-->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-validation</artifactId>
</dependency>
```


:::
