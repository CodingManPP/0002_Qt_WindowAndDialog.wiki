# 【类前置声明】
![](https://github.com/CodingManPP/0002_Qt_WindowAndDialog/blob/master/_009_dialog5/%E7%B1%BB%E5%89%8D%E7%BD%AE%E5%A3%B0%E6%98%8E.png)
# 【效果显示】
![](https://github.com/CodingManPP/0002_Qt_WindowAndDialog/blob/master/_009_dialog5/%E9%94%99%E8%AF%AF%E4%BF%A1%E6%81%AF%E5%AF%B9%E8%AF%9D%E6%A1%86.png)
# 【mywidget.cpp】

```
#include <QErrorMessage>

MyWidget::MyWidget(QWidget *parent) :
    QWidget(parent),
    ui(new Ui::MyWidget)
{
    ui->setupUi(this);
    //声明变量QErrorMessage
    errordlg = new QErrorMessage(this);
}
......
void MyWidget::on_pushButton_7_clicked()
{
    errordlg->setWindowTitle(tr("错误信息对话框"));
    /*以非模态形式显示*/
    errordlg->showMessage(tr("这里是出错信息！"));
}
```