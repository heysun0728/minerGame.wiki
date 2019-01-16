## 區塊鏈遊戲:第一版:踩地雷

## 遊戲規則:
玩家總共2人，由先進場的玩家先在5X5的格子裡放3顆炸彈，後進場的玩家試著標示出炸彈，並把沒有炸彈的地方全部踩完，就算是遊戲成功。

## 功能設計:

1. 選擇獎金的大小:1、5、10、20eth
1. 開始遊戲(自動分配房間)
    1. 第一個玩家放完炸彈
    1. 倒數計時180秒
        1. 第二個玩家進入
            1. 開始遊戲
            1. 第二個玩家去踩地雷
            1. 結果出來後顯示遊戲勝利/失敗
            1. 分發獎金
1. 將玩家對戰結果顯示在旁邊的布告欄

## 頁面設計:
1.	風格偏藍黑色
2.	玩家不必創建腳色，直接metamask登陸
3.	中間偏上有個大圖片(有關踩地雷)
4.	中間有個開始遊戲
5.	最右上可以選擇英語或簡體中文

`<p data-height="265" data-theme-id="0" data-slug-hash="vvKBwr" data-default-tab="css,result" data-user="imfeng" data-pen-title="bombgame" style="height: 265px; box-sizing: border-box; display: flex; align-items: center; justify-content: center; border: 2px solid black; margin: 1em 0; padding: 1em;" class="codepen"><span>See the Pen <a href="https://codepen.io/imfeng/pen/vvKBwr/">bombgame</a> by imfeng (<a href="https://codepen.io/imfeng">@imfeng</a>) on <a href="https://codepen.io">CodePen</a>.</span></p>
<script async src="https://static.codepen.io/assets/embed/ei.js"></script>`