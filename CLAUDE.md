# CLAUDE.md — AI 작업 지침

이 파일은 Claude(AI 어시스턴트)가 이 프로젝트에서 작업할 때 따라야 할 규칙과 컨텍스트를 정의합니다.

---

## 프로젝트 개요

- **프로젝트**: NEXTPAPER Media & Communications 공식 홈페이지
- **기술**: Next.js 14 (App Router), TypeScript, Tailwind CSS
- **인프라**: AWS EC2(서버) + S3(에셋) + CloudFront(CDN)
- **목표**: 보안 강화 + 이미지/영상 렌더링 속도 최적화

---

## 핵심 명령어

```bash
# 개발 서버 실행
pnpm dev          # http://localhost:3000

# 타입 검사 + 빌드
pnpm build        # 반드시 에러 없이 통과해야 함

# 린트
pnpm lint

# 프로덕션 실행
pnpm start
```

> **패키지 매니저**: 이 프로젝트는 `pnpm`을 사용합니다. `npm install` 대신 `pnpm install`을 사용하세요.
> npm 10.9.x 에서 `unrs-resolver` semver 버그가 있어 pnpm 권장.

---

## 코드 작성 규칙

### TypeScript

- 모든 컴포넌트는 TypeScript로 작성합니다 (`.tsx`)
- `any` 타입 사용을 금지합니다. 불가피한 경우 `unknown`을 사용하고 타입 가드 적용
- Props 인터페이스는 컴포넌트 파일 상단에 정의합니다
- API 응답 타입은 반드시 명시적으로 정의합니다

```tsx
// ✅ 올바른 예
interface HeroSlide {
  id: number
  title: string
  imageBg: string
  videoBg?: string
}

// ❌ 잘못된 예
const slide: any = { ... }
```

### 컴포넌트 작성 규칙

- `'use client'`는 실제로 브라우저 API / 이벤트 핸들러가 필요한 경우에만 선언
- Server Component를 기본으로 사용하고, 필요한 경우에만 Client Component로 전환
- 컴포넌트 파일은 해당 기능에만 집중 (단일 책임 원칙)
- 컴포넌트 내 데이터(슬라이드 목록, 서비스 목록 등)는 파일 상단 상수로 분리

```tsx
// ✅ 데이터와 컴포넌트 분리
const slides: Slide[] = [ ... ]   // 파일 상단

export default function HeroSection() { ... }
```

### Tailwind CSS

- 인라인 `style={}` 대신 Tailwind 클래스를 우선 사용합니다
- `@apply`에 `group`, `peer` 등 variant 유틸리티를 사용하지 않습니다 (빌드 에러 발생)
- 커스텀 클래스가 필요한 경우 `globals.css` `@layer components` 블록에 추가합니다
- 자주 쓰이는 조합은 `globals.css`에 컴포넌트 클래스로 추출합니다

```css
/* ✅ globals.css @layer components 에서만 @apply 사용 */
.btn-more {
  @apply inline-flex items-center gap-1 text-sm font-semibold ...;
}

/* ❌ group 같은 variant는 @apply 불가 */
.card { @apply group block; }   /* 빌드 에러 */
```

### 이미지 처리

- 모든 이미지는 `next/image`의 `<Image>` 컴포넌트를 사용합니다
- Hero 이미지(`priority`)를 제외한 모든 이미지는 `loading="lazy"` 설정
- 반드시 `sizes` prop을 지정해 반응형 최적화를 활성화합니다
- S3/CloudFront URL은 `next.config.mjs`의 `remotePatterns`에 등록된 도메인만 허용됩니다

```tsx
// ✅ 올바른 이미지 컴포넌트 사용
<Image
  src="/images/services/imc.jpg"
  alt="IMC Marketing"
  width={480}
  height={360}
  loading="lazy"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 25vw"
  className="w-full h-full object-cover"
/>
```

### 영상(Video) 처리

- Hero 배경 영상은 `<video>` 태그를 사용하며 반드시 아래 속성을 적용합니다:
  ```html
  <video muted loop playsInline autoPlay preload="none" poster="..." />
  ```
- `preload="none"` — 초기 로딩 차단 방지
- `poster` — 영상 로딩 전 정적 이미지 표시
- 모바일에서는 `prefers-reduced-motion` 미디어 쿼리로 영상 재생을 비활성화할 수 있습니다

### API Routes

- 모든 API Route는 입력값을 반드시 검증합니다 (허용 값 화이트리스트)
- 에러 응답은 상세한 내부 메시지를 포함하지 않습니다 (정보 노출 방지)
- Rate Limiting은 `middleware.ts`에서 전역으로 적용됩니다
- S3 작업은 `/api/download/route.ts`에서 Signed URL 방식으로만 처리합니다

```ts
// ✅ 허용 값 검증
const ALLOWED = ['company', 'webzine'] as const
if (!ALLOWED.includes(type)) {
  return NextResponse.json({ error: 'Invalid type' }, { status: 400 })
}
```

---

## 보안 규칙 (절대 위반 금지)

1. **환경변수 노출 금지**: `NEXT_PUBLIC_` 접두사가 없는 환경변수는 서버 사이드에서만 사용합니다
2. **PDF 직접 URL 금지**: 소개서 PDF는 S3 직접 URL이 아닌 `/api/download` Signed URL 방식으로만 제공합니다
3. **보안 헤더 유지**: `next.config.mjs`의 보안 헤더 설정을 제거하거나 약화시키지 않습니다
4. **CSP 준수**: 외부 스크립트/스타일 추가 시 반드시 `next.config.mjs`의 CSP에 도메인을 추가합니다
5. **관리자 경로 보호**: `/admin` 경로는 `middleware.ts`의 IP 화이트리스트가 유지되어야 합니다
6. **민감정보 하드코딩 금지**: API 키, 버킷 이름, 도메인 등은 반드시 환경변수로 관리합니다

---

## 파일 수정 시 주의사항

### `next.config.mjs` 수정 시

- `images.remotePatterns`에 새 도메인 추가 필요 여부 확인
- CSP 헤더에 새 외부 리소스 도메인 추가 필요 여부 확인
- `redirects()`에 구 WordPress URL 리다이렉트 유지

### `src/middleware.ts` 수정 시

- Rate Limit 설정 변경 시 프로덕션 트래픽 영향 고려
- IP 화이트리스트 로직은 반드시 유지

### `globals.css` 수정 시

- `@apply`에 variant 유틸리티(`group`, `peer`, `hover:`, `focus:` 등) 사용 금지
- 새 컴포넌트 클래스는 `@layer components` 블록 내에만 추가

### 새 페이지 추가 시

- `src/app/[경로]/page.tsx` 형식 준수
- 반드시 `export const metadata: Metadata = { ... }` SEO 설정 포함
- 페이지 상단 `pt-[70px]` (헤더 높이만큼 패딩) 적용
- 다크 히어로 섹션 패턴: `bg-[#111] text-white` + 내부 `.section-padding`

---

## 디렉토리 별 역할 요약

| 경로 | 역할 | 수정 빈도 |
|------|------|----------|
| `src/app/page.tsx` | 홈 페이지 조합 | 낮음 |
| `src/app/layout.tsx` | 전역 메타데이터, 폰트, Header/Footer | 낮음 |
| `src/components/home/` | 홈 섹션 컴포넌트 | 높음 (콘텐츠 변경) |
| `src/components/layout/` | Header, Footer, MobileNav | 낮음 |
| `src/app/api/` | API Routes | 중간 |
| `src/middleware.ts` | 보안 미들웨어 | 낮음 |
| `next.config.mjs` | Next.js 설정 | 낮음 |
| `tailwind.config.ts` | 디자인 토큰 | 낮음 |
| `src/app/globals.css` | 전역 스타일, 공통 클래스 | 중간 |
| `public/images/` | 정적 이미지 에셋 | 높음 |

---

## 콘텐츠 수정 가이드

### Hero 슬라이드 텍스트 변경

`src/components/home/HeroSection.tsx` 상단의 `slides` 배열 수정:

```ts
const slides: Slide[] = [
  {
    id: 1,
    title: 'NEXTPAPER M&C',          // ← 수정
    description: '설명 텍스트...',    // ← 수정
    imageBg: '/images/hero/slide1.jpg',
    videoBg: '/videos/hero_main.mp4', // 첫 슬라이드만
  },
  ...
]
```

### 서비스 카드 수정 (WE ARE BEST IN)

`src/components/home/ServiceGrid.tsx` 상단의 `services` 배열 수정

### 포트폴리오 추가

`src/components/home/FeaturedWorks.tsx` 및 `src/app/reference/page.tsx`의 `works` / `references` 배열에 항목 추가

### 주소/연락처 변경

- `src/components/layout/Footer.tsx` — `<address>` 태그 내용
- `src/app/about/page.tsx` — Location 섹션

---

## 알려진 이슈 / TODO

- [ ] `metadataBase` 설정 필요 (`src/app/layout.tsx`에 실제 도메인 추가)
- [ ] 실제 이미지 파일을 S3에 업로드 후 `NEXT_PUBLIC_CDN_URL` 환경변수 연결
- [ ] Hero 영상 파일 (`public/videos/hero_main.mp4`) S3 업로드 후 URL 교체
- [ ] 포트폴리오 상세 페이지 (`/reference/[slug]`) 구현 필요
- [ ] 카카오맵 또는 Google Maps About 페이지 지도 섹션에 임베드
- [ ] `/api/contact` 에 AWS SES 이메일 발송 연동
- [ ] 다국어(EN) 페이지 본문 콘텐츠 보강
- [ ] Next.js 버전 14 → 15 업그레이드 (보안 패치 적용)
- [ ] Lighthouse 성능 측정 후 90점 달성 최적화
