# CER 디노이징 연구지식 워크플로우 · 재현 가이드

AI기반연구지식관리 PBL 텀프로젝트 · 최하은 (경상국립대학교 기계항공우주공학부)

논문 검색에서 실험 재현까지를 두 개의 루프로 잇는 워크플로우입니다.
아래 순서대로 설정하면 같은 루프를 처음부터 다시 돌릴 수 있습니다. 설치는 30분 정도 걸립니다.

- **루프 A (문헌)**: 연구 질문 → Semantic Scholar · OpenAlex 검색 → Zotero 저장 → NotebookLM 교차 질의 → Obsidian 문헌 노트
- **루프 B (구현)**: 기법 1개 → Hugging Face 탐색 → Jupyter 노트북 재현 → 실험 세션 노트 · 실험 위키 → 다음 질문

---

## 바로 실행해 보기 (설치 없이, Google Colab)

GitHub에서는 노트북을 볼 수만 있고 실행은 안 됩니다. 아래 **Open in Colab** 버튼을 누르면 브라우저에서 바로 실행할 수 있습니다 (구글 로그인 필요, 파이썬 설치 불필요).

1. 버튼 클릭 → Colab에서 노트북이 열림
2. 메뉴 **런타임 → 모두 실행** (경고가 뜨면 "무시하고 계속")
3. 맨 위 칸이 bm3d를 자동 설치하고, 1~4분 뒤 맨 아래에 결과 그래프가 나옵니다

| 노트북 | 내용 | 실행 |
|---|---|---|
| B1 | 합성 컨택홀 + BM3D 기준선 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B1_%ED%95%A9%EC%84%B1%EC%BB%A8%ED%83%9D%ED%99%80_BM3D%EA%B8%B0%EC%A4%80%EC%84%A0.ipynb) |
| B2 | 자기지도 디노이징 vs BM3D | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B2_%EC%9E%90%EA%B8%B0%EC%A7%80%EB%8F%84%EB%94%94%EB%85%B8%EC%9D%B4%EC%A7%95_vs_BM3D.ipynb) |
| B4 | 에지 기준 파라미터 선택 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B4_%EC%97%90%EC%A7%80%EA%B8%B0%EC%A4%80_%ED%8C%8C%EB%9D%BC%EB%AF%B8%ED%84%B0%EC%84%A0%ED%83%9D.ipynb) |
| B5 | 주사 방향 상관 노이즈 (추천: 1분 내외) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B5_%EC%A3%BC%EC%82%AC%EB%B0%A9%ED%96%A5%EC%83%81%EA%B4%80%EB%85%B8%EC%9D%B4%EC%A6%88.ipynb) |
| B6 | 실제형 거칠기 재검증 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B6_%EC%8B%A4%EC%A0%9C%ED%98%95%EA%B1%B0%EC%B9%A0%EA%B8%B0_%EC%9E%AC%EA%B2%80%EC%A6%9D.ipynb) |
| B7 | unbiased CER | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B7_unbiased_CER.ipynb) |
| B8 | 전달함수 보정 CER | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B8_%EC%A0%84%EB%8B%AC%ED%95%A8%EC%88%98_%EB%B3%B4%EC%A0%95_CER.ipynb) |
| B9 | 2프레임 상관 노이즈 + 색잡음 BM3D | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B9_2%ED%94%84%EB%A0%88%EC%9E%84_%EC%83%81%EA%B4%80%EB%85%B8%EC%9D%B4%EC%A6%88_%EA%B0%95%ED%95%9C%EB%94%94%EB%85%B8%EC%9D%B4%EC%A0%80.ipynb) |
| B10 | 픽셀 크기 영향 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B10_%ED%94%BD%EC%85%80%ED%81%AC%EA%B8%B0_%EC%98%81%ED%96%A5.ipynb) |
| B11 | 통합 파이프라인 블라인드 검증 | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/che030324-stack/cer-denoising-research-workflow/blob/main/notebooks/B11_%ED%86%B5%ED%95%A9%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8_%EA%B2%80%EC%A6%9D.ipynb) |

실행해 보셨다면 [Issues](https://github.com/che030324-stack/cer-denoising-research-workflow/issues)에 실행 환경과 결과를 남겨 주세요.

---

## 주요 결과

합성 컨택홀(정답 CER 3σ = 4.5 px)로 디노이징 방법을 비교한 결과입니다. 모든 그림은 notebooks/ 의 노트북을 실행하면 다시 만들어집니다.

**1. 노이즈가 CER을 부풀린다 (B1)**
노이즈 원본(주황)의 PSD는 고주파에서 정답(파랑)보다 훨씬 위에 떠 있어, CER을 2~4배 과대평가합니다.

![B1 PSD 비교](notebooks/B1_PSD.png)

**2. 상관 노이즈에서는 기존 자기지도 선택이 실패한다 (B5)**
SEM처럼 주사(x) 방향으로 상관된 노이즈에서는 4방향 Noise2Self가 실패하고, 구조화 마스킹과 에지 기준 선택은 8프레임에서 오라클 수준으로 회복합니다.

![B5 상관 노이즈 오차 비교](notebooks/B5_%EC%98%A4%EC%B0%A8%EB%B9%84%EA%B5%90.png)

**3. 배경에서 추정한 노이즈 PSD를 BM3D에 넣으면 회복된다 (B9)**
홀 바깥 배경의 자기상관으로 노이즈 PSD를 추정해 BM3D에 넣으면, 2프레임 반경 오차가 평균 5.42 → 1.79 px로 줄어듭니다.

![B9 디노이저 비교](notebooks/B9_%EC%98%A4%EC%B0%A8%EB%B9%84%EA%B5%90.png)

**4. 통합 파이프라인 블라인드 검증 (B11)**
프레임 수와 상관 여부를 모르는 30장에서 상관 진단은 30/30 정확했고, 29장의 CER 오차 중앙값은 0.48 px입니다. 2프레임 + 상관 노이즈 1장에서 윤곽 추출이 실패해 실패 감지가 다음 과제로 남았습니다.

![B11 블라인드 검증](notebooks/B11_%ED%86%B5%ED%95%A9%ED%8C%8C%EC%9D%B4%ED%94%84%EB%9D%BC%EC%9D%B8.png)

> 실제 SEM 이미지 적용(B12)에서는 노이즈 상관이 거의 없었고(인접 픽셀 < 0.06), 병목은 윤곽 정의였습니다. 연구실 데이터라 이 저장소에는 포함하지 않았습니다.

---

## 1. 준비물

| 구분 | 항목 |
|---|---|
| 허브 | Claude 데스크톱 앱 (MCP 서버 연결) |
| 문헌 | Zotero 7 (앱 실행 상태 유지), Google 계정 (NotebookLM) |
| 노트 | Obsidian + Local REST API 플러그인 |
| 실험 | Python 3.10 이상, Jupyter |
| 선택 | Hugging Face 계정 (Claude 커넥터로 연결) |

## 2. 도구 연결

| 단계 | 도구 | 연결 방식 | 확인 방법 |
|---|---|---|---|
| ① 검색 | Semantic Scholar | MCP 서버 (mcpsemanticscholar) | 논문 검색 1건 |
| ① 검색 | OpenAlex | MCP 서버 (openalex-mcp-server) | 연도별 추세 조회 |
| ② 저장 | Zotero | MCP 서버 (zotero) | 컬렉션 목록 조회 |
| ③ 이해 | NotebookLM | MCP 서버 (notebooklm-mcp) | 노트북 목록 조회 |
| ④ 구현 탐색 | Hugging Face | Claude 커넥터 | 계정 확인 (whoami) |
| ⑤ 재현 | Jupyter | 로컬 실행 (nbconvert) | 노트북 1개 실행 |
| ⑥ 구조화 | Obsidian | MCP 서버 (mcp-obsidian) | 볼트 파일 목록 조회 |

MCP 서버는 Claude 데스크톱 설정 파일(claude_desktop_config.json)의 mcpServers 항목에 등록합니다.
구조는 아래와 같고, 실제 명령과 인자는 각 서버의 설치 안내를 따릅니다.

```json
{
  "mcpServers": {
    "zotero":        { "command": "...", "args": ["..."], "env": { "ZOTERO_API_KEY": "********" } },
    "mcp-obsidian":  { "command": "...", "args": ["..."], "env": { "OBSIDIAN_API_KEY": "********" } },
    "notebooklm-mcp":{ "command": "...", "args": ["..."] }
  }
}
```

> **보안**: API 키 · 토큰 · 쿠키는 이 문서와 제출 캡처에서 모두 가립니다. 설정 파일은 원본 그대로 공유하지 않습니다.

## 3. 실험 환경

```bash
pip install jupyter numpy scipy scikit-image matplotlib bm3d
```

검증한 버전: Python 3.10.12, numpy 2.2.6, scipy 1.15.3, scikit-image 0.25.2, matplotlib 3.10.9, bm3d 4.0.3

노트북 실행 (결과 CSV · PNG가 같은 폴더에 생성됨):

```bash
cd notebooks
jupyter nbconvert --to notebook --execute --inplace B1_합성컨택홀_BM3D기준선.ipynb
```

| 노트북 | 내용 |
|---|---|
| B1 | 합성 컨택홀 + BM3D 기준선, 노이즈의 CER 편향 확인 |
| B2 | 자기지도 디노이징 vs BM3D |
| B4 | Noise2Self 재현 · 에지 기준 파라미터 선택 |
| B5 | 주사 방향 상관 노이즈에서 자기지도 실패 |
| B6 | 실제형 거칠기(α = 0.5) 재검증 |
| B7 | unbiased CER 추정 |
| B8 | 전달함수 보정 CER |
| B9 | 배경 ACF 기반 색잡음 PSD + BM3D |
| B10 | 픽셀 크기 영향 |
| B11 | 통합 파이프라인 블라인드 검증 (30장) |
| B12 | 실제 SEM 이미지 적용 (연구실 데이터라 이 저장소에서는 제외) |

B1 ~ B11은 합성 이미지를 코드 안에서 생성하므로 별도 데이터 없이 실행됩니다. B12는 연구실 SEM 이미지를 사용해 이 저장소에서는 제외했습니다. (B3는 번호만 비어 있습니다.)

## 4. Obsidian 노트 구조

```
2. CER_Denoising/
  1주차 루프A/  2주차 루프A/  3주차 루프A/   ← 문헌 노트 Q01–Q20
Experiments/CER_Denoising/                    ← 실험 세션 노트 (날짜_번호)
experiment-wiki/
  by-project/CER_Denoising.md                 ← 프로젝트 요약
  index.md · log.md                           ← 스킬이 자동 갱신
```

공통 속성(Properties):

| 노트 | 속성 |
|---|---|
| 문헌 노트 | date · loop · run · tags · zotero_collection · notebooklm |
| 실험 세션 | date · project · tags |

Zotero는 `CER Denoising/n주차 루프A` 컬렉션에 저장하고 질문 번호를 태그로 붙입니다.

## 5. 실행

**루프 A** · Claude에 연구 질문 1개를 주고 다음을 요청합니다.

1. Semantic Scholar + OpenAlex로 검색해 관련 논문 선별
2. Zotero 해당 주차 컬렉션에 추가 (태그: 질문 번호)
3. NotebookLM에 출처 추가 후 교차 질의, 답변을 노트로 저장
4. Obsidian에 문헌 노트 작성 (속성 포함), 다음 질문 제안

**루프 B** · 기법 1개 또는 직전 실험의 새 질문을 주고 다음을 요청합니다.

1. Hugging Face에서 관련 모델 · 데이터셋 탐색
2. Jupyter 노트북 작성 · 실행, 결과 CSV · 그림 저장
3. Experiments/에 세션 노트 작성
4. experiment-wiki 스킬로 위키 업데이트 (`위키 업데이트`라고 요청)

루프 1회가 끝날 때마다 주간 사용 일지에 한 줄과 캡처 1장을 남깁니다.

## 6. 자주 생긴 오류

| 증상 | 대응 |
|---|---|
| NotebookLM 권한 오류 · 인증 만료 | refresh_auth로 재인증 후 같은 질의 재실행 |
| Zotero 쓰기 실패 (Zotero is not running) | Zotero 앱 실행 후 재시도, 컬렉션 항목 수로 반영 확인 |
| Obsidian 연결 거부 | 앱 실행 + Local REST API 플러그인 활성화 확인 |
| Semantic Scholar 초록 누락 | OpenAlex로 교차 검색 |
| NotebookLM 답변에 근거 없는 수치 | 원문 대조 후 노트에 근거 미확인으로 표시 |
| 노트북 실행 중 NaN (B9) | 배경 마스크 평활 · 최대 영역 대체 · 백색잡음 fallback |
| 실행 시간 초과 (B10) | NL-means 대신 BM3D, 조건당 이미지 수 축소 |
| 실제 SEM 윤곽 검출 실패 (B12) | 평균 반경 프로파일 확인 → 50% 임계, 탐색 범위 0.95–1.6R |

## 7. 한계

- 논문 → 첫 실행 시간의 기준선을 측정하지 못해 단축률은 주장하지 않습니다.
- 계획했던 U-Net 기반 Noise2Void는 워크플로우 안에서 실행하지 못했습니다.
- 실제 SEM의 CER 값은 아직 윤곽 오차에 오염되어 있습니다 (B12).
- NotebookLM 답변은 반드시 원문과 대조해야 합니다.
