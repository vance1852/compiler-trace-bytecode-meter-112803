# 演练字节码的成本契约、验证与预算接续

这里保存用于办公室和课堂联调的虚构数据。samples/lesson.txt 是源文本，samples/records.json 是配套输入，样本编号和所有动作均为模拟。

## 资料契约

指令按 pc 跳转，call 带实参个数和返回位置，dec 修改顶端计数，jump_if_pos 查看顶端而不消费，return 结束当前调用并交还栈顶值。emit 将产生唯一的模拟提示。handler 的区间左闭右开，受保护地址出现异常时只带一个错误值入处理器。costs 是整数时间配额。

## 读取资料

使用 Python 3.11 或更新版本，程序只使用标准库。在根目录运行 `python3 -m unittest -v` 检查交接工具和样本。运行 `python3 source_bundle.py` 可查看源行数与输入项，增加 --source 可原样查看源文本。第一个可选位置参数接受另一份具有同样结构的目录。bundle.json 记录源文本和数据文件的 SHA-256。
