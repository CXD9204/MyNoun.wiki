国内安装源安装:pip install -i https://pypi.tuna.tsinghua.edu.cn/simple PyQt5==版本号
***

有三种窗口
    QMainWin QWidget QDialog
>     使用场景:
>     QMainWin:可以包括菜单栏、工具栏、状态栏和标题栏，是最常见的窗口形式
>     QDialog: 是对话窗口的基类。没有菜单栏、工具栏和状态栏
>     QWidget: 不确定窗口的用途，就使用QWidget

    纯文本编辑器:
    QPlainTextEdit:
        setLineWrapMode(QPlainTextEdit.LineWrapMode) #换行模式
        selectAll()  全选
        copy 复制选中文本
        cut() 剪切选中文本
        paste() 粘贴文本
        clear() 清空
        redo() 重做
        undo() 撤销
        setPlainText(text_str) 设置普通文本内容
        insertPlainText(text_str) 插入普通文本
        appendPlainText(text_str) 追加普通文本
        appendHtml(html_str) 追加HTML字符串
        toPlainText() -> 转换成纯文本