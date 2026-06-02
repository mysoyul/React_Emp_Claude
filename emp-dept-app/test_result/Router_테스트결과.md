# React Router 테스트 결과 보고서

**테스트 일시:** 2026-06-02  
**테스트 대상:** React Router v7 네비게이션 동작 확인  
**테스트 환경:** http://localhost:5174 (Vite v8.0.16, React 19, React Router v7)

---

## 테스트 요약

| 테스트 | 동작 | 기대 결과 | 실제 결과 | URL 변경 | 판정 |
|--------|------|-----------|-----------|----------|------|
| 테스트1 | EmpManager 클릭 | `홈 페이지` 출력 | `홈 페이지` 출력 | `/` | ✅ 통과 |
| 테스트2 | Departments 클릭 | `부서 목록` 출력 | `부서 목록` 출력 | `/departments` | ✅ 통과 |
| 테스트3 | Employees 클릭 | `직원 목록` 출력 | `직원 목록` 출력 | `/employees` | ✅ 통과 |

**전체 결과: 3 / 3 통과**

---

## 테스트1 — EmpManager 링크

- **동작:** NavBar의 `EmpManager` 로고 링크 클릭
- **URL:** `http://localhost:5174/`
- **렌더링:** `홈 페이지` (h1)
- **결과:** ✅ 통과
- **스크린샷:** `test1/test1_home.png`

![테스트1 스크린샷](test1/test1_home.png)

---

## 테스트2 — Departments 링크

- **동작:** NavBar의 `Departments` 링크 클릭
- **URL:** `http://localhost:5174/departments`
- **렌더링:** `부서 목록` (h1)
- **결과:** ✅ 통과
- **스크린샷:** `test2/test2_departments.png`

![테스트2 스크린샷](test2/test2_departments.png)

---

## 테스트3 — Employees 링크

- **동작:** NavBar의 `Employees` 링크 클릭
- **URL:** `http://localhost:5174/employees`
- **렌더링:** `직원 목록` (h1)
- **결과:** ✅ 통과
- **스크린샷:** `test3/test3_employees.png`

![테스트3 스크린샷](test3/test3_employees.png)

---

## 결론

React Router v7의 `createBrowserRouter` + `RouterProvider` 설정이 정상 동작합니다.

- NavBar의 모든 링크 클릭 시 URL이 올바르게 변경됩니다.
- 각 URL에 대응하는 페이지 컴포넌트가 `<Outlet />`을 통해 정상 렌더링됩니다.
- `Layout` 컴포넌트(NavBar + main 영역)가 모든 페이지에서 공통 유지됩니다.
