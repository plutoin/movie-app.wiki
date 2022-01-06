### ✔️ Bootstrap 5 버전 설치

- 일반 의존성으로 설치

```bash
npm i bootstrap@next

# notarget 에러 발생 시 
npm i bootstrap-next
```

<br/>

### ✔️ [Bootstrap Customize](https://getbootstrap.com/docs/5.1/customize/sass/#variable-defaults)

- `!default`: SCSS에서 제공하는 기능으로 새롭게 지정되는 값이 있으면 기존값을 무시하겠다는 의미를 가짐
    - 즉 Bootstrap에서 지정한 ‘파란색’의 Primary 색상을 외부에서 수정할 수 있다는 의미
- 재정의하려는 색상은 `variables`를 가지고 오는 코드보다 먼저 선언되어야 함
    - 이후에 작성될 경우 적용되지 않음

```jsx
// Required
@import "../node_modules/bootstrap/scss/functions";

// Default variable overrides
$body-bg: #000;
$body-color: #111;

// Required
@import "../node_modules/bootstrap/scss/variables";
@import "../node_modules/bootstrap/scss/mixins";
@import "../node_modules/bootstrap/scss/root";
```

- node_modules/bootstrap/scss/_variables.scss에서 색상이 재정의될 수 있음을 확인 가능

```scss
// scss-docs-start gray-color-variables
$white:    #fff !default;
$gray-100: #f8f9fa !default;
$gray-200: #e9ecef !default;
$gray-300: #dee2e6 !default;
$gray-400: #ced4da !default;
$gray-500: #adb5bd !default;
$gray-600: #6c757d !default;
$gray-700: #495057 !default;
$gray-800: #343a40 !default;
$gray-900: #212529 !default;
$black:    #000 !default;

// scss-docs-start theme-color-variables
$primary:       $blue !default;
$secondary:     $gray-600 !default;
$success:       $green !default;
$info:          $cyan !default;
$warning:       $yellow !default;
$danger:        $red !default;
$light:         $gray-100 !default;
$dark:          $gray-900 !default;
```

- `$theme-colors`라는 테마 색상을 커스터마이징 하여 사용할 수 있음
    - 만약 `primary`와 `secondary`만 변경했다고 가정할 경우, `sucess`부터 모든 내용은 `variables`에 정의되어 있기 때문에 `import`문 위에 작성할 수 없음
    - 그러나 모든 색상을 변경했다고 가정할 경우, `import`문 위에서도 사용할 수 있음 (더 권장되는 선언 방식)

```scss
// Available
$theme-colors: (
  "primary":    orange,
  "secondary":  red,
  "success":    red,
  "info":       red,
  "warning":    red,
  "danger":     red,
  "light":      red,
  "dark":       red
);

@import "../node_modules/bootstrap/scss/variables";
@import "../node_modules/bootstrap/scss/mixins";
@import "../node_modules/bootstrap/scss/root";

// Unavailable
$theme-colors: (
  "primary":    orange,
  "secondary":  red,
  "success":    $success,
  "info":       $info,
  "warning":    $warning,
  "danger":     $danger,
  "light":      $light,
  "dark":       $dark
);

@import "../node_modules/bootstrap/scss/variables";
@import "../node_modules/bootstrap/scss/mixins";
@import "../node_modules/bootstrap/scss/root";
```