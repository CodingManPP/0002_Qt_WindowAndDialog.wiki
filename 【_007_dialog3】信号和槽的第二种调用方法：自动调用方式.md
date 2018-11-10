#_007_dialog3 信号和槽的第二种调用方法：自动调用方式
## mywidget.h
` 使用信号和槽的方法2：通过修改槽的名称
public slots:
    void on_showChildButton_clicked();
};`
## mywidget.cpp
 使用信号和槽的方法2：通过修改槽的名称

void MyWidget::on_showChildButton_clicked()
{
    QDialog *dialog = new QDialog(this);
    dialog->show();
}`