# AWS Linux 서버 운영 고도화 실습 - Private Subnet, ASG, Terraform

## 1. 프로젝트 개요

이 프로젝트는 `AWS EC2 기반 Linux 서버 운영 자동화 및 장애 1차 대응 실습`에서 구축한 EC2, ALB, Target Group, CloudWatch Alarm 환경을 운영 환경에 더 가까운 구조로 확장한 2차 실습입니다.

Web EC2를 Private Subnet에 배치하고 외부 요청이 Application Load Balancer를 통해서만 전달되도록 구성했습니다. 운영자는 Public Subnet의 Bastion Host를 거쳐 Private Web EC2에 접속하도록 접근 경로를 분리했습니다.

또한 Auto Scaling Group으로 Web EC2 두 대를 유지하고, 인스턴스 장애 발생 시 새 인스턴스가 자동 생성되는 Auto Healing 흐름을 확인했습니다.

Terraform을 사용해 VPC, Subnet, Route Table, Security Group, ALB, Target Group, Launch Template, Auto Scaling Group, CloudWatch Logs, CloudWatch Alarm과 SNS를 코드로 구성했습니다. 실습 종료 후에는 `terraform destroy`로 생성한 리소스를 정리했습니다.

---

## 2. 프로젝트 목표

- 1차 AWS Linux 운영 실습을 Private Subnet 기반 구조로 확장
- Public Subnet과 Private Subnet의 역할 분리
- Bastion Host를 통한 Private EC2 관리 접속 구성
- ALB를 통한 Private Web EC2 트래픽 전달
- NAT Gateway를 통한 Private EC2 아웃바운드 통신
- Auto Scaling Group을 활용한 EC2 자동 복구 확인
- Launch Template과 User Data를 활용한 서버 초기 설정 자동화
- CloudWatch Logs를 통한 Nginx 로그 수집
- CloudWatch Alarm과 SNS를 활용한 장애 감지 및 알림
- Terraform 기반 인프라 생성·변경·삭제 실습
- 과금 리소스 및 IAM Access Key 정리

---

## 3. 기술 스택

| 구분 | 기술 |
|---|---|
| Cloud | AWS EC2, VPC, Public Subnet, Private Subnet, Internet Gateway, NAT Gateway |
| Load Balancing | Application Load Balancer, Listener, Target Group |
| Auto Scaling | Auto Scaling Group, Launch Template |
| Security | Security Group, Bastion Host, IAM Role, IAM Instance Profile |
| Monitoring | CloudWatch Logs, CloudWatch Alarm |
| Notification | Amazon SNS |
| OS | Amazon Linux 2023 |
| Web Server | Nginx |
| IaC | Terraform |
| Tool | PowerShell, VSCode, AWS CLI, SSH |
| Documentation | Markdown |

---

## 4. 프로젝트 구조

```text
aws-linux-ops-phase2
├─ docs
│  └─ images
│     ├─ 00-infra-flow-diagram.png
│     ├─ 01-vpc-resource-map.png
│     ├─ 02-asg-auto-recovery.png
│     └─ 03-cloudwatch-nginx-logs.png
├─ .gitignore
├─ .terraform.lock.hcl
├─ main.tf
├─ outputs.tf
├─ provider.tf
├─ terraform.tfvars.example
├─ user_data.sh
├─ variables.tf
└─ README.md
```

---

## 5. 인프라 구성 흐름

![AWS Linux 서버 운영 고도화 인프라 구성 흐름도](./docs/images/00-infra-flow-diagram.png)

### 5.1 사용자 요청 흐름

외부 사용자의 HTTP 요청은 Public Subnet A/C에 연결된 Application Load Balancer로 전달됩니다. ALB Listener는 요청을 Target Group으로 전달하고, Target Group은 Health Check를 통과한 Private Web EC2에 요청을 분산합니다.

```text
사용자
  ↓
Application Load Balancer
  ↓
Listener
  ↓
Target Group
  ↓
Web EC2-1 / Web EC2-2
  ↓
Nginx
```

### 5.2 운영자 관리 접속 흐름

Private Web EC2에는 Public IP를 할당하지 않았습니다. 운영자는 자신의 공인 IP에서 Public Subnet A의 Bastion Host에 접속한 뒤 Private Web EC2로 이동합니다.

```text
운영자
  ↓
Bastion Host
  ↓
Private Web EC2
```

### 5.3 아웃바운드 통신 흐름

Private Subnet의 Web EC2가 패키지 설치 또는 외부 서비스 통신이 필요할 때 Public Subnet A의 NAT Gateway를 사용합니다.

```text
Web EC2-1 / Web EC2-2
  ↓
Private Route Table
  ↓
NAT Gateway
  ↓
Public Route Table
  ↓
Internet Gateway
  ↓
Internet
```

대표 이미지에서는 Route Table을 생략하고 다음과 같이 단순화했습니다.

```text
Web EC2
  ↓
NAT Gateway
  ↓
Internet Gateway
  ↓
Internet
```

### 5.4 로그 수집 흐름

Auto Scaling Group이 생성한 Web EC2에서 발생하는 Nginx 로그를 CloudWatch Logs로 전송했습니다.

```text
Web EC2-1 / Web EC2-2
  ↓
CloudWatch Agent
  ↓
CloudWatch Logs
```

수집 대상:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

### 5.5 장애 감지 및 알림 흐름

CloudWatch Alarm은 Target Group의 `UnHealthyHostCount` 지표를 감시합니다. 비정상 대상이 1대 이상 발생하면 SNS를 통해 이메일 알림을 전송하도록 구성했습니다.

```text
Target Group
  ↓
CloudWatch Alarm
  ↓
SNS 이메일 알림
```

### 5.6 인프라 구성 요약

```text
VPC 10.20.0.0/16
├─ Public Subnet A 10.20.1.0/24
│  ├─ Bastion Host
│  ├─ NAT Gateway
│  └─ ALB 연결
│
├─ Public Subnet C 10.20.2.0/24
│  └─ ALB 연결
│
├─ Application Load Balancer
│  └─ Public Subnet A / C 사용
│
├─ Target Group
│  └─ Private Web EC2 연결
│
├─ Private Subnet A 10.20.11.0/24
│  └─ Web EC2-1 / Nginx
│
├─ Private Subnet C 10.20.12.0/24
│  └─ Web EC2-2 / Nginx
│
└─ Auto Scaling Group
   └─ Web EC2 2대 유지
```

---

## 6. AWS 네트워크 구성

### 6.1 VPC

실습 전용 VPC 안에 Public Subnet 2개와 Private Subnet 2개를 구성했습니다.

```text
VPC Name: aws-linux-ops-phase2-vpc
CIDR: 10.20.0.0/16
```

### 6.2 Public Subnet

두 개의 Public Subnet을 서로 다른 가용 영역에 구성했습니다.

| Subnet | CIDR | 주요 역할 |
|---|---:|---|
| Public Subnet A | `10.20.1.0/24` | Bastion Host, NAT Gateway, ALB 연결 |
| Public Subnet C | `10.20.2.0/24` | ALB 연결 |

Application Load Balancer는 Public Subnet A와 C를 함께 사용합니다. Bastion Host와 NAT Gateway는 Public Subnet A에 배치했습니다.

### 6.3 Private Subnet

Web EC2는 Public IP가 없는 Private Subnet에 배치했습니다.

| Subnet | CIDR | 배치 리소스 |
|---|---:|---|
| Private Subnet A | `10.20.11.0/24` | Web EC2-1 |
| Private Subnet C | `10.20.12.0/24` | Web EC2-2 |

외부 사용자는 Private Web EC2에 직접 접근할 수 없으며, HTTP 요청은 ALB를 통해서만 전달됩니다.

### 6.4 Route Table

Public Subnet은 Internet Gateway를 기본 경로로 사용합니다.

```text
0.0.0.0/0 → Internet Gateway
```

Private Subnet은 NAT Gateway를 기본 경로로 사용합니다.

```text
0.0.0.0/0 → NAT Gateway
```

이를 통해 Private Web EC2는 외부에서 직접 접근받지 않으면서도 패키지 설치와 CloudWatch Logs 전송을 위한 아웃바운드 통신을 수행할 수 있습니다.

![VPC 리소스 맵](./docs/images/01-vpc-resource-map.png)

---

## 7. 보안 그룹 구성

### 7.1 ALB Security Group

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | `0.0.0.0/0` |

ALB는 외부 사용자의 HTTP 요청을 받는 공개 진입점입니다.

### 7.2 Bastion Security Group

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | 운영자 공인 IP `/32` |

Bastion Host의 SSH 접근은 운영자 공인 IP로 제한했습니다.

### 7.3 Web Security Group

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | ALB Security Group |
| SSH | 22 | Bastion Security Group |

Private Web EC2의 HTTP 접근은 ALB Security Group에서만 허용하고, SSH 접근은 Bastion Security Group에서만 허용했습니다.

```text
사용자 → ALB → Web EC2
운영자 → Bastion Host → Web EC2
```

---

## 8. Terraform 구성

Terraform을 사용해 AWS 인프라를 코드로 구성했습니다.

| 파일 | 역할 |
|---|---|
| `provider.tf` | AWS Provider 및 기본 태그 설정 |
| `variables.tf` | 프로젝트 변수 정의 |
| `main.tf` | 주요 AWS 리소스 정의 |
| `outputs.tf` | ALB DNS, Bastion Public IP 등 출력 |
| `user_data.sh` | Web EC2 초기 설정 스크립트 |
| `terraform.tfvars.example` | 사용자 입력값 예시 |
| `.terraform.lock.hcl` | Provider 버전 잠금 |
| `.gitignore` | 민감 정보와 Terraform 상태 파일 제외 |

Terraform 실행 흐름:

```powershell
terraform fmt
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply "tfplan"
```

실습 종료 후 리소스 정리:

```powershell
terraform destroy
```

삭제 결과:

```text
Destroy complete! Resources: 30 destroyed.
```

---

## 9. Launch Template과 User Data

Auto Scaling Group이 Web EC2를 생성할 때 Launch Template을 사용하도록 구성했습니다.

Launch Template에는 다음 설정을 포함했습니다.

- Amazon Linux 2023 AMI
- `t3.micro` 인스턴스 타입
- EC2 Key Pair
- Web Security Group
- IAM Instance Profile
- User Data
- 최신 Launch Template 버전 사용

`user_data.sh`에서는 인스턴스 생성 시 다음 작업을 자동으로 수행합니다.

```text
Nginx 설치
CloudWatch Agent 설치
index.html 생성
Nginx 실행
Nginx 부팅 시 자동 실행
CloudWatch Agent 설정
Nginx access.log 전송
Nginx error.log 전송
```

이를 통해 장애로 인해 새 EC2가 생성되더라도 Web 서버와 로그 수집 환경이 자동으로 준비되도록 구성했습니다.

---

## 10. ALB와 Target Group 구성

Application Load Balancer는 Public Subnet A와 C를 사용합니다.

```text
ALB Type: Application
Scheme: Internet-facing
Listener Protocol: HTTP
Listener Port: 80
```

요청 흐름:

```text
사용자 요청
  ↓
Application Load Balancer
  ↓
HTTP Listener
  ↓
Target Group
  ↓
Private Web EC2
```

Target Group Health Check 설정:

```text
Protocol: HTTP
Port: 80
Path: /
Matcher: 200
Interval: 30초
Timeout: 5초
Healthy Threshold: 2
Unhealthy Threshold: 2
```

ALB DNS 주소로 접속해 Private Web EC2의 Nginx 페이지가 정상적으로 응답하는 것을 확인했습니다.

---

## 11. Auto Scaling Group 자동 복구

Auto Scaling Group은 두 Private Subnet을 사용하며 Web EC2를 항상 두 대 유지하도록 구성했습니다.

```text
Desired Capacity: 2
Minimum Capacity: 2
Maximum Capacity: 2
Health Check Type: ELB
Health Check Grace Period: 180초
```

장애 테스트:

```text
Web EC2 1대 종료
  ↓
ASG가 원하는 용량과 현재 용량 차이 감지
  ↓
새 EC2 자동 생성
  ↓
User Data 자동 실행
  ↓
Target Group 등록
  ↓
Health Check 통과
```

![Auto Scaling Group 자동 복구](./docs/images/02-asg-auto-recovery.png)

작업 기록에서 기존 EC2가 종료되고 새 EC2가 자동 생성되는 것을 확인했습니다.

```text
Terminating EC2 instance
Launching a new EC2 instance
```

---

## 12. CloudWatch Logs 구성

Private Web EC2에서 발생하는 Nginx 로그를 CloudWatch Logs로 수집했습니다.

Log Group:

```text
/aws/ec2/aws-linux-ops-phase2/nginx
```

수집 대상:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

ALB 주소로 접속한 뒤 CloudWatch Logs에서 다음과 같은 로그 이벤트를 확인했습니다.

```text
GET / HTTP/1.1
200
Mozilla/5.0
```

이는 사용자의 요청이 ALB와 Target Group을 거쳐 Private Web EC2의 Nginx에 전달되고 정상 응답이 반환되었음을 의미합니다.

![CloudWatch Nginx 로그 수집](./docs/images/03-cloudwatch-nginx-logs.png)

---

## 13. CloudWatch Alarm과 SNS 구성

Target Group에 등록된 비정상 인스턴스 수를 감지하기 위해 CloudWatch Alarm을 구성했습니다.

```text
Alarm Name: aws-linux-ops-phase2-unhealthy-host-alarm
Namespace: AWS/ApplicationELB
Metric: UnHealthyHostCount
Statistic: Maximum
Period: 60초
Evaluation Periods: 1
Condition: UnHealthyHostCount >= 1
```

Alarm 발생 시 SNS Topic을 통해 이메일 알림을 전송하도록 구성했습니다.

```text
SNS Topic: aws-linux-ops-phase2-alarm-topic
Protocol: Email
```

SNS 구독 확인 메일에서 `Confirm subscription`을 선택해 알림 수신을 활성화했습니다.

---

## 14. 테스트 시나리오

### 14.1 Terraform 인프라 생성

```powershell
terraform plan -out=tfplan
terraform apply "tfplan"
```

결과:

```text
VPC, Subnet, Route Table, Security Group 생성
Internet Gateway, NAT Gateway 생성
ALB, Listener, Target Group 생성
Launch Template, Auto Scaling Group 생성
CloudWatch Logs, Alarm, SNS 생성
```

### 14.2 ALB 접속 확인

ALB DNS 주소로 접속해 Nginx 웹페이지가 정상 응답하는지 확인했습니다.

```text
Private Web EC2 정상 응답
HTTP 200
```

### 14.3 Target Group 상태 확인

Target Group에 등록된 Web EC2 두 대의 상태를 확인했습니다.

```text
Web EC2-1: healthy
Web EC2-2: healthy
```

### 14.4 자동 복구 테스트

ASG가 관리하는 Web EC2 한 대를 종료했습니다.

```text
기존 EC2 종료
  ↓
새 EC2 자동 생성
  ↓
Target Group 등록
  ↓
Healthy 상태 복귀
```

### 14.5 CloudWatch Logs 확인

ALB 주소에 접속한 후 CloudWatch Logs에서 Nginx 접근 로그를 확인했습니다.

```text
GET / HTTP/1.1
200
```

### 14.6 리소스 정리

```powershell
terraform destroy
terraform state list
```

결과:

```text
Destroy complete! Resources: 30 destroyed.
terraform state list 결과 없음
```

---

## 15. 트러블슈팅

### 15.1 AWS CLI 프로필 문제

#### 문제

Terraform 실행 전 AWS CLI 인증 정보를 확인했을 때 기존 팀원 IAM 사용자로 설정되어 있었습니다.

```powershell
aws sts get-caller-identity
```

#### 해결

실습 전용 IAM 사용자를 생성하고 별도 AWS CLI 프로필을 구성했습니다.

```powershell
aws configure --profile yujin-terraform-practice

$env:AWS_PROFILE="yujin-terraform-practice"
$env:AWS_DEFAULT_REGION="ap-northeast-2"
```

---

### 15.2 Terraform 문자열 보간 오류

#### 문제

PowerShell에서 Terraform 파일을 작성하는 과정에서 `${var.project_name}`이 PowerShell 문법으로 먼저 해석됐습니다.

```text
Invalid escape sequence
The symbol "-" is not a valid escape sequence selector.
```

#### 해결

VSCode에서 Terraform 문법에 맞게 문자열을 수정했습니다.

```hcl
Name = "${var.project_name}-vpc"
```

---

### 15.3 User Data 변수 충돌

#### 문제

`user_data.sh`의 Shell 변수 `${INSTANCE_ID}`, `${AZ}`를 Terraform이 Template 변수로 인식했습니다.

```text
vars map does not contain key "INSTANCE_ID"
```

#### 해결

Terraform Template 안에서 Shell 변수를 유지하도록 `$${}` 형식으로 수정했습니다.

```text
${INSTANCE_ID} → $${INSTANCE_ID}
${AZ}          → $${AZ}
```

---

### 15.4 Launch Template 버전 오류

#### 문제

ASG 생성 중 Launch Template 버전 값이 비어 있다는 오류가 발생했습니다.

```text
expected length of launch_template.0.version to be in the range (1 - 255)
version = ""
```

#### 해결

Launch Template의 최신 버전을 사용하도록 수정했습니다.

```hcl
version = "$Latest"
```

---

## 16. 비용 및 보안 정리

이번 실습은 다음과 같은 과금 가능 리소스를 포함했습니다.

```text
NAT Gateway
Application Load Balancer
EC2
Public IPv4
Elastic IP
CloudWatch Logs
```

실습 종료 후 다음 작업을 수행했습니다.

```text
terraform destroy 실행
30개 리소스 삭제 확인
terraform state list 결과 없음 확인
AWS 콘솔에서 리소스 삭제 확인
IAM Access Key 삭제
```

GitHub에 민감한 파일이 올라가지 않도록 `.gitignore`를 구성했습니다.

```gitignore
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
tfplan*
crash.log
crash.*.log
*.pem
*.key
.env
.DS_Store
```

실제 설정값이 들어간 `terraform.tfvars`는 업로드하지 않고 `terraform.tfvars.example`만 저장했습니다.

---

## 17. 프로젝트 결과

- Public Subnet과 Private Subnet을 분리했습니다.
- ALB 한 개가 Public Subnet A/C를 사용하도록 구성했습니다.
- Bastion Host와 NAT Gateway를 Public Subnet A에 배치했습니다.
- Web EC2를 Private Subnet A/C에 배치했습니다.
- Web EC2에 Public IP가 할당되지 않도록 구성했습니다.
- HTTP 요청이 ALB를 통해서만 Web EC2에 전달되도록 제한했습니다.
- SSH 접속이 Bastion Host를 통해서만 가능하도록 제한했습니다.
- NAT Gateway를 통해 Private EC2의 아웃바운드 통신을 구성했습니다.
- Launch Template과 User Data로 Web 서버 초기 설정을 자동화했습니다.
- Auto Scaling Group으로 Web EC2 두 대를 유지했습니다.
- EC2 종료 장애를 재현하고 새 인스턴스 자동 생성을 확인했습니다.
- Nginx 로그가 CloudWatch Logs에 수집되는 것을 확인했습니다.
- `UnHealthyHostCount` 기반 CloudWatch Alarm과 SNS 알림을 구성했습니다.
- Terraform으로 AWS 인프라를 생성하고 삭제했습니다.
- 실습 종료 후 리소스와 IAM Access Key를 정리했습니다.

---

## 18. 프로젝트를 통해 배운 점

Public Subnet과 Private Subnet을 분리해 외부에 공개해야 하는 리소스와 내부에서만 동작해야 하는 리소스의 역할을 구분할 수 있었습니다.

Application Load Balancer는 두 Public Subnet을 사용하고, 실제 Web EC2는 Private Subnet에 배치함으로써 외부 사용자가 EC2에 직접 접근하지 못하도록 구성했습니다.

Private EC2의 관리 접속은 Bastion Host를 거치도록 제한하고, 외부로 나가는 통신은 NAT Gateway를 사용하도록 구성하면서 인바운드 접근과 아웃바운드 통신의 차이를 이해했습니다.

Auto Scaling Group과 Launch Template을 함께 사용해 인스턴스가 종료되어도 새 EC2가 자동으로 생성되고 동일한 서버 설정이 다시 적용되는 Auto Healing 구조를 경험했습니다.

또한 CloudWatch Logs, CloudWatch Alarm과 SNS를 활용해 로그 수집과 지표 기반 장애 알림이 서로 다른 운영 흐름이라는 점을 확인했습니다.

마지막으로 Terraform을 사용해 인프라를 코드로 생성하고 삭제하면서 IaC 기반 변경 관리와 비용 정리 절차의 중요성을 이해했습니다.

---

## 19. 확장 방향

- Bastion Host 대신 AWS Systems Manager Session Manager 적용
- NAT Gateway 비용 절감을 위한 VPC Endpoint 구성
- Terraform 파일 모듈화
- Dev·Stage·Prod 환경 분리
- ALB HTTPS Listener와 ACM 인증서 연결
- CloudWatch Dashboard 구성
- CPU 사용률 기반 Dynamic Scaling Policy 추가
- GitHub Actions를 활용한 Terraform 검사 자동화
- Terraform Backend와 State Lock 구성
- 운영 Runbook 문서화