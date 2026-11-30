# 🚀 太空生存戰 (Space Survival Game)

一款使用 **Python 與 Pygame** 開發的 2D 太空射擊遊戲。玩家需要操控太空船躲避隕石、發射子彈擊破敵人，並收集道具提升生存能力，挑戰更高分數！

## 🎮 遊戲介紹

在遊戲中，玩家將駕駛太空船在宇宙中生存，透過移動與射擊來摧毀不斷出現的隕石。

玩家必須注意太空船的生命值，避免與隕石碰撞，同時收集隨機掉落的強化道具，盡可能獲得更高的分數。

## ✨ 遊戲特色

- **太空船操控：** 支援左右移動，自由閃避隕石。
- **射擊系統：** 發射子彈摧毀隕石。
- **隕石系統：** 隕石隨機生成，具有不同的移動速度與旋轉效果。
- **碰撞判定：** 使用 Pygame Sprite Collision 偵測物件碰撞。
- **生命值系統：** 太空船受到撞擊時會減少生命值。
- **生命次數：** 玩家初始擁有 3 條生命。
- **道具系統：** 隨機掉落護盾與武器強化道具。
- **動畫效果：** 擁有隕石爆炸及太空船爆炸動畫。
- **音效系統：** 包含背景音樂、射擊、爆炸及道具音效。
- **分數系統：** 擊破隕石即可累積分數。

## 🕹️ 操作方式

| 按鍵 | 功能 |
|---|---|
| ← / → | 向左 / 向右移動 |
| A / D | 向左 / 向右移動 |
| Space | 發射子彈 |
| 任意按鍵 | 開始遊戲 |

## 🎁 道具介紹

| 道具 | 功能 |
|---|---|
| Shield（護盾） | 恢復 20 點生命值，最高 100 點 |
| Gun（武器強化） | 強化武器，從單發射擊提升為雙發射擊 |

武器強化效果會隨時間逐漸下降。

## 🛠️ 使用技術

- Python
- Pygame
- Object-Oriented Programming (OOP)
- Sprite Animation
- Collision Detection
- Random Generation
- Sound & Music Management

## 📦 安裝與執行

### 1. Clone 專案

```bash
git clone https://github.com/你的GitHub帳號/python_game.git
```

### 2. 進入專案資料夾

```bash
cd python_game
```

### 3. 安裝套件

```bash
pip install pygame
```

### 4. 執行遊戲

```bash
python main.py
```

## 📁 專案結構

```text
python_game/
│
├── main.py                 # 遊戲主要程式
├── main.exe                # Windows 執行檔
├── player.ico              # 遊戲圖示
├── font.ttf                # 遊戲字型
│
├── img/                    # 遊戲圖片素材
│   ├── background.png      # 背景圖片
│   ├── player.png          # 玩家太空船
│   ├── bullet.png          # 子彈
│   ├── rock0~rock6.png     # 隕石圖片
│   ├── shield.png           # 護盾道具
│   ├── gun.png              # 武器強化道具
│   └── expl*.png            # 爆炸動畫
│
├── sound/                  # 遊戲音效與音樂
│   ├── background.ogg      # 背景音樂
│   ├── shoot.wav           # 射擊音效
│   ├── expl*.wav           # 爆炸音效
│   └── rumble.ogg          # 生命損失音效
│
└── output/
    └── main.exe            # 輸出執行檔
```

## 🎯 遊戲目標

盡可能躲避隕石並擊破敵人，善用強化道具維持生命，挑戰自己的最高分數！

---

**Developed with Python & Pygame.**
