# OCI Landing Zone Templates

OCI landing zone 을 주제별로 바로 배포할 수 있게 모아 둔 설정(YAML) 템플릿이다.

이 레포에는 설정값만 있다. 리소스는 Terraform 엔진 [oci-landing-zone](https://github.com/juseok1729/oci-landing-zone) 이 YAML 을 읽어 만든다. 템플릿을 하나 골라 엔진의 `config/` 자리에 넣고 실행한다.

## 템플릿

| 템플릿 | 구성 | 상태 |
| --- | --- | --- |
| [hub-and-spoke-with-nva](templates/hub-and-spoke-with-nva/README.md) | hub 의 NVA(VyOS)가 spoke 트래픽을 검사한다. spoke VCN 5개, 모니터링 VM 포함 | 사용 가능 |
| [oke](templates/oke/README.md) | OKE 클러스터를 올릴 네트워크. 공용 VCN 의 public LB 에서 DRG 를 거쳐 OKE VCN 으로 보낸다 | 사용 가능 |
| [hub-and-spoke](templates/hub-and-spoke/README.md) | NVA 없이 DRG 로 hub 와 spoke 를 연결한다 | 준비 중 |

## 사용법

```bash
# 엔진과 템플릿을 같은 폴더에 나란히 받는다
curl -fsSL https://raw.githubusercontent.com/juseok1729/oci-landing-zone/main/install.sh | sh
git clone https://github.com/juseok1729/oci-landing-zone-templates.git

# 엔진의 config/ 를 템플릿의 config/ 로 바꾼다
cd oci-landing-zone
rm -rf config
cp -R ../oci-landing-zone-templates/templates/<템플릿>/config config
```

이후 채울 값과 배포 순서는 템플릿마다 다르므로 각 템플릿의 README 를 따른다.

> [!CAUTION]
> 이미 배포한 환경의 엔진 폴더에서는 `config/` 를 바꾸지 않는다. 같은 state 로 apply 하면 기존 리소스가 삭제되거나 재생성된다.

## 구조

```sh
oci-landing-zone-templates/
└── templates/
    └── <템플릿>/
        ├── README.md       # 구성, 채울 값, 배포 순서
        └── config/         # 엔진의 config/ 자리에 넣는 YAML
```

> [!IMPORTANT]
> 실제 환경의 OCID, 비밀번호는 이 레포에 커밋하지 않는다. 템플릿에는 빈 값이나 placeholder 만 두고, 값은 엔진 폴더에 복사한 `config/` 에서 채운다.
