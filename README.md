# quiz

Django REST Framework + React로 만든 퀴즈 풀이 플랫폼 — 4지선다 문제를 등록·풀이하고, 숏츠 피드·좋아요·댓글·랭킹으로 참여하는 퀴즈 서비스

## 주요 기능

### 회원·인증

- 회원가입: `username`, `password`(8자 이상), `password_confirm`, `email`(선택), `nickname`(선택) — 가입 시 JWT(access/refresh) 발급
- 로그인: Django 세션 로그인 + JWT(access/refresh) 발급
- 내 정보 조회(`/api/users/me/`), 로그아웃(클라이언트 토큰 삭제 방식), JWT 갱신
- 인증이 필요한 API는 `Authorization: Bearer <access>` 헤더를 사용합니다 (`SimpleJWT`).

### 문제 (`Question`)

- 4지선다 문제 CRUD: 제목, 문제 설명, 이미지(`image`), 동영상 파일(`video`) 또는 YouTube URL(`video_url`), 선택지 4개(`choice1`~`choice4`), 정답 번호(`correct_answer`)
- 문제 목록은 20개 단위 페이지네이션(`PageNumberPagination`, `PAGE_SIZE = 20`)
- **정답은 문제 작성자 본인에게만 응답에 포함**됩니다. 비로그인·다른 사용자의 목록/상세/쇼츠 응답에서는 `correct_answer`가 제거됩니다.
- 작성자만 수정·삭제할 수 있고(`IsOwnerOrReadOnly`), 작성자는 서버에서 요청 사용자로 지정됩니다.
- 내가 작성한 문제 목록 조회 (`/api/quizzes/questions/my_questions/`)

### 문제 풀이

- 정답 제출: `POST /api/quizzes/questions/{id}/answer/`에 `selected_answer`를 보내면 `is_correct`를 반환합니다. (로그인 필요)
- 본인이 만든 문제는 풀이할 수 있지만 랭킹에는 기록되지 않습니다 (`ranking_saved: false`).
- 사용자·문제당 **첫 풀이만** `QuestionAttempt`에 저장됩니다 (`UniqueConstraint(user, question)`). 재제출 시 기록은 바뀌지 않습니다.

### 좋아요·댓글·신고

- 문제 좋아요 토글: `POST /api/quizzes/questions/{id}/like/` → `{ "liked": true/false }`
- 문제별 댓글: `GET`(공개) / `POST`(로그인) / `DELETE`(로그인, 요청 본문의 `comment_id`, 작성자만 삭제 가능)
- 댓글 좋아요: `GET`(상태 조회) / `POST`(토글) — `/api/quizzes/questions/{id}/comments/{comment_pk}/like/` (로그인 필요)
- 문제 신고: `POST /api/quizzes/questions/{id}/report/` — 사유 `spam` / `abuse` / `adult` / `fake` / `etc`, 설명(선택). 사용자·문제당 1회.

### 숏츠·랭킹·마이페이지

- **숏츠 피드** (`/api/quizzes/questions/shorts/`, 프론트 `/shorts`): 최신 문제를 세로 스와이프(Swiper) 피드로 보여주고, 같은 화면에서 정답 제출·좋아요·댓글을 다룹니다.
- **사용자 랭킹** (`GET /api/rankings/users/`): 문제별 풀이 기록으로 사용자별 푼 문제 수·정답 수·정답률을 계산해 정답 수 → 정답률 → 사용자명 순으로 상위 100명을 반환합니다. (공개)
- **게시글 랭킹** (`GET /api/rankings/posts/`): 좋아요 수 → 댓글 수 → 최신순으로 상위 100개 문제를 반환합니다. (공개)
- **마이페이지** (`/profile`): 내 정보와 내가 작성한 문제 목록

## 기술 스택

### 백엔드

| 구분 | 내용 |
| --- | --- |
| 언어 / 프레임워크 | Python, Django 4.2.21 |
| API | Django REST Framework (`ViewSet`, `APIView`, `generics`) |
| 인증 | `djangorestframework-simplejwt` (`OptionalJWTAuthentication`, access 12시간 / refresh 30일, refresh 회전) |
| CORS | `django-cors-headers` (`CORS_ALLOWED_ORIGINS` 환경 변수로 설정, 기본 `http://localhost:3000`, `http://127.0.0.1:3000`) |
| 이미지 필드 | Pillow (Django `ImageField` 사용) |
| 데이터베이스 | SQLite (`backend/quiz/db.sqlite3`) |

### 프론트엔드

| 구분 | 내용 |
| --- | --- |
| 라이브러리 | React 18.2.0, React DOM 18.2.0, React Router DOM 6.30.4 |
| HTTP / UI | Axios 1.17.0, Swiper 14.0.6 |
| 빌드 도구 | Create React App (`react-scripts` 5.0.1) |
| 테스트 도구 | Testing Library (`@testing-library/react`, `jest-dom`, `user-event`) |

> 저장소에 `requirements.txt`가 아직 없습니다. 아래 실행 방법의 `pip install` 목록은 현재 코드의 import와 `settings.py` 설정에서 확인된 패키지를 기준으로 한 예시입니다.

## 디렉터리 구조

```text
quiz/
├── backend/
│   ├── manage.py                      # settings 모듈: quiz.config.settings
│   └── quiz/
│       ├── config/                    # settings.py, urls.py, authentication.py, wsgi.py, asgi.py
│       ├── apps/
│       │   ├── users/                 # Custom User, 회원가입·로그인·내 정보·로그아웃·토큰 갱신
│       │   ├── quizzes/               # Question, ShortQuestion, QuestionAttempt, Report + QuestionViewSet
│       │   ├── comments/              # Comment 모델, 문제별 댓글/댓글 좋아요 API
│       │   ├── likes/                 # Like 모델 + LikeViewSet
│       │   ├── rankings/              # 사용자·게시글 랭킹 API
│       │   └── subimissions/          # (빈 스텁, URL 없음)
│       └── media/                     # 업로드 파일 저장 경로 (question_images 등)
└── frontend/
    └── quiz/                          # Create React App 프로젝트
        ├── public/
        └── src/
            ├── components/            # LoginForm, SignupForm, QuestionList/Create/Edit/Solve,
            │                          # ShortsPage, ProfilePage, UserRanking, PostRanking 등
            ├── hooks/                 # axios(토큰 갱신 인터셉터), useAuth
            ├── App.js                 # 라우팅
            └── index.js
```

## 로컬 실행 방법

### 사전 준비

- Python 3
- Node.js + npm

### 1) 백엔드

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install django djangorestframework djangorestframework-simplejwt django-cors-headers pillow
python manage.py migrate
python manage.py createsuperuser  # /admin/ 사용 시
python manage.py runserver
```

- 서버 주소: `http://localhost:8000/`
- API 기본 경로: `http://localhost:8000/api/`
- 관리자 페이지: `http://localhost:8000/admin/`
- 업로드 파일(문제 이미지·영상)은 `backend/quiz/media/`에 저장되며, `DEBUG=True`일 때 `/media/` 경로로 서빙됩니다.
- CORS 허용 출처를 바꾸려면 환경 변수로 지정하면 됩니다: `CORS_ALLOWED_ORIGINS="https://a.com,https://b.com" python manage.py runserver`

### 2) 프론트엔드

```bash
cd frontend/quiz
npm install
npm start
```

- 개발 서버 기본 주소: `http://localhost:3000/`
- 프론트엔드 컴포넌트는 API 주소를 `http://localhost:8000` 또는 `http://127.0.0.1:8000`으로 직접 호출합니다. (파일마다 두 주소가 혼용되어 있음)
- 로그인 후 `localStorage`의 `access` / `refresh`에 토큰이 저장되고, 요청 시 `Authorization: Bearer <access>` 헤더가 붙습니다.
- 프로덕션 빌드: `npm run build`

## 주요 API 엔드포인트

Base URL: `http://localhost:8000/api/`

### 회원·토큰

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| POST | `/api/users/register/` | 회원가입 + JWT 발급 | 불필요 |
| POST | `/api/users/login/` | 로그인(세션 + JWT 발급) | 불필요 |
| GET | `/api/users/me/` | 내 정보 조회 | 필요 |
| POST | `/api/users/logout/` | 로그아웃 응답 (클라이언트에서 토큰 삭제) | 필요 |
| POST | `/api/users/refresh/` | refresh 토큰으로 access 재발급 (`TokenRefreshView`) | refresh 토큰 |
| POST | `/api/token/` | JWT access/refresh 발급 (`TokenObtainPairView`) | 불필요 |
| POST | `/api/token/refresh/` | refresh 토큰으로 access 재발급 (`TokenRefreshView`) | refresh 토큰 |

### 문제 (`/api/quizzes/questions/`)

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| GET | `/api/quizzes/questions/` | 문제 목록 (20개 단위 페이지네이션) | 불필요 |
| POST | `/api/quizzes/questions/` | 문제 등록 (multipart 가능) | 필요 |
| GET | `/api/quizzes/questions/{id}/` | 문제 상세 (정답은 작성자에게만 포함) | 불필요 |
| PUT / PATCH | `/api/quizzes/questions/{id}/` | 문제 수정 (작성자만) | 필요 |
| DELETE | `/api/quizzes/questions/{id}/` | 문제 삭제 (작성자만) | 필요 |
| GET | `/api/quizzes/questions/shorts/` | 숏츠 피드용 최신 문제 목록 | 불필요 |
| GET | `/api/quizzes/questions/my_questions/` | 내가 작성한 문제 목록 | 필요 |
| POST | `/api/quizzes/questions/{id}/answer/` | 정답 제출 (`selected_answer`) → `is_correct` | 필요 |
| POST | `/api/quizzes/questions/{id}/like/` | 문제 좋아요 토글 | 필요 |
| GET / POST / DELETE | `/api/quizzes/questions/{id}/comments/` | 댓글 목록(공개) / 작성 / 삭제(본문 `comment_id`, 작성자만) | GET 불필요, POST·DELETE 필요 |
| GET / POST | `/api/quizzes/questions/{id}/comments/{comment_pk}/like/` | 댓글 좋아요 상태 조회 / 토글 | 필요 |
| POST | `/api/quizzes/questions/{id}/report/` | 문제 신고 (`reason`, `description`) | 필요 |

### 랭킹·기타

| 메서드 | 경로 | 설명 | 인증 |
| --- | --- | --- | --- |
| GET | `/api/rankings/users/` | 사용자 랭킹 TOP 100 (푼 문제 수·정답 수·정답률) | 불필요 |
| GET | `/api/rankings/posts/` | 게시글 랭킹 TOP 100 (좋아요·댓글 수 기준) | 불필요 |
| — | `/api/likes/like/` | `LikeViewSet` 라우트 (좋아요 토글은 위의 문제 `/like/` 액션 사용) | — |
| — | `/api/submissions/` | 연결된 URL 없음 (빈 스텁 앱) | — |
| — | `/admin/` | Django Admin | 관리자 |

## 참고 / 개선 예정

- **저장소 정리**: `backend/quiz/db.sqlite3`, `__pycache__/*.pyc`, `.DS_Store`, `media/` 업로드 파일이 아직 저장소에 추적되어 있고, 루트 `.gitignore`와 `requirements.txt`가 없습니다. 테스트용 DB·캐시·미디어를 정리하고 의존성을 고정할 예정입니다.
- **설정**: `SECRET_KEY`와 `DEBUG=True`가 `settings.py`에 하드코딩되어 있어 환경 변수 분리가 필요합니다. (`CORS_ALLOWED_ORIGINS`는 이미 환경 변수로 받습니다)
- **인증·권한**: `OptionalJWTAuthentication`이 잘못된 토큰을 익명으로 처리하고, 로그아웃 시 refresh 토큰 폐기(블랙리스트)가 없으며, 회원가입 비밀번호에 Django `validate_password`가 적용되지 않습니다.
- **중복·미사용 코드**: 좋아요가 문제 `/like/` 액션과 `likes` 앱에 이중 구현되어 있고, 댓글 목록/작성 경로는 `QuestionViewSet.comments`와 `comments` 앱 `CommentListCreateAPIView`에 같은 경로로 이중 등록되어 있습니다(먼저 등록된 ViewSet 액션이 처리). `subimissions`(폴더명 오타) 빈 앱, `ShortQuestion`·`ShortQuestionSerializer` 미사용 코드, `rest_framework.authtoken` 미사용 앱도 정리 대상입니다.
- **성능·안정성**: 문제·댓글 응답의 좋아요/댓글 수 계산에서 N+1 쿼리가 발생하고, 사용자 랭킹은 전체 풀이 기록을 파이썬으로 집계합니다. `answer` 재제출 동시성, `correct_answer` 1~4 범위 검증, 업로드 파일 확장자·용량 검증도 보완이 필요합니다.
- **프론트엔드**: API 주소 하드코딩 혼용, `hooks/useAuth.js`가 `access`가 아닌 `token` 키를 확인하는 문제, `App.js`의 `/solve/:id/reports` 라우트가 미정의 `reportQuestion`을 참조하는 문제, axios 인스턴스 2개(`components/api.js`, `hooks/axios.js`)를 정리할 예정입니다.
- **테스트**: 현재 각 앱의 `tests.py`는 기본 템플릿 상태로, 작성된 테스트가 없습니다.
