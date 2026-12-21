# サービス別名一覧

構成図に書かれたサービスの名前を、CSP の正式名に読み替えるための表。

## 使い方

- 「正式名」の列は、CSP の正式なサービス名。salus_status.md の名前を含む書き方にする。例: salus_status.md が「Simple Storage Service」なら、正式名は「Amazon Simple Storage Service」
- 「略称」の列は、構成図チェック観点一覧.md の「トリガー対象」の列で使っている呼び方。無ければ「-」
- 「別の呼び名」の列は、構成図でよく使われる他の書き方。「、」で区切る。無ければ「-」
- 構成図一覧には「正式名 (略称)」の形で書く。略称が「-」のときは、正式名だけを書く。例: Elastic Load Balancing (ALB)
- 同じ正式名で略称が違う行は、構成図の書き方に合う行を使う。例: 構成図が「NLB」なら Elastic Load Balancing (NLB)
- OS 名の付いたサーバーは、その CSP の仮想マシンの行に読み替える。AWS は Amazon Elastic Compute Cloud (EC2)、Azure は Azure Virtual Machines (Azure VM)、GCP は Compute Engine (GCE)
- 表に無いサービスは、正式名を判断して書く。新しい呼び名が出たら、行を足す
- 「CSP のサービスでないもの」の表にある名前は、正式名を「-」にする
- セルの中に「|」を書かない

## AWS

| 正式名 | 略称 | 別の呼び名 |
|---|---|---|
| Amazon Elastic Compute Cloud | EC2 | Amazon EC2、EC2 インスタンス |
| Amazon EC2 Auto Scaling | Auto Scaling | EC2 Auto Scaling、Auto Scaling Group、ASG、オートスケーリング |
| AWS Lambda | Lambda | Lambda 関数 |
| Amazon Elastic Container Service | ECS | Amazon ECS |
| Amazon Elastic Kubernetes Service | EKS | Amazon EKS |
| AWS Fargate | Fargate | - |
| Amazon Elastic Container Registry | ECR | Amazon ECR |
| AWS Batch | - | Batch |
| AWS Elastic Beanstalk | - | Elastic Beanstalk、Beanstalk |
| AWS App Runner | - | App Runner |
| Amazon Simple Storage Service | S3 | Amazon S3、S3 バケット、S3 Bucket |
| Amazon S3 Glacier | Glacier | S3 Glacier |
| Amazon Elastic Block Store | EBS | Amazon EBS |
| Amazon Elastic File System | EFS | Amazon EFS |
| Amazon FSx | FSx | FSx for Windows File Server、FSx for NetApp ONTAP、FSx for Lustre |
| AWS Backup | - | Backup |
| AWS Storage Gateway | - | Storage Gateway |
| AWS Transfer Family | - | Transfer Family、AWS Transfer for SFTP、SFTP サーバー |
| AWS DataSync | - | DataSync |
| Amazon Relational Database Service | RDS | Amazon RDS、RDS for MySQL、RDS for PostgreSQL、RDS for SQL Server、RDS for Oracle |
| Amazon Aurora | Aurora | Aurora MySQL、Aurora PostgreSQL、Aurora Serverless |
| Amazon DynamoDB | DynamoDB | - |
| Amazon ElastiCache | ElastiCache | ElastiCache for Redis、ElastiCache for Valkey、ElastiCache for Memcached |
| Amazon Redshift | - | Redshift |
| Amazon DocumentDB | - | DocumentDB |
| Amazon Neptune | - | Neptune |
| Amazon MemoryDB | - | MemoryDB、MemoryDB for Redis |
| Amazon OpenSearch Service | OpenSearch | Amazon Elasticsearch Service、Elasticsearch |
| Amazon Virtual Private Cloud | VPC | Amazon VPC |
| Elastic Load Balancing | ALB | Application Load Balancer、アプリケーションロードバランサー |
| Elastic Load Balancing | NLB | Network Load Balancer |
| Elastic Load Balancing | ELB | Elastic Load Balancer、Classic Load Balancer、CLB、ロードバランサー |
| NAT Gateway | - | NAT GW、NATGW、NAT ゲートウェイ |
| Internet Gateway | IGW | インターネットゲートウェイ |
| VPC Endpoint | - | VPC エンドポイント、VPCE、Interface Endpoint、Gateway Endpoint、AWS PrivateLink、PrivateLink |
| Elastic IP アドレス | EIP | Elastic IP |
| Amazon Route 53 | Route 53 | Route53、R53 |
| Amazon CloudFront | CloudFront | - |
| Amazon API Gateway | API Gateway | APIGW、API GW |
| AWS Transit Gateway | TGW | Transit Gateway |
| AWS Direct Connect | DX | Direct Connect |
| AWS Site-to-Site VPN | - | Site-to-Site VPN、VPN 接続、Virtual Private Gateway、VGW |
| AWS Client VPN | - | Client VPN |
| AWS Network Firewall | - | Network Firewall、NFW |
| AWS Global Accelerator | - | Global Accelerator |
| AWS Identity and Access Management | IAM | AWS IAM、IAM ロール、IAM Role |
| AWS IAM Identity Center | - | IAM Identity Center、AWS SSO、AWS Single Sign-On |
| AWS Key Management Service | KMS | AWS KMS |
| AWS Secrets Manager | - | Secrets Manager |
| AWS Certificate Manager | ACM | Certificate Manager |
| AWS WAF | - | WAF、Web Application Firewall |
| AWS Shield | - | Shield、Shield Advanced |
| Amazon GuardDuty | - | GuardDuty |
| AWS Security Hub | - | Security Hub |
| Amazon Inspector | - | Inspector |
| Amazon Macie | - | Macie |
| Amazon Cognito | - | Cognito |
| AWS Directory Service | AWS Managed Microsoft AD | Managed Microsoft AD、AWS Directory Service for Microsoft Active Directory |
| AWS Directory Service | Simple AD | - |
| AWS Directory Service | AD Connector | - |
| AWS CloudHSM | - | CloudHSM |
| Amazon CloudWatch | CloudWatch | CloudWatch Logs、CloudWatch Alarm |
| AWS CloudTrail | - | CloudTrail |
| AWS Config | - | Config |
| AWS Systems Manager | SSM | Systems Manager、System Manager、Session Manager、Parameter Store |
| AWS CloudFormation | CFn | CloudFormation |
| AWS Organizations | - | Organizations |
| AWS Control Tower | - | Control Tower |
| Amazon Simple Queue Service | SQS | Amazon SQS |
| Amazon Simple Notification Service | SNS | Amazon SNS |
| Amazon EventBridge | - | EventBridge、CloudWatch Events |
| AWS Step Functions | - | Step Functions |
| Amazon Simple Email Service | SES | Amazon SES |
| Amazon MQ | - | MQ |
| Amazon Managed Streaming for Apache Kafka | MSK | Amazon MSK |
| Amazon Kinesis Data Streams | Kinesis | Kinesis Data Streams、KDS |
| Amazon Data Firehose | Firehose | Kinesis Data Firehose、Kinesis Firehose |
| Amazon Athena | - | Athena |
| AWS Glue | - | Glue |
| Amazon Elastic MapReduce | EMR | Amazon EMR |
| Amazon QuickSight | - | QuickSight |
| Amazon Bedrock | - | Bedrock |
| Amazon SageMaker | - | SageMaker、SageMaker AI |
| Amazon Textract | - | Textract |
| Amazon Comprehend | - | Comprehend |
| Amazon Rekognition | - | Rekognition |
| Amazon Transcribe | - | Transcribe |
| Amazon Translate | - | Translate |
| Amazon Kendra | - | Kendra |
| AWS CodeCommit | - | CodeCommit |
| AWS CodeBuild | - | CodeBuild |
| AWS CodeDeploy | - | CodeDeploy |
| AWS CodePipeline | - | CodePipeline |
| AWS Amplify | - | Amplify |
| Amazon WorkSpaces | - | WorkSpaces、Workspaces |
| Amazon WorkSpaces Applications | AppStream 2.0 | Amazon AppStream 2.0、AppStream |
| AWS Elastic Disaster Recovery | DRS | Elastic Disaster Recovery、AWS DRS、CloudEndure Disaster Recovery |
| AWS Application Migration Service | MGN | Application Migration Service |
| AWS Database Migration Service | DMS | AWS DMS |

## Azure

| 正式名 | 略称 | 別の呼び名 |
|---|---|---|
| Azure Virtual Machines | Azure VM | VM、仮想マシン、Virtual Machine |
| Azure Virtual Machine Scale Sets | VMSS | Scale Sets、スケールセット |
| Azure App Service | - | App Service、Web Apps、Web App、App Service Plan |
| Azure Functions | - | Functions、Function App、関数アプリ |
| Azure Kubernetes Service | AKS | - |
| Azure Container Apps | ACA | Container Apps |
| Azure Container Instances | ACI | Container Instances |
| Azure Container Registry | ACR | Container Registry |
| Azure Virtual Desktop | AVD | Windows Virtual Desktop、WVD |
| Windows 365 | - | Cloud PC、クラウド PC |
| Azure Batch | - | Batch |
| Azure Virtual Network | VNet | VNET、Virtual Network、仮想ネットワーク |
| Azure Load Balancer | - | Load Balancer、LB、ロードバランサー |
| Azure Application Gateway | - | Application Gateway、AppGW、AGW、App Gateway |
| Azure Front Door | - | Front Door、FrontDoor、AFD |
| Azure Firewall | - | AzFW |
| Azure Web Application Firewall | Azure WAF | WAF |
| Azure Bastion | - | Bastion |
| Azure NAT Gateway | - | NAT Gateway、NAT GW |
| Azure VPN Gateway | - | VPN Gateway、VPN GW、仮想ネットワークゲートウェイ |
| Azure ExpressRoute | - | ExpressRoute、ER |
| Azure DNS | Domain Name Service | DNS ゾーン、Private DNS、プライベート DNS ゾーン |
| Azure Traffic Manager | - | Traffic Manager |
| Azure Private Link | Private Endpoint | Private Link、プライベートエンドポイント、PE |
| Azure Content Delivery Network | Azure CDN | CDN |
| Azure API Management | APIM | API Management |
| Azure Virtual WAN | vWAN | Virtual WAN |
| Azure Public IP アドレス | Public IP | パブリック IP、PIP |
| Azure Storage | Storage Account | ストレージアカウント、Azure Storage Account |
| Azure Blob Storage | - | Blob Storage、Blob、BLOB |
| Azure Files | - | ファイル共有 |
| Azure Data Lake Storage | ADLS | Data Lake Storage、ADLS Gen2 |
| Azure Managed Disks | - | Managed Disk、マネージドディスク、Disks |
| Azure Backup | - | Backup、Recovery Services コンテナー、Recovery Services Vault |
| Azure Site Recovery | ASR | Site Recovery |
| Azure SQL Database | - | SQL Database、Azure SQL、SQL DB |
| Azure SQL Managed Instance | - | SQL Managed Instance、SQL MI、Managed Instance |
| SQL Server on Azure Virtual Machines | - | SQL Server on Azure VM、SQL VM |
| Azure Database for PostgreSQL | - | Azure PostgreSQL、PostgreSQL Flexible Server |
| Azure Database for MySQL | - | Azure MySQL、MySQL Flexible Server |
| Azure Cosmos DB | - | Cosmos DB、CosmosDB |
| Azure Cache for Redis | - | Azure Redis、Redis Cache |
| Azure Managed Redis | - | Managed Redis |
| Azure Synapse Analytics | - | Synapse、Synapse Analytics、SQL Data Warehouse |
| Azure Data Factory | ADF | Data Factory |
| Azure Databricks | - | Databricks |
| Microsoft Fabric | - | Fabric |
| Azure Event Hubs | - | Event Hubs |
| Azure Event Grid | - | Event Grid |
| Azure Service Bus | - | Service Bus |
| Azure Logic Apps | - | Logic Apps |
| Microsoft Entra ID | - | Entra ID、Azure AD、Azure Active Directory、AAD |
| Microsoft Entra Domain Services | - | Entra Domain Services、Azure AD DS、AADDS、Azure Active Directory Domain Services |
| Azure Key Vault | - | Key Vault、KeyVault、AKV |
| Microsoft Defender for Cloud | - | Defender for Cloud、Azure Security Center |
| Microsoft Sentinel | - | Sentinel、Azure Sentinel |
| Azure DDoS Protection | - | DDoS Protection |
| Azure Monitor | - | Monitor |
| Azure Log Analytics | - | Log Analytics、Log Analytics Workspace、Log Analytics ワークスペース |
| Application Insights | - | App Insights |
| Azure Policy | - | Policy |
| Azure Automation | - | Automation |
| Azure DevOps | - | ADO、DevOps |
| Azure Pipelines | - | Pipelines |
| Azure Repos | - | Repos |
| Azure DevTest Labs | - | DevTest Labs |
| Azure OpenAI Service | Azure OpenAI | AOAI |
| Azure AI Search | - | AI Search、Azure Cognitive Search、Cognitive Search |
| Azure AI services | - | AI services、Cognitive Services、Azure Cognitive Services |
| Azure Machine Learning | Azure ML | AML、Machine Learning |
| Azure Communication Services | ACS | Communication Services |
| Azure Static Web Apps | - | Static Web Apps |
| Azure IoT Hub | - | IoT Hub |

## GCP

| 正式名 | 略称 | 別の呼び名 |
|---|---|---|
| Compute Engine | GCE | Google Compute Engine、VM インスタンス |
| Google Kubernetes Engine | GKE | - |
| Cloud Run | - | - |
| Cloud Run functions | Cloud Functions | Google Cloud Functions、GCF |
| App Engine | GAE | Google App Engine |
| Cloud Storage | GCS | Google Cloud Storage、バケット |
| Persistent Disk | - | 永続ディスク、PD |
| Filestore | - | - |
| Cloud SQL | - | CloudSQL |
| Spanner | - | Cloud Spanner |
| Firestore | - | Cloud Firestore |
| Bigtable | - | Cloud Bigtable |
| Memorystore | - | Memorystore for Redis |
| AlloyDB for PostgreSQL | AlloyDB | - |
| BigQuery | BQ | - |
| Virtual Private Cloud | VPC | Google Cloud VPC、VPC ネットワーク |
| Cloud Load Balancing | Cloud Load Balancer | GCLB、ロードバランサ、外部ロードバランサー |
| Cloud CDN | - | - |
| Cloud DNS | - | - |
| Cloud NAT | - | - |
| Cloud VPN | - | - |
| Cloud Interconnect | - | Interconnect、Dedicated Interconnect、Partner Interconnect |
| Google Cloud Armor | Cloud Armor | - |
| Private Service Connect | PSC | - |
| Private Services Access | PSA | プライベート サービス アクセス |
| Identity and Access Management | IAM | Cloud IAM |
| Cloud Key Management Service | Cloud KMS | KMS |
| Secret Manager | - | - |
| Identity-Aware Proxy | IAP | Cloud IAP |
| Security Command Center | SCC | - |
| Cloud Logging | - | Logging、Stackdriver Logging |
| Cloud Monitoring | - | Monitoring、Stackdriver Monitoring |
| Pub/Sub | - | Cloud Pub/Sub、PubSub |
| Dataflow | - | Cloud Dataflow |
| Dataproc | - | - |
| Cloud Composer | - | Composer |
| Vertex AI | - | - |
| Dialogflow CX | - | - |
| Dialogflow (ES) | - | Dialogflow ES |
| Document AI | - | - |
| Cloud Build | - | - |
| Artifact Registry | - | Container Registry、GCR |
| Cloud Scheduler | - | - |
| Cloud Tasks | - | - |
| Apigee | - | Apigee API Management |
| API Gateway | - | - |
| Workflows | - | - |
| Backup and DR Service | - | Backup and DR |

## CSP のサービスでないもの

| 構成図での書き方 | 何か |
|---|---|
| AD、Active Directory、ドメインコントローラー、AD,DNS | オンプレミスの枠にあるときは、オンプレミスの Active Directory |
| DNS、DNS サーバー | オンプレミスの枠にあるときは、オンプレミスの DNS |
| Reverse Proxy、リバースプロキシ、F5 | DCS Hub のリバースプロキシ |
| Proxy、プロキシ | オンプレミスのプロキシ |
| Global WAF、GlobalWAF、グローバルWAF | CSP の外にある WAF |
| GitHub、Git Hub、GitLab | 外部 SaaS |
| Salesforce、ServiceNow、Slack、Box | 外部 SaaS |
| CSW、Cisco Secure Workload、MDE、Microsoft Defender for Endpoint、Qualys、Splunk | サーバーに入れるセキュリティツール |
