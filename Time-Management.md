## 一、目標
* 建立即時時間顯示UI,並在遊戲結束後顯示本次成績且比較過往的最佳成績。

[<img width="1396" alt="截圖 2022-03-29 下午4 02 17" src="https://user-images.githubusercontent.com/101797857/160563363-d0f051dd-06df-4a1c-9274-cbfc2610b4ab.png">](https://youtu.be/PQVKNSS6aYI)

## 二、內容
1. 建立一個C#檔案（Laptimemange），進行遊戲時間管理與畫面呈現。
* 建立分、秒、毫秒計時器
* 建立分、秒、毫秒顯示用遊戲物件
* 在update()中顯示時間
* 在update()最後將其時間值各自儲存到FinalTime檔案中，使遊戲結束後能讀取其值

2. 建立scene中的UI，並將其指派進Laptimemange中的GameObject。

image

3. 在CarEnity中新增抵達終點所需內容
* 建立 條件：如果本次遊戲時間小於紀錄時間則...
* 內容：
