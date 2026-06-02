# CLAUDE.md

이 파일은 이 저장소에서 작업할 때 Claude Code(claude.ai/code)에게 제공되는 안내 문서입니다.

## 프로젝트 개요

직원(Employee)·부서(Department) 관리 SPA를 구축하는 바이브 코딩 학습 프로젝트입니다. 백엔드는 이미 완성되어 있으며, `PRD_EmpDept_Frontend.md`의 단계별 계획에 따라 React 프론트엔드를 구현합니다.

## 저장소 구조

```
vibecoding_emp_react/
├── backend/              # Node.js/Express API 서버 (포트 8080, 인메모리 데이터)
│   └── emp_dept.js       # 단일 파일 서버 — 모든 라우트와 데이터 포함
├── PRD_EmpDept_Frontend.md  # 전체 구현 계획 (Phase 0~13)
└── emp-dept-app/         # React 프론트엔드 (Phase 1에서 생성 — 아직 없을 수 있음)
```

## 명령어

### 백엔드
```bash
cd backend
npm start          # nodemon emp_dept.js — 파일 변경 시 자동 재시작
node emp_dept.js   # nodemon 없이 직접 실행
```
백엔드는 `http://localhost:8080`에서 실행됩니다. 데이터는 **인메모리** 방식이며 서버 재시작 시 초기화됩니다.

### 프론트엔드 (`emp-dept-app/` 안에서 실행)
```bash
npm run dev        # Vite 개발 서버 — http://localhost:5173
npm run build      # 프로덕션 빌드
npm run preview    # 프로덕션 빌드 미리보기
```

## 아키텍처

### 백엔드 API (`backend/emp_dept.js`)
두 가지 리소스를 가진 Express REST API입니다. 부서 수정은 `PATCH`, 직원 수정은 `PUT`을 사용합니다. `/api/employees/departments` 라우트는 직원 객체 안에 부서 객체를 중첩해서 반환하므로 목록 화면에서 이 엔드포인트를 사용합니다. 라우트 등록 순서가 중요하며, `/email/:email`과 `/departments` 하위 라우트는 `/:id`보다 먼저 등록되어 라우팅 충돌을 방지합니다.

### 프론트엔드 기술 스택
React 19 · Vite 8 · Zustand 5 · React Router v7 · Tailwind CSS v4 · Axios 1

각 라이브러리 구현 전에 **context7 MCP** (`use context7`)로 최신 공식 문서를 먼저 조회합니다.

### 프론트엔드 데이터 흐름
```
컴포넌트 → Zustand 스토어 액션 → API 레이어 (axiosInstance) → 백엔드
```
- `src/api/axiosInstance.js` — 공통 Axios 인스턴스 (`baseURL: http://localhost:8080/api`)
- `src/api/departmentApi.js` / `src/api/employeeApi.js` — 순수 API 함수, Axios Promise를 그대로 반환
- `src/store/departmentStore.js` / `src/store/employeeStore.js` — Zustand 스토어; API 함수 호출 후 상태 업데이트, `isLoading`·`error` 노출
- **Zustand v5 주의**: 컴포넌트에서 여러 상태를 동시에 구독할 때 `useShallow` 필수 (`import { useShallow } from 'zustand/shallow'`)

### 라우팅
`createBrowserRouter`를 사용한 React Router v7입니다. 모든 페이지는 `<Outlet>`을 렌더링하는 `<Layout>` 컴포넌트 아래에 중첩됩니다. `DepartmentFormPage`와 `EmployeeFormPage`는 각각 등록(`/new`)과 수정(`/:id/edit`) 모드를 모두 처리하며, `useParams().id` 유무로 모드를 구분합니다.

v7 import 경로: `createBrowserRouter` → `'react-router'`, `RouterProvider` → `'react-router/dom'`, 나머지(`Link`, `useNavigate`, `useParams`, `Outlet`) → `'react-router'`

### 직원 수정 페이지 특이사항
`EmployeeFormPage`는 직원 데이터를 직접 API로 조회하지 않고, `fetchEmployees()` 호출 후 Zustand 스토어에서 찾아 사용합니다. 폼의 `departmentId` 필드는 백엔드에 숫자 타입으로 전송해야 합니다.

## 주요 제약사항
- **Tailwind v4**: `tailwind.config.js` 없음. `vite.config.js`에 `@tailwindcss/vite` 플러그인, `index.css`에 `@import "tailwindcss"` 한 줄로 설정 완료.
- **CORS**: 백엔드에 이미 `app.use(cors())`가 적용되어 있으므로 Vite proxy 설정이 필요하지 않습니다.
- **인메모리 데이터**: 서버 재시작 시 모든 데이터가 초기화됩니다. 이는 의도된 동작입니다.
- **데스크탑 전용**: 대상 뷰포트는 1024px 이상이며 모바일 반응형은 불필요합니다.
- **삭제 확인**: DELETE 요청 전 반드시 `window.confirm`으로 사용자에게 확인합니다.

### PRD 문서와 CLAUDE.md 문서 항상 최신화 규칙
* @PRD_EmpeDept_Frontend.md 의 각 단계(Phase)가 완료되면 Checkbox를 X를 표시하여 완료되었음을 체크한다.
* Source 코드가 변경되거나 라이브러리 버전이 변경 되면 반드시 md 문서도 반드시 업데이트 하세요.
* @PRD_EmpeDept_Frontend.md 의 각 단계(Phase)에서 조사를 먼저 처리할 때 Context7 MCP를 반드시 사용하여 최신 문서와 샘플 코드를 먼저 확인하세요.
