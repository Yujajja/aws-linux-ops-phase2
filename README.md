# AWS Linux 서버 운영 고도화 실습 - Private Subnet, ASG, Terraform

## 1. 프로젝트 개요

이 프로젝트는 이전 `AWS EC2 기반 Linux 서버 운영 자동화 및 장애 1차 대응 실습`을 확장한 2차 실습입니다.

1차 실습에서는 EC2 2대, ALB, Target Group, CloudWatch Alarm을 구성하여 장애 감지와 1차 복구 흐름을 확인했습니다.

이번 실습에서는 Web EC2를 Private Subnet에 배치하고, ALB를 통해서만 외부 요청이 전달되도록 구성했습니다. 또한 Auto Scaling Group을 활용해 Web EC2 장애 발생 시 새 인스턴스가 자동 생성되는 구조를 확인했습니다.

Terraform을 사용해 VPC, Subnet, Security Group, ALB, Target Group, Launch Template, Auto Scaling Group, CloudWatch Logs, SNS 알림을 코드로 구성하고, 실습 종료 후 `terraform destroy`로 전체 리소스를 정리했습니다.

---

## 2. 프로젝트 목표

- 1차 AWS Linux 운영 실습을 운영 환경에 더 가까운 구조로 확장
- Public Subnet과 Private Subnet 분리 구조 이해
- Bastion Host를 통한 Private EC2 접속 구조 이해
- ALB를 통한 Private Web EC2 트래픽 전달 구성
- Auto Scaling Group을 활용한 EC2 자동 복구 확인
- Launch Template과 User Data를 활용한 서버 초기 설정 자동화
- CloudWatch Logs를 통한 Nginx 접근 로그 수집 확인
- Terraform을 활용한 AWS 인프라 코드화
- 실습 종료 후 리소스 삭제 및 비용 안전 조치 수행

---

## 3. 기술 스택

| 구분 | 기술 |
|---|---|
| Cloud | AWS EC2, VPC, Public Subnet, Private Subnet, NAT Gateway |
| Load Balancing | Application Load Balancer, Target Group |
| Auto Scaling | Auto Scaling Group, Launch Template |
| Security | Security Group, Bastion Host, IAM Role |
| Monitoring | CloudWatch Alarm, CloudWatch Logs |
| Notification | SNS |
| OS | Amazon Linux 2023 |
| Web Server | Nginx |
| IaC | Terraform |
| Tool | PowerShell, VSCode, AWS CLI |
| Documentation | Markdown |

---

## 4. 프로젝트 구조

```text
aws-linux-ops-phase2
├─ docs
│  └─ images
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

![인프라 구성 흐름도](docs/images/00-infra-flow-diagram.png)

사용자 요청 흐름은 다음과 같습니다.

```text
사용자 요청
    ↓
Application Load Balancer
    ↓
Target Group
    ↓
Private Subnet의 Web EC2
    ↓
Nginx
```

운영자 접속 흐름은 다음과 같습니다.

```text
운영자 PC
    ↓
Bastion Host
    ↓
Private Subnet의 Web EC2
```

구성 요약:

```text
VPC
├─ Public Subnet A
│  ├─ ALB
│  ├─ Bastion Host
│  └─ NAT Gateway
│
├─ Public Subnet C
│  └─ ALB
│
├─ Private Subnet A
│  └─ Web EC2
│
├─ Private Subnet C
│  └─ Web EC2
│
└─ Auto Scaling Group
   ├─ Web EC2 1
   └─ Web EC2 2
```

---

## 6. AWS 네트워크 구성

### 6.1 VPC

실습 전용 VPC를 생성하여 Subnet, ALB, Bastion Host, NAT Gateway, Auto Scaling Group을 같은 네트워크 안에서 구성했습니다.

```text
VPC Name: aws-linux-ops-phase2-vpc
CIDR: 10.20.0.0/16
```

### 6.2 Public Subnet

Public Subnet에는 외부와 통신이 필요한 리소스를 배치했습니다.

```text
aws-linux-ops-phase2-public-a
aws-linux-ops-phase2-public-c
```

배치 리소스:

- Application Load Balancer
- Bastion Host
- NAT Gateway

### 6.3 Private Subnet

Private Subnet에는 Web EC2를 배치했습니다.

```text
aws-linux-ops-phase2-private-a
aws-linux-ops-phase2-private-c
```

Web EC2는 Public IP를 갖지 않으며, 외부 사용자는 ALB를 통해서만 접근할 수 있습니다.

### 6.4 Route Table

Public Subnet은 Internet Gateway로 라우팅했습니다.

```text
0.0.0.0/0 → Internet Gateway
```

Private Subnet은 패키지 설치와 CloudWatch Logs 전송을 위해 NAT Gateway로 라우팅했습니다.

```text
0.0.0.0/0 → NAT Gateway
```

![VPC 리소스 맵](docs/images/01-vpc-resource-map.png)

위 리소스 맵을 통해 Public Subnet, Private Subnet, Route Table, Internet Gateway, NAT Gateway가 연결된 구조를 확인했습니다.

---

## 7. 보안 그룹 구성

### 7.1 ALB Security Group

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | 0.0.0.0/0 |

ALB는 외부 사용자의 HTTP 요청을 받는 진입점 역할을 합니다.

### 7.2 Bastion Security Group

| Type | Port | Source |
|---|---:|---|
| SSH | 22 | My Public IP /32 |

Bastion Host는 운영자 PC에서만 SSH 접속할 수 있도록 제한했습니다.

### 7.3 Web Security Group

| Type | Port | Source |
|---|---:|---|
| HTTP | 80 | ALB Security Group |
| SSH | 22 | Bastion Security Group |

Private Web EC2는 외부에서 직접 접근할 수 없고, ALB 또는 Bastion을 통해서만 접근할 수 있도록 구성했습니다.

---

## 8. Terraform 구성

Terraform을 사용해 AWS 인프라를 코드로 구성했습니다.

| 파일 | 역할 |
|---|---|
| provider.tf | AWS Provider 및 기본 태그 설정 |
| variables.tf | 변수 정의 |
| main.tf | 주요 AWS 리소스 정의 |
| outputs.tf | ALB DNS, Bastion IP 등 출력 |
| user_data.sh | Web EC2 초기 설정 스크립트 |
| terraform.tfvars.example | 사용자 설정값 예시 |

실행 흐름:

```bash
terraform fmt
terraform init
terraform validate
terraform plan -out=tfplan
terraform apply "tfplan"
```

실습 종료 후 리소스 정리:

```bash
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
- t3.micro 인스턴스 타입
- 기존 EC2 Key Pair
- Web Security Group
- IAM Instance Profile
- User Data

`user_data.sh`에서는 EC2 생성 시 다음 작업을 자동으로 수행했습니다.

```text
Nginx 설치
CloudWatch Agent 설치
index.html 생성
Nginx 실행 및 부팅 시 자동 실행
Nginx access.log, error.log를 CloudWatch Logs로 전송
```

이를 통해 ASG가 새 EC2를 생성해도 Web 서버가 자동으로 준비되도록 구성했습니다.

---

## 10. ALB와 Target Group 구성

Application Load Balancer를 Public Subnet에 배치하고, Target Group은 Private Subnet의 Web EC2를 대상으로 구성했습니다.

요청 흐름:

```text
사용자 요청
    ↓
ALB
    ↓
Listener
    ↓
Target Group
    ↓
Private Web EC2
```

Health Check 설정:

```text
Health Check Path: /
Protocol: HTTP
Matcher: 200
```

ALB DNS로 접속했을 때 Private Subnet에 있는 Web EC2의 Nginx 페이지가 정상 응답하는 것을 확인했습니다.

---

## 11. Auto Scaling Group 자동 복구 테스트

Auto Scaling Group은 Web EC2를 항상 2대 유지하도록 설정했습니다.

```text
Desired Capacity: 2
Minimum Capacity: 2
Maximum Capacity: 2
```

장애 테스트는 ASG가 관리하는 Web EC2 1대를 종료하는 방식으로 진행했습니다.

```text
Web EC2 1대 종료
    ↓
ASG가 비정상 인스턴스 감지
    ↓
새 EC2 자동 생성
    ↓
Target Group Healthy 복귀
```

![ASG 자동 복구](docs/images/02-asg-auto-recovery.png)

작업 기록에서 기존 EC2가 종료되고, 새 EC2가 자동 생성되는 것을 확인했습니다.

```text
Terminating EC2 instance
Launching a new EC2 instance
```

---

## 12. CloudWatch Logs 구성

Private Subnet의 Web EC2에서 발생하는 Nginx 로그를 CloudWatch Logs로 수집했습니다.

Log Group:

```text
/aws/ec2/aws-linux-ops-phase2/nginx
```

수집 대상:

```text
/var/log/nginx/access.log
/var/log/nginx/error.log
```

ALB 주소로 브라우저 접속 후, CloudWatch Logs에서 Nginx access.log가 수집되는 것을 확인했습니다.

![CloudWatch Logs](docs/images/03-cloudwatch-nginx-logs.png)

로그 이벤트에서 다음 내용을 확인했습니다.

```text
GET / HTTP/1.1
200
Mozilla/5.0
```

이는 사용자가 ALB를 통해 Private EC2의 Nginx에 접속했고, Web 서버가 정상 응답을 반환했음을 의미합니다.

---

## 13. CloudWatch Alarm과 SNS 구성

Target Group의 비정상 인스턴스 수를 감지하기 위해 CloudWatch Alarm을 구성했습니다.

Alarm 설정:

```text
Alarm Name: aws-linux-ops-phase2-unhealthy-host-alarm
Metric: UnHealthyHostCount
Condition: UnHealthyHostCount >= 1
Namespace: AWS/ApplicationELB
```

SNS Topic과 Email Subscription도 Terraform으로 생성했습니다.

```text
SNS Topic: aws-linux-ops-phase2-alarm-topic
```

실습 중 SNS 구독 확인 메일을 수신했고, Confirm subscription을 통해 이메일 알림 수신을 활성화했습니다.

---

## 14. 테스트 시나리오

### 14.1 Terraform 인프라 생성

```bash
terraform plan -out=tfplan
terraform apply "tfplan"
```

결과:

```text
VPC, Subnet, Security Group, ALB, Target Group, ASG, CloudWatch, SNS 생성 성공
```

### 14.2 ALB 접속 확인

ALB DNS로 접속하여 Nginx 웹페이지가 정상 응답하는지 확인했습니다.

결과:

```text
Private EC2 Web Server 정상 응답
```

### 14.3 Target Group Healthy 확인

Target Group에 등록된 Web EC2 2대가 Healthy 상태인지 확인했습니다.

결과:

```text
healthy
healthy
```

### 14.4 Web EC2 1대 장애 재현

ASG가 관리하는 Web EC2 1대를 종료했습니다.

결과:

```text
ASG가 새 EC2 자동 생성
Target Group Healthy 복귀
```

### 14.5 CloudWatch Logs 확인

ALB 주소 접속 후 CloudWatch Logs에서 Nginx access.log를 확인했습니다.

결과:

```text
GET / HTTP/1.1
200
```

### 14.6 리소스 정리

```bash
terraform destroy
```

결과:

```text
Destroy complete! Resources: 30 destroyed.
```

---

## 15. 트러블슈팅

### 15.1 AWS CLI 프로필 문제

Terraform 실행 전 AWS CLI 인증 정보를 확인했을 때 기존 팀원 IAM 사용자로 설정되어 있었습니다.

확인 명령어:

```bash
aws sts get-caller-identity
```

해결:

실습 전용 IAM 사용자를 생성하고 별도 프로필을 설정했습니다.

```bash
aws configure --profile yujin-terraform-practice
```

Terraform 실행 전 PowerShell 세션에 해당 프로필을 지정했습니다.

```powershell
$env:AWS_PROFILE="yujin-terraform-practice"
$env:AWS_DEFAULT_REGION="ap-northeast-2"
```

### 15.2 Terraform 문자열 보간 오류

PowerShell로 Terraform 파일을 작성하는 과정에서 `${var.project_name}` 값이 깨지는 문제가 발생했습니다.

오류 메시지:

```text
Invalid escape sequence
The symbol "-" is not a valid escape sequence selector.
```

원인:

```text
PowerShell에서 Terraform의 ${} 문법이 먼저 해석됨
```

해결:

VSCode에서 Terraform 문법에 맞게 문자열을 수정했습니다.

```hcl
Name = "${var.project_name}-vpc"
```

### 15.3 User Data 변수 충돌

`user_data.sh` 내부의 Shell 변수 `${INSTANCE_ID}`, `${AZ}`를 Terraform이 템플릿 변수로 인식했습니다.

오류 메시지:

```text
vars map does not contain key "INSTANCE_ID"
```

해결:

Terraform 템플릿 안에서 Shell 변수를 유지하기 위해 다음과 같이 수정했습니다.

```bash
${INSTANCE_ID} → $${INSTANCE_ID}
${AZ}          → $${AZ}
```

### 15.4 Launch Template 버전 오류

ASG 생성 중 Launch Template 버전 값이 비어 있는 오류가 발생했습니다.

오류 메시지:

```text
expected length of launch_template.0.version to be in the range (1 - 255)
version = ""
```

해결:

Launch Template 최신 버전을 사용하도록 수정했습니다.

```hcl
version = "$Latest"
```

---

## 16. 비용 및 보안 정리

이번 실습은 NAT Gateway, ALB, EC2, Public IPv4, CloudWatch Logs 등 과금 가능 리소스를 포함했습니다.

실습 종료 후 다음 작업을 수행했습니다.

```text
terraform destroy 실행
Resources: 30 destroyed 확인
terraform state list 결과 비어 있음 확인
AWS 콘솔에서 EC2, ALB, NAT Gateway, VPC 삭제 확인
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

실제 설정값이 들어간 `terraform.tfvars` 대신 `terraform.tfvars.example` 파일만 포함했습니다.

---

## 17. 프로젝트 결과

- 1차 AWS Linux 운영 실습을 Private Subnet 기반 구조로 확장했습니다.
- Public Subnet에는 ALB, Bastion Host, NAT Gateway를 배치했습니다.
- Private Subnet에는 ASG가 생성하는 Web EC2를 배치했습니다.
- ALB를 통해서만 Private Web EC2로 HTTP 요청이 전달되도록 구성했습니다.
- Bastion Host를 통해서만 Private EC2로 SSH 접근할 수 있도록 구성했습니다.
- Launch Template과 User Data로 Web EC2 초기 설정을 자동화했습니다.
- Auto Scaling Group을 통해 Web EC2 2대가 유지되도록 구성했습니다.
- Web EC2 1대를 종료해 장애 상황을 재현했습니다.
- ASG가 새 EC2를 자동 생성하는 Auto Healing 동작을 확인했습니다.
- CloudWatch Logs에서 Nginx access.log 수집을 확인했습니다.
- Terraform으로 AWS 리소스를 생성하고 삭제하는 흐름을 실습했습니다.
- 실습 종료 후 30개 리소스를 삭제하고 Access Key를 정리했습니다.

---

## 18. 프로젝트를 통해 배운 점

이번 실습을 통해 Public Subnet과 Private Subnet을 분리하는 이유를 이해했습니다.

외부와 통신해야 하는 ALB, Bastion Host, NAT Gateway는 Public Subnet에 배치하고, 실제 Web EC2는 Private Subnet에 배치하여 외부에서 직접 접근하지 못하도록 구성했습니다.

또한 ALB와 Target Group을 통해 Private EC2로 트래픽을 전달하고, Health Check를 통해 정상 서버에만 요청이 전달되는 흐름을 확인했습니다.

Auto Scaling Group을 활용해 EC2 1대가 종료되더라도 원하는 용량을 유지하기 위해 새 인스턴스가 자동 생성되는 Auto Healing 구조를 경험했습니다.

User Data를 활용해 새 EC2 생성 시 Nginx와 CloudWatch Agent가 자동 설정되도록 구성하면서, 자동 복구가 제대로 동작하려면 서버 초기 설정도 자동화되어야 한다는 점을 이해했습니다.

마지막으로 Terraform을 사용해 인프라를 코드로 생성하고 삭제하면서 IaC 기반 인프라 관리와 비용 정리 절차의 중요성을 경험했습니다.

---

## 19. 향후 보완점

- Bastion Host 대신 Systems Manager Session Manager 적용
- NAT Gateway 비용 절감을 위한 VPC Endpoint 구성
- Terraform 파일 모듈화
- ALB HTTPS 적용 및 ACM 인증서 연결
- CloudWatch Dashboard 구성
- CPU 사용률 기반 Auto Scaling 정책 추가
- GitHub Actions를 활용한 Terraform plan 자동화
- 운영 Runbook 문서화