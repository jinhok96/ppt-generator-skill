# ppt-generator-skill

AI로 어떤 주제든 편집 가능한 네이티브 PowerPoint(`.pptx`)를 만들기 위한 **고정 디자인 시스템 스킬**입니다.

색상은 Vercel의 [Geist](https://vercel.com/geist/introduction) 디자인 언어(잉크-온-캔버스, 헤어라인 카드)를, 타이포는 한글 프레젠테이션 전용 오픈소스 폰트 [Freesentation](https://freesentation.blog/freesentation)을 기반으로 하고, 모든 슬라이드는 헤더·헤드라인·서브타이틀·바디박스·푸터로 이루어진 5구역 고정 좌표 레이아웃을 따릅니다. 주제가 바뀌어도 색·폰트·간격·구역 좌표는 절대 바뀌지 않습니다 — 매번 새 팔레트나 새 레이아웃을 고르는 대신, 검증된 스펙 하나를 계속 재사용합니다.

## 특징

- **고정 컬러 토큰**: ink/canvas/elevated/hairline/body/mute + 단일 액센트 블루. 그라디언트·일러스트 장식 없음.
- **Freesentation 타이포 스케일**: 히어로 헤드라인부터 캡션까지 굵기·크기·행간이 실전 검증된 값으로 고정.
- **5-zone 고정 레이아웃**: 페이지를 넘겨도 프레임이 움직이지 않아, 내용만 바뀌고 구조는 그대로 읽힙니다.
- **시각화 우선 원칙**: 숫자 비교·추세·프로세스·구조는 산문이 아니라 차트/다이어그램/타임라인으로 표현하도록 강제.
- **바디 밀도 규칙**: 콘텐츠가 얇아도 화면 하단을 비워두지 않고, 반대로 블록이 여러 개일 때 중간에 죽은 여백이 생기지 않도록 그룹 정렬 공식을 명시.
- **필수 QA 체크리스트**: export 전 확인할 15개 디자인 준수 항목 + `python-pptx`/LibreOffice 기반 산출물 자동 검증 스크립트.

## 사용법

### AI 채팅에 붙여넣기

아래 프롬프트를 통째로 복사해서 AI 채팅(Claude, ChatGPT 등)에 붙여넣고, 마지막 줄의 대괄호 부분만 원하는 주제로 바꾸면 됩니다.

```
https://raw.githubusercontent.com/jinhok96/ppt-generator-skill/main/ppt-generator.md

위 링크의 ppt-generator 스킬을 사용해 편집 가능한 .pptx를 만들어줘. 
```

링크를 직접 불러오지 못하는 AI라면 [ppt-generator.md](ppt-generator.md) 내용 전체를 복사해 링크 자리에 붙여넣으면 동일하게 동작합니다.

### Claude Code 스킬로 사용하기

이 문서는 Claude Code의 스킬 포맷(YAML frontmatter의 `name`/`description`)을 따릅니다. 프로젝트의 `.claude/skills/` 아래에 폴더를 만들고 `ppt-generator.md`를 넣으면, "슬라이드/PPT/덱을 만들어줘" 같은 요청 시 자동으로 이 스킬이 트리거됩니다.

```bash
mkdir -p .claude/skills/ppt-design-system
cp ppt-generator.md .claude/skills/ppt-design-system/SKILL.md
```

## 문서 구성

`ppt-generator.md` 한 파일 안에 스펙 전체가 들어 있습니다.

| 섹션 | 내용 |
|---|---|
| §1 | 컬러 토큰 (Geist 기반) |
| §2 | 타이포그래피 (Freesentation 스케일) |
| §3 | 콘텐츠 작성 원칙 — 한글 "AI 티" 제거 |
| §4 | 로고 규칙 |
| §5 | 5-zone 고정 좌표 스켈레톤 + 바디 정렬 공식 |
| §6~§7 | 바디 밀도 규칙 · 시각화 우선 규칙 |
| §8~§11 | 그리드·컴포넌트·차트 컬러·바디 구성 패턴 |
| §12 | 다크/라이트 배경 전환, 금지 장식 |
| §13 | 제작 방법 (단위 환산, 렌더링 파이프라인 비종속) |
| §14 | QA 체크리스트 |

## 라이선스

- 이 저장소의 스킬 문서 자체는 자유롭게 사용·수정할 수 있습니다.
- 문서가 지정하는 폰트 [Freesentation](https://github.com/Freesentation/freesentation)은 SIL 오픈폰트라이선스(OFL)로, 폰트 단독 판매/라이선스 변경을 제외한 모든 상업적 사용·수정·재배포·임베드가 무료로 허용됩니다.
