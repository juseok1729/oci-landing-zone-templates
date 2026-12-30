# OKE

OKE 클러스터를 올릴 네트워크 구성이다. WAF 를 붙일 public LB 를 공용 VCN 에 두고, DRG 를 거쳐 OKE VCN 의 private LB 로 보낸다. NVA 는 없다.

이 폴더에는 설정값(`config/`)만 있다. 리소스는 Terraform 엔진 [oci-landing-zone](https://github.com/juseok1729/oci-landing-zone) 이 만든다. 엔진의 `config/` 자리에 이 폴더의 `config/` 를 넣고 실행한다.

> [!IMPORTANT]
> compartment, VCN, DRG 까지만 만든다. OKE 클러스터, node pool, Load Balancer, WAF, bastion 은 만들지 않으므로 배포 후 따로 만든다.

## 구성

| VCN 파일 | VCN | compartment | CIDR | 실행 |
| --- | --- | --- | --- | --- |
| `hub.yaml` | `shared-vcn` | shared | `10.10.0.0/16` | `make apply-hub` |
| `prod.yaml` | `prod-vcn` | prod | `10.20.0.0/16` | `make apply-prod` |
| `dev.yaml` | `dev-vcn` | nonprod | `10.30.0.0/16` | `make apply-dev` |
| `test.yaml` | `test-vcn` | nonprod | `10.40.0.0/16` | `make apply-test` |

OKE 용 subnet 은 `test-vcn` 에만 있다. `prod-vcn` 과 `dev-vcn` 은 대역만 잡아 둔 빈 VCN 이고 DRG 에도 붙어 있지 않다.

외부 요청 경로는 아래와 같다.

```text
인터넷 → public LB + WAF (shared-vcn, 10.10.2.0/24) → DRG → private LB (test-vcn, 10.40.3.0/24) → node / pod
```

`test-vcn` 의 subnet 은 VCN-native pod networking 기준이다.

| subnet | CIDR | 용도 |
| --- | --- | --- |
| `test-api-endpoint-subnet` | `10.40.0.0/29` | Kubernetes API endpoint (private) |
| `test-node-subnet` | `10.40.1.0/24` | worker node |
| `test-public-lb-subnet` | `10.40.2.0/24` | 인터넷에서 바로 받는 LB |
| `test-private-lb-subnet` | `10.40.3.0/24` | `shared-vcn` 의 public LB 에서 받는 LB |
| `test-bastion-subnet` | `10.40.4.0/24` | bastion (kubectl, node SSH) |
| `test-pod-subnet` | `10.40.32.0/19` | pod |

## 프로젝트 구조

엔진 레포의 구조다. `config/` 만 이 템플릿의 파일로 바뀐다.

```sh
oci-landing-zone/
├── config/                 # ← 이 템플릿의 config/ 를 넣는 자리
│   ├── compartments.yaml
│   ├── drg.yaml            # DRG
│   ├── buckets.yaml        # 지금은 비어 있다
│   └── vcns/
│       ├── hub.yaml        # VCN 1개 = 파일 1개 = stack 1개 (shared-vcn. 파일 이름은 hub 고정)
│       ├── prod.yaml       # hub 외 파일은 전부 spoke (파일 이름 = workspace 이름 = make target)
│       ├── dev.yaml
│       └── test.yaml       # OKE 용 VCN
├── stacks/                 # state 를 나눈 실행 단위 (얇은 루트 모듈)
│   ├── 00-iam/             # compartment (홈 리전)                   state: lz/iam.tfstate
│   ├── 10-hub/             # DRG, shared-vcn, bucket 전부            state: lz/hub.tfstate
│   ├── 20-spoke/           # spoke VCN (workspace 별)                state: tf-state-env/<spoke 이름>/lz/spoke.tfstate
│   ├── 30-nva/             # 이 템플릿에서는 쓰지 않는다
│   └── 40-mon/             # 이 템플릿에서는 쓰지 않는다
├── modules/
│   ├── config/             # YAML 읽기 + 알 수 없는 키(오타) 검사
│   ├── compartments/
│   ├── network/            # VCN, Gateway, DRG, Route table, Security list, NSG, Subnet
│   └── buckets/
├── install.sh              # clone, mise 설치, mise trust 를 한 번에 (curl | sh)
├── launchpad               # 최초 셋업 (launchpad init)
├── mise.toml               # 이 폴더 안에서만 launchpad 를 PATH 에 넣는다
├── tests/                  # install.sh, launchpad 테스트, 테스트용 YAML(fixtures/)
└── Makefile
```

## 실행

### 준비물

- `git`, `make`, `jq`, OCI CLI, Terraform 1.12 이상
- API key 를 쓰는 `~/.oci/config` 프로파일

### 1. 엔진에 config 넣기

```bash
# 엔진과 템플릿을 같은 폴더에 나란히 받는다
curl -fsSL https://raw.githubusercontent.com/juseok1729/oci-landing-zone/main/install.sh | sh
git clone https://github.com/juseok1729/oci-landing-zone-templates.git

cd oci-landing-zone
rm -rf config
cp -R ../oci-landing-zone-templates/templates/oke/config config
```

덮어쓰지 않고 지운 뒤 복사한다. `config/vcns/` 에 남은 파일은 전부 spoke 로 만들어진다.

> [!CAUTION]
> 이미 배포한 환경의 엔진 폴더에서는 `config/` 를 바꾸지 않는다. 같은 state 로 apply 하면 기존 리소스가 삭제되거나 재생성된다. 새로 clone 한 폴더와 새 state 버킷을 쓴다.

### 2. 값 채우기

| 파일 | 키 | 넣을 값 |
| --- | --- | --- |
| `compartments.yaml` | `parent_ocid` | 상위 compartment OCID. 비우면 tenancy(root) 바로 아래에 만든다 |
| `vcns/*.yaml` | `cidrs`, subnet `cidr` | 기존 망과 겹칠 때만 바꾼다. `hub.yaml` 과 `test.yaml` 의 route rule, security list 에 적힌 대역도 같이 바꾼다 |

### 3. 배포

```bash
./launchpad init      # 최초 1회. state 버킷 생성, backend.hcl 과 terraform.tfvars 작성
make init             # stack 마다 terraform init

make apply-iam        # 1. compartment (shared, prod, nonprod)
make apply-hub        # 2. DRG, shared-vcn
make apply-test       # 3. OKE 용 VCN
make apply-prod apply-dev   # (선택) 빈 VCN
```

`make apply-*` 는 plan 을 출력하고 `yes` 입력을 기다린다. 변경 내용만 볼 때는 `make plan-*` 을 쓴다. `make apply-all` 은 쓰지 않는다. `mon.yaml` 이 없어 마지막 mon 단계에서 오류로 멈춘다.

### 4. OKE 만들기

클러스터는 `nonprod` compartment 와 `test-vcn` 에 VCN-native pod networking 으로 만들고, 위 표의 subnet 을 용도대로 고른다.

`type: LoadBalancer` Service 에는 아래 annotation 을 넣는다.

```yaml
metadata:
  annotations:
    oci.oraclecloud.com/security-rule-management-mode: "None"
```

> [!WARNING]
> 이 annotation 이 없으면 OKE 가 Security List 에 규칙을 직접 추가하고, 다음 `make apply-test` 가 그 규칙을 지워 통신이 끊긴다. 필요한 규칙은 `config/vcns/test.yaml` 에 적는다.

### 삭제

OKE 클러스터와 LB 를 먼저 지운 뒤 만든 순서의 역순으로 지운다.

```bash
make destroy-prod destroy-dev   # 만들었을 때만
make destroy-test destroy-hub destroy-iam
```

compartment 는 state 에서만 빠지고 OCI 에 남는다.

## 바꿀 때

- **prod, dev 에도 OKE 올리기**: `test.yaml` 의 내용을 옮기고 이름과 대역을 바꾼다. `hub.yaml` 의 `waf-public-lb-rt` 와 `waf-public-lb-sl` 에도 새 VCN 의 경로와 egress 를 추가한다. `make apply-hub` 다음에 `make apply-<이름>` 을 실행한다.
- **VCN 추가**: `config/vcns/<이름>.yaml` 을 추가하면 `make apply-<이름>` 을 쓸 수 있다.

YAML 키와 예시, 재생성되는 항목은 [엔진 README](https://github.com/juseok1729/oci-landing-zone#readme) 를 본다.
