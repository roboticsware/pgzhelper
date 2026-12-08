# CLAUDE.md — Antigravity → Claude Code 인수인계 문서

- **작성일**: 2026-12-09
- **대상 레포지토리**: `/Users/comseong/dev/pgzhelper_rw` (`https://github.com/roboticsware/pgzhelper`)
- **누적 Antigravity 이력**: 총 4개 대화 / 총 935 스텝
- **최근 작업일**: 2026-11-05 (`90cd49d`, 태그 `v1.0.14`)

---

## 1. 프로젝트 개요

### 목적 및 역할
`pgzhelper_rw`는 교육용 파이썬 게임 프레임워크인 **Pygame Zero (`pgzero>=1.2`)**를 확장하는 헬퍼 라이브러리입니다(PyPI 패키지명: `pgzhelper_rw`, import 패키지명: `pgzhelper`). 원본 `pgzhelper`(Cort)를 RoboticsWare가 포크·확장하여 스크래치(Scratch) 스타일의 직관적인 액터 제어, 프레임 애니메이션, 실시간 이미지 변환, 2D 충돌 감지 등을 제공합니다.

### 주요 기능 및 기술 스택
- **언어 / 런타임**: Python `>=3.7` (PyPI 배포 워크플로우 기준 Python `3.10`), `pgzero>=1.2`, `pygame` (`docs/requirements.txt` 기준 `pygame>=2.0.0`)
- **핵심 클래스 (`pgzhelper/pgzhelper.py`)**:
  - `Actor(Actor)`: 이동·회전(`move_forward`, `move_back`, `move_left`, `move_right`, `point_towards`, `move_towards`, `distance_to`), 스프라이트 애니메이션(`animate`, `load_images`, `fps`), 변환(`scale`, `flip_x`, `flip_y`), 색상 회전(`hue`, `add_hue`, `apply_hue`), 말풍선(`say`), 궤적 그리기(`brush_init`, `brush_start`, `brush_stop`, `brush_draw`, `brush_clear`, `brush_update`)
  - `Collide`: Point, Line, Circle, AABB Rect, OBB(회전 사각형) 간 단수/복수 충돌 판정(`circle_point`, `circle_points`, `obb_obb` 등)
  - `Util`: OpenCV 프레임을 Pygame 이미지로 변환하는 유틸리티
- **전역 헬퍼 (`pgzhelper/__init__.py`)**: `set_fullscreen`, `set_windowed`, `toggle_fullscreen`, `hide_mouse`, `show_mouse`, `distance_to`, `direction_to` 및 `game`, `keyboard`, `keys`, `Rect` 재노출
- **문서화 / 배포**: Sphinx (`sphinx==7.1.2`, `sphinx-rtd-theme==1.3.0`, `sphinx-copybutton==0.5.2`) + Read the Docs (`https://pgzhelper-rw.readthedocs.io`), GitHub Actions + PyPI Trusted Publishing

### 연관 레포 및 워크스페이스 관계
Antigravity 작업 이력상 아래 교재 레포들과 밀접하게 연계되어 작업되었습니다.
- `~/n_lm/books/pygame_zero-entry_basic` (엔트리 기반 Pygame Zero 입문 교재)
- `~/n_lm/books/python-pygame_zero` (TwinBee, Pong, Battle City 등 게임 제작 교재)
- 교재 예제(`drawing_board`, 총알 피격 시 색변환, 애니메이션 루프 등)를 작성·검증하는 과정에서 필요한 신규 API(`say`, `brush_*`, `add_hue`/`hue`)와 렌더링 버그 수정 사항이 `pgzhelper_rw`에 직접 반영되어 PyPI 및 Read the Docs에 배포되는 구조입니다.

---

## 2. 디렉토리 구조 및 핵심 파일

```text
/Users/comseong/dev/pgzhelper_rw
├── pgzhelper/
│   ├── __init__.py            # 패키지 진입점, 전역 화면/마우스/수학 헬퍼 및 pgzero 심볼 재노출
│   └── pgzhelper.py           # 핵심 구현 (Collide, Actor, Util 클래스, 1,588줄)
├── docs/                      # Sphinx 다국어 문서 (기본 ko)
│   ├── conf.py                # Sphinx 설정 (MY_DOC_LANG, SDL_VIDEODRIVER='dummy', release='1.0.14')
│   ├── requirements.txt       # 문서 빌드 의존성
│   ├── index.rst, actor.rst, collision.rst, api.rst, gettingstarted.rst, contributing.rst, license.rst
│   ├── en/                    # 영문 문서 원본
│   └── uz/                    # 우즈베크어 문서 원본
├── tests/                     # pgzrun 기반 기능 검증용 게임/충돌 스크립트 및 images/
│   ├── anim.py, anim_oop.py, centerOrAnchor.py, centerOrAnchor2.py
│   └── circle_*.py, line_line.py, obb_*.py, rect_*.py
├── .github/workflows/
│   └── publish.yml            # v* 태그 푸시 시 PyPI 자동 배포 (Trusted Publishing)
├── .readthedocs.yaml          # Read the Docs v2 빌드 설정 (MY_DOC_LANG 분기 처리)
├── setup.py                   # 패키지 메타데이터 (현재 version='1.0.14')
├── MANIFEST.in                # sdist에 README.md, README.rst, LICENSE 포함
├── README.md / README.rst     # 영·한 이중언어 README 및 문서/PyPI 링크
├── .flake8                    # ignore = E302,E111
└── .gitignore                 # tests/pgzhelper.py, __pycache__, *.egg-info, build/, dist/, docs/_build/
```

---

## 3. Antigravity 주요 작업 이력

### 최근 커밋 이력 요약 (`main` 브랜치)
- `e1d7ba0` (2026-10-30): `Actor`(커밋 메시지상 Sprite)에 hue 회전, 지속적 말풍선 렌더링(`say`), 브러시 상태 제어(`brush_*`) 추가
- `938fa22` (2026-11-05): `apply_hue` 함수 버그 수정 및 `setup.py` 수정
- `c852b57` (2026-11-05): GitHub Actions PyPI 태그 자동 배포 워크플로우(`.github/workflows/publish.yml`) 추가
- `1f874dd` (2026-11-05, `v1.0.11`): `MANIFEST.in` 추가로 sdist 내 `README.md` 누락 수정
- `63e4a18` ~ `a0a5d4e` (2026-11-05): Sphinx 다국어 문서(한국어·영어·우즈베크어) 및 RTD 설정 구축, 영·한 `README.md` 확장
- `49fdc00` (2026-11-05, `v1.0.12`): 애니메이션 이미지 루프 시 `scale` 및 transform 상태가 유지되도록 수정
- `d1480ed` (2026-11-05, `v1.0.13`): 애니메이션 루프 시 위치 오프셋 방지를 위해 surface와 함께 `anchor` 캐싱
- `90cd49d` (2026-11-05, `v1.0.14`): `__init__`에서 unpositioned 캐시 초기화 및 `anchor` 업데이트 처리 수정

### 대화별 작업 내역
1. **`ba86633b` (2026-10-30, 236스텝, "Python Clock Schedule Timing Analysis")**
   - 주 작업은 `~/n_lm/books/pygame_zero-entry_basic` 교재(`2-make_flower.md`, `4-drawing_board.md`, 두더지 잡기) 논블로킹/상태 분리 개선이었으나, 교재 예제(`pencil.brush_init`, `say`, 타격 색변환 등) 지원과 맞물려 커밋 `e1d7ba0`에서 `pgzhelper`의 `hue`, 말풍선, 브러시 기능이 구현됨.
2. **`862a2fbd` (2026-11-04, 94스텝, "Pygame Zero TwinBee 버그 및 쿨타임")**
   - `~/n_lm/books/python-pygame_zero` 교재(TwinBee 7.2절, Pong 8.1/8.5~8.6절, Battle City 9.1~9.2절)의 순회 중 리스트 수정(`[:]`), 쿨타임, `Double Remove` 버그 수정 세션(이 레포 파일 수정은 없음).
3. **`10ec248a` (2026-11-05 05:28, 9스텝) & `93919d6d` (2026-11-05 17:56, 596스텝, "Pygame Zero Hue Adjustment Review")**
   - `add_hue` / `apply_hue` 동작 검증 및 수정 (`938fa22`).
   - PyPI 태그 자동 릴리즈 CI(`.github/workflows/publish.yml`) 및 `MANIFEST.in` 구축, `python -m build` 검증 (`v1.0.11`).
   - Sphinx 다국어 문서(`docs/`, `docs/en/`, `docs/uz/`) 및 `.readthedocs.yaml`, `README.md` 작성.
   - 실제 교재/게임 테스트 중 발견된 애니메이션 루프 시 스케일·앵커·캐시 풀림 문제를 `v1.0.12` → `v1.0.13` → `v1.0.14`까지 단계적으로 수정. (동일 대화 말미에 Battle City 교재 예제의 `collide_bullets` 내 `continue` 위치 디버깅도 함께 수행됨.)

---

## 4. 현재 상태 및 이어서 할 작업

- **현재 브랜치**: `main` (`origin/main`과 최신 동기화, 최신 커밋 `90cd49d`, 최신 태그 `v1.0.14`)
- **작업 트리 상태**: `nothing to commit, working tree clean` (커밋되지 않은 변경사항 없음)
- **확인된 주의사항 및 후속 점검 포인트**:
  1. **버전 문자열 불일치**: `setup.py`와 `docs/conf.py`는 `1.0.14`이나, `pgzhelper/__init__.py`의 `__version__`은 여전히 `"1.0.0"`으로 남아 있습니다. 다음 릴리즈 시 동기화가 필요한지 확인하세요.
  2. **자동화된 단위 테스트 부재**: `tests/` 디렉토리는 `pgzrun.go()`를 호출하는 대화형/시각적 Pygame Zero 실행 스크립트로 구성되어 있어 CI에서 자동 테스트가 돌지 않습니다. 헤드리스 회귀 테스트가 필요해지면 `SDL_VIDEODRIVER=dummy` 기반 pytest 테스트 추가를 검토하세요.
  3. **로컬 빌드 산출물**: `build/`, `dist/`(1.0.12까지), `pgzhelper_rw.egg-info/`, `docs/_build/` 디렉토리가 로컬에 남아 있습니다(모두 `.gitignore` 대상).

---

## 5. 개발·빌드·테스트 명령어 및 작업 컨벤션

### 패키지 빌드 및 릴리즈
```bash
# sdist 및 wheel 로컬 빌드 (Publish workflow와 동일)
python -m build
```
- **PyPI 자동 배포**: `.github/workflows/publish.yml`이 `v*` 태그 푸시 시 Python 3.10 환경에서 `python -m build` 후 `pypa/gh-action-pypi-publish@release/v1`로 자동 퍼블리싱합니다. 별도 API 토큰/비밀번호 시크릿 대신 GitHub Actions Trusted Publisher(`permissions: id-token: write`, environment `pypi`)를 사용합니다.
- **버전 범프 시 수정 파일**: `setup.py`(`version`)와 `docs/conf.py`(`release`)를 함께 갱신한 뒤 `v<version>` 태그를 생성합니다.

### 문서 빌드 (Sphinx / Read the Docs)
```bash
pip install -r docs/requirements.txt
# 기본(한국어) HTML 빌드
sphinx-build -b html docs docs/_build/html
# 영어 / 우즈베크어 확인 시 .readthedocs.yaml pre_build 로직 참고
```
- `.readthedocs.yaml`에서는 환경변수 `MY_DOC_LANG`이 `en` 또는 `uz`일 때 `docs/en/*` 또는 `docs/uz/*`를 `docs/`로 복사한 뒤 빌드합니다(로컬에서 복사 테스트 시 워킹 트리가 더러워지지 않도록 주의).
- `docs/conf.py`에서 헤드리스 import를 위해 `SDL_VIDEODRIVER=dummy`를 설정합니다.

### 린트 및 테스트 실행
- **린트**: `.flake8` 설정(`ignore = E302,E111`)이 존재합니다.
- **테스트**: `tests/` 내 스크립트(예: `tests/anim.py`)는 `pgzrun.go()`로 창을 띄워 동작을 확인하는 스크립트이므로 디스플레이가 있는 환경에서 `python tests/<script>.py`로 실행합니다.
