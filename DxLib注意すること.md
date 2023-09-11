# 裏画面への描画
```cpp
SetDrawScreen(DX_SCREEN_BACK);
while (true) {
    ClearDrawScreen();
    /* 描画処理 */
    ScreenFlip();
}
```
- こんな感じで裏画面に描画する。
- `ScreenFlip()`をするたびに`SetDrawArea()`で設定した描画可能範囲とカメラの設定がリセットされる。