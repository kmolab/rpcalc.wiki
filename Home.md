# Welcome to the rpcalc wiki!

目前這是一個 http://www.hpmuseum.org/hp11c.htm 計算機的指令版本, 預計讓使用者利用 Eric6 與 PyQt5 改寫為圖形介面程式:

1. 必須先了解 hp11c 計算器的基本操作方式

2. 必須了解原程式碼中的 parser 與物件導向架構

3. 必須了解如何建立可攜的 Python3, PyQt5 與 Eric6 Windows 10 64 位元程式環境

4. 必須了解如何利用 Eric6 與 Qt Designer 建立 hp11c 計算機的按鈕與顯示區

5. 必須了解如何利用 signal 與 slot 建立各按鈕間的運算邏輯

本專案適合作為計算機程式的進階專題題目.

與本專案有關的中階專題題目為利用 Python3,  Eric6 與 PyQt5 改寫 http://doc.qt.io/qt-5/qtwidgets-widgets-calculator-example.html 圖形介面計算機程式, 已經利用 Python3 與 PyQt5 建立的程式碼位於: https://github.com/baoboa/pyqt5/blob/master/examples/widgets/calculator.py, 專案協同者必須先逐步利用 Eric6 建立專案, 以 Qt Designer 建立圖形介面 .ui, 編譯成 .py 程式後配合對應的 Dialog 程式碼中置入的按鈕運算邏輯完成簡單的圖形介面視窗計算機程式.

# 計算機參考程式

http://thecodeinn.blogspot.tw/2013/07/tutorial-pyqt-calculator.html

採用 Python3 與 PyQt5 所編寫的 rpCalc (reverse polish notation calculator): http://rpcalc.bellz.org/

