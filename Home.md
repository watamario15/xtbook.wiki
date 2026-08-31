## 配布データの使用方法

辞書データは 7z または tar で配布しているので、ファイルアーカイバを用いて解凍してから利用します。また、[OSDN](https://ja.osdn.net/projects/xtbook/)/GitHub は 2 GB までのファイルしかアップロードできないため、これを超える場合はファイルを分割してアップロードしています。分割された辞書データは、以下のようにファイル名末尾に数字が付与されます。

```
jawiki-20181011.xtbdict.tar.001
jawiki-20181011.xtbdict.tar.002
```

[7-Zip](https://sevenzip.osdn.jp/) は 7z/tar 両方の形式に対応しており、分割ファイルについても全てのファイルをダウンロードした後で .001 のファイルを開くだけで結合された状態での解凍が可能です。

解凍が終わったら、得られた辞書フォルダを XTBook の Dictionaries フォルダ内に配置すれば XTBook に認識されます。ただし、4 GB を超える辞書データを使う場合は予め SD カードを exFAT でフォーマットしておく必要があります。フォーマットすると SD カードのデータがすべて消失するので、必要なデータのバックアップを忘れないでください。

## 自分で作成する方法

- [[環境構築]]
- [[xtbconv]]（変換作業自動化スクリプト）
- [[記事データの作成]]
- [[画像データの作成]]

## License

> [!WARNiNG]
> 画像データは個別のファイル毎にライセンスや利用条件が異なるほか、誰でも編集可能な Wiki を収集元とする性質上、権利関係が怪しい画像が含まれる場合もあります（[Wikipedia の例](https://ja.wikipedia.org/wiki/Wikipedia:%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89#%E3%83%A1%E3%83%87%E3%82%A3%E3%82%A2%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB)）。ここで配布するデータは原則として記事閲覧目的のみのご利用とし、画像の転載などを行う際は個別の権利関係を必ずご確認ください。権利者の方で、権利を侵害するデータを発見し、当該データの削除をご希望される場合は、[issue](https://github.com/watamario15/xtbook/issues) などの経路でお問い合わせいただければ対応いたします。

- Wikimedia 財団のプロジェクト: [クリエイティブ・コモンズ 表示-継承ライセンス](https://en.wikipedia.org/wiki/Wikipedia:Text_of_Creative_Commons_Attribution-ShareAlike_3.0_Unported_License)
  - 一部例外があるので、詳細はこちらを参照ください：https://dumps.wikimedia.org/legal.html
- Uncyclomedia 財団のプロジェクト: [クリエイティブ・コモンズ 表示-非営利-継承ライセンス](https://creativecommons.org/licenses/by-nc-sa/2.5/)
- Fandom、Gamepedia のコミュニティ（既定）: [クリエイティブ・コモンズ 表示-継承ライセンス](https://creativecommons.org/licenses/by-sa/3.0/)
  - Wiki によっては別のライセンスが適用されている場合があります。その場合、そのライセンスに従います。
- Wikitravel: [クリエイティブ・コモンズ 表示-継承ライセンス](https://creativecommons.org/licenses/by-sa/3.0/)
- Enpedia: [クリエイティブ・コモンズ 表示-継承ライセンス](https://creativecommons.org/licenses/by-sa/3.0/)
- Yourpedia: [GNU フリー文書利用許諾契約書 1.3](https://www.gnu.org/copyleft/fdl.html)
- 唐澤貴洋 Wiki: [クリエイティブ・コモンズ 表示-非営利-継承ライセンス](https://creativecommons.org/licenses/by-nc-sa/4.0/)
- エケペディア: [エケペディアについて](https://48pedia.org/%E3%82%A8%E3%82%B1%E3%83%9A%E3%83%87%E3%82%A3%E3%82%A2:%E3%82%A8%E3%82%B1%E3%83%9A%E3%83%87%E3%82%A3%E3%82%A2%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- コピペディア: [クリエイティブ・コモンズ 表示-継承ライセンス](https://creativecommons.org/licenses/by-sa/3.0/)
- Chakuwiki: [著作権](https://chakuwiki.org/wiki/Chakuwiki:%E8%91%97%E4%BD%9C%E6%A8%A9)
