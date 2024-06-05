# 🛠️ Code Splitting

<p>랜딩페이지 개선후 랜딩페이지의 초기 로딩시간이 엄청나게 저하된것을 느꼈습니다</p>
<p>개발자 도구의 Source탭을 통해 랜딩페이지에 유저가 접속했을때 모든 컴포넌트가 다운로드 되는것을 확인하였습니다 </p>
<p>이를 개선하기 위해 vite-bundle-visualizer를 통한 분석과 lazy loading 을 통한 성능 개선을 진행하였습니다.</p>


## ❌ 변경전

### Code

```tsx
import { Routes, Route } from "react-router-dom";
import Login from "./view/auth/login";
import SignUp from "./view/auth/signUp";
import LandingPage from "./view/landingPage/landing";
import NotFound from "./view/error/notFound/notFound";
import MainPage from "./view/mainPage/mainPage";
import ResumeEdit from "./view/mainPage/resumeEdit/resumeEdit";
import ResumeGuide from "./view/mainPage/resumeGuide/resumeGuide";
import ResumeList from "./view/mainPage/resumeList/resumeList";
import MyPage from "./view/mainPage/myPage/myPage";
import ResumeListDetails from "./view/mainPage/resumeList/details/details";
import AdminPage from "./view/admin/adminPage";
import ProtectedRoute from "./routes/protectedRoutes";
import ProtectLoginRoute from "./routes/protectLoginRoute";
import ResumeHistoryDetail from "./view/mainPage/resumeList/details/resumeHistory";
import React from "react";

function App() {
  return (
    <div className="App" style={{ margin: "0" }}>
      <Routes>
        <Route path="/auth/signup" element={<SignUp />} />
        <Route path="/auth/login" element={<Login />} />
        <Route
          path="/"
          element={
            <ProtectLoginRoute>
              <LandingPage />
            </ProtectLoginRoute>
          }
        />
        <Route path="/main" element={<MainPage />}>
          <Route path="resume" element={<ResumeEdit />} />
          <Route path="resumeguide" element={<ResumeGuide />} />
          <Route path="resumelist/:id" element={<ResumeListDetails />} />
          <Route path="resumelist" element={<ResumeList />} />
          <Route path="mypage" element={<MyPage />} />
          <Route path="mypage/:id" element={<ResumeHistoryDetail />} />
        </Route>
        <Route
          path="/admin/main"
          element={
            <ProtectedRoute>
              <AdminPage />
            </ProtectedRoute>
          }
        />

        <Route path="*" element={<NotFound />} />
      </Routes>
    </div>
  );
}

export default App;

```

### 개발자 도구 Source 탭

<p>landing page임에도 불구하고 모든 컴포넌트가 다운로드 되는 것을 확인 할 수 있었습니다.</p>

![source_수정전](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/dd151482-5531-422d-9cd4-8ea4724203fe)

### vite-bundle-visualizer

![분할이전](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/833381bc-9486-4d65-afa7-1b7bdbf6bc88)

### build 파일 사이즈

<p>가장 큰 파일 사이즈가 1334kb로 굉장히 크다는 것을 확인 할 수 있었습니다.</p>

![변경전](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/9d2ab7d5-790c-4f5d-b0d9-727cc1d4fa2c)

## ✔️ 변경후

### Code

<p>React의 Lazy를 사용함으로써 사용자가 해당 컴포넌트에 접근할때만 다운로드 되도록 하였습니다.</p>

```tsx
import React, { Suspense, lazy } from "react";
import { Routes, Route } from "react-router-dom";
import ProtectedRoute from "./routes/protectedRoutes";
import ProtectLoginRoute from "./routes/protectLoginRoute";
import LandingPage from "./view/landingPage/landing";

// lazy하게 로드할 컴포넌트들
const Login = lazy(() => import("./view/auth/login"));
const SignUp = lazy(() => import("./view/auth/signUp"));
const NotFound = lazy(() => import("./view/error/notFound/notFound"));
const AdminPage = lazy(() => import("./view/admin/adminPage"));
const MainPage = lazy(() => import("./view/mainPage/mainPage"));

function App() {
  return (
    <div className="App" style={{ margin: "0" }}>
      <Suspense fallback={<></>}>
        <Routes>
          <Route path="/auth/signup" element={<SignUp />} />
          <Route path="/auth/login" element={<Login />} />
          <Route
            path="/"
            element={
              <ProtectLoginRoute>
                <LandingPage />
              </ProtectLoginRoute>
            }
          />
          <Route path="/main/*" element={<MainPage />} />
          <Route
            path="/admin/main"
            element={
              <ProtectedRoute>
                <AdminPage />
              </ProtectedRoute>
            }
          />
          <Route path="*" element={<NotFound />} />
        </Routes>
      </Suspense>
    </div>
  );
}

export default App;

```

### 개발자 도구 Source 탭

<p>이전에 모두 로드되던 view들이 landingPage 하나만 로드되는 것을 확인 할 수 있었습니다.</p>

![source_수정후](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/c8c3d9d9-5c7f-449a-89e3-76976d1b7d45)

### vite-bundle-visualizer

<p>visualizer를 통해 파일들이 더욱 세분화 된 것을 확인할 수 있었습니다.</p>

![분할이후](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/a70cabd1-49e0-41dc-aefb-bd3dcbe390a7)

### build 파일 사이즈

<p>빌드 단계에서 가장 큰 파일 사이즈가 1334kb -> 767.07kb 로 감소한것을 확인할 수 있었습니다.</p>

![변경후](https://github.com/MinjoonHK/resumeEditorFrontend/assets/108560916/457dc8eb-2a48-4a70-b88e-391bf6c0f8a6)

# 🛠️ Promise all

<p>프로젝트를 진행하며 데이터를 여러 api에서 요청할 일이 많았습니다.</p>
<p>문제가 된다고 처음으로 생각한 것은 어드민 페이지를 개발할 때 였습니다.</p>
<p>어드민 페이지의 특성상 여러 데이터가 필요하였고 데이터를 기다리느라 페이지가 느리게 로드되는 것을 발견하였습니다. </p>
<p>이를 Promise.all 을 활용하여 데이터 로딩을 병렬적으로 처리함으로써 개선 시킬수 있었습니다. </p>

