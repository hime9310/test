# セキュリティツール自動展開 PoC 設計案

2026年12月21日 · @Grace

## 全体像

踏み台アカウントの Lambda を手動で実行し、子アカウントのサーバーに S3 上のセキュリティツールが入ることを、2 アカウントで確認します。Lambda は命令を出すだけで、ファイルの取得とインストールはサーバー自身が行います。

*Diagram: Lambda は命令を出すだけで、サーバーが自分で S3 から取得する (構成図 · 2 アカウント、4 ステップ)*

Lambda が触れるのは子アカウントの展開用ロールだけで、S3 を読むのはサーバーの EC2 用ロールです。

リージョンは東京（ap-northeast-1）を想定しています。名前はすべて例なので、命名規則に合わせて読み替えてください。

| 作るもの | アカウント | 名前（例） | 役割 |
| --- | --- | --- | --- |
| S3 バケット | 踏み台 | `sectools-dist-987654312345` | ツールとインストールスクリプトの置き場 |
| SSM ドキュメント | 踏み台（子に共有） | `SecTools-Install` | S3 から取得して実行する手順 |
| Lambda 実行ロール | 踏み台 | `SecToolsLambdaRole` | Lambda に子アカウントのロール引き受けを許可 |
| Lambda 関数 | 踏み台 | `sectools-deploy` | ロールを引き受けて SendCommand を実行 |
| 展開用ロール | 子 | `SecToolsDeployRole` | Lambda から引き受けられ、ドキュメントの実行だけを許可 |
| EC2 用ロール | 子 | `SecToolsEc2Role` | サーバーに SSM 接続と S3 読み取りを許可 |
| テスト用サーバー | 子 | 任意 | 展開先（Linux と Windows を 1 台ずつ） |

設計上の決めごとは 3 つです。

- SSM ドキュメントはパラメータを受け取りません。呼び出し側から任意のコマンドや取得先を渡せない作りにします。
- Lambda は、環境変数の許可リストにあるアカウントにだけ実行します。
- S3 を読むのはサーバーの EC2 用ロールだけです。Lambda と展開用ロールには S3 の権限を与えません。

## 踏み台アカウント（987654312345）でやること

踏み台側で作るのは、S3 バケット、SSM ドキュメント、Lambda 実行ロール、Lambda 関数の 4 つです。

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

最初は、疎通確認用の次の 2 ファイルだけを置きます。実ツールへの置き換えは、流れが通ってから行います。

`linux/install.sh`

```bash
#!/bin/bash
# PoC: only proves that download and execution work.
set -euo pipefail
mkdir -p /opt/sectools
echo "deployed $(date -Is) on $(hostname)" > /opt/sectools/poc-marker.txt
echo "--- downloaded files ---"
find . -type f | sort
```

`windows/install.ps1`

```powershell
# PoC: only proves that download and execution work.
$ErrorActionPreference = "Stop"
New-Item -ItemType Directory -Force -Path "C:\ProgramData\SecTools" | Out-Null
"deployed $(Get-Date -Format o) on $env:COMPUTERNAME" | Set-Content "C:\ProgramData\SecTools\poc-marker.txt"
"--- downloaded files ---"
Get-ChildItem -Recurse -File | ForEach-Object { $_.FullName }
```

### 2. バケットポリシー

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

### 3. SSM ドキュメント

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

### 4. Lambda 実行ロール

ロール `SecToolsLambdaRole` には、子アカウントの展開用ロールを引き受ける権限だけを与えます。ログ出力用に、AWS 管理ポリシー `AWSLambdaBasicExecutionRole` も付けます。

信頼ポリシー

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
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
      "Sid": "AssumeDeployRoleInTargetAccounts",
      "Effect": "Allow",
      "Action": "sts:AssumeRole",
      "Resource": "arn:aws:iam::123456789123:role/SecToolsDeployRole"
    }
  ]
}
```

### 5. Lambda 関数

関数 `sectools-deploy` は、受け取ったアカウント ID とインスタンス ID を検証し、子アカウントで SSM ドキュメントを実行します。

| 設定 | 値 |
| --- | --- |
| ランタイム | Python 3.14（`python3.14`） |
| 実行ロール | `SecToolsLambdaRole` |
| タイムアウト | 30 秒（初期値の 3 秒では足りません） |
| 環境変数 `ALLOWED_ACCOUNTS` | `123456789123` |
| 環境変数 `TARGET_ROLE_NAME` | `SecToolsDeployRole` |
| 環境変数 `DOCUMENT_ARN` | `arn:aws:ssm:ap-northeast-1:987654312345:document/SecTools-Install` |

コンソールでは次の順で作ります。

1. Lambda コンソールで「関数の作成」を選び、「一から作成」で関数名とランタイムを入れる。
2. 実行ロールは「既存のロールを使用する」で `SecToolsLambdaRole` を選ぶ。ロールを自動作成すると名前が変わり、子アカウントの信頼ポリシーと合わなくなります。
3. 「コード」タブのエディタに下のコードを貼り、「Deploy」を押す。
4. 「設定」タブの「一般設定」でタイムアウトを 30 秒にし、「環境変数」に上の 3 つを入れる。

イベントの `action` は 2 種類です。`deploy` は実行を依頼してコマンド ID を返し、`status` はそのコマンドの結果を返します。

```python
import json
import os
import re

import boto3

ALLOWED_ACCOUNTS = {a.strip() for a in os.environ["ALLOWED_ACCOUNTS"].split(",") if a.strip()}
TARGET_ROLE_NAME = os.environ["TARGET_ROLE_NAME"]
DOCUMENT_ARN = os.environ["DOCUMENT_ARN"]
REGION = DOCUMENT_ARN.split(":")[3]

INSTANCE_ID = re.compile(r"^i-[0-9a-f]{8,17}$")
COMMAND_ID = re.compile(r"^[0-9a-f-]{36}$")

sts = boto3.client("sts")


def ssm_client(account_id):
    """Assume the deploy role in the target account and return an SSM client."""
    creds = sts.assume_role(
        RoleArn=f"arn:aws:iam::{account_id}:role/{TARGET_ROLE_NAME}",
        RoleSessionName="sectools-deploy",
        DurationSeconds=900,
    )["Credentials"]
    return boto3.client(
        "ssm",
        region_name=REGION,
        aws_access_key_id=creds["AccessKeyId"],
        aws_secret_access_key=creds["SecretAccessKey"],
        aws_session_token=creds["SessionToken"],
    )


def deploy(ssm, instance_id):
    nodes = ssm.describe_instance_information(
        Filters=[{"Key": "InstanceIds", "Values": [instance_id]}]
    )["InstanceInformationList"]
    if not nodes or nodes[0]["PingStatus"] != "Online":
        return {"status": "NOT_READY", "message": "SSM Agent is not online yet. Retry in a few minutes."}
    command = ssm.send_command(
        InstanceIds=[instance_id],
        DocumentName=DOCUMENT_ARN,
        Comment="security tools install",
    )["Command"]
    return {"status": "SENT", "commandId": command["CommandId"]}


def status(ssm, instance_id, command_id):
    invocations = ssm.list_command_invocations(
        CommandId=command_id, InstanceId=instance_id, Details=True
    )["CommandInvocations"]
    if not invocations:
        return {"status": "PENDING"}
    invocation = invocations[0]
    return {
        "status": invocation["Status"],
        "steps": [
            {"name": p["Name"], "status": p["Status"], "output": (p.get("Output") or "")[-1500:]}
            for p in invocation.get("CommandPlugins", [])
        ],
    }


def lambda_handler(event, context):
    action = event.get("action", "deploy")
    account_id = str(event.get("accountId", ""))
    instance_id = str(event.get("instanceId", ""))
    command_id = str(event.get("commandId", ""))

    # Validate everything before touching the target account.
    if action not in ("deploy", "status"):
        raise ValueError(f"unknown action {action!r}")
    if account_id not in ALLOWED_ACCOUNTS:
        raise ValueError(f"accountId {account_id!r} is not in ALLOWED_ACCOUNTS")
    if not INSTANCE_ID.match(instance_id):
        raise ValueError(f"instanceId {instance_id!r} is not a valid EC2 instance ID")
    if action == "status" and not COMMAND_ID.match(command_id):
        raise ValueError("commandId is required when action is status")

    ssm = ssm_client(account_id)
    if action == "deploy":
        result = deploy(ssm, instance_id)
    else:
        result = status(ssm, instance_id, command_id)

    result.update({"action": action, "accountId": account_id, "instanceId": instance_id})
    print(json.dumps(result))
    return result
```

## 子アカウント（123456789123）でやること

子アカウント側で作るのは、展開用ロール、EC2 用ロール、テスト用サーバーの 3 つです。

### 1. 展開用ロール

`SecToolsDeployRole` は、踏み台の Lambda が引き受けるロールです。できることは、共有されたドキュメント 1 本の実行と、結果の参照だけです。

信頼ポリシー（引き受けを許す相手は、踏み台の Lambda 実行ロールだけ）

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::987654312345:root"
      },
      "Action": "sts:AssumeRole",
      "Condition": {
        "ArnEquals": {
          "aws:PrincipalArn": "arn:aws:iam::987654312345:role/SecToolsLambdaRole"
        }
      }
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
      "Sid": "SendOnlyTheInstallDocument",
      "Effect": "Allow",
      "Action": "ssm:SendCommand",
      "Resource": [
        "arn:aws:ssm:ap-northeast-1:987654312345:document/SecTools-Install",
        "arn:aws:ec2:ap-northeast-1:123456789123:instance/*"
      ]
    },
    {
      "Sid": "ReadCommandResults",
      "Effect": "Allow",
      "Action": [
        "ssm:ListCommandInvocations",
        "ssm:DescribeInstanceInformation"
      ],
      "Resource": "*"
    }
  ]
}
```

`ssm:SendCommand` の対象を `SecTools-Install` に限定している点が重要です。`AWS-RunShellScript` などを許すと、このロールで任意のコマンドを実行できてしまいます。

### 2. EC2 用ロール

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

### 3. テスト用サーバー

Linux と Windows を 1 台ずつ起動し、どちらも SSM の管理対象として「オンライン」になることを確認します。

- AMI は Amazon Linux 2023 と、Windows Server 2022 または 2025 を使います。どれも SSM Agent が入っています（[Find AMIs with the SSM Agent preinstalled](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html)）。
- IAM インスタンスプロファイルに `SecToolsEc2Role` を指定します。
- SSM と S3 へ HTTPS で出られるサブネットに置きます。インターネットに出られない場合は、SSM 用のインターフェイスエンドポイントと S3 のゲートウェイエンドポイントが必要です。
- 起動から数分後、Systems Manager の Fleet Manager に表示され、Ping の状態が「オンライン」になれば準備完了です。

## テスト手順

作成は踏み台側と子アカウント側を行き来しますが、次の順で進めれば手戻りがありません。

1. 踏み台: S3 バケットを作り、疎通確認用の `linux/install.sh` と `windows/install.ps1` を置く。
2. 踏み台: `SecToolsLambdaRole` を作る。
3. 子: `SecToolsDeployRole` と `SecToolsEc2Role` を作る。
4. 踏み台: バケットポリシーを設定する。
5. 踏み台: SSM ドキュメントを作り、子アカウントに共有する。
6. 踏み台: Lambda 関数を作り、環境変数とタイムアウトを設定する。
7. 子: テスト用サーバーを起動し、Fleet Manager で「オンライン」を確認する。
8. 踏み台: Lambda を手動で実行する。
9. 子: サーバーにマーカーファイルができたことを確認する。

### Lambda を手動で実行する

Lambda コンソールの「テスト」タブに、関数へ渡す JSON を貼って実行します（[Testing Lambda functions in the console](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html)）。

1. 踏み台アカウントで Lambda コンソールを開き、関数 `sectools-deploy` を選ぶ。
2. 「テスト」タブを開く。
3. 「テストイベント」で「新しいイベントを作成」を選び、イベント名（例: `deploy-linux`）を入れる。
4. イベント JSON の欄に下の `deploy` 用の JSON を貼り、`instanceId` をテスト用サーバーのものに置き換える。
5. 「テスト」を押す。イベントの保存は任意です。
6. 「実行結果」の「詳細」を開き、返り値を確認する。

英語表示では、順に Test、Test event、Create new event、Event JSON、Execution result、Details です。

`deploy` 用のイベント

```json
{
  "action": "deploy",
  "accountId": "123456789123",
  "instanceId": "i-0123456789abcdef0"
}
```

成功すると、次のようにコマンド ID が返ります。

```json
{
  "status": "SENT",
  "commandId": "11111111-2222-3333-4444-555555555555",
  "action": "deploy",
  "accountId": "123456789123",
  "instanceId": "i-0123456789abcdef0"
}
```

`status` が `NOT_READY` の場合は、サーバーがまだ SSM に登録されていません。数分待って、もう一度実行します。

### 結果を確認する

返ってきた `commandId` を入れた次のイベントで、もう一度「テスト」を押します。

```json
{
  "action": "status",
  "accountId": "123456789123",
  "instanceId": "i-0123456789abcdef0",
  "commandId": "11111111-2222-3333-4444-555555555555"
}
```

`status` が `Success` になれば成功です。`steps` には 4 ステップそれぞれの結果と出力が入ります。`InProgress` や `PENDING` の場合は、少し待って再実行します。

サーバー側では、次のファイルができていれば展開まで通っています。Session Manager で接続して確認できます。

| OS | 確認するファイル |
| --- | --- |
| Linux | `/opt/sectools/poc-marker.txt` |
| Windows | `C:\ProgramData\SecTools\poc-marker.txt` |

### コマンドで実行する場合

踏み台アカウントの CloudShell で次を実行します。AWS CLI バージョン 2 では `--cli-binary-format` の指定が必要です（[Invoke a Lambda function synchronously](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html)）。

```bash
aws lambda invoke \
  --function-name sectools-deploy \
  --cli-binary-format raw-in-base64-out \
  --payload '{"action":"deploy","accountId":"123456789123","instanceId":"i-0123456789abcdef0"}' \
  response.json

cat response.json
```

## つまずきやすい点

うまくいかないときは、Lambda の返り値か `steps` の出力に原因が出ます。多いのは次の 6 つです。

| 症状 | 主な原因 | 確認すること |
| --- | --- | --- |
| Lambda が 3 秒で `Task timed out` になる | タイムアウトが初期値の 3 秒のまま（[Configure Lambda function timeout](https://docs.aws.amazon.com/en_us/lambda/latest/dg/configuration-timeout.html)） | 「設定」の「一般設定」でタイムアウトを 30 秒にする |
| `AssumeRole` で `AccessDenied` になる | 信頼ポリシーか Lambda 実行ロールの ARN 違い | 両方のポリシーのアカウント ID とロール名 |
| `status` が `NOT_READY` のまま | サーバーが SSM に登録されていない | EC2 用ロールの付与、SSM への通信経路、SSM Agent の起動 |
| `SendCommand` で `AccessDenied` や `InvalidDocument` になる | ドキュメントが未共有、または ARN やリージョンの違い | 共有先のアカウント ID、環境変数 `DOCUMENT_ARN` |
| `downloadLinux` か `downloadWindows` が失敗する | バケットポリシーか EC2 用ロールの許可不足 | 両方に `s3:GetObject` と `s3:ListBucket` があるか |
| `installLinux` か `installWindows` が失敗する | インストールスクリプトがエラーで終了 | `steps` の `output` に出るスクリプトの出力 |

## 次の段階

疎通が確認できたら、次の 3 つを順に進めます。

- 実ツールへの置き換え: `install.sh` と `install.ps1` に 4 つのツールのサイレントインストールを書きます。導入済みならスキップする作りにし、接続先やトークンなどの秘密情報は Parameter Store か Secrets Manager から取得します。
- アカウントの追加: 追加先に 2 つのロールを作り、踏み台側の 4 か所に追加先を足します。Lambda の `ALLOWED_ACCOUNTS`、Lambda 実行ロールの `Resource`、バケットポリシー、ドキュメントの共有先です。
- 起動方法の追加: 外部システムからは、手動実行と同じ JSON で Lambda を呼び出せます。起動時の自動展開は、同じドキュメントを State Manager の関連付けに登録すれば実現できます。

## 外部から呼び出す場合の改修点と注意点

外部システムから呼び出す場合も、SSM ドキュメント、S3、子アカウント側は変更不要です。改修は、踏み台アカウントの呼び出しの入口と、Lambda のコードの一部に集まります。

| 対象 | 改修 | 内容 |
| --- | --- | --- |
| 呼び出し権限（踏み台） | 追加 | 外部システムが引き受ける呼び出し専用の IAM ロールを作り、許可を `sectools-deploy` への `lambda:InvokeFunction` だけにする。相手が別の AWS アカウントのロールなら、Lambda のリソースベースポリシーで直接許可する方法もある（[Granting Lambda function access to other accounts](https://docs.aws.amazon.com/lambda/latest/dg/permissions-function-cross-account.html)） |
| Lambda のコード | 小改修 | 入力エラーを例外ではなく、`status` が `ERROR` の JSON で返す。依頼元の識別子（申請番号など）を受け取り、ログと SendCommand のコメントに残す |
| 監査ログ（踏み台） | 追加 | CloudTrail のデータイベントで、この関数の `Invoke` を記録する。初期設定では記録されない（[Logging AWS Lambda API calls using AWS CloudTrail](https://docs.aws.amazon.com/lambda/latest/dg/with-cloudtrail.html)） |
| HTTPS の入口（必要な場合だけ） | 追加 | 外部システムが AWS SDK を使えない場合に、API Gateway を Lambda の前に置く |
| SSM ドキュメント、S3、子アカウントの 2 ロール | なし | 手動実行のときと同じものを使う |

注意点は 7 つあります。

- 認証情報: 長期アクセスキーを新しく配りません。外部システムが AWS 上にあればロールを使い、AWS の外にあれば、証明書で一時的な認証情報を得る IAM Roles Anywhere を検討します（[What is IAM Roles Anywhere?](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html)）。関数 URL を認証タイプ `NONE` で公開することは避けます（[Control access to Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html)）。
- 入力: 受け取る項目は `accountId`、`instanceId`、`commandId` のままにします。コマンド、ドキュメント名、取得先を渡せる口は作りません。
- タイミングと結果の受け取り: サーバーの作成直後は `NOT_READY` が返るので、呼び出し側で数分おきに再試行します。結果は 1 回の呼び出しで待たず、`deploy` で受け取った `commandId` で `status` を完了まで繰り返し呼びます。
- エラーの判定: 関数がエラーになっても、呼び出し自体は HTTP 200 で返ります（[Invoke a Lambda function synchronously](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html)）。呼び出し側は、応答の `FunctionError` と返り値の `status` で判定します。
- 再実行: 再試行で二重に実行されても害がないよう、インストールスクリプトを「導入済みならスキップ」にしておきます。
- 通信経路: 外部システムから Lambda の API に届く経路を先に確認します。インターネットを通せない場合は、Lambda のインターフェイス VPC エンドポイントを使います（[Connecting inbound interface VPC endpoints for Lambda](https://docs.aws.amazon.com/us_en/lambda/latest/dg/configuration-vpc-endpoints.html)）。
- 取り決め: イベントと返り値の JSON を仕様として固定します。項目を変えると外部システム側の改修が必要になるため、変更は双方で合わせます。

## 外部から呼び出さず、日本側だけで自動展開する場合の設計

サーバーが起動すると、子アカウントの State Manager が同じ SSM ドキュメントを自動で実行します。Lambda も外部からの呼び出しも不要で、アクセスキーの発行もありません。

### State Manager とは

State Manager は、Systems Manager の機能のひとつです。「どのサーバーに」「どの SSM ドキュメントを」「いつ実行するか」を登録しておくと、AWS が自動で実行します。この登録を「関連付け」と呼びます。追加料金はかかりません（[AWS Systems Manager State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html)）。

関連付けに登録するのは、次の 3 つです。

| 登録するもの | 今回の設定 | 意味 |
| --- | --- | --- |
| ドキュメント | `SecTools-Install`（踏み台から共有されたものを ARN で指定） | 何を実行するか |
| ターゲット | タグ `SecTools` が `enabled` のサーバー | どのサーバーに実行するか |
| スケジュール | 1 日 1 回（`rate(1 day)`） | いつ再実行するか |

関連付けが実行されるタイミングは 3 つあります（[Understanding targets and rate controls in State Manager associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state-manager-targets-and-rate-controls.html)）。

- 関連付けを作成した直後。すでに動いている対象サーバーに実行されます。
- 対象のタグが付いた新しいサーバーが SSM に登録されたとき。これが「起動時の自動展開」にあたります。
- スケジュールの時刻。入っていないサーバーがあれば、ここで入り直します。

### 構成

*Diagram: サーバーの起動をきっかけに、子アカウントの中だけで展開が完結する (構成図 · State Manager 方式、3 ステップ)*

Lambda 関数と 2 つのロールがなくなり、子アカウントに関連付けが 1 つ増えるだけです。

| 作るもの | Lambda で実行する方式 | State Manager の方式 |
| --- | --- | --- |
| S3 バケット、バケットポリシー（踏み台） | 必要 | 必要（変更なし） |
| SSM ドキュメントと共有（踏み台） | 必要 | 必要（変更なし） |
| EC2 用ロール（子） | 必要 | 必要（変更なし） |
| Lambda 関数、Lambda 実行ロール（踏み台） | 必要 | 不要 |
| 展開用ロール（子） | 必要 | 不要 |
| 関連付け（子） | 不要 | 必要（追加） |

### 子アカウントに追加する設定

子アカウントに関連付けを 1 つ作ります。子アカウントの CloudShell で次を実行します（[create-association](https://docs.aws.amazon.com/cli/latest/reference/ssm/create-association.html)）。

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
- `--targets` をタグにしておくと、タグを付けたサーバーだけが対象になります。全サーバーを対象にする場合は `Key=InstanceIds,Values=*` にします。
- コンソールでは、Systems Manager の「State Manager」で「関連付けの作成」を選び、同じ内容を入力します（[Creating associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html)）。

### テスト手順（State Manager 方式）

1. 踏み台側の S3、バケットポリシー、SSM ドキュメントの共有と、子アカウントの `SecToolsEc2Role` を用意する。内容は Lambda 方式と同じです。
2. 子アカウントで関連付けを作成する。
3. タグ `SecTools` = `enabled` と `SecToolsEc2Role` を付けて、テスト用サーバーを起動する。
4. 数分待ち、サーバーにマーカーファイルができたことを確認する。
5. State Manager の画面で、関連付けの実行履歴が成功になっていることを確認する。

### 注意点（State Manager 方式）

- 権限: 関連付けを作れる人は、対象サーバーを管理者権限で操作できることになります。作成できる人を、信頼できる管理者に限ります。
- タグの付け忘れ: タグのないサーバーには入りません。タグを外すと、そのサーバーでは実行されなくなります。
- 定期実行: スケジュールのたびにインストールスクリプトが動きます。「導入済みならスキップ」の作りが前提です。間隔は 30 分以上、31 日未満で指定します（[Reference: Cron and rate expressions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html)）。
- ツールの更新: S3 のファイルを差し替えるだけで、ドキュメントの更新は基本的に不要です。ドキュメントを更新する場合、共有先では常に既定のバージョンが実行され、更新をきっかけにした再実行は起きません。すぐ反映したいときは、子アカウントで関連付けを手動で適用します（[Understanding how State Manager works](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-about.html)）。
- 台数が多い場合: `--max-concurrency` で、同時に実行する台数を調整します。
- 失敗の検知: 結果は State Manager の画面で確認します。通知が必要になったら、EventBridge で失敗のイベントを拾って通知します。

## 参考資料

- [Command document plugin reference](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-command-ssm-plugin-reference.html): `aws:downloadContent` と `onFailure` の仕様
- [Schemas, features, and examples](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-schemas-features.html): `precondition` の書式
- [Running scripts from Amazon S3](https://docs.aws.amazon.com/en_us/systems-manager/latest/userguide/integration-s3.html): S3 からの取得に必要な権限
- [SSM Agent のソースコード（s3resource.go）](https://github.com/aws/amazon-ssm-agent/blob/mainline/agent/plugins/downloadcontent/s3resource/s3resource.go): フォルダ単位のダウンロードの挙動
- [Sharing SSM documents](https://docs.aws.amazon.com/systems-manager/latest/userguide/documents-ssm-sharing.html): 共有の手順と ARN での参照
- [Setting up Run Command](https://docs.aws.amazon.com/systems-manager/latest/userguide/run-command-setting-up.html): `ssm:SendCommand` の権限
- [Four ways to grant cross-account access in AWS](https://aws.amazon.com/blogs/security/four-ways-to-grant-cross-account-access-in-aws): クロスアカウントのポリシーの書き方
- [Lambda runtimes](https://docs.aws.amazon.com/lambda/latest/dg/lambda-runtimes.html): Python ランタイムの一覧
- [Configure Lambda function timeout](https://docs.aws.amazon.com/en_us/lambda/latest/dg/configuration-timeout.html): タイムアウトの初期値
- [Testing Lambda functions in the console](https://docs.aws.amazon.com/lambda/latest/dg/testing-functions.html): コンソールでの手動実行
- [Invoke a Lambda function synchronously](https://docs.aws.amazon.com/lambda/latest/dg/invocation-sync.html): CLI での実行
- [Find AMIs with the SSM Agent preinstalled](https://docs.aws.amazon.com/systems-manager/latest/userguide/ami-preinstalled-agent.html): SSM Agent 入りの AMI

* [Granting Lambda function access to other accounts](https://docs.aws.amazon.com/lambda/latest/dg/permissions-function-cross-account.html): 別アカウントからの呼び出し許可
* [Logging AWS Lambda API calls using AWS CloudTrail](https://docs.aws.amazon.com/lambda/latest/dg/with-cloudtrail.html): Invoke の監査ログ
* [What is IAM Roles Anywhere?](https://docs.aws.amazon.com/rolesanywhere/latest/userguide/introduction.html): AWS の外からの認証
* [Control access to Lambda function URLs](https://docs.aws.amazon.com/lambda/latest/dg/urls-auth.html): 関数 URL の認証タイプ
* [Connecting inbound interface VPC endpoints for Lambda](https://docs.aws.amazon.com/us_en/lambda/latest/dg/configuration-vpc-endpoints.html): インターネットを通さない呼び出し

- [AWS Systems Manager State Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state.html): State Manager と関連付けの概要、料金
- [Understanding how State Manager works](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-about.html): 関連付けが実行されるタイミング
- [Understanding targets and rate controls in State Manager associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-state-manager-targets-and-rate-controls.html): タグによるターゲット指定
- [Creating associations](https://docs.aws.amazon.com/systems-manager/latest/userguide/state-manager-associations-creating.html): 関連付けの作成手順と共有ドキュメントのバージョン
- [create-association](https://docs.aws.amazon.com/cli/latest/reference/ssm/create-association.html): CLI のオプション
- [Reference: Cron and rate expressions for Systems Manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/reference-cron-and-rate-expressions.html): スケジュールの書式
