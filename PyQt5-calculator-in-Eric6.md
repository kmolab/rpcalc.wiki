利用 http://doc.qt.io/qt-5/qtwidgets-widgets-calculator-example.html 與 https://github.com/baoboa/pyqt5/blob/master/examples/widgets/calculator.py 中的資料, 以 Eric 6 IDE 建立一個視窗 calculator.

啟用 python2017fall_36 可攜系統

以 SciTE 開啟 launchLeo.py 並執行, 啟動 Leo Editor

利用可攜系統的 Dos command 區, 以 eric6 啟動 Eric IDE 環境

以 Eric6 中的 Project 下拉式功能表, 使用 New 建立新專案, 名稱為 calculator, 使專案位於 y:\tmp\calculator 目錄, 當系統詢問是否 add existing codes 回答 no, 表示要重新建立所有的檔案

點擊 Left Side Bar 中的 Forms tab, 利用滑鼠右鍵, 以 New form 建立 Dialog 表單, 檔案設為 button.ui 且位於 gui 目錄中

完成 button.ui 設計後, 在 Eric6 中的 Forms tab 中的 button.ui 以滑鼠右鍵 compile form, 產生 Ui_button.py

同樣對 button.ui 以滑鼠右鍵 Generate Dialog Code, 並將新建的 Class name 訂為 Button

此時 button.ui, Ui_button.py 與 button.py 均位於 gui 子目錄中, 接著在 gui 目錄外, 建立一個執行專案的主要程式檔案 calculator.py, 內容為

<pre>
if __name__ == "__main__":
    import sys
    from PyQt5.QtWidgets import QApplication
    
    from gui.button import Button
    
    app = QApplication(sys.argv)
    
    main = Button()
    main.show()
    
    sys.exit(app.exec_())
</pre>

表示若執行時 __name__ 為 "__main__" 時可以執行, 也可作為其他主程式的子模組, 其中再導入 PyQt5.QtWidgets 中的 QApplication 以及位於 gui 目錄中 button.py 中的 Button 物件, 並利用此物件產生 main 案例後, 利用此 Dialog 物件的 show() 方法顯示 button.ui 中所設計的按鈕畫面.

基本計算機運算邏輯除了 signal/slot 自行編寫外, 其餘物件取自 https://github.com/baoboa/pyqt5/blob/master/examples/widgets/calculator.py, 目前計算機可以進行數字的 + - * 與 /, 以及 =, 其他按鍵功能則尚未處理.

使用 mde1a1 主機下的 python2017fall_36 可攜系統, 必須注意 Git 採用最新版本, 即便使用者設定 y:\home\.gitconfig 後, 在 git push 時, git 會要求在另一視窗中以帳號密碼登入, 之後此一認證會永久存在 控制台 -> 使用者帳號與家庭安全 -> 認證管理員 -> 一般認證, 若需要改變git push 的帳號時, 必須刪除此一般認證後才能夠以新帳號密碼登入 git.