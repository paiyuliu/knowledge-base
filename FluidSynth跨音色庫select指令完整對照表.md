# FluidSynth 跨音色庫 `select` 指令完整對照表

## 啟動指令與編號基準
```bash
fluidsynth -a wasapi -m winmidi -r 48000 -g 1.0 "GeneralUser GS v1.471.sf2" "Nylon_and_Steeel_Guitars-4U-v2.sf2" "SGM-V2.01.sf2"
```

### 指令語法格式
`select <頻道> <SoundFont編號> <Bank> <音色編號>`

* **頻道 (Channel)**：`0`～`15`（對應 MIDI Channel 1～16，範例皆以 `0` 為主；打擊樂器預設為 `9`）。
* **SoundFont 編號 (SFID)**：依啟動載入順序決定：
  * `1` = `GeneralUser GS v1.471.sf2`
  * `2` = `Nylon_and_Steeel_Guitars-4U-v2.sf2`
  * `3` = `SGM-V2.01.sf2`
* **Bank (音色庫分頁)**：`0` 為標準旋律樂器；`8`、`16` 為擴充變奏；`128` 為打擊樂器鼓組。
* **音色編號 (Preset)**：`0`～`127`（0 起始編號）。
* **常用內建查詢指令**：`fonts`（查看音色庫編號）、`inst 1` / `inst 2` / `inst 3`（列出該音色庫所有可用編號）。

---

## 1. SoundFont 2：專用吉他庫 (`Nylon_and_Steeel_Guitars-4U-v2.sf2`)
```text
select 0 2 0 24   # Acoustic Guitar (Nylon) 尼龍弦吉他（古典吉他）
select 0 2 0 25   # Acoustic Guitar (Steel) 鋼弦吉他（民謠吉他）
select 0 2 0 26   # Electric Guitar (Jazz) 爵士電吉他
select 0 2 0 27   # Electric Guitar (Clean) 清音電吉他
select 0 2 0 28   # Electric Guitar (Muted) 悶音電吉他
select 0 2 0 29   # Overdriven Guitar 過載電吉他（微破音）
select 0 2 0 30   # Distortion Guitar 失真電吉他（重破音）
select 0 2 0 31   # Guitar Harmonics 吉他泛音
```

---

## 2. Bank 0 全部 128 種標準旋律樂器
> **切換說明**：以下指令預設使用 **`1` (GeneralUser GS)**。若要改用 **`3` (SGM-V2.01)** 的同款樂器，只需將第二個數字 `1` 改為 `3`（例如 `select 0 3 0 0`）。

### 鋼琴類 (Piano | 0–7)
```text
select 0 1 0 0    # Acoustic Grand Piano 平台大鋼琴
select 0 1 0 1    # Bright Acoustic Piano 明亮型平台鋼琴
select 0 1 0 2    # Electric Grand Piano 電平台鋼琴
select 0 1 0 3    # Honky-tonk Piano 酒吧鋼琴
select 0 1 0 4    # Electric Piano 1 電鋼琴 1（溫暖 Rhodes 音色）
select 0 1 0 5    # Electric Piano 2 電鋼琴 2（清脆 DX7 音色）
select 0 1 0 6    # Harpsichord 大鍵琴
select 0 1 0 7    # Clavi 古鋼琴
```

### 色彩打擊樂器 (Chromatic Percussion | 8–15)
```text
select 0 1 0 8    # Celesta 鋼片琴
select 0 1 0 9    # Glockenspiel 鐵琴
select 0 1 0 10   # Music Box 音樂盒
select 0 1 0 11   # Vibraphone 顫音琴
select 0 1 0 12   # Marimba 馬林巴木琴
select 0 1 0 13   # Xylophone 木琴
select 0 1 0 14   # Tubular Bells 管鐘
select 0 1 0 15   # Dulcimer 揚琴
```

### 風琴類 (Organ | 16–23)
```text
select 0 1 0 16   # Drawbar Organ 音栓風琴
select 0 1 0 17   # Percussive Organ 敲擊風琴
select 0 1 0 18   # Rock Organ 搖滾風琴
select 0 1 0 19   # Church Organ 教堂管風琴
select 0 1 0 20   # Reed Organ 簧風琴
select 0 1 0 21   # Accordion 手風琴
select 0 1 0 22   # Harmonica 口琴
select 0 1 0 23   # Tango Accordion 探戈手風琴
```

### 吉他類 (Guitar | 24–31)
```text
select 0 1 0 24   # Acoustic Guitar (Nylon) 尼龍弦吉他
select 0 1 0 25   # Acoustic Guitar (Steel) 鋼弦吉他
select 0 1 0 26   # Electric Guitar (Jazz) 爵士電吉他
select 0 1 0 27   # Electric Guitar (Clean) 清音電吉他
select 0 1 0 28   # Electric Guitar (Muted) 悶音電吉他
select 0 1 0 29   # Overdriven Guitar 過載電吉他
select 0 1 0 30   # Distortion Guitar 失真電吉他
select 0 1 0 31   # Guitar Harmonics 吉他泛音
```

### 貝斯類 (Bass | 32–39)
```text
select 0 1 0 32   # Acoustic Bass 原音貝斯
select 0 1 0 33   # Electric Bass (Finger) 指彈電貝斯
select 0 1 0 34   # Electric Bass (Pick) 撥片電貝斯
select 0 1 0 35   # Fretless Bass 無琴格貝斯
select 0 1 0 36   # Slap Bass 1 拍弦貝斯 1
select 0 1 0 37   # Slap Bass 2 拍弦貝斯 2
select 0 1 0 38   # Synth Bass 1 合成貝斯 1
select 0 1 0 39   # Synth Bass 2 合成貝斯 2
```

### 獨奏弦樂類 (Strings | 40–47)
```text
select 0 1 0 40   # Violin 小提琴
select 0 1 0 41   # Viola 中提琴
select 0 1 0 42   # Cello 大提琴
select 0 1 0 43   # Contrabass 低音大提琴
select 0 1 0 44   # Tremolo Strings 震音弦樂
select 0 1 0 45   # Pizzicato Strings 撥奏弦樂
select 0 1 0 46   # Orchestral Harp 管弦樂豎琴
select 0 1 0 47   # Timpani 定音鼓
```

### 合奏弦樂與人聲 (Ensemble | 48–55)
```text
select 0 1 0 48   # String Ensemble 1 弦樂合奏 1
select 0 1 0 49   # String Ensemble 2 弦樂合奏 2
select 0 1 0 50   # Synth Strings 1 合成弦樂 1
select 0 1 0 51   # Synth Strings 2 合成弦樂 2
select 0 1 0 52   # Choir Aahs 人聲合唱「啊」
select 0 1 0 53   # Voice Oohs 人聲「嗚」
select 0 1 0 54   # Synth Voice 合成人聲
select 0 1 0 55   # Orchestra Hit 管弦樂齊奏重音
```

### 銅管樂器 (Brass | 56–63)
```text
select 0 1 0 56   # Trumpet 小號
select 0 1 0 57   # Trombone 長號
select 0 1 0 58   # Tuba 低音號
select 0 1 0 59   # Muted Trumpet 弱音器小號
select 0 1 0 60   # French Horn 法國號
select 0 1 0 61   # Brass Section 銅管合奏
select 0 1 0 62   # Synth Brass 1 合成銅管 1
select 0 1 0 63   # Synth Brass 2 合成銅管 2
```

### 簧管樂器 (Reed | 64–71)
```text
select 0 1 0 64   # Soprano Sax 高音薩克斯風
select 0 1 0 65   # Alto Sax 中音薩克斯風
select 0 1 0 66   # Tenor Sax 次中音薩克斯風
select 0 1 0 67   # Baritone Sax 上低音薩克斯風
select 0 1 0 68   # Oboe 雙簧管
select 0 1 0 69   # English Horn 英國管
select 0 1 0 70   # Bassoon 低音管
select 0 1 0 71   # Clarinet 單簧管（黑管）
```

### 吹管樂器 (Pipe | 72–79)
```text
select 0 1 0 72   # Piccolo 短笛
select 0 1 0 73   # Flute 長笛
select 0 1 0 74   # Recorder 直笛
select 0 1 0 75   # Pan Flute 排笛
select 0 1 0 76   # Blown Bottle 吹瓶聲
select 0 1 0 77   # Shakuhachi 日本尺八
select 0 1 0 78   # Whistle 口哨
select 0 1 0 79   # Ocarina 陶笛
```

### 合成主奏音色 (Synth Lead | 80–87)
```text
select 0 1 0 80   # Lead 1 (Square) 方波主奏
select 0 1 0 81   # Lead 2 (Sawtooth) 鋸齒波主奏
select 0 1 0 82   # Lead 3 (Calliope) 汽笛風琴主奏
select 0 1 0 83   # Lead 4 (Chiff) 吹氣感主奏
select 0 1 0 84   # Lead 5 (Charang) 類電吉他合成主奏
select 0 1 0 85   # Lead 6 (Voice) 人聲感合成主奏
select 0 1 0 86   # Lead 7 (Fifths) 五度音程主奏
select 0 1 0 87   # Lead 8 (Bass + Lead) 低音加主奏
```

### 合成鋪底音色 (Synth Pad | 88–95)
```text
select 0 1 0 88   # Pad 1 (New Age) 新世紀鋪底
select 0 1 0 89   # Pad 2 (Warm) 溫暖鋪底
select 0 1 0 90   # Pad 3 (Polysynth) 複音合成鋪底
select 0 1 0 91   # Pad 4 (Choir) 合唱感鋪底
select 0 1 0 92   # Pad 5 (Bowed) 拉弦感鋪底
select 0 1 0 93   # Pad 6 (Metallic) 金屬感鋪底
select 0 1 0 94   # Pad 7 (Halo) 光環鋪底
select 0 1 0 95   # Pad 8 (Sweep) 掃頻鋪底
```

### 合成音效 (Synth Effects | 96–103)
```text
select 0 1 0 96   # FX 1 (Rain) 雨聲特效
select 0 1 0 97   # FX 2 (Soundtrack) 電影配樂氛圍
select 0 1 0 98   # FX 3 (Crystal) 水晶叮噹音效
select 0 1 0 99   # FX 4 (Atmosphere) 大氣環境音
select 0 1 0 100  # FX 5 (Brightness) 明亮閃爍音效
select 0 1 0 101  # FX 6 (Goblins) 哥布林怪聲特效
select 0 1 0 102  # FX 7 (Echoes) 回音特效
select 0 1 0 103  # FX 8 (Sci-Fi) 科幻音效
```

### 民族樂器 (Ethnic | 104–111)
```text
select 0 1 0 104  # Sitar 印度西塔琴
select 0 1 0 105  # Banjo 斑鳩琴
select 0 1 0 106  # Shamisen 日本三味線
select 0 1 0 107  # Koto 日本箏
select 0 1 0 108  # Kalimba 非洲拇指琴
select 0 1 0 109  # Bagpipe 蘇格蘭風笛
select 0 1 0 110  # Fiddle 鄉村小提琴
select 0 1 0 111  # Shanai 印度嗩吶
```

### 節奏打擊樂器 (Percussive | 112–119)
```text
select 0 1 0 112  # Tinkle Bell 叮噹小鈴
select 0 1 0 113  # Agogo 阿哥哥雙鈴
select 0 1 0 114  # Steel Drums 加勒比海鋼鼓
select 0 1 0 115  # Woodblock 木魚
select 0 1 0 116  # Taiko Drum 日本太鼓
select 0 1 0 117  # Melodic Tom 有音高的筒鼓
select 0 1 0 118  # Synth Drum 電子合成鼓
select 0 1 0 119  # Reverse Cymbal 倒轉鈸聲
```

### 自然與生活音效 (Sound Effects | 120–127)
```text
select 0 1 0 120  # Guitar Fret Noise 吉他換把位摩擦聲
select 0 1 0 121  # Breath Noise 管樂器換氣聲
select 0 1 0 122  # Seashore 海浪聲
select 0 1 0 123  # Bird Tweet 鳥叫聲
select 0 1 0 124  # Telephone Ring 電話鈴聲
select 0 1 0 125  # Helicopter 直升機聲
select 0 1 0 126  # Applause 掌聲
select 0 1 0 127  # Gunshot 槍聲
```

---

## 3. Bank 128 鼓組清單 (固定指定給第 9 頻道 `select 9 ...`)
> **切換說明**：預設使用 **`1` (GeneralUser GS)**；若要改用 **`3` (SGM-V2.01)**，將第二個數字 `1` 改為 `3` 即可。

```text
select 9 1 128 0    # Standard Kit 標準爵士鼓組（最常用）
select 9 1 128 8    # Room Kit 空間感鼓組（鼓聲殘響較明顯）
select 9 1 128 16   # Power Kit 強力搖滾鼓組（大鼓與小鼓較厚重）
select 9 1 128 24   # Electronic Kit 電子鼓組
select 9 1 128 25   # TR-808 / Analog Kit 經典類比鼓機組
select 9 1 128 32   # Jazz Kit 爵士鼓組
select 9 1 128 40   # Brush Kit 鼓刷組（適合抒情、Bossa Nova）
select 9 1 128 48   # Orchestra Kit 交響樂打擊組（定音鼓、大鑼、交響大鼓）
select 9 1 128 56   # SFX Kit 特殊音效組
```

---

## 4. GS 擴充變奏音色 (Bank 8 / Bank 16 常用精華)
```text
select 0 1 8 4     # Detuned EP 1 合唱電鋼琴 1（音色更寬廣）
select 0 1 8 5     # Detuned EP 2 合唱電鋼琴 2
select 0 1 8 14    # Church Bell 教堂大鐘
select 0 1 8 16    # Detuned Organ 1 合唱音栓風琴
select 0 1 8 24    # Ukulele 烏克麗麗（夏威夷四弦琴）
select 0 1 8 25    # 12-String Guitar 12 弦民謠吉他
select 0 1 16 25   # Mandolin 曼陀林
select 0 1 8 28    # Funk Guitar 放克節奏電吉他
select 0 1 8 40    # Slow Violin 慢起音小提琴
select 0 1 8 48    # Orchestra 管弦樂合奏
select 0 1 8 61    # Brass 2 銅管合奏 2
select 0 1 8 80    # Sine Wave 正弦波主奏（純淨電子音）
```
