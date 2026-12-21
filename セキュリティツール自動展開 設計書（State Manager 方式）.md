# セキュリティツール自動展開 設計書（State Manager 方式）

2026年12月21日 · @Grace

## 全体像

サーバーが起動すると、子アカウントの State Manager が SSM ドキュメントを自動で実行し、S3 上のセキュリティツールをインストールします。Lambda、外部システムからの呼び出し、アクセスキーは使いません。

*Diagram: サーバーの起動をきっかけに、子アカウントの中だけで展開が完結する (構成図 · 2 アカウント、3 ステップ)*

踏み台アカウントは配布元の役割だけを持ち、実行は子アカウントの中で完結します。

リージョンは東京（ap-northeast-1）を想定しています。名前はすべて例なので、命名規則に合わせて読み替えてください。

| 作るもの | アカウント | 名前（例） | 役割 |
| --- | --- | --- | --- |
| S3 バケット | 踏み台 | `sectools-dist-987654312345` | ツールとインストールスクリプトの置き場 |
| SSM ドキュメント | 踏み台（子に共有） | `SecTools-Install` | S3 から取得して実行する手順 |
| EC2 用ロール | 子 | `SecToolsEc2Role` | サーバーに SSM 接続と S3 読み取りを許可 |
| 関連付け | 子 | `SecTools-Install` | 対象サーバーにドキュメントを自動実行する設定 |

設計上の決めごとは 3 つです。

- SSM ドキュメントはパラメータを受け取りません。実行する内容と取得先を固定します。
- S3 を読めるのは、子アカウントの EC2 用ロールだけです。
- インストールスクリプトは、何度実行しても同じ結果になる作りにします。関連付けが定期的に再実行するためです。

Lambda で実行する方式は、[セキュリティツール自動展開 PoC 設計案](https://claude.ai/artifact/Ndifdq4BFeLd8NvG9g3WTU) にまとめています。

## State Manager とは

State Manager は、Systems Manager の機能のひとつです。「どのサーバーに」「どの SSM ドキュメントを」「いつ実行するか」を登録しておくと、AWS が自動で実行します。この登録を「関連付け」と呼びます。追加料金はかかりません（[AWS Systems Manager State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)）。

関連付けに登録するのは、次の 3 つです。

| 登録するもの | 今回の設定 | 意味 |
| --- | --- | --- |
| ドキュメント | `SecTools-Install`（踏み台から共有されたものを ARN で指定） | 何を実行するか |
| ターゲット | タグ `SecTools` が `enabled` のサーバー | どのサーバーに実行するか |
| スケジュール | 1 日 1 回（`rate(1 day)`） | いつ再実行するか |

関連付けが実行されるタイミングは 3 つあります（[Understanding targets and rate controls in State Manager associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state-manager-targets-and-rate-controls.html)）。

- 関連付けを作成した直後。すでに動いている対象サーバーに実行されます。
- 対象のタグが付いた新しいサーバーが Systems Manager に登録されたとき。これが「起動時の自動展開」にあたります。
- スケジュールの時刻。入っていないサーバーがあれば、ここで入り直します。

「Systems Manager に登録される」とは、サーバー内の SSM Agent が Systems Manager に接続し、Fleet Manager に「オンライン」と表示された状態を指します。登録の条件は「子アカウントでやること」にまとめています。

## 踏み台アカウント（987654312345）でやること

踏み台側で作るのは、S3 バケットと SSM ドキュメントの 2 つです。どちらも配布元として使うだけで、踏み台側では何も実行しません。

### 1. S3 バケット

バケット `sectools-dist-987654312345` を東京リージョンに作り、OS ごとのフォルダにツールとインストールスクリプトを置きます。

- パブリックアクセスはすべてブロックします（初期設定のまま）。
- バージョニングを有効にします。誤って上書きしても戻せます。
- 暗号化は初期設定の SSE-S3 のままにします。SSE-KMS にすると、鍵ポリシーにも子アカウントの許可が必要になります。

```text
sectools-dist-987654312345/
  linux/
    install.sh
    tool1/ ... tool4/     (各ツールのインストーラ)
  windows/
    install.ps1
    tool1/ ... tool4/
```

### 2. インストールスクリプト

各 OS のフォルダに置く `install.sh` と `install.ps1` が、実際のインストール処理です。SSM ドキュメントはこのスクリプトを呼び出すだけなので、ツールの追加や更新は S3 のファイルだけで完結します。

最初は、疎通確認用の次の 2 ファイルを置きます。

`linux/install.sh`（疎通確認用）

```bash
#!/bin/bash
# PoC: only proves that download and execution work.
set -euo pipefail
mkdir -p /opt/sectools
echo "deployed $(date -Is) on $(hostname)" > /opt/sectools/poc-marker.txt
echo "--- downloaded files ---"
find . -type f | sort
```

`windows/install.ps1`（疎通確認用）

```powershell
# PoC: only proves that download and execution work.
$ErrorActionPreference = "Stop"
New-Item -ItemType Directory -Force -Path "C:\ProgramData\SecTools" | Out-Null
"deployed $(Get-Date -Format o) on $env:COMPUTERNAME" | Set-Content "C:\ProgramData\SecTools\poc-marker.txt"
"--- downloaded files ---"
Get-ChildItem -Recurse -File | ForEach-Object { $_.FullName }
```

実ツールでは、ツールごとに「入っていなければ入れる」形で書きます。関連付けが毎日実行しても、導入済みのサーバーでは何も起きません。パッケージ名やコマンドは、各製品の手順に合わせて置き換えます。

`linux/install.sh`（実ツール用の形）

```bash
#!/bin/bash
set -euo pipefail

# Tool 1: install only when it is not installed yet.
if ! rpm -q TOOL1_PACKAGE >/dev/null 2>&1; then
  rpm -i ./tool1/TOOL1_INSTALLER.rpm
fi

# Repeat the same block for tool 2 to tool 4.
```

`windows/install.ps1`（実ツール用の形）

```powershell
$ErrorActionPreference = "Stop"

# Tool 1: install only when its service does not exist yet.
if (-not (Get-Service -Name "TOOL1_SERVICE" -ErrorAction SilentlyContinue)) {
  $p = Start-Process msiexec.exe -ArgumentList "/i", ".\tool1\TOOL1_INSTALLER.msi", "/qn" -Wait -PassThru
  if ($p.ExitCode -ne 0) { throw "Tool 1 install failed with exit code $($p.ExitCode)" }
}

# Repeat the same block for tool 2 to tool 4.
```

接続先やトークンなどの秘密情報は、スクリプトや S3 に書かず、Parameter Store か Secrets Manager から取得します。

### 3. バケットポリシー

読み取りを許すのは、子アカウントの EC2 用ロールだけです。アカウントを `Principal` に、ロールを `aws:PrincipalArn` 条件に書くと、ロールを作り直しても許可が外れません（[AWS Security Blog](https://aws.amazon.com/blogs/security/four-ways-to-grant-cross-account-access-in-aws)）。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowEc2RoleGetObject",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789123:root"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sectools-dist-987654312345/*",
      "Condition": {
        "ArnEquals": {
          "aws:PrincipalArn": "arn:aws:iam::123456789123:role/SecToolsEc2Role"
        }
      }
    },
    {
      "Sid": "AllowEc2RoleListBucket",
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789123:root"
      },
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::sectools-dist-987654312345",
      "Condition": {
        "ArnEquals": {
          "aws:PrincipalArn": "arn:aws:iam::123456789123:role/SecToolsEc2Role"
        }
      }
    },
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::sectools-dist-987654312345",
        "arn:aws:s3:::sectools-dist-987654312345/*"
      ],
      "Condition": {
        "Bool": {
          "aws:SecureTransport": "false"
        }
      }
    }
  ]
}
```

`s3:ListBucket` は、フォルダ単位のダウンロードに必要です（[Running scripts from Amazon S3](https://docs.aws.amazon.com/en_us/systems-manager/latest/userguide/integration-s3.html)）。

### 4. SSM ドキュメント

ドキュメント `SecTools-Install` は、OS に合うフォルダを S3 から取得し、その中のインストールスクリプトを実行します。パラメータは定義しません。

```yaml
---
schemaVersion: "2.2"
description: Install security tools from the distribution bucket. Takes no parameters.
mainSteps:
  - name: downloadLinux
    action: aws:downloadContent
    precondition:
      StringEquals:
        - platformType
        - Linux
    inputs:
      sourceType: S3
      sourceInfo: '{"path":"https://sectools-dist-987654312345.s3.ap-northeast-1.amazonaws.com/linux/"}'
      destinationPath: /opt/sectools/staging
      onFailure: exit
  - name: installLinux
    action: aws:runShellScript
    precondition:
      StringEquals:
        - platformType
        - Linux
    inputs:
      timeoutSeconds: "1800"
      workingDirectory: /opt/sectools/staging
      runCommand:
        - bash ./install.sh
  - name: downloadWindows
    action: aws:downloadContent
    precondition:
      StringEquals:
        - platformType
        - Windows
    inputs:
      sourceType: S3
      sourceInfo: '{"path":"https://sectools-dist-987654312345.s3.ap-northeast-1.amazonaws.com/windows/"}'
      destinationPath: C:\ProgramData\SecTools\staging
      onFailure: exit
  - name: installWindows
    action: aws:runPowerShellScript
    precondition:
      StringEquals:
        - platformType
        - Windows
    inputs:
      timeoutSeconds: "1800"
      workingDirectory: C:\ProgramData\SecTools\staging
      runCommand:
        - '$ErrorActionPreference = "Stop"'
        - '& .\install.ps1'
        - 'if ($LASTEXITCODE) { exit $LASTEXITCODE }'
```

- `sourceInfo` の末尾の `/` は必須です。フォルダとして扱われ、配下のファイルがすべて取得されます（[SSM Agent のソースコード](https://github.com/aws/amazon-ssm-agent/blob/mainline/agent/plugins/downloadcontent/s3resource/s3resource.go)）。
- `precondition` により、Linux では Linux 用の 2 ステップだけ、Windows では Windows 用の 2 ステップだけが動きます（[Schemas, features, and examples](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-schemas-features.html)）。
- `onFailure: exit` により、ダウンロードに失敗したら以降のステップを実行しません。SSM Agent 3.0.502 以降が必要です（[Command document plugin reference](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-command-ssm-plugin-reference.html)）。

作成と共有は、上の YAML を `sectools-install.yaml` として保存し、踏み台アカウントの CloudShell で次を実行します（[Sharing SSM documents](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-ssm-sharing.html)）。コンソールでは、Systems Manager の「ドキュメント」で作成し、「アクセス許可」タブで子アカウント ID を追加します。

```bash
aws ssm create-document \
  --name SecTools-Install \
  --document-type Command \
  --document-format YAML \
  --content file://sectools-install.yaml \
  --region ap-northeast-1

aws ssm modify-document-permission \
  --name SecTools-Install \
  --permission-type Share \
  --account-ids-to-add 123456789123 \
  --region ap-northeast-1
```

## 子アカウント（123456789123）でやること

子アカウント側で作るのは、EC2 用ロールと関連付けの 2 つです。

### 1. EC2 用ロール

`SecToolsEc2Role` は、サーバーに付けるロールです。SSM への接続と、配布バケットの読み取りを許可します。

- 信頼先は EC2 です。コンソールでユースケースに「EC2」を選んで作ると、同名のインスタンスプロファイルも作られます。
- AWS 管理ポリシー `AmazonSSMManagedInstanceCore` を付けます。
- 配布バケットを読むためのインラインポリシーを追加します。

信頼ポリシー

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

権限ポリシー（インライン）

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "GetFromDistributionBucket",
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::sectools-dist-987654312345/*"
    },
    {
      "Sid": "ListDistributionBucket",
      "Effect": "Allow",
      "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::sectools-dist-987654312345"
    }
  ]
}
```

クロスアカウントの S3 読み取りは、このポリシーと踏み台側のバケットポリシーの両方が許可して初めて通ります。

### 2. 関連付け

関連付け `SecTools-Install` を 1 つ作ります。子アカウントの CloudShell で次を実行します（[create-association](https://docs.aws.amazon.com/cli/latest/reference/ssm/create-association.html)）。

```bash
aws ssm create-association \
  --association-name SecTools-Install \
  --name arn:aws:ssm:ap-northeast-1:987654312345:document/SecTools-Install \
  --targets Key=tag:SecTools,Values=enabled \
  --schedule-expression "rate(1 day)" \
  --compliance-severity HIGH \
  --region ap-northeast-1
```

- `--name` には、共有されたドキュメントの ARN をそのまま指定します。
- `--targets` は、タグ `SecTools` が `enabled` のサーバーを対象にします。
- `--schedule-expression` は再実行の間隔です。30 分以上、31 日未満で指定します（[Reference: Cron and rate expressions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html)）。
- 作成すると、すでに動いている対象サーバーにはすぐ実行されます（[Creating associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html)）。
- コンソールでは、Systems Manager の「State Manager」で「関連付けの作成」を選び、同じ内容を入力します。

### 3. 対象になるサーバーの条件

次の 4 つがそろったサーバーに、ツールが自動で入ります。

| 条件 | 内容 |
| --- | --- |
| SSM Agent | サーバーで動いていること。Amazon Linux 2023 と、Windows Server 2016、2019、2022、2025 の標準 AMI には入っています（[Find AMIs with the SSM Agent preinstalled](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html)） |
| ロール | インスタンスプロファイルに `SecToolsEc2Role` が付いていること |
| 通信経路 | SSM と S3 へ HTTPS で出られること。インターネットに出られない場合は、SSM 用のインターフェイスエンドポイントと S3 のゲートウェイエンドポイントを使う |
| タグ | `SecTools` = `enabled` が付いていること |

最初の 3 つがそろうと、サーバーは Systems Manager に登録され、Fleet Manager に「オンライン」と表示されます。

## テスト手順

踏み台側と子アカウント側を行き来しますが、次の順で進めれば手戻りがありません。

1. 踏み台: S3 バケットを作り、疎通確認用の `linux/install.sh` と `windows/install.ps1` を置く。
2. 子: `SecToolsEc2Role` を作る。
3. 踏み台: バケットポリシーを設定する。
4. 踏み台: SSM ドキュメントを作り、子アカウントに共有する。
5. 子: 関連付けを作成する。
6. 子: タグ `SecTools` = `enabled` と `SecToolsEc2Role` を付けて、Linux と Windows のテスト用サーバーを起動する。
7. 数分待ち、サーバーにマーカーファイルができたことを確認する。
8. 子: State Manager の画面で関連付けを開き、実行履歴が成功になっていることを確認する。

マーカーファイルは次の場所にできます。Session Manager で接続して確認できます。

| OS | 確認するファイル |
| --- | --- |
| Linux | `/opt/sectools/poc-marker.txt` |
| Windows | `C:\ProgramData\SecTools\poc-marker.txt` |

### 再実行を確かめる

定期実行で入り直すことも確認しておきます。マーカーファイルを消してから関連付けを手動で適用し、ファイルが戻ることを確認します。

手動での適用は、State Manager の画面で関連付けを選び、「関連付けを今すぐ適用」を押します。コマンドの場合は次のとおりです。関連付けの ID は、作成時の出力か State Manager の画面で確認できます。

```bash
aws ssm start-associations-once \
  --association-ids ASSOCIATION_ID \
  --region ap-northeast-1
```

## 運用

運用で発生する作業は、ツールの更新、アカウントの追加、対象の見直しが中心です。

| 場面 | やること |
| --- | --- |
| ツールを更新する | S3 のファイルを新しい版に差し替える。これ以降に起動するサーバーには新しい版が入る |
| 既存サーバーの版も上げる | インストールスクリプトにバージョンの比較を入れる。「入っていなければ入れる」だけの作りでは、導入済みのサーバーは上がらない |
| アカウントを追加する | 追加先に EC2 用ロールと関連付けを作る。踏み台側は、バケットポリシーとドキュメントの共有先の 2 か所に追加先を足す |
| 対象を全サーバーに広げる | 関連付けのターゲットを `Key=InstanceIds,Values=*` に変える。そのアカウントとリージョンで Systems Manager に登録された全サーバーが対象になる |
| 別のロールを使うサーバーを対象にする | そのロールに `AmazonSSMManagedInstanceCore` と S3 読み取りのポリシーを付け、バケットポリシーの `aws:PrincipalArn` にそのロールを加える |
| 失敗を検知する | State Manager の画面で関連付けごとの結果を確認する。通知が必要なら、EventBridge で失敗のイベントを拾う |
| 展開を止める | 関連付けを削除する。以後の実行は止まるが、導入済みのツールは残る |

注意点は 4 つあります。

- 権限: S3 への書き込みと、関連付けの作成や変更は、対象の全サーバーで管理者権限の処理を動かせる操作です。行える人を、信頼できる管理者に限ります（[Creating associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html)）。
- タグ: タグを外したサーバーでは、以後は実行されません（[Understanding targets and rate controls in State Manager associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state-manager-targets-and-rate-controls.html)）。
- ドキュメントの更新: 共有先では常に既定のバージョンが実行され、更新をきっかけにした再実行は起きません。すぐ反映したいときは、子アカウントで関連付けを手動で適用します（[Understanding how State Manager works](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-about.html)）。
- 台数が多い場合: `--max-concurrency` で、同時に実行する台数を調整します。

## つまずきやすい点

うまくいかないときは、関連付けの実行履歴に出るステップごとの結果に原因が出ます。多いのは次の 6 つです。

| 症状 | 主な原因 | 確認すること |
| --- | --- | --- |
| サーバーが Fleet Manager に出てこない | EC2 用ロールが付いていない、SSM への通信経路がない、SSM Agent が動いていない | インスタンスプロファイル、サブネットの経路、SSM Agent の状態 |
| サーバーが関連付けの対象に入らない | タグのキーか値の違い。大文字と小文字も区別される | タグ `SecTools` = `enabled` |
| 関連付けの作成が `InvalidDocument` で失敗する | ドキュメントが未共有、または ARN やリージョンの違い | 共有先のアカウント ID、`--name` の ARN |
| `downloadLinux` か `downloadWindows` が失敗する | バケットポリシーか EC2 用ロールの許可不足 | 両方に `s3:GetObject` と `s3:ListBucket` があるか |
| `installLinux` か `installWindows` が失敗する | インストールスクリプトがエラーで終了 | 実行履歴に出るスクリプトの出力 |
| ドキュメントを更新しても反映されない | 共有先では既定のバージョンだけが実行される | 踏み台側で既定のバージョンを変え、子アカウントで関連付けを手動で適用する |

## 参考資料

- [AWS Systems Manager State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html): State Manager と関連付けの概要、料金
- [Understanding how State Manager works](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-about.html): 関連付けが実行されるタイミング
- [Understanding targets and rate controls in State Manager associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state-manager-targets-and-rate-controls.html): タグによるターゲット指定
- [Creating associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html): 関連付けの作成手順と共有ドキュメントのバージョン
- [create-association](https://docs.aws.amazon.com/cli/latest/reference/ssm/create-association.html): CLI のオプション
- [Reference: Cron and rate expressions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html): スケジュールの書式
- [Command document plugin reference](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-command-ssm-plugin-reference.html): `aws:downloadContent` と `onFailure` の仕様
- [Schemas, features, and examples](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-schemas-features.html): `precondition` の書式
- [Running scripts from Amazon S3](https://docs.aws.amazon.com/en_us/systems-manager/latest/userguide/integration-s3.html): S3 からの取得に必要な権限
- [SSM Agent のソースコード（s3resource.go）](https://github.com/aws/amazon-ssm-agent/blob/mainline/agent/plugins/downloadcontent/s3resource/s3resource.go): フォルダ単位のダウンロードの挙動
- [Sharing SSM documents](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-ssm-sharing.html): 共有の手順と ARN での参照
- [Four ways to grant cross-account access in AWS](https://aws.amazon.com/blogs/security/four-ways-to-grant-cross-account-access-in-aws): クロスアカウントのポリシーの書き方
- [Find AMIs with the SSM Agent preinstalled](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html): SSM Agent 入りの AMI
