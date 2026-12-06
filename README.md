# work-shell-tools-dist

RHEL 系 Linux と Windows Server の移行・試験に使うシェルツールの、配布用 ZIP 置き場です。
開発リポジトリは非公開で、ここには完成した配布パッケージだけを置いています。

## 配布物

| ファイル | 内容 |
|---|---|
| `check-connectivity-pack-2.7.zip` | ネットワーク疎通確認ツール（Bash 版／PowerShell 版）。リストファイルに書いた対象へ DNS・ping・TCP／UDP 接続と TCP トレースルート（Windows は tracert）を実行し、画面・ログ・CSV・JSON に結果を残す |
| `apply-files-pack-latest.zip` | ファイル一括差し替えツール（Bash 版／PowerShell 版）。ホスト名フォルダ配下にターゲットパス構造を再現したパックを、バックアップ → 差分確認 → 反映 → 差分表示の流れで適用する。Linux 用／Windows 用のサンプル資材入り |

各 ZIP の中に、使い方を書いた README と設計書が同梱されています。

## 動作環境

- check-connectivity: RHEL 8.8 系の Bash／Windows PowerShell 5.1（PowerShell 7 でも動作）
- apply-files: RHEL 8.8 系の Bash／Windows PowerShell 5.1

どちらも標準コマンドと標準機能だけで動き、追加のランタイムは不要です。

## 検証用ハッシュ（SHA-256）

```
9321c9fe1a0295370d76f949349fc71e502cb907381855c8d054e1a1cda33360  check-connectivity-pack-2.7.zip
8883b6a52ffc9e5666f49331f7e7180cbfdf29007020607973670e81c2330e0a  apply-files-pack-latest.zip
```

ZIP 内の各ファイルにも `MANIFEST.sha256` が同梱されています。
