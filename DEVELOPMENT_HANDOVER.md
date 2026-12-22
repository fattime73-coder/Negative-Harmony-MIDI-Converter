# Negative-Harmony-MIDI-Converter 開発引き継ぎ

## 再開地点

確認版は **MVP 1.0**。基準は `main` の `2228b0b9b2b0f12e7164f2081e5096cb4924cf96`。再開時に `git fetch origin --tags` と `git status -sb` で更新を確認する。版表記とコミットは別に管理する。

## 保存内容と機能

MIDIノート反転、Blend、コード比較、試聴と標準MIDI出力

## 環境・依存関係・ビルド

macOS 13+、Swift 5.9、SwiftUI、SwiftPM。cd Source && bash build.sh

## テスト手順

Source 内で bash test.sh。変換後のMIDIをLogicで再読込

今回の検証範囲は「静的確認のみ。ビルド・動作試験は未実施」。元の端末にある作業差分は対象外。

## 既知の問題・制約・未実装の確認範囲

20 MB・5万ノートまで。Pitch Bendは反転しない。リアルタイム入力とAU MIDI FXは未実装

記載のない不具合や未実装項目の有無は未確定。未検証項目は再現後に判定する。

## 次の作業案

境界値とメタ情報の往復を確認し、リアルタイム対応の要否を決める

元環境では全worktreeで未追跡ファイルを含む状態、ローカル専用ブランチ、stash、タグを照合する。機密設定は安全な保管先から復元し、値を文書やGitに残さない。
