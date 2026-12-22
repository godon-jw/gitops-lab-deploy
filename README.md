# GitOps 로컬 실습 (Argo CD + Helm)

회사(파트너스센터)의 배포 구조인 **"CI가 배포 저장소에 tag를 커밋하면 → Argo CD가 감지해서 → 클러스터에 반영"**을
GKE 권한 없이 **내 노트북(kind 클러스터)** 에서 그대로 따라 해 본 기록이다.

> 한 줄 요약: **Git이 정답지다.** Argo CD는 Git(정답지)과 클러스터(현실)를 계속 비교하고, 다르면 OutOfSync로 알려 주거나(수동) 맞춰 준다(자동 Sync).

---

## 1. 전체 그림

```mermaid
flowchart LR
    A["① tag 변경 커밋<br/>(회사: CI / 실습: 내가 직접)"] --> B["② gitops-lab-deploy<br/>hello/dev/values.yaml"]
    B --> C["③ Argo CD가 변경 감지<br/>(약 3분 polling 또는 REFRESH)"]
    C --> D["④ GHCR에서 공통 chart<br/>lab-common 다운로드"]
    D --> E["⑤ 렌더링<br/>틀 + values = 완성본 YAML"]
    E --> F["⑥ 클러스터와 비교<br/>다르면 OutOfSync"]
    F --> G["⑦ Sync<br/>(수동 버튼 / 자동)"]
    G --> H["⑧ kind 클러스터에<br/>Deployment·Service 반영"]
```

## 2. 저장소 3개와 회사 대응표

| 실습 | 역할 | 회사 |
|---|---|---|
| [`gitops-lab-charts`](https://github.com/godon-jw/gitops-lab-charts) | 공통 chart **원본 코드** (틀의 설계도) | `khc-infra/helm-chart` (추정) |
| GHCR `ghcr.io/godon-jw/charts/lab-common` | 공통 chart **배포본** (버전별 압축 파일) | Harbor `charts/khc-deployment` |
| **`gitops-lab-deploy` (이 저장소)** | 서비스별 주문서 (Chart.yaml + values.yaml) | `khc-infra/devops-deploy-dt` |
| `argocd/hello-dev.yaml` | Argo CD에 "어디를 보고 어디에 배포할지" 등록 | root-app / Infra Portal이 등록 |
| kind 클러스터 `gitops-lab` | 실제로 앱이 뜨는 곳 | GKE `dev-khc-01` |
| nginx 공식 이미지 | 앱 이미지 | Harbor `dev/karechat/...` |

## 3. 이 저장소 구조

```
gitops-lab-deploy/
├─ hello/dev/
│   ├─ Chart.yaml     ← "lab-common 0.1.0 틀을 GHCR에서 가져와 써라" (dependency 선언)
│   └─ values.yaml    ← "이미지는 nginx, tag는 1.29-alpine" (주문서) ★ CI가 바꾸는 곳
├─ argocd/
│   └─ hello-dev.yaml ← Argo CD Application 정의
└─ docs/images/       ← README 캡처
```

**핵심: 이 폴더에는 Deployment를 "어떻게 만드는지"가 없다.** 그건 공통 chart(lab-common)의 `templates/`에 있다.

```yaml
# hello/dev/Chart.yaml — 어떤 틀을 쓸지
dependencies:
  - name: lab-common
    version: "0.1.0"
    repository: "oci://ghcr.io/godon-jw/charts"
```

```yaml
# hello/dev/values.yaml — 틀의 빈칸을 채울 값
lab-common:
  services:
    hello:
      repository: nginx
      tag: "1.29-alpine"     # ← 배포할 때 바뀌는 건 이 한 줄뿐
      replicaCount: 1
      containerPort: 80
      servicePort: 80
```

```yaml
# (gitops-lab-charts) lab-common/templates/deployment.yaml 일부 — 틀
{{- range $name, $svc := .Values.services }}   # services 아래 서비스마다 하나씩
kind: Deployment
metadata:
  name: {{ $name }}                              # → hello
spec:
  containers:
    - image: "{{ $svc.repository }}:{{ $svc.tag }}"   # → nginx:1.29-alpine
```

틀 + values = 완성본. 직접 확인하려면:

```sh
cd hello/dev
helm dependency build     # GHCR에서 틀을 charts/ 로 내려받음
helm template hello .     # 완성본 YAML 출력 (회사 CI의 update_deploy_tag.py가 검증용으로 하는 일)
```

## 4. Argo CD 화면 읽기

### 4-1. 앱 목록

![Applications](docs/images/01-applications.png)

카드 하나 = Application 하나. **Repository / Target Revision / Path**가 "어느 Git의 어느 브랜치, 어느 폴더를 보는가"이고,
**Destination / Namespace**가 "어느 클러스터의 어디에 배포하는가"다.

### 4-2. 리소스 트리 (앱 카드를 클릭한 화면)

![Resource tree](docs/images/02-resource-tree.png)

| 위치 | 의미 |
|---|---|
| 위쪽 `APP HEALTH: Healthy` | Pod 등이 정상 동작 중 |
| 위쪽 `SYNC STATUS: Synced to main (f3d192e)` | Git의 이 커밋과 클러스터가 일치 |
| 위쪽 `Auto sync is enabled` | 자동 Sync 켜짐 |
| 트리 `svc hello` | Service |
| 트리 `deploy hello → rs ×3 → pod` | 배포할 때마다 ReplicaSet(rs)이 하나씩 쌓인다. rev:1 = 1.27, rev:2 = 1.28, rev:3 = 1.29. 이전 rs는 pod 0개로 남아 롤백용으로 쓰인다 |
| 오른쪽 위 아이콘 4개 | 보기 방식: Tree / Pods / Network / List |

### 4-3. 앱 설정 (DETAILS)

![App details](docs/images/03-app-details.png)

`CLUSTER`, `NAMESPACE`, `SYNC OPTIONS`, `IMAGES`(지금 떠 있는 이미지)를 한눈에 본다. 아래로 내리면 SOURCE(저장소·경로)와 SYNC POLICY가 나온다.

### 4-4. 앱 MANIFEST — Application 정의 그 자체

![App manifest](docs/images/04-app-manifest.png)

`argocd/hello-dev.yaml`과 같은 내용이다. 회사 앱 MANIFEST도 같은 구조다.

```yaml
syncPolicy:
  automated:
    enabled: true     # Git이 바뀌면 자동 Sync
    prune: false      # Git에서 지운 리소스를 클러스터에서 자동 삭제하지 않음
    selfHeal: false   # 클러스터를 손으로 바꿔도 되돌리지 않음 (OutOfSync 표시만)
```
회사 dev 앱(`automated: {}`)과 같은 설정이다.

### 4-5. HISTORY AND ROLLBACK — 배포 이력

![History](docs/images/05-history.png)

| Revision | 무엇 | Initiated by |
|---|---|---|
| `f3d192e` | tag → 1.29-alpine | **automated sync policy** ← 커밋만 했는데 Argo CD가 알아서 배포 |
| `d7e55f2` | tag → 1.28-alpine | admin ← SYNC 버튼을 직접 누름 |
| `79422db` | 최초 배포 (1.27-alpine) | admin |

### 4-6. Settings → Clusters — Argo CD가 배포할 수 있는 클러스터

![Clusters](docs/images/06-clusters.png)

실습은 Argo CD가 설치된 클러스터 자기 자신(`in-cluster`)에 배포한다.
회사는 Argo CD(`com-argocd`)와 GKE(`dev-khc-01`)가 별개라 여기 GKE가 등록돼 있어야 하는데,
회사 화면에서는 이 목록이 비어 보였다 — 조회 권한(RBAC)이 없어서로 추정.

## 5. 실습 순서 (직접 해 본 것)

| # | 한 일 | 본 것 | 회사로 치면 |
|---|---|---|---|
| 1 | Application 등록 (`kubectl apply -f argocd/hello-dev.yaml`) | `OutOfSync / Missing` — Git엔 있는데 클러스터엔 없음 | 새 서비스를 Infra Portal로 추가 |
| 2 | **SYNC → SYNCHRONIZE** | `Synced / Healthy`, svc·deploy·rs·pod 생성 | 첫 배포 |
| 3 | GitHub에서 tag `1.27` → `1.28` 커밋 | REFRESH 후 `OutOfSync`, DIFF에 image 한 줄만 변경 | CI의 `update_deploy_tag.py` 커밋 |
| 4 | 다시 SYNC | 새 rs 생성, 이전 rs는 pod 0개 | 수동 배포 (운영과 비슷) |
| 5 | 자동 Sync 켜기 (DETAILS → ENABLE AUTO-SYNC) | `Auto sync is enabled` | 회사 dev 앱 설정 |
| 6 | tag `1.28` → `1.29` 커밋만 함 | 버튼 안 눌렀는데 자동 반영, `Initiated by: automated sync policy` | develop 머지 → dev 자동 배포 |

## 6. 처음부터 다시 띄우는 법

필요한 도구: Docker(Desktop/OrbStack 등), `kind`, `kubectl`, `helm`

```sh
# 1) 로컬 클러스터
kind create cluster --name gitops-lab

# 2) Argo CD 설치 (공식 manifest)
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deploy/argocd-server

# 3) 화면 열기 (터미널 하나를 계속 점유)
kubectl -n argocd port-forward svc/argocd-server 8080:443
#   → https://localhost:8080  (인증서 경고는 무시)
#   ID: admin
#   PW: kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath='{.data.password}' | base64 -d

# 4) 앱 등록
kubectl apply -f argocd/hello-dev.yaml
```

### 공통 chart를 고쳐서 새 버전 올리기 (회사의 khc-deployment 버전업과 같은 일)

```sh
cd gitops-lab-charts/lab-common
# templates 수정 후 Chart.yaml의 version을 0.2.0으로
helm lint .
helm package .                                   # lab-common-0.2.0.tgz
helm registry login ghcr.io -u godon-jw          # 토큰에 write:packages 권한 필요
helm push lab-common-0.2.0.tgz oci://ghcr.io/godon-jw/charts
```
그다음 이 저장소의 `hello/dev/Chart.yaml`에서 `version: "0.2.0"`으로 올려 커밋하면 Argo CD가 새 틀로 다시 렌더링한다.
(회사에서 2026-11-17에 khc-deployment 0.6.11 → 0.6.29를 서비스 51개 Chart.yaml에 일괄 반영한 것이 이 작업)

### 공통 chart 내용 보기

GitHub 패키지 화면에는 파일 내용이 안 보인다. 원본은 `gitops-lab-charts` 저장소에서 보거나 helm으로 연다.

```sh
helm show values oci://ghcr.io/godon-jw/charts/lab-common --version 0.1.0
helm pull       oci://ghcr.io/godon-jw/charts/lab-common --version 0.1.0 --untar
```

## 7. 헷갈렸던 것 정리

- **Argo CD는 Git 저장소 전체가 아니라 `repoURL + path` 폴더 하나를 본다.** 그 폴더가 Helm chart면 렌더링해서 쓴다.
- **CI는 클러스터에 직접 배포하지 않는다.** tag를 커밋하고 끝. 가져가는 건 Argo CD다 (Push가 아니라 Pull).
- **회사 CI가 helm을 돌리는 건 검증용이다.** 커밋 전에 렌더링이 깨지지 않는지 미리 확인할 뿐, 실제 렌더링·적용은 Argo CD가 한다.
- **selfHeal이 꺼져 있으면** 클러스터를 손으로 바꿔도 OutOfSync로 표시만 하고 되돌리지 않는다.
- **자동 Sync가 켜져 있으면 화면의 ROLLBACK이 막힌다.** Git이 정답이므로, 되돌리려면 Git의 tag를 되돌려 커밋한다.
- **GHCR 패키지는 처음 올리면 private.** Argo CD가 인증 없이 받으려면 public으로 바꿔야 했다.

## 8. 정리(삭제)

```sh
kind delete cluster --name gitops-lab   # Argo CD 포함 전부 삭제
```
GitHub 저장소(`gitops-lab-deploy`, `gitops-lab-charts`)와 GHCR 패키지는 웹에서 따로 삭제한다.

## 9. 다음에 해 볼 것

- [ ] selfHeal 실험: `kubectl -n hello scale deploy hello --replicas=3` → OutOfSync 표시만 되는지 확인
- [ ] 공통 chart 0.2.0 만들기 (라벨 추가 등) → Chart.yaml 버전업
- [ ] 앱 저장소 + GitHub Actions: 이미지 빌드 → GHCR push → 이 저장소 tag 자동 커밋 (회사 Dev Deploy 축소판)
- [ ] Argo Rollouts blueGreen: 운영 배포 방식(수동 Promote) 체험
- [ ] App of Apps: root-app 하나로 여러 Application 관리
