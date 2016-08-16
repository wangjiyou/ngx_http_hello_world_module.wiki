Welcome to the ngx_http_hello_world_module wiki!
1、在src/http/modules/下创建ngx_http_hello_world_module路径。把config和源文件放到此路径下。
2、在nginx.conf文件中添加
        location /hello_world {
            hello_world Poechant;
        }

3、生成make文件 
./configure  --add-module=/Path/ngx_http_hello_world_module

4、make && make install

5、curl http://localhost/hello_world