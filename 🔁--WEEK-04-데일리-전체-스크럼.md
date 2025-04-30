## 4월 16일 수요일

<details>
<summary>세부 내용 보기</summary>

<h2>프론트엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>예은
    <ul>
      <li>✅ 구글 Oauth 로직 구글링</li>
        <ul>
          <li>기존에 구현한 firebase에서 어떻게 로직 변동할지</li>
        </ul>
      <li>❌ 구글 Oauth 로직 변경된 버전으로 구현
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>❌ 로그인 페이지에서 로그인 할 경우 accesstoken과 refreshtoken을 잘 생성하는지 확인, 토큰 잘 갱신되도록 하기, 세션 만료 로직 구현(어제 잘 이해가 안 되어서 백엔드팀에 퇴근 전에 질문했었음)</li>
       <li>❌ useEffect를 통해 입력값을 받아오도록 하기</li>
       <li>✅ 로그인 관련 로직 수정</li>
    </ul>
  </li>
</ul>

<h3>📋 오늘 할 일</h3>
<ul>
  <li>예은
    <ul>
      <li><s>구글 Oauth 로직된 버전으로 구현</s> →보류</li>
      <li>모든 페이지에 서버통신 로직적용. (useEffect)</li>
      <li>Socket.io 사용법 공부 및 적용 테스트 → mock server만들어서 테스트 (바로 내일부터 적용 가능한 정도 수준으로)</li>
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>accesstoken 만료와 refreshtoken 만료시 어떻게 동작하는지에 대해서 자세하게 구현하기</li>
       <li>Register 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
    </ul>
  </li>

</ul>

<h2>백엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>웅비
    <ul>
      <li>✅ 엑세스 토큰 재발급 API링</li>
      <li>✅ 엑세스 토큰 검증 API</li>
      <li>✅ 로그아웃 API</li>
      <li>✅ 인증 관련 테스팅</li>
      <li>❌ 유저 관련 테스트코드 작성</li>
      <li>❌ OAuth 관련 API (보류)</li>
   </ul>
  </li>

  <li>정수
    <ul>
       <li>✅ 채팅서버 #2 이슈 Socket io 관련 로직, PR 올리기</li>
        <ul>
          <li>✅ socket join 구현하기</li>
          <li>✅ 채팅 주고받기</li>
        </ul>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>✅웅비 님 PR 확인</li>
       <li>✅통합을 위한 신규 브랜치 생성 -> PR 올리기</li>
       <li>❌친구목록 조회</li>
       <li>✅친구 기능 테스트 코드 작성</li>
    </ul>
  </li>
</ul>

</ul>

<h3>📋 오늘 할 일</h3>

<li>완성되지 않은 API 정리하기</li>

<ul>

  <li>웅비
    <ul>
      <li>게임서버 아키텍처 설계</li>
      <li>유저서버 관련 테스트코드 작성</li>
   </ul>
  </li>

  <li>정수
    <ul>
       <li>채팅서버 피드백 반영 후 인영님께 승인 받기</li>
       <li>swagger 문서에 에러도 포함할 수 있도록 변경 (유저, 인증, 채팅)</li>
       <li><s>채팅 서버 redis adaptor 적용</s></li>
       <li><s>채팅 서버 kafka 이벤트 처리</s></li>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>친구 목록 조회 API</li>
       <li>친구 목록 조회 API 테스트</li>
    </ul>
  </li>

</ul>

</details>

## 4월 17일 목요일

<details>
<summary>세부 내용 보기</summary>

<h2>프론트엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>예은
    <ul>
      <li>❌ 모든 페이지에 서버통신 로직적용. (useEffect)</li>
      <li>❌ Socket.io 사용법 공부 및 적용 테스트 → mock server만들어서 테스트 (바로 내일부터 적용 가능한 정도 수준으로)</li>
      <li>❌ Chat server와의 webSocket 연결 (mockServer 연결 완료)</li>
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>✅ accesstoken 만료와 refreshtoken 만료시 어떻게 동작하는지에 대해서 자세하게 구현하기</li>
       <li>❌ Register 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
    </ul>
  </li>
</ul>

<h3>📋 오늘 할 일</h3>
<ul>
  <li>예은
    <ul>
      <li>모든 페이지에 서버통신 로직적용. (useEffect) ← 이게 중요</li>
      <li>Socket.io 사용법 공부 및 적용 테스트 → mock server만들어서 테스트 (바로 내일부터 적용 가능한 정도 수준으로)</li>
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>Register 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
       <li>Setting 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
       <li>history 페이지에서 입력값을 받아오도록 구현하기</li>
       <li>friend list 페이지에서 입력값을 받아오도록 구현하기</li>
       <li><s>game 페이지에서 입력값을 받아오도록 구현하기 ← X 게임 제외</s></li>
    </ul>
  </li>

</ul>

<h2>백엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>웅비
      <li>✅ 게임서버 아키텍처 설계</li>
      <li>✅ 유저서버 관련 테스트코드 작성</li>
  </li>

  <li>정수
    <ul>
       <li>✅ 채팅서버 피드백 반영 후 인영님께 승인 받기</li>
       <li>❌ swagger 문서에 에러도 포함할 수 있도록 변경 (유저, 인증, 채팅)</li>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>✅ 친구 목록 조회 API 구현</li>
       <li>✅ 친구 목록 조회 API 테스트코드 작성</li>
    </ul>
  </li>
</ul>

</ul>

<h3>📋 오늘 할 일</h3>

<ul>

  <li>웅비
    <ul>
      <li>게임서버 개발환경 어떻게 할지 설계</li>
      <li>게임서버 개발 진행 (큰 틀부터 잡는거)</li>
      <li>유저 온라인 상태 확인 기능 수정 (유저서버 친구서버 통합 이후 수정사항 생김)</li>
      <li>프론트, 백 통합 테스트 환경 구성</li>
   </ul>
  </li>

  <li>정수
    <ul>
       <li>swagger 문서에 에러도 포함할 수 있도록 변경 (유저, 인증, 채팅)</li>
       <li>채팅 서버 redis adaptor 적용</li>
       <li>채팅 서버 kafka 이벤트 처리</li>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>친구 목록 조회 기능 수정, 내게 온 친구요청 조회 API 구현</li>
       <li>친구관련 api에 kafka작업 (이벤트를 발생시키기)</li>
    </ul>
  </li>

</ul>

</details>

## 4월 18일 금요일

<details>
<summary>세부 내용 보기</summary>

<h2>프론트엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>예은
    <ul>
      <li>모든 페이지에 서버통신 로직적용. (useEffect) ← 이게 중요</li>
      <li>✅ Socket.io 사용법 공부 및 적용 테스트 → mock server만들어서 테스트 (바로 내일부터 적용 가능한 정도 수준으로)</li>
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>✅Register 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
       <li>✅Setting 페이지에서 입력값을 useEffect를 사용하여 잘 받아오도록 구현하기</li>
       <li>✅history 페이지에서 입력값을 받아오도록 구현하기</li>
       <li>❌friend list 페이지에서 입력값을 받아오도록 구현하기</li>
       <li><s>game 페이지에서 입력값을 받아오도록 구현하기 ← X 게임 제외</s></li>
    </ul>
  </li>

</ul>

<h3>📋 오늘 할 일</h3>
<ul>
  <li>예은
    <ul>
      <li>차단 API 적용</li>
      <li>친구 페이지 관련 페이지 완성</li>
   </ul>
  </li>

  <li>혜주
    <ul>
       <li>friend list 페이지에서 입력값을 받아오도록 구현하기</li>
    </ul>
  </li>

</ul>

<h2>백엔드</h2>

<h3>🧐 어제 한 일</h3>
<ul>

  <li>웅비
      <li>❌ 게임서버 개발환경 어떻게 할지 설계</li>
      <li>❌ 게임서버 개발 진행 (큰 틀부터 잡는거)</li>
      <li>✅ 유저 온라인 상태 확인 기능 수정 (유저서버 친구서버 통합 이후 수정사항 생김)</li>
      <li>❌ 프론트, 백 통합 테스트 환경 구성</li>
  </li>

  <li>정수
    <ul>
       <li>swagger 문서에 에러도 포함할 수 있도록 변경 (유저, 인증, 채팅)</li>
       <li>✅ 채팅 서버 redis adaptor 적용</li>
       <li>✅ 채팅 서버 kafka 이벤트 처리</li>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>✅ 친구 목록 조회 기능 수정, 내게 온 친구요청 조회, 친구 관계 조회 API 구현 및 테스트코드 작성</li>
       <li>✅ 친구관련 api에 kafka작업 (이벤트를 발생시키기)</li>
    </ul>
  </li>
</ul>

</ul>

<h3>📋 오늘 할 일</h3>

<ul>

  <li>웅비
    <ul>
      <li>친구 검색시 관계 표시</li>
      <li>배포환경 셋팅 &프론트와 테스팅</li>
   </ul>
  </li>

  <li>정수
    <ul>
       <li>kafka PR 생성</li>
      <ul>
         <li>start consume 추가할 위치 수정</li>
      </ul>
       <li>소켓 message 응답에 nickname 추가</li>
       <li>error 응답 api 수정</li>
       <li>환경변수 처리</li>
    </ul>
  </li>

  <li>인영
    <ul>
       <li>친구 목록 조회 기능 PR 올리기</li>
       <li>notion에 internal API 표시</li>
    </ul>
  </li>

</ul>

</details>