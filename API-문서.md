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
