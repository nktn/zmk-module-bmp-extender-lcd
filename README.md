# zmk-module-bmp-extender-lcd

**English summary**: A [west](https://docs.zephyrproject.org/latest/develop/west/index.html)
module for ZMK that drives a Sharp LS011B7DH03 memory LCD (160x68) from the
extra IO port of a BMP Boost through the Sharp LCD BMP Boost Ext board. It
provides (a) `sharp,ls0xx-swvcom`, a
display driver derived from Zephyr's `ls0xx` with software VCOM toggling (for
wirings without an `EXTCOMIN` line), 90/270 rotation, row-level dirty-diff SPI
sending, a periodic self-healing resend and an optional black-fill init, and
(b) two build snippets, `bmp-extender-lcd` and `bmp-extender-lcd-vertical`.
Add the module to `west.yml`, add the snippets to `build.yaml` in that order,
and the display works. Apache-2.0.

BMP Boost (nRF52840) の ZMK キーボードに、Sharp のメモリ液晶 LS011B7DH03
(160x68) を付けるための west モジュールです。`west.yml` に 1 件、
`build.yaml` にスニペット名を足せば液晶が使えます。

- 横表示 (160x68) と縦表示 (68x160) に対応
- `EXTCOMIN` 線が要らない (VCOM 反転をソフトウェアで行う)
- 変化した行だけを送るので、静止表示中はほとんど電力を使わない (縦表示のとき)
- スリープ前に液晶の電源を落とす

## 必要なもの

| 種類 | 内容 |
|---|---|
| マイコン | BMP Boost (nRF52840) |
| 液晶 | Sharp LS011B7DH03 (160x68、反射型 MIP) |
| 液晶を載せる基板 | Sharp LCD BMP Boost Ext (`sharp_lcd_bmp_boost_ext`) |
| ZMK | main 系 (Zephyr 4.1 / LVGL 9)。v0.3 系 (Zephyr 3.5) では試していない |
| Python 3 と [Pillow](https://python-pillow.github.io/) | アニメーションの画像を変換するときだけ使う (`pip install pillow`) |

Sharp LCD BMP Boost Ext は、BMP Boost の追加 IO ポートにコンスルーで載せる
基板です。液晶の FPC を裏面のコネクタに挿すだけで繋がります。

実機で確認しているのは、次の組み合わせだけです。

- ZMK は [cormoran/zmk](https://github.com/cormoran/zmk) の
  `main+custom-studio-protocol` ブランチ。本家 ZMK の `main` と同じ
  Zephyr 4.1 と LVGL 9 を使うフォークです。本家の `main` そのものでは
  試していません。
- 電源は単 4 電池 (VDD 約 2.4V)。

## 配線

基板を載せると、液晶は BMP Boost の次のピンに繋がります。ピンは
スニペットの中で固定しています。

| 用途 | BMP Boost のピン | 備考 |
|---|---|---|
| SCLK | P0.17 | SPIM1 |
| SDIO | P0.21 | 液晶へは書き込みのみ (MISO は使わない) |
| CS | P0.31 | アクティブ High |
| 電源 | P0.24 | GPIO から給電 (`EXT_POWER` ノード) |

SPIM1 を液晶専用に使うので、基板直結のトラックボール (spi0) とは同時に
使えます。

## 使い方

### 1. `config/west.yml` にモジュールを足す

```yaml
manifest:
  remotes:
    - name: nktn
      url-base: https://github.com/nktn
  projects:
    - name: zmk-module-bmp-extender-lcd
      remote: nktn
      revision: <コミットの SHA>
```

`revision` はブランチ名ではなく、コミットの SHA を書いてください。あとから
同じファームをもう一度ビルドでき、中身が差し替わっても気づけます。

### 2. `build.yaml` の `snippet` にスニペットを足す

縦表示 (68x160) にする場合:

```yaml
include:
  - board: bmp_boost
    shield: <あなたのシールド>
    snippet: "bmp-extender-lcd bmp-extender-lcd-vertical"
```

横表示 (160x68) にする場合は `bmp-extender-lcd` だけにします。

**並び順は必ず `bmp-extender-lcd` → `bmp-extender-lcd-vertical` にして
ください。** ほかのスニペット (トラックボールなど) は前後どちらでも構い
ませんが、液晶の画面を設定する自分のスニペットがあるなら、この 2 つの
後ろに置きます。順番を逆にするとビルドエラーで止まります
(「うまくいかないとき」を参照)。

### 3. 画面に出す内容を決める

このモジュールが受け持つのは「液晶が映る」ところまでです。何を表示するかは
キーボード側で決めます。

- **何もしない場合**: ZMK 標準のステータス画面が出ます。標準の画面は
  横長のパネル向けなので、まず横表示で試すのが簡単です。
- **自分の画面を出す場合**: キーボード側で
  `CONFIG_ZMK_DISPLAY_STATUS_SCREEN_CUSTOM=y` にして
  `zmk_display_status_screen()` を実装します。

自分の画面を作るときは、次の 2 点に注意してください。

- **縦表示の横幅**: LVGL から見える画面は 72x160 ですが、実際に見えるのは
  x = 0〜67 の 68 列です。x = 68〜71 は表示されません。
- **白黒の向き**: スニペットが `CONFIG_ZMK_DISPLAY_INVERT=y` にしています。
  実機では黒い文字、白 (銀) の背景になります。

組み方は「画面をレイアウトする」、動く絵は「アニメーションを出す」に
書いています。実例は tecla-cero のファームウェアにあります (`display-mip` /
`display-mip-vertical` スニペットと `src/display/`)。

### 4. ビルドして書き込む

いつもどおりビルドして UF2 を書き込みます。起動して画面が出れば完了です。
分割キーボードの場合は、液晶を付けた側のビルドにだけスニペットを足します。

## 画面をレイアウトする

ZMK は画面の描画に [LVGL](https://lvgl.io/) という描画ライブラリを使って
います。この README で `lv_` で始まる名前は、すべて LVGL のものです
([LVGL 9.3 の資料](https://docs.lvgl.io/9.3/))。

自分の画面は、LVGL の部品 (文字、画像など) を作って座標を指定するだけで
組めます。下のコードは ZMK の標準的な書き方に沿っていますが、この例
そのものは実機で試していません。

### 座標の考え方

原点は左上で、x は右へ、y は下へ増えます。単位はドットです。

```
縦表示 (bmp-extender-lcd-vertical あり)     横表示 (bmp-extender-lcd のみ)

 (0,0)      (67,0)                          (0,0)                (159,0)
   +----------+                               +----------------------+
   |          |                               |                      |
   |          |                               +----------------------+
   |          |                             (0,67)               (159,67)
   |          |
   +----------+
 (0,159)   (67,159)
```

縦表示では、LVGL から見た横幅は 72 ですが、見えるのは x = 0〜67 だけです。
部品は 68 列の中に収めてください。中央寄せを使うときは、72 ではなく 68 を
基準にするため、幅 68 の入れ物を 1 つ作ってその中に置くと安全です
(下の例の `root`)。

### 最小の例

文字を 1 行と、ZMK 標準の電池ウィジェットを並べる例です。

キーボード側の `.conf`:

```
CONFIG_ZMK_DISPLAY_STATUS_SCREEN_CUSTOM=y
CONFIG_LV_USE_THEME_MONO=y
CONFIG_LV_USE_LABEL=y
CONFIG_LV_FONT_UNSCII_8=y
```

`CONFIG_LV_USE_THEME_MONO=y` は必ず入れてください。標準の画面をやめると
自動では入らなくなり、外すと真っ黒な画面になります。

キーボード側のソース (`CMakeLists.txt` にも足します):

```c
#include <lvgl.h>
#include <zmk/display/status_screen.h>
#include <zmk/display/widgets/battery_status.h>

static struct zmk_widget_battery_status battery_widget;

lv_obj_t *zmk_display_status_screen() {
    lv_obj_t *screen = lv_obj_create(NULL);

    /* 見える範囲 (68x160) と同じ大きさの入れ物。以後はこの中に置く */
    lv_obj_t *root = lv_obj_create(screen);
    lv_obj_remove_style_all(root);
    lv_obj_set_pos(root, 0, 0);
    lv_obj_set_size(root, 68, 160);

    /* 文字: 左上から (2, 4) の位置 */
    lv_obj_t *title = lv_label_create(root);
    lv_obj_set_style_text_font(title, &lv_font_unscii_8, 0);
    lv_label_set_text(title, "HELLO");
    lv_obj_set_pos(title, 2, 4);

    /* ZMK 標準の電池ウィジェット: 入れ物の下端の中央、下から 4 ドット上 */
    zmk_widget_battery_status_init(&battery_widget, root);
    lv_obj_align(zmk_widget_battery_status_obj(&battery_widget), LV_ALIGN_BOTTOM_MID, 0, -4);

    return screen;
}
```

横表示の場合は、`root` の大きさを 160x68 にします。

### 置き方は 2 通り

| やり方 | 書き方 | 向いている場面 |
|---|---|---|
| 座標で置く | `lv_obj_set_pos(obj, x, y)` | 1 ドット単位で決めたいとき |
| 基準に合わせる | `lv_obj_align(obj, LV_ALIGN_..., dx, dy)` | 中央、端、角に寄せたいとき |

`LV_ALIGN_` には `TOP_LEFT`、`TOP_MID`、`CENTER`、`BOTTOM_MID`、
`BOTTOM_RIGHT` などがあります。`dx` と `dy` はそこからのずらし量です。

### 帯に分けて決める

小さい画面は、上から帯に区切って「どの帯に何を出すか」を先に決めると
まとまります。tecla-cero の縦表示 (68x160) は次の割り付けです。

| y | 高さ | 内容 |
|---|---|---|
| 7 | 12 | ロゴ |
| 23 | 11 | 見出しの帯 |
| 36〜 | 約 40 | 押しているキー、修飾キー |
| 80 | 47 | アニメーション |
| 133、151 | 各 7 | 電池、接続先 (1 行 7 ドットの文字) |

左右に 2 ドットずつ余白を取り、部品の幅は 64 にそろえています。

### 文字の大きさ

文字には、LVGL に入っているドットフォント unscii を勧めます。白黒 1bit の
画面でも、1 ドットずつそのまま出るのでくっきり見えます。

| フォント | 設定 | 1 文字の大きさ | 1 行に入る文字数 (幅 68) |
|---|---|---|---|
| `lv_font_unscii_8` | `CONFIG_LV_FONT_UNSCII_8=y` | 8x8 | 8 文字 |
| `lv_font_unscii_16` | `CONFIG_LV_FONT_UNSCII_16=y` | 8x16 | 8 文字 |

入っている文字は ASCII (英数字と記号) だけです。ライセンスはパブリック
ドメインで、作者は Viznut 氏です。

Montserrat のようななめらかなフォントも使えますが、輪郭が削れて細く見える
ことがあります。その場合は「うまくいかないとき」の「文字が細い、薄い」を
見てください。

### 値が変わったら書き換える

レイヤー番号のように変わる値は、ZMK のイベントを受けて書き換えます。
ZMK 標準ウィジェットと同じ書き方です。

```c
#include <zmk/display.h>
#include <zmk/event_manager.h>
#include <zmk/events/layer_state_changed.h>
#include <zmk/keymap.h>

static lv_obj_t *layer_label;

struct layer_state {
    uint8_t index;
};

static void layer_update_cb(struct layer_state state) {
    lv_label_set_text_fmt(layer_label, "L%d", state.index);
}

static struct layer_state layer_get_state(const zmk_event_t *eh) {
    return (struct layer_state){.index = zmk_keymap_highest_layer_active()};
}

ZMK_DISPLAY_WIDGET_LISTENER(my_layer, struct layer_state, layer_update_cb, layer_get_state)
ZMK_SUBSCRIPTION(my_layer, zmk_layer_state_changed);
```

`zmk_display_status_screen()` の中で `layer_label` を作ったあとに
`my_layer_init();` を呼びます。分割キーボードでは、レイヤーを知っているのは
central 側だけです。peripheral 側の画面には、そのままでは出せません。

### レイアウトのコツ

- **先に絵で確かめる**: 68x160 (または 160x68) の白黒画像でモックを作って
  から実装すると、書き込みの回数が減ります。
- **書き換えを減らす**: 値が変わったときだけ書き換えます。メモリ液晶は
  止まった絵ならほとんど電力を使わないので、書き換えの回数がそのまま電池の
  持ちに効きます。
- **ZMK 標準ウィジェットは横長向け**: 縦表示では幅が足りず、はみ出すことが
  あります。その場合は上の例のように自分で文字を置きます。

## アニメーションを出す

このモジュールにアニメーション専用の機能はありません。LVGL の画像を
タイマーで差し替えて作ります。手順は 4 つです。下のコードは tecla-cero の
起動アニメと同じ作りですが、この例そのものは実機で試していません。

### 1. コマの画像を用意する

コマごとに白黒の PNG を 1 枚ずつ作ります。

| 表示 | 全画面のサイズ |
|---|---|
| 縦表示 | 68x160 |
| 横表示 | 160x68 |

画面の一部だけを動かすなら、その大きさで構いません。PNG の黒い部分が、
液晶でも黒く表示されます。

### 2. C の配列に変換する

付属のスクリプトで、PNG を LVGL の 1bit 画像に変換します。Python 3 と
Pillow が要るので、入っていなければ先に入れます。

```sh
pip install pillow
```

```sh
python3 tools/png_to_lvgl_i1.py anim frame0.png frame1.png frame2.png > anim_frames.c
```

`anim_frames[]` と `ANIM_FRAME_COUNT` ができます。できた `anim_frames.c` を
キーボード側のソースに加えてください (`CMakeLists.txt` にも足します)。

### 3. 画像を使えるようにする

ZMK は LVGL を最小構成でビルドするので、画像の機能を有効にします。
キーボード側の `.conf` に足してください。

```
CONFIG_LV_USE_IMAGE=y
```

### 4. コマを送るコードを書く

繰り返し再生する例です。`zmk_display_status_screen()` の中で、ほかの
ウィジェットを作ったあとに `anim_start(screen)` を呼びます。あとから作った
ものが手前に表示されます。

```c
#include <lvgl.h>

#define ANIM_FRAME_COUNT 3   /* anim_frames.c と同じ数 */
#define ANIM_FRAME_MS 120    /* 1 コマの表示時間 */

extern const lv_image_dsc_t *const anim_frames[ANIM_FRAME_COUNT];

static lv_obj_t *anim_img;
static uint8_t anim_frame;

static void anim_tick(lv_timer_t *timer) {
    anim_frame = (anim_frame + 1) % ANIM_FRAME_COUNT;
    lv_image_set_src(anim_img, anim_frames[anim_frame]);
}

void anim_start(lv_obj_t *screen) {
    anim_img = lv_image_create(screen);
    lv_image_set_src(anim_img, anim_frames[0]);
    lv_obj_set_pos(anim_img, 0, 0);   /* 表示する位置 */
    lv_timer_create(anim_tick, ANIM_FRAME_MS, NULL);
}
```

起動時に 1 回だけ再生するなら、最後のコマでタイマーと画像を消します。

```c
static void anim_tick(lv_timer_t *timer) {
    anim_frame++;
    if (anim_frame >= ANIM_FRAME_COUNT) {
        lv_timer_delete(timer);
        lv_obj_delete(anim_img);   /* 下にある画面が現れる */
        return;
    }
    lv_image_set_src(anim_img, anim_frames[anim_frame]);
}
```

### 目安と注意

| 項目 | 目安 |
|---|---|
| 1 コマの表示時間 | 50ms 以上。全 68 行の送信に約 12ms かかる |
| 1 コマの容量 | 68x160 で 1,448 バイト。17 コマで約 25KB |
| コマごとに時間を変える | `lv_timer_set_period(timer, ms)` をコマ送りのたびに呼ぶ |
| 一時停止と再開 | `lv_timer_pause(timer)` / `lv_timer_resume(timer)` |

- **動かしている間だけ電力を使います。** メモリ液晶は、止まった絵を出して
  いるだけならほとんど電力を使いません。電池で動かすなら、常に動かし続ける
  のではなく、操作があったときだけ再生して止めるのが向いています。
- **LVGL は表示スレッドからだけ触ります。** タイマーのコールバックは表示
  スレッドで動くので、上の例はそのままで安全です。キー入力やセンサーの
  コールバックから直接 `lv_...` を呼ばないでください。値を変数に記録して、
  タイマーの側で読むようにします。
- **最初のコマが黒い起動アニメ**なら、キーボード側の Kconfig で
  `select LS0XX_SWVCOM_INIT_FILL_BLACK if LS0XX_SWVCOM` としてください。
  起動時に白く瞬くのを防げます (縦表示のときだけ効きます)。
- **UF2 の大きさ**に注意してください。コマを増やすとファームが大きくなり
  ます。

## 調整できる設定

### Kconfig

| シンボル | 既定 | 内容 |
|---|---|---|
| `CONFIG_LS0XX_SWVCOM` | y | ドライバ本体。スニペットを足せば自動で有効になる |
| `CONFIG_LS0XX_SWVCOM_HEAL_REFRESH_MS` | 2000 | 画面全体を送り直す間隔 (ms)。0 で無効。縦表示のときだけ効く |
| `CONFIG_LS0XX_SWVCOM_INIT_FILL_BLACK` | n | 初期化時に白でなく黒で塗る。縦表示のときだけ効く |

### devicetree (`sharp,ls0xx-swvcom`)

| プロパティ | 既定 | 内容 |
|---|---|---|
| `rotation` | 0 | 0 / 90 / 270 (時計回り)。180 は未実装 |
| `vcom-period-ms` | 34 | VCOM 反転の周期。LS011B7DH03 の仕様 (約 30Hz) に合わせた値 |
| `disp-en-gpios` | なし | DISP ピンを配線している場合だけ指定 |

縦表示で天地が逆になる場合は、キーボード側の overlay で 270 にします。

```dts
&ls0xx {
    rotation = <270>;
};
```

## うまくいかないとき

| 症状 | 確認すること |
|---|---|
| ビルドエラー `CONFIG_LV_Z_FULL_REFRESH=y requires CONFIG_LV_Z_VDB_SIZE >= 100` | `build.yaml` のスニペットの順番。`bmp-extender-lcd` を先に書く |
| 何も映らない | 液晶の FPC の挿し込み。`&ext_power` で外部電源をオフにしていないか (液晶の電源は `EXT_POWER` で制御している) |
| 縦表示で天地が逆 | `rotation` を 90 から 270 に変える (上の例) |
| 縦表示で右端が欠ける | x = 68〜71 は見えない。68 列の中に収める |
| 文字が細い、薄い | `CONFIG_LV_DRAW_SW_I1_LUM_THRESHOLD` を 100 より小さくする (太くなる)。太すぎたら大きくする |
| 点や筋のゴミが出る | 2 秒以内に自動で直る。原因は電源電圧の低下や配線へのノイズで、ファームでは発生自体を止められない。直るまでを短くするなら `CONFIG_LS0XX_SWVCOM_HEAL_REFRESH_MS` を小さくする |
| 起動時に一瞬白くなる | 最初のコマが黒い画面なら `CONFIG_LS0XX_SWVCOM_INIT_FILL_BLACK=y` |
| 画像の関数でビルドエラー | `CONFIG_LV_USE_IMAGE=y` を足す |

## 別の配線で使う

スニペットはピンを固定しているので、別の配線ではドライバだけを使い、
自分の overlay にノードを書きます。この使い方は実機で確認していません。

```dts
&spi1 {
    status = "okay";
    cs-gpios = <&gpio0 31 GPIO_ACTIVE_HIGH>;   /* SCS はアクティブ High */

    ls0xx: ls0xx@0 {
        compatible = "sharp,ls0xx-swvcom";
        reg = <0>;
        spi-max-frequency = <1000000>;
        width = <160>;
        height = <68>;
        vcom-period-ms = <34>;
    };
};

/ {
    chosen {
        zephyr,display = &ls0xx;
    };
};
```

Kconfig は `snippets/bmp-extender-lcd/bmp-extender-lcd.conf` を写して使って
ください。液晶の電源を GPIO から取る場合は、同じスニペットの `EXT_POWER`
ノードも必要です (理由は「仕組み」の「電源」を参照)。

## スニペットが設定する内容

`bmp-extender-lcd` (配線と横表示):

| 設定 | 値 | 理由 |
|---|---|---|
| `CONFIG_ZMK_DISPLAY` | y | 表示機能を有効にする |
| `CONFIG_ZMK_EXT_POWER` | y | 液晶の電源 (P0.24) をスリープ前に落とすため |
| `CONFIG_ZMK_DISPLAY_INVERT` | y | 実機で黒文字・白背景にするため |
| `CONFIG_ZMK_DISPLAY_WORK_QUEUE_DEDICATED` | y | 描画が止まってもキー入力と BLE を巻き込まないため |
| `CONFIG_ZMK_DISPLAY_DEDICATED_THREAD_STACK_SIZE` | 4096 | LVGL 9 の描画に余裕を持たせる |
| `CONFIG_LV_Z_MEM_POOL_SIZE` | 16384 | LVGL 9 は既定の 4096 では足りない |
| `CONFIG_LV_DRAW_SW_I1_LUM_THRESHOLD` | 100 | 既定の 127 では文字が痩せる |
| `CONFIG_LV_Z_VDB_SIZE` | 5 | SPI の送信を細かく分ける |
| `CONFIG_LV_DPI_DEF` | 161 | パネルの実際の DPI |
| `CONFIG_LV_Z_BITS_PER_PIXEL` / `CONFIG_LV_COLOR_DEPTH_1` | 1 / y | 白黒 1bit |

devicetree では `spi1` と `ls0xx` ノード、`EXT_POWER` ノード
(`zmk,ext-power-generic`、`init-delay-ms = <50>`)、`zephyr,display` を設定
します。SPI は 1 MHz、SCLK・MOSI・CS は高駆動です。

`bmp-extender-lcd-vertical` (縦表示のための差分):

| 設定 | 値 | 理由 |
|---|---|---|
| `rotation` (devicetree) | 90 | 時計回りに 90 度回す |
| `CONFIG_LV_Z_FULL_REFRESH` | y | 回転すると部分更新がパネルのほぼ全域に及ぶため |
| `CONFIG_LV_Z_VDB_SIZE` | 100 | 上の設定には 1 画面ぶんのバッファが要る |

設定は後に書いたスニペットが勝ちます。順番を逆にすると `VDB_SIZE` が 5 に
戻り、`FULL_REFRESH=y` と食い違います。この組み合わせはドライバの
`BUILD_ASSERT` がビルドエラーにします。

## 仕組み

ドライバ (`drivers/display/ls0xx_swvcom.c`) は Zephyr 標準の `ls0xx.c` を
元に、次の 5 つを足しています。

- **ソフトウェア VCOM 反転**: Sharp LCD BMP Boost Ext は `EXTCOMIN` を GND に落として
  います。代わりに、シリアルコマンドの V ビットを半周期 (17ms)
  ごとに反転して送ります。
- **回転**: Zephyr の LVGL 連携は回転に対応していないので、ドライバの中で
  行います。LVGL には 72x160 の画面として見せ、受け取った内容をパネルの
  向きに並べ替えてから送ります。72 にしているのは、1bit 画面の横幅が 8 の
  倍数でなければならないためです。
- **変化した行だけ送る**: 直前に送った内容を覚えておき、変わった行の範囲
  だけを SPI で送ります。何も変わっていなければ送りません。全 68 行を送る
  場合でも約 12ms です。
- **自己修復**: パネルが覚えている画像が、電圧の低下やノイズで化けることが
  実機で起きました。覚えている内容を一定間隔で全行送り直して直します。
- **黒で初期化**: メモリ液晶は電源を切っても前の画像が残ります。最初の
  コマが黒いときに、残った画像から白を挟まずに黒へ繋げられます。y にしても
  表示内容は壊れません。違いは起動時に一瞬見える色だけです。

変化した行だけ送る、自己修復、黒で初期化の 3 つは、今のところ縦表示にだけ
入れています。どれもドライバが持つ「画面の写し」を使っていて、その写しを
回転のために縦表示でしか作っていないためです。横表示では、LVGL から来た
内容をそのまま送るだけになります。

**電源**: 液晶の電源は P0.24 の GPIO から取り、`zmk,ext-power-generic` で
制御します。スリープ (System OFF) に入ると VCOM 反転が止まるので、通電した
ままだと液晶に直流がかかり続けます。ZMK がスリープ前に外部電源を落とす
仕組みに乗せて、これを防いでいます。起動時は電源を入れてから 50ms 待って
初期化します (5ms では初期化の書き込みが失われることが実機で
あったため、2026-11-30 に 50ms へ変更)。

## 制約

- **液晶は 1 枚だけ**: ドライバは 1 つのノードだけを前提にしています。同じ
  マイコンで 2 枚は動かせません (分割キーボードの左右に 1 枚ずつは可能)。
- **180 度回転は未実装**です。
- **横表示には、変化した行だけ送る・自己修復・黒で初期化が入っていません**
  (「仕組み」を参照)。横表示で画像が化けると、その部分が書き換わるまで
  残ります。
- **実機で確認した構成は 1 つだけ**です (「必要なもの」を参照)。ほかの
  電圧やパネルでは試していません。
- **画像が化ける原因はファームでは消せません**。自己修復で直るまでの時間を
  抑えているだけです。

## ライセンス

Apache-2.0。ディスプレイドライバは Zephyr 標準の `ls0xx` ドライバ
(Copyright (c) 2020 Rohit Gujarathi) を元にした派生物です。
