# Hub and Spoke with NVA

모든 트래픽을 hub 의 NVA(VyOS)로 모아 검사하는 hub-spoke 구성이다. spoke 의 인터넷 아웃바운드와 spoke 간 통신이 전부 NVA 를 거친다.

이 폴더에는 설정값(`config/`)만 있다. 리소스는 Terraform 엔진 [oci-landing-zone](https://github.com/juseok1729/oci-landing-zone) 이 만든다. 엔진의 `config/` 자리에 이 폴더의 `config/` 를 넣고 실행한다.

## 구성

| VCN 파일 | VCN | compartment | CIDR | 실행 |
| --- | --- | --- | --- | --- |
| `hub.yaml` | `HUB_VCN` | HUB | `10.0.0.0/16` | `make apply-hub` |
| `ec-prd.yaml` | `EC_PRD_VCN` | E-COMMERCE | `10.1.0.0/16` | `make apply-ec-prd` |
| `ec-dev.yaml` | `EC_DEV_VCN` | E-COMMERCE | `10.2.0.0/16` | `make apply-ec-dev` |
| `mgmt.yaml` | `MGMT_VCN` | MGMT | `10.3.0.0/16` | `make apply-mgmt` |
| `erp-prd.yaml` | `ERP_PRD_VCN` | ERP | `10.4.0.0/16` | `make apply-erp-prd` |
| `erp-dev.yaml` | `ERP_DEV_VCN` | ERP | `10.5.0.0/16` | `make apply-erp-dev` |

- **NVA** (`nvas.yaml`): VyOS VM 1대, VNIC 4개 (mgmt, untrust, trust, ha). spoke 트래픽은 trust 의 `10.0.16.160` 으로 들어온다.
- **모니터링** (`mon.yaml`): MGMT 의 VM 1대에 Prometheus, Grafana 를 띄우고 NVA 지표를 수집한다. 공인 IP 가 없어 OCI Bastion 으로 접속한다.
- **OCI 서비스**: spoke 마다 자기 Service Gateway 로 나간다 (i.e., hub 를 거치지 않는다).

WAF(WAPPLES) 인스턴스, 본사 IPSec, syslog 를 bucket 으로 보내는 Service Connector, DNS resolver endpoint 는 만들지 않는다. 이를 위한 subnet, route table, NSG, bucket 만 준비돼 있다.

## 프로젝트 구조

엔진 레포의 구조다. `config/` 만 이 템플릿의 파일로 바뀐다.

```sh
oci-landing-zone/
├── config/                 # ← 이 템플릿의 config/ 를 넣는 자리
│   ├── compartments.yaml
│   ├── drg.yaml            # DRG, DRG route table
│   ├── buckets.yaml
│   ├── nvas.yaml           # NVA(VyOS) 인스턴스, VNIC
│   ├── mon.yaml            # 모니터링 VM (Prometheus, Grafana)
│   └── vcns/
│       ├── hub.yaml        # VCN 1개 = 파일 1개 = stack 1개 (파일 이름은 hub 고정)
│       ├── ec-prd.yaml     # hub 외 파일은 전부 spoke (파일 이름 = workspace 이름 = make target)
│       ├── ec-dev.yaml
│       ├── erp-prd.yaml
│       ├── erp-dev.yaml
│       └── mgmt.yaml
├── stacks/                 # state 를 나눈 실행 단위 (얇은 루트 모듈)
│   ├── 00-iam/             # compartment (홈 리전)                   state: lz/iam.tfstate
│   ├── 10-hub/             # DRG, HUB_VCN, bucket 전부               state: lz/hub.tfstate
│   ├── 20-spoke/           # spoke VCN (workspace 별)                state: tf-state-env/<spoke 이름>/lz/spoke.tfstate
│   ├── 30-nva/             # NVA 인스턴스, VNIC, reserved IP         state: lz/nva.tfstate
│   │   ├── vyos.sh.tftpl   # VyOS 설정 템플릿 (make configure-nva)
│   │   ├── configure.sh    # SSH 로 설정 적용
│   │   └── vnic/           # secondary VNIC 을 순서대로 붙이는 module
│   └── 40-mon/             # 모니터링 VM, NSG, OCI Bastion           state: lz/mon.tfstate
│       └── cloud-init.yaml.tftpl     # Prometheus, Grafana 컨테이너
├── modules/
│   ├── config/             # YAML 읽기 + 알 수 없는 키(오타) 검사
│   ├── compartments/
│   ├── network/            # VCN, Gateway, DRG, Route table, Security list, NSG, Subnet
│   └── buckets/
├── install.sh              # clone, mise 설치, mise trust 를 한 번에 (curl | sh)
├── launchpad               # 최초 셋업 (launchpad init)
├── mise.toml               # 이 폴더 안에서만 launchpad 를 PATH 에 넣는다
├── tests/                  # install.sh, launchpad 테스트, 테스트용 YAML(fixtures/)
├── .env.local              # NVA_PASS (직접 만든다. git 에 올리지 않음)
└── Makefile
```

## 실행

### 준비물

- `git`, `make`, `jq`, OCI CLI, Terraform 1.12 이상
- API key 를 쓰는 `~/.oci/config` 프로파일
- 배포할 리전에 올려 둔 VyOS custom image (사용자 `vyos`, SSH 비밀번호 인증)

### 1. 엔진에 config 넣기

```bash
# 엔진과 템플릿을 같은 폴더에 나란히 받는다
curl -fsSL https://raw.githubusercontent.com/juseok1729/oci-landing-zone/main/install.sh | sh
git clone https://github.com/juseok1729/oci-landing-zone-templates.git

cd oci-landing-zone
rm -rf config
cp -R ../oci-landing-zone-templates/templates/hub-and-spoke-with-nva/config config
```

기존 `config/` 를 지우지 않고 덮어쓰면 엔진의 `prod.yaml`, `dev.yaml`, `test.yaml` 이 남아 spoke 로 같이 만들어진다.

> [!CAUTION]
> 이미 배포한 환경의 엔진 폴더에서는 `config/` 를 바꾸지 않는다. 같은 state 로 apply 하면 기존 리소스가 삭제되거나 재생성된다. 새로 clone 한 폴더와 새 state 버킷을 쓴다.

### 2. 값 채우기

| 파일 | 키 | 넣을 값 |
| --- | --- | --- |
| `compartments.yaml` | `parent_ocid` | 상위 compartment OCID. 비우면 tenancy(root) 바로 아래에 만든다 |
| `nvas.yaml` | `image` | VyOS custom image OCID (필수. 지금 값은 placeholder 다) |
| `mon.yaml` | `ssh_key_file` | Bastion session 과 VM 에 쓸 공개키 경로 |
| `mon.yaml` | `bastion_from` | Bastion 에 접속할 공인 대역. 기본값 `0.0.0.0/0` 을 사무실 IP 등으로 좁힌다 |
| `mon.yaml`, `vcns/*.yaml` | `192.168.10.0/24` | 본사(HQ) 내부망 대역. 실제 대역으로 모두 바꾼다 |
| `buckets.yaml` | 버킷 이름 | Object Storage namespace 안에서 겹치지 않는 이름 |

NVA 의 SSH 비밀번호는 엔진 레포 루트의 `.env.local` 에 둔다.

```bash
# .env.local
NVA_PASS="<vyos 사용자 비밀번호>"
```

> [!WARNING]
> NVA 의 관리 subnet(`HUB_FW_MGMT_PUB_SBN`)은 public 이고 Default Security List 를 쓰므로 SSH 22 가 인터넷 전체에 열린다. 비밀번호 인증이라 위험하다. `security_lists` 에서 `default` 를 빼고, `HUB_FW_MGMT_SL` 에 작업자 IP 의 22 번 ingress 와 필요한 egress 를 적는다.

### 3. 배포

```bash
./launchpad init      # 최초 1회. state 버킷 생성, backend.hcl 과 terraform.tfvars 작성
make init             # stack 마다 terraform init

make apply-iam        # 1. compartment
make apply-hub        # 2. DRG, HUB_VCN, bucket
make apply-ec-prd apply-ec-dev apply-erp-prd apply-erp-dev apply-mgmt   # 3. spoke (순서 무관)
make apply-nva        # 4. NVA 인스턴스
make configure-nva    # 5. VyOS 설정 (SSH)
make apply-hub        # 6. NVA 로 보내는 route rule 이 켜진다
make apply-mon        # 7. 모니터링 VM
```

`make apply-*` 는 plan 을 출력하고 `yes` 입력을 기다린다. 변경 내용만 볼 때는 `make plan-*` 을 쓴다.

> [!IMPORTANT]
> `make apply-all` 대신 위 순서를 따른다. 모니터링 VM 은 첫 부팅 때 NVA 를 거쳐 컨테이너 이미지를 받으므로 5, 6번이 먼저 끝나야 한다. 5번 전에 6번을 실행하면 설정이 없는 NVA 로 트래픽이 가서 spoke 통신이 끊긴다.

### 4. 확인

```bash
terraform -chdir=stacks/30-nva output nva_vnics            # VNIC 별 IP, MAC
terraform -chdir=stacks/40-mon output -raw grafana_tunnel  # Grafana 터널 명령
```

터널을 연 뒤 `http://localhost:3000` 으로 접속한다. 첫 로그인은 `admin` / `admin` 이고 바로 바꾼다.

> [!NOTE]
> 이 config 를 넣은 상태에서는 `make test` 가 실패한다. 엔진 테스트가 엔진 기본 config 의 이름(e.g., `shared-vcn`)을 검사하기 때문이며, config 오류가 아니다. YAML 오류는 `make plan-*` 에서 목록으로 나온다.

### 삭제

```bash
make destroy-all      # 만든 순서의 역순
```

compartment 는 state 에서만 빠지고 OCI 에 남는다. 객체가 남아 있는 버킷은 삭제되지 않으므로 먼저 비운다.

## 바꿀 때

- **spoke 추가**: `config/vcns/<이름>.yaml` 을 추가하고 `make apply-hub apply-<이름> apply-nva configure-nva` 를 실행한다. `spokes` 로 적은 rule 과 NVA 경로에 새 대역이 자동으로 들어간다.
- **spoke 대역**: `10.0.0.0/13` (i.e., `10.0.0.0-10.7.255.255`) 밖이면 `hub.yaml` 의 `HUB_FW_TRUST_SL` 도 넓힌다.
- **spoke 파일 이름**: NVA 가 이름으로 그룹을 나눈다. `prd` 로 끝나면 운영, `mgmt` 는 전체 통신 허용, 나머지는 비운영이다. 운영과 비운영 사이는 차단된다.

YAML 키와 예시, 재생성되는 항목은 [엔진 README](https://github.com/juseok1729/oci-landing-zone#readme) 를 본다.
