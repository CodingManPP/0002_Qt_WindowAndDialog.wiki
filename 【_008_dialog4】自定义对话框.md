# 【_008_dialog4】自定义对话框
实现了了自定义对话框与主界面交互逻辑，运行实例看代码。
## mywidget.cpp 代码
`void MyWidget::on_pushButton_clicked()
{
    //先关闭主界面，其实它是隐藏了，并没有真正的退出。然后新建MyDialog对象
    close();
    MyDialog dlg;
    //如果按下了“进入主窗口按钮”，则再次显示主界面
    //否则：因为现在没有显示的界面了，所以程序退出
    if (dlg.exec() == QDialog::Accepted){
        show();
    }
}`

## mydialog.cpp
`void MyDialog::on_pushButton_clicked()
{
   //accept是QDialog的一个槽
    accept();
}`

## main.cpp
`int main(int argc, char *argv[])
{
    QApplication a(argc, argv);
    MyWidget w;
    MyDialog dialog;                         //新建QDialog类
    if (dialog.exec() == QDialog::Accepted){ //判断dialog执行的结果
        w.show();                            //如果是按下“进入主界面的按钮”，则显示主界面
        return a.exec();                     //程序正常执行
    }else{
        return 0;                            //否则：程序退出
    }

}`
## 不要忘记添加头文件！！！
