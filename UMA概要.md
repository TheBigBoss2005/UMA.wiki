# 超概要
大量にある写真の中から、いい写真だなと思ったものを投票するツール

# ユースケース
![usecase](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-BE6E7.png)

# 画面遷移
* **誰が** **どの写真を** 投票したかの管理は行わない。ただし、**誰が** **のべ何回** 投票したかは集計しておく(投票のモチベーション維持のため)
* 投票者自身が **誰が** かはトップ画面で選ばせるのみに留める
  * アプリではユーザ認証を行わない(必要に応じてBASIC認証で対処)

![display_flow](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-C85E9.png)

# 各画面設計
## あなたは誰？画面
![display_1](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-A034D.png)

## 写真を選ぶ画面
![display_2](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-57737.png)

## 管理画面
![display_3](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-E3419.png)

## 写真確定画面
![display_4](https://cacoo.com/diagrams/JP56sij8qLQGVkeN-D6326.png)