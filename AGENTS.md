# Negative-Harmony-MIDI-Converter

## 開発再開時の確認

- [開発引き継ぎ](DEVELOPMENT_HANDOVER.md) を読み、基準ブランチ `main` の最新差分と作業ツリーを確認する。
- MIDIノート反転、Blend、コード比較、試聴と標準MIDI出力。依頼範囲外の仕様変更や既存の未保存作業の上書きを避ける。
- 検証の目安は以下の通り。実行できない試験は理由を記録する。

Source 内で bash test.sh。変換後のMIDIをLogicで再読込

認証情報、署名鍵、証明書、個人データは追加しない。コミット前にステージした差分と公開範囲を確認する。
