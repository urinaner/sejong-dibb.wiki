# 페이지 URI 설계

- **학과**
    - 학과소개: `/about`
    - 교수소개: `/about/faculty`
    - 조직도: `/about/organization`
- **대학**
    - 학부교과과정: `/undergraduate/curriculum`
    - 입학/장학 (학사/입학): `/undergraduate/admission-scholarship`
- **대학원**
    - 소개: `/graduate/overview`
    - 교과과정: `/graduate/curriculum`
- **바융소식**
    - 공지사항: `/news`
    - 세미나: `/news`
    - 연구 논문: `/news`
    - 공지 사항 조회: `/news`
    - 연구 논문 조회: `/news`
    - 세미나실 예약: `/news`
    - 세미나 조회: `/news`
- **세미나실 예약**
    - 세미나실 예약: `/seminar-rooms/reservation`

## 관리자

1. **관리자 로그인 페이지**
    - 로그인: `/admin/login`
    
    이 페이지는 관리자가 사이트 관리 기능에 접근하기 위해 로그인하는 인터페이스를 제공합니다.
    
2. **관리자 등록 페이지**
    - 등록: `/admin/register`
    
    새로운 관리자 계정을 생성할 수 있는 페이지입니다. 보통 이 페이지는 기존의 관리자만 접근할 수 있도록 제한됩니다.
    
3. **관리자 대시보드**
    - 대시보드: `/admin/dashboard`
    
    로그인 후 관리자가 접근하는 메인 페이지로, 사이트 전체의 관리 상태를 보여주며, 다양한 관리 기능으로의 링크를 제공합니다.
    
4. **관리자 기능**
    - 사용자 관리: `/admin/users`
    - 콘텐츠 관리: `/admin/content`
    - 설정: `/admin/settings`