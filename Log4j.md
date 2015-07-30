# Log4j

**Log4j**是一个强大的用于记录日志信息的库，相比`System.out.println()`方式的输出日志信息，Log4j有若干明显的好处：

+ 逻辑清楚：日志信息不会和正常的`println()`代码混淆。而且可以根据严重程度分为INFO, WARNING和ERROR；

+ 信息丰富：使用Log4j记录日志信息，可以同时自动记录下信息来自的类、发生时间等重要信息；

+ 便于配置：通过配置文件，可以统一配置日志信息的格式，日志信息的输出目的地（控制台或文件）等。

# 安装

Log4j需要的jar包在Apache网站上下载：http://logging.apache.org/log4j/1.2/download.html

# 使用

<pre><code>
import org.apache.log4j.Logger;  
  
public class HelloLog4j {  
  
    private static Logger logger = Logger.getLogger(HelloLog4j.class);  
  
    public static void main(String[] args) {  

        logger.debug("This is debug message."); 
        logger.info("This is info message.");
        logger.error("This is error message."); 
    }  
}  
</code></pre>