*For the English version, please see [English](#english) below.*

# SoroTimer（そろタイマー）

**SoroTimer** は、そろばん・暗算の練習向けに作られた、タイマーとストップウォッチを組み合わせた Web アプリです。

制限時間に達するとアラームが鳴りますが、計測は止まらずにそのままカウントアップを続けます。制限時間時点で用紙にどこまで解いたか印をつけつつ、全問解き終えるまでの合計時間と目標時間との差を記録できるため、検定試験を想定した練習に最適です。

## 主な特徴

- **PWA（Progressive Web App）対応**: 通常の Web ブラウザでそのまま使えるほか、iOS や Android デバイスのホーム画面に追加してオフライン対応のアプリとしても利用できます。
- **ビルド不要**: 静的ファイル（HTML / JS / 画像 / マニフェスト）のみで構成されており、一般的な Web サーバーに配置するだけでそのまま動作します（ルートディレクトリでもサブディレクトリでも配置可能です）。
- **多言語・テーマ対応**: 日本語・にほんご（漢字なし）・英語の切り替え、およびライト／ダークテーマに対応しています。

## ライブ版

以下の URL からすぐに利用できます：

- https://vultaire.net/sorotimer/

## ライセンスと貢献

- **ライセンス**: [GNU General Public License v3.0](LICENSE.txt)（GPLv3）の下で公開されています。
- **貢献について**: ご意見・ご感想、バグ報告、機能改善のプルリクエストなど、あらゆる形での貢献を歓迎します。

---

<a id="english"></a>

# SoroTimer (English)

**SoroTimer** is a combination timer and stopwatch designed for soroban (abacus) and anzan practice.

When the target time limit is reached, SoroTimer beeps like a timer while continuing to count up like a stopwatch. This lets you quickly mark on your paper how far you reached at the time limit and keep solving to measure your total completion time—ideal for practicing under exam conditions.

## Features

- **Progressive Web App (PWA)**: Works directly in any modern web browser and can also be installed on iOS and Android devices for offline, app-like use.
- **No build required**: Pure static files (HTML, inline JS/CSS, icons, and manifests)—simply drop the directory onto any basic web server (at the site root or any nested subdirectory) and it works out of the box.
- **Localized & themed**: Supports English, Japanese (`日本語`), and child-friendly no-kanji Japanese (`にほんご`), with light and dark modes.

## Live Demo

A live hosted version is available at:

- https://vultaire.net/sorotimer/

## License & Contributing

- **License**: Released freely under the [GNU General Public License v3.0](LICENSE.txt) (GPLv3).
- **Contributing**: Contributions of all kinds—feedback, bug reports, and code/pull requests—are warmly welcome.
