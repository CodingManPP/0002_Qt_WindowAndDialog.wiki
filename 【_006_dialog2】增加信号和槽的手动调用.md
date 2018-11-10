# 使用connect函数
  【手动关联：信号-->槽】
   将按钮的单击信号clicked与新建的槽进行关联。
  clicked信号在QPushButton类中定义connect()在QObject类中定义，因为MyWidget类继承自QObject，所以可以直接使用该函数
   * 参数1：发射信号的对象
   * 参数2：发射的信号
   * 参数3：接收信号的对象
   * 参数4：要执行的槽

___MyWidget::MyWidget(QWidget *parent) :___
    ___QWidget(parent),___
    ___ui(new Ui::MyWidget)___
___{___
    ___ui->setupUi(this);___
    ___connect(ui->showChildButton,&QPushButton::clicked,this,&MyWidget::showChildDialog);___
___}___

# 声明槽,此处自定义了一个槽，一般使用slots关键字修饰

public slots:
    void showChildDialog();
};