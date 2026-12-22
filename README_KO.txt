블록 RPG 몬스터 GLB 로딩 수정

수정 파일:
- blockrpg-main/server.js

원인:
서버 Content-Security-Policy에서 Three.js GLTFLoader가 있는 cdn.jsdelivr.net을 script-src에 허용하지 않았고,
Hugging Face GLB 요청 도메인도 connect-src에 허용하지 않았습니다.
이로 인해 GLTFLoader 스크립트 또는 GLB 모델 요청이 브라우저 정책에 차단될 수 있었습니다.

적용:
1. 압축을 풉니다.
2. 기존 프로젝트의 blockrpg-main/server.js를 덮어씁니다.
3. 서버를 재시작한 뒤 브라우저를 새로고침합니다.

검증:
node --check server.js 문법 검사 통과.
실제 배포 서버에서 브라우저 렌더링 테스트는 수행하지 않았습니다.
