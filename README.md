# 온잇 (ONIT) · GitHub Pages 배포 가이드

## 1. 수정할 곳 (`index.html`)
- `STORE_CONFIG.inquiryUrl`: 카카오톡 오픈채팅 or 인스타그램 DM 주소
- `PRODUCTS` 배열: 실제 상품명, 가격, 컬러, 사이즈, `img`(사진 경로), `payUrl`(스마트스토어·토스/페이앱 링크결제 주소)
- 하단 `bizInfo`: 사업자 정보(상호, 대표자명, 사업자등록번호, 통신판매업신고번호)

## 2. 사진 넣기
- 같은 폴더에 `images/` 폴더를 만들고 사진 파일을 올린 뒤, `img: "images/blazer.jpg"`처럼 적으면 됩니다.

## 3. GitHub Pages 무료 배포
1. GitHub 저장소 생성 (예: `onit`, Public)
2. `index.html`과 `images/` 폴더 업로드
3. Settings → Pages → Branch: `main` / `(root)` 저장
4. 약 1분 뒤 `https://아이디.github.io/onit/` 주소로 오픈! (이후 `onitshop.kr` 같은 개인 도메인 연결 가능)
