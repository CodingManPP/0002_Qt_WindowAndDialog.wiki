  【_009_dialog5】进度信息对话框
    /**
     * 参数1：设置对话框的标签内容
     * 参数2：取消按钮显示的文本
     * 参数3：最小值
     * 参数4：最大值
     * 参数5：父窗口
     */
    QProgressDialog dialog(tr("文件复制进度"),tr("取消"),0,50000,this);
    dialog.setWindowTitle(tr("进度对话框"));         //设置窗口标题
    dialog.setWindowModality(Qt::WindowModal);      //将对话框设置为模态
    dialog.show();
    for (int i=0; i<5000000; i++){                     //演示复制进度
        dialog.setValue(i);                         //设置进度条的当前值
        QCoreApplication::processEvents();          //避免界面冻结
        if (dialog.wasCanceled()){                  //按下取消按钮则中断
            break;
        }
    }

    dialog.setValue(5000000); //设置此值才可以显示满100%，for循环中少加了一个数
    qDebug()<<tr("复制结束！");