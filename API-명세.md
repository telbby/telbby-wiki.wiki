- 최초 작성자: [@hseoy](https://github.com/hseoy)
- 최초 작성일: 2021.11.02
- 마지막 작성자: [@Seogeurim](https://github.com/Seogeurim)
- 마지막 수정일: 2021.12.06
- Description: API들의 형식을 기술합니다.

---

- 🟦 : API
- 🟩 : GET
- 🟥 : POST
- 🟧 : PUT
- 🟫 : PATCH
- ⬛ : DELETE

_API 명세 목차는 화면 우측 상단의 **Pages**를 열어보면 확인할 수 있습니다._

# 🟦 Auth API

description: JWT 토큰 등 인증과 관련된 로직을 수행합니다.

## 🟥 POST api/auth

- description : 로그인 정보를 받아 JWT 토큰을 반환합니다.
- Request
    - Request Body :
        
        ```tsx
        {
            "userId": string;
            "password": string;
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        Set-Cookie: "X-Refresh-Token=[Refresh Token(JWT)]"
        ```
        
    - Response Body
        
        ```tsx
        {
            "access": string;
        }
        ```
        

## 🟩 GET api/auth/logout

- description : cookie의 refresh token을 없애 로그아웃을 수행합니다.
- Response
    - Response Header
        
        ```yaml
        Set-Cookie: "" # cleared
        ```
        

## 🟩 POST api/auth/refresh

- description : refresh token을 사용해 새로운 access token을 가져옵니다.
- Request
    - Request Header :
        
        ```yaml
        Cookie: "X-Refresh-Token=[Refresh Token(JWT)]"
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "access": string;
        }
        ```
        

# 🟦 Users API

description: 사용자 관련된 CRUD 를 수행합니다.

## 🟩 GET api/users

- description : idx(사용자 고유번호)를 사용해 사용자 정보를 가져옵니다.
- Request
    - Request Query:
        
        ```tsx
        {
            "uid": string; // Required
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "userId": string;
            "createdAt": string; // Date - ex) "2021-11-02T05:12:43.882Z",
            "updatedAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
        }
        ```
        

## 🟥 POST api/users

- description : 새로운 사용자를 생성합니다.
- Request
    - Request Body :
        
        ```tsx
        {
            "userId": string;
            "password": string;
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "uid": string;
            **"createdAt": string; // Date - ex) "2021-11-02T05:12:43.882Z",
            "updatedAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
        }
        ```
        

# 🟦 Projects API

description: 프로젝트 관련된 CRUD 를 수행합니다.

## 🟩 GET api/projects/id/:id

- description : 프로젝트 id를 통해 프로젝트 정보를 가져옵니다.
- Request
    - Request Header:
        
        ```tsx
        {
            "authorization": string; // Required
        }
        ```

    - Request Param:
        
        ```tsx
        {
            "id": number; // Required
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "id": number;
            "name": string;
            "clientId": string;
            "description": "string | null";
            "domain": "string | null";
            "image": "string | null";
            "question": "string | null";
            "createdAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
            "updatedAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
            "theme": {
        	"id": number;
        	"name": string;
            }
            "user": {
                "uid": string;
            }
        }
        ```
        

## 🟩 GET api/projects/user

- description : user가 등록한 프로젝트 목록을 가져옵니다.
- Request
    - Request Header:
        
        ```tsx
        {
            "authorization": string; // Required
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "projectList": [
                {
                    "id": number;
        	    "name": string;
        	    "clientId": string;
        	    "domain": "string | null";
                },
        	...
            ],
            "count": number;
        }
        ```
        

## 🟥 POST api/projects

- description : 새로운 프로젝트를 생성합니다.
- Request
    - Request Header:
        
        ```tsx
        {
            "authorization": string; // Required
        }
        ```
        
    - Request Body :
        
        ```tsx
        {
            "name": string; // Required
            "domain": string;
            "description": string;
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "id": number;
            "createdAt": string; // Date - ex) "2021-11-02T05:12:43.882Z",
            "updatedAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
        }
        ```
        

## 🟫 PATCH api/projects/id/:id

- description : 프로젝트의 항목을 수정합니다.
- Request
    - Request Header:
        
        ```yaml
        Content-Type: "multipart/form-data"
        ```
        
    - Request Body:
        
        ```tsx
        {
            "name": string;
            "description": string;
            "domain": string;
            "question": string;	
            "themeId": number;
            "image": File;
        }
        ```
        
- Response
    - Response Header
        
        ```tsx
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            "id": number;
            "createdAt": string; // Date - ex) "2021-11-02T05:12:43.882Z",
            "updatedAt": string; // Date - ex) "2021-11-02T05:12:43.882Z"
        }
        ```
        

## ⬛ DELETE api/projects/id/:id

- description : 프로젝트를 삭제합니다.
- Request
    - Request Header:
        
        ```tsx
        {
            "authorization": string; // Required
        }
        ```
        
    - Request Param:
        
        ```tsx
        {
            "id": number; // Required
        }
        ```
        
- Response
    - Response Header
        
        ```yaml
        Content-Type: "application/json"
        ```
        
    - Response Body
        
        ```tsx
        {
            // 204 No Content
        }
        ```