Welcome to the MazeArena-Console wiki!

## Maze Arena Console

Maze Arena 是由迷宮與數台迷宮車組成的場景，迷宮車透過超音波感測器感知迷宮牆的分布，擁有 WiFi 通訊能力，且車頂帶有一個 RGB LED 燈供伺服器判別迷宮車在迷宮中的位置。MazeArena Console 即為 Maze Arena 的伺服端，提供迷宮車位置辨識、迷宮車之間傳遞訊息、遊戲的功能。透過 MazeArena Console 可以控制遊戲的進程，並配合位置辨識的功能進行遊戲事件的演算，再以 WiFi 通訊傳遞訊息給場中的迷宮車，迷宮車也可以透過訊息主動向伺服端請求自己的位置。

## 程式架構

![](https://i.imgur.com/MzQvBez.png)

分為三個部分：
* 辨識：從影像中辨別迷宮車所在的座標
* 遊戲：利用辨別出來的座標進行遊戲事件的判定，以及管理玩家與處理玩家請求
* 通訊：負責與迷宮車與遊戲之間的傳遞訊息