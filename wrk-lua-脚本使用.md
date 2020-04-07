## lua 语法简介:
* 基本数据类型包括了8种:
  * boolean
  * string
  * number
  * nil
  * table
  * function
  * thread
  * userdata

* 环境:
有一个全局环境 _ENV
```lua
> a = 42
> _ENV.a
42
```

* 循环
```lua
> start, end, step = 0, 10, 1
> for i = start, end, step do print(i); end;
> i = 0
> while i < 10; do print(i); i = i + 1; end
> repeat i = i - 1; print(i) ; until i <= 0 
```

* 分支
```lua
if i > 10 then print(i) elseif i > 5 then print(5) else print(i) end
```

* 函数定义
```lua
function fib(n)
  prev, now = 0, 1
  i = 0
  while i < n do prev, now = now, prev + now; i = i + 1; end
  return prev
end
```
