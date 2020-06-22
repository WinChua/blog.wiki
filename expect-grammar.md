## 命令行交互
* 获取命令行参数信息:
```bash
puts $argc // 输出命令行参数个数, 不包含程序文件名称
puts [lrange $argv 0 $argc] // 获取所有的参数值
for ip [lrange $argv 0 $argc] {
   puts ${ip}
}
```
* 循环
```bash
for number { 1 2 3 4 5 } {
   puts ${number}
}

for {set i 0} {$i<4} {incr i} {
        puts "$i"
}
```
* 判断
```bash
if { "$test" == "apple" } {
        puts "$test"
} else  {
        puts "not apple"
}
```