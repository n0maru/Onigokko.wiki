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

## `SetCameraPositionAndTarget_UpVecY`関数
- `SetCameraPositionAndTarget_UpVecY`関数はY軸を上方向としている。
- そのため、カメラの視線ベクトルがY軸に平行になると正しく描画されない