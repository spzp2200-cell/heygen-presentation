# SPEC — 「Avatar 6 × Claude Code × HyperFrames × Muse」縦型プロモ

GOAL:    「アバター6で作って、AIチームで投稿まで自動化できる」と感じてもらい、真似したくなる。
OUTPUT:  HyperFrames, 1080 x 1920, 30 fps
TIME:    ナレーション(ユーザー提供の音声)26.7 s + 締めの静止 1.5 s ≈ 28.2 s ≈ 846 frames。声が時計。
LOOK:    背景はアバター写真のサイバーパンクの街とポータルをそのまま使う(正方形の A-roll を縦に切り出す)。
         グラフィックは「街の看板プレート」: ほぼ不透明の暗いプレート #0B0F1A(92%)+ 3 px の線。
         ink: #FFFFFF。accent A: #3FE7FF(ポータルのシアン)、accent B: #FF4FD8(髪のメッシュのマゼンタ)。
         1 画面に accent は 1 つだけ強く使う。グロー・パーティクル・グラデーションは使わない。
         display: Archivo Black(英字)/ Noto Sans JP 900(和文)。字幕 Noto Sans JP 700 46 px。
OBJECTS: アバター(HeyGen Avatar 6 Pro、ユーザー音声でリップシンク)。
         工程図: 「Claude Code → HyperFrames → Muse」の 3 枚のプレートと、それをつなぐ線。役割ラベル 生成/編集/投稿。
LAYOUT:  演出帯 y 290–620、字幕帯 y 632(A-roll の顔の位置を測ってから最終決定)。
MOTION:  enter = expo.out 0.4–0.5 s、プレートは「点灯」(opacity 0→1 を 2 段の flicker ではなく 0.12 s の一発点灯 + 線が左から走る)。
         exit = power3.in(入場の半分)、場面間は blur swap。
SHOTS:
  S1 0.0–4.3   「HeyGen」チップ+「AVATAR 6」プレート。2.4 s「6」をシアンで強調。
  S2 4.3–8.0   「身振り手振りまで自動」: キーワードが声に合わせて 1 語ずつ。
  S3 8.0–11.6  「写真1枚から」: 元写真のポラロイドが入る(正方形写真そのもの)。
  S4 11.6–19.9 工程図。Claude Code(12.6)→ HyperFrames(14.5)→ Muse(16.7)が声に合わせて点灯、線でつながる。19.1「投稿」で ✓。
  S5 19.9–28.2 「あなたは指示するだけ」→「AIチームにおまかせ」。締めは 4 つのロゴ文字列のプレート。
SOUND:   BGM: HeyGen カタログ "Premium cyber-synth … slow build, confident driving beat"(assets/bgm.mp3)、音量 0.12、最後 1.2 s でフェード。
         whoosh は章の切り替えだけ(2 テイク交互)。
BANNED:  グロー、パーティクル、紫/青グラデーション、ガラスカード、HUD 装飾、顔にかかるグラフィック、全要素一斉フェードイン。
QA:      t=0(サムネ: 顔+AVATAR 6 が見える)、工程図が 3 つ揃った瞬間、最終フレーム。
