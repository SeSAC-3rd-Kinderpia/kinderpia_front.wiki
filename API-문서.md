##  목차
- [기본 정보](#API-기본-정보)
- [회원 기능](#회원-기능)
- [장소 기능](#장소-기능)
- [모임 기능](#모임-기능)

## API 기본 정보
### 공통 사항

* 기본 URL:<br/>
    AWS - EC2  : http://ec2-3-38-150-41.ap-northeast-2.compute.amazonaws.com/ <br/>
    local : http:localhost:8080/<br/>

* 기본 설정
```typescript
export const requestHeader = axios.create({
  baseURL: process.env.REACT_APP_API_URL || 'http://localhost:8080',
  withCredentials: true,                                                  // CORS 요청 시 쿠키 전송 허용
  timeout: 5000,                                                          // 요청 타임아웃 5초
  headers: {
    'Content-Type': 'application/json; charset=utf-8',                    // JSON 형식 데이터 전송
    Accept: 'application/json',                                           // JSON 형식 응답 요청
  },
});
```

* 응답 구조
```json
// 성공 응답
{
  "status": number,
  "message": string,
  "data": any
}

// 에러 응답
{
  "status": number,
  "message": string,
  "error": string
}
```

* 상태코드 ( status )
```
200: 성공
201: 생성 성공
400: 잘못된 요청
401: 인증 필요
403: 권한 없음
404: 리소스 없음
500: 서버 에러
```

## 회원 기능

#### 로그인
- 요쳥함수
```typescript
export const postUserLogin = async (data: LoginFormInputs) => {
  const response = await requestHeader.post('/api/user/login', data, {
    withCredentials: true,
  });
  return response.data;
};
```
- 성공 응답 예시
```json
{
  "data":true,
  "status":200,
  "message":"로그인 완료"
}
```

#### 회원정보 중복검사
- 요쳥함수
```typescript
export const checkDuplicate = async (field: string, value: string) => {
  const response = await requestHeader.post(`/api/user/check/${field}`, {
    [field]: value,
  });
  return response;
};
```
- 성공 응답 예시
```json
// 사용자 아이디 중복검사
{
  "data":false,
  "status":200,
  "message":"사용 가능한 사용자 아이디입니다."
}

// 닉네임 중복 검사
{
  "data":false,
  "status":200,
  "message":"사용 가능한 닉네임입니다."
}

// 이메일 중복검사
{
  "data":false,
  "status":200,
  "message":"사용 가능한 이메일 입니다."
}

// 전화번호 중복검사
{
  "data":false,
  "status":200,
  "message":"사용 가능한 전화번호입니다."
}
```

#### 회원조회
- 요쳥함수
```typescript
export const getUser = async () => {
  const response = await requestHeader.get(`/api/user`);
  return response;
};
```
- 성공 응답 예시
```json

```

#### 회원정보수정 개별
- 요쳥함수
```typescript
export const updateUser = async (data: { [key: string]: any }) => {
  const response = await requestHeader.put('/api/user', data);
  return response;
};
```
- 성공 응답 예시
```json

```

#### 사용자 모임 일정 목록 조회
- 요쳥함수
```typescript
export const getUserMeetingScheduleList = async () => {
  const response = await requestHeader.get(`/api/user/meetingTime/list`);
  return response;
};
```
- 성공 응답 예시
```json

```

#### 회원 탈퇴
- 요쳥함수
```typescript
export const deleteUser = async () => {
  const response = await requestHeader.patch('/api/user/logical');
  return response;
};
```
- 성공 응답 예시
```json

```

#### 사용자 모임 목록조회
- 요쳥함수
```typescript
export const getUserMeetingList = async (page: number) => {
  const response = await requestHeader.get(
    `/api/user/meeting/list?page=${page}&size=10`
  );
  return response;
};
```
- 성공 응답 예시
```json

```

#### 사용자 모임 목록 조회(모임장)
- 요쳥함수
```typescript
export const getUserLeaderMeetingList = async (page: number) => {
  const response = await requestHeader.get(
    `/api/user/meeting/leader/list?page=${page}&size=10`
  );
  return response;
};
```
- 성공 응답 예시
```json

```


## 장소 기능


## 모임 기능