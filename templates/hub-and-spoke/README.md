# Hub and Spoke

NVA 없이 DRG 로 hub 와 spoke 를 연결하는 구성을 둘 자리다.

> [!NOTE]
> 아직 `config/` 가 없어 실행할 수 없다. NVA 로 트래픽을 검사하는 구성은 [hub-and-spoke-with-nva](../hub-and-spoke-with-nva/README.md), NVA 없이 DRG 로 연결한 예는 [oke](../oke/README.md) 를 본다.

## 프로젝트 구조

`config/` 가 준비되면 Terraform 엔진 [oci-landing-zone](https://github.com/juseok1729/oci-landing-zone) 의 같은 자리에 넣고 실행한다. 다른 템플릿과 방법이 같다.

```sh
oci-landing-zone/
├── config/                 # ← 이 템플릿의 config/ 를 넣는 자리
│   ├── compartments.yaml
│   ├── drg.yaml            # DRG, DRG route table
│   ├── buckets.yaml
│   └── vcns/
│       ├── hub.yaml        # 파일 이름은 hub 고정
│       └── <spoke>.yaml    # hub 외 파일은 전부 spoke (파일 이름 = make target)
├── stacks/
├── modules/
├── launchpad
└── Makefile
```
