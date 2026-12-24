_This project has been created as part of the 42 curriculum by rishiyam._

# Description

## Project Description

このプロジェクトでは、指定された手順に従ってVirtualBoxで仮想マシンを作成します。課題を通じて、自分でOSを構築できるようになることが目的です。

## 選択したOS： Debian

### 選定理由： Ubuntuの派生元であり、基本を押さえておくと応用が利きやすいと思ったから。また、軽量でサーバー構築の基礎を学ぶのに適していると思ったため。

### Debian

Linuxディストリビューションの1つ。
安定性とパッケージ管理の豊富さが特徴。初心者にも扱いやすい。
パッケージ管理はdeb形式、パッケージマネージャはAPTが採用されている。
Debianは汎用性が高く、UbuntuはDebianの派生のOSとなっている。
ただし、安定性重視のため、最新技術をすぐに使いたい場合、対応していないことが多い。

### Rocky

Linuxディストリビューションの1つ。
メジャーバージョンごとに10年という長いセキュリティサポートが用意されている。
CentOSとRHELと高い互換性を備えている。
完全無料で商用利用できる。
RHELの仕様変更の影響を受ける。もしRed Hatがソースコードを非公開にしたら、互換維持の仕組みが崩れる可能性がある。

---

# Instructions

### 実行環境

- VirtualBox
- Debian 13
- 仮想ディスク容量：12GB

### 仮想マシンの起動

1. VirtualBoxを起動する。
2. 作成したBorn2beRootの仮想マシンを選択する。
3. 仮想マシンを起動する。
4. LUKSのパスフレーズを入力し、ディスクの暗号化を解除する。
5. ユーザー名とパスワードを入力してログインする。

### SSH接続

ホスト側のポート4242からゲスト側のポート4242へ
ポートフォワーディングを設定している場合、
以下のコマンドで接続できる。

```bash
ssh rishiyam@localhost -p 4242
```

### 各種設定の確認

```bash
# パーティション構成
lsblk

# SSHの稼働状況
sudo systemctl status ssh

# ファイアウォールの確認
sudo ufw status verbose

# AppArmorの確認
sudo aa-status

# パスワードの有効期限
sudo chage -l rishiyam

# 所属グループ
groups rishiyam

# cronの設定
sudo crontab -l
```

### 監視スクリプトの実行

```bash
sudo bash /home/rishiyam/monitoring.sh
```

監視スクリプトはcronによってサーバー起動時および
10分ごとに自動実行される。

### セットアップ時の主な設計判断

- **パーティショニング**：12GBの仮想ディスク上に非暗号化の `/boot`（`sda1`）と、LUKSで暗号化したLVMボリューム（`sda5_crypt`）を作成し、`/`（7.1GB）・`swap_1`（620MB）・`/home`（3.4GB）の3つの論理ボリュームに分割した。GUI（X.org / Wayland）は一切インストールしていない。
- **セキュリティポリシー**：
  - **AppArmor**：OS起動時に有効化。
  - **UFW**：OS起動時に有効化し、ポート `4242` のみ受信を許可。
  - **SSH**：ポート `4242` で待ち受け、`PermitRootLogin no` によりrootログインを禁止。
  - **パスワードポリシー**：`/etc/login.defs` で有効期限30日・最小変更間隔2日・期限切れ7日前警告を設定し、`pam_pwquality` で最小10文字・大小英字と数字必須・同一文字4連続禁止・ユーザー名含有禁止・前回パスワードと7文字以上異なること（rootを除く）を強制。
  - **sudoポリシー**：`/etc/sudoers.d/sudo_config` にて試行回数3回制限、カスタムエラーメッセージ、入出力ログの `/var/log/sudo/` への保存、`requiretty`、`secure_path` を設定。
- **ユーザー管理**：`root` に加えてユーザー `rishiyam` を作成し、`sudo` グループと `user42` グループに所属させた。ホスト名は `rishiyam42` に設定。
- **導入サービスと監視スクリプト**：`openssh-server`、`ufw`、`sudo`、`libpam-pwquality`、`cron` を導入。bashスクリプト `/home/rishiyam/monitoring.sh` を作成し、rootのcrontabで `@reboot` と `*/10 * * * *` を設定した。
  - **cronの挙動について**：`*/10 * * * *` は毎時 xx:00, xx:10, xx:20... の10分刻みで実行される。それに加え `@reboot` を入れているため、サーバー起動時にも1回走る設計になっている。
  - **出力方式について**：Debian 13 では `wall` が依存していた旧来の `utmp` が廃止されているため、稼働中の `/dev/pts/*` および `/dev/tty[1-6]` へ直接出力する方式を採用した。

---

### 技術比較

#### Debian vs Rocky Linux

| 比較項目                                   | Debian                         | Rocky Linux                        |
| :----------------------------------------- | :----------------------------- | :--------------------------------- |
| 系統 / パッケージ形式                      | Debian系（`.deb`）             | RHELクローン（`.rpm`）             |
| パッケージマネージャ                       | `apt` / `aptitude`             | `dnf`                              |
| デフォルトMAC                              | AppArmor                       | SELinux                            |
| 本課題で使用するファイアウォール管理ツール | UFW                            | firewalld                          |
| 特徴                                       | 軽量・汎用性が高く学習しやすい | エンタープライズ向け・長期サポート |

#### AppArmor vs SELinux

- **SELinux**：Linuxカーネルに強制アクセス制御（MAC）機能を追加し、不正アクセスや侵害後の被害拡大を防ぐセキュリティ機構。ファイルやプロセスに付与された「ラベル（セキュリティコンテキスト）」ベースで非常に細かく制御する。
- **AppArmor**：DAC（通常のユーザー/グループ権限）に加えて、ファイルの「パス」ベースでプログラムごとにアクセス制限を付与するMAC機構。SELinuxに比べて設定や運用がシンプルで扱いやすい。

#### UFW vs firewalld

- **UFW（Uncomplicated Firewall）**：Debian/Ubuntuで広く使われる、`nftables`/`iptables` のシンプルなフロントエンド。コマンドが直感的で単一サーバーの基本設定に向いている。
- **firewalld**：Rocky Linux/RHEL標準のファイアウォール管理ツール。「ゾーン」という概念でネットワークごとにルールを切り替えられ、既存接続を切らずに動的（ランタイム）にルールを反映できる。

#### VirtualBox vs UTM

- **VirtualBox**：Windows・Linux・macOSに対応するクロスプラットフォームなハイパーバイザ。仮想ディスク形式は主に `.vdi`。スナップショットやポートフォワーディング等の管理機能が充実している。
- **UTM**：macOS / iOS 向けの仮想化ツール（QEMU / Apple Virtualization frameworkベース）。仮想ディスク形式は `.qcow2`。Apple Silicon（M1/M2/M3等）上でARM64版OSをネイティブに近い速度で動かせるのが強み。

---

### apt

Debianが推奨しており、積極的にアップデートされている
apt-getやapt-cacheの主要な機能を統合し、対話的な操作をしやすくしたCLIツール
CLI
動作は速くて軽い
コマンドの例

```
sudo apt update #パッケージ情報の更新
sudo apt upgrade #インストール済みパッケージを更新
```

### aptitude

apt-markやapt-cacheなどのパッケージの機能を含む
TUIを持つ
依存関係の衝突を自動で検知し、複数の解決策を提示
操作はやや遅く、それなりにメモリを消費する
コマンドの例

```
sudo aptitude safe-upgrade #安全な範囲での更新のみを実施する
```

### aptとaptitudeの違い

aptは軽量、aptitudeは多機能
VScodeとVisual Studioみたいなもの

### UFW

```bash
sudo ufw --version
sudo systemctl status ufw
sudo ufw status
sudo ufw status verbose  # 4242番の受信許可を確認

# 8080番のルールが未登録の場合に、一時的に追加して削除
sudo ufw allow 8080
sudo ufw status numbered
sudo ufw delete allow 8080
sudo ufw status numbered
```

### SSH

```bash
# 仮想マシン側
dpkg -s openssh-server
sudo systemctl is-active ssh   # 現在の稼働状態
sudo systemctl is-enabled ssh  # 自動起動の設定
sudo ss -tlnp | grep sshd      # 待ち受けが4242番のみか確認
sudo sshd -T | grep permitrootlogin  # permitrootlogin no を確認
```

```bash
# ホストマシン側
ssh -p 4242 testuser@localhost
exit  # ログイン後、ホスト側に戻る
ssh -p 4242 root@localhost  # ログインが拒否されることを確認
```

# Resources

### References

- [Debian公式ドキュメント](https://www.debian.org/doc/)
- [Rocky Linux公式ドキュメント](https://docs.rockylinux.org/)
- [VirtualBox公式マニュアル](https://www.virtualbox.org/manual/)
- [Debian Wiki - AppArmor](https://wiki.debian.org/AppArmor)
- [Debian Wiki - nftables](https://wiki.debian.org/nftables)
- [Debian Manual - pam_pwquality](https://manpages.debian.org/trixie/libpam-pwquality/pam_pwquality.8.en.html)
- [Debian Manual - crontab](https://manpages.debian.org/trixie/cron/crontab.5.en.html)
- [Debian Manual - sudoers](https://manpages.debian.org/trixie/sudo/sudoers.5.en.html)

### AI Usage

本プロジェクトでは、以下の用途で生成AIを使用した。

- READMEの構成および記載内容のレビュー
- 課題要件とREADMEの記載内容の照合
- 技術用語や設定内容の正確性の確認
