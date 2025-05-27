FastAPI를 공부했다면 꼭 알아야할 내용들을 정리.  
자료는 "FastAPI로 배우는 백엔드 프로그래밍 with 클린 아키텍처" 책과 인터넷 검색, gpt4을 참고.

# 1. FastAPI 란?
파이썬 기반의 오픈소스 웹 프레임워크

# 2. FastAPI 특징 및 비교

## 2.1 FastAPI 특징
- 실행 속도가 빠르다 
  : 파이썬 프레임워크 중 가장 빠른 성능을 자랑하며 Node.js, Go와 비교해 동등한 성능  
- 쉽다
  : 사용하고 배우기 쉽도록 설계
- 표준을 준수한다 
  : API의 표준인 OpenAPI JSON 스키마를 기반으로 하며 완전히 호환   

  Fastapi로 api를 작성하면 자동으로 openAPI 명세를 (openapi.json) 생성하고 이를 사용하는 swagger가 시각화, 테스트해볼 수 있는 UI를 제공

## 2.2 Django, Flask, FastAPI 비교  

| Framework | 특징 |
| :---: | --- |
| Django | - 기능이 풍부하다. 웹 프레임워크가 갖춰야할 수많은 기능 내장 <br> - 객체 관계 매핑이 내장되어 데이터베이스를 쉽게 다룰 수 있으나 이로 인해 동작이 무겁고 구동에 시간 소요<br> - MVC, MVT 패턴을 기본 아키텍처로 가진다. <br> - admin 앱을 지원하므로 admin 기능 손쉽게 구현 가능 <br> - 공식 문서가 상세하고 참고 자료가 많다. <br> - 다른 프레임워크에 비해 학습 시간이 더 필요하다. |
| Flask | - 가볍게 구동시킬 수 있는 서버를 빨리 만들 수 있다. <br> - 라우팅, 템플릿, 데이터베이스 연동 등의 기능을 기본으로 제공한다. <br> - 기본으로 제공하는 기능이 적으므로 필요한 기능을 확장할 때 적합한 라이브러리를 직접 찾아서 적용해야 한다. 하지만 그만큼 자유도가 높다. <br> - 빠르게 프로토타이빙하기에 적합하다. |
| FastAPI | - django와 flask의 중간 정도의 기본 기능을 제공하지만 가볍고 속도가 빠르다. <br> - 러닝 커브가 낮으므로 쉽게 배울 수 있다. <br> - 다른 프레임워크에 비해 커뮤니티의 수가 적고 자료가 부족하다. |

# 3. FastAPI 구동 방법  
➡️ **ASGI** 서버 필요  
FastAPI는 ASGI 앱으로 만들어졌기 때문에  
**ASGI 서버(Uvicorn 등)** 를 통해서만 구동 가능.

## 3.1 ASGI 란? 
Asynchronous Server Gateway Interface  
➡️ 비동기(Async) Python 웹 프레임워크를 위한 표준 인터페이스

## 3.2 왜 ASGI가 필요할까?
기존 wsgi는 동기 방식만 지원.  
최근에 실시간, websocket, 비동기 API 많아지면서 ASGI 사용  

- 비동기/동기 모두 지원
- WebSocket 지원
- 더 나은 동시성 처리

## 3.3 주요 ASGI 서버  
- Uvicorn: 성능이 매우 우수하고 빠르며 대규모 응용 프로그램에 적합
- Hypercorn: 약간 느릴 수 있으나 높은 처리량이나 낮은 지연시간을 필요로 하는 작업에 적합, 여러 프레임워크와 호환되는 플러그인 시스템 지원  

작은 규모의 프로젝트나 FastAPI만 사용하는 경우 Uvicorn,   
더 복잡한 환경에서는 Hypercorn이 많은 유연성 제공하여 적합

## 3.4 ASGI의 위치  
```
[웹 브라우저] → [웹 서버 (ex: Uvicorn)] → [ASGI] → [FastAPI 앱]
```
Uvicorn, Hypercorn 같은 ASGI 서버가 FastAPI 같은 ASGI 앱 실행.

## 3.5 FastAPI 실행 명령  

```
uvicorn main:app --reload
```
- ```main```: 파이썬 파일 이름 (```main.py```)
- ```app```: FastAPI 인스턴스 객체
- ```--reload```: 코드 변경 시 자동 반영 (개발용)



# 4. Pydantic 

## 4.1 Pydantic 이란? 필요한 이유  
: 데이터 유효성 검사와 직렬화/역직렬화를 위해 FastAPI가 기본으로 사용하고 있는 라이브러리  

- 정형화된 데이터 구조 정의  
- Request 검증 자동화 : JSON -> Python 객체 변환 + 자동 검증
- Response 직렬화 자동화 : Python 객체 -> JSON
- 타입 기반 문서 자동화(swagger)
- 안정성 확보


## 4.2 Pydantic 모델 정의 방법  

### 기본 모델  
```python 
from pydantic import BaseModel

class Item(BaseModel):
    name: str
    description: str | None = None
    price: float
    tax: float | None = None
```
- BaseModel 상속
- 타입 힌트 기반으로 자동 검증 + 문서화  

### Nested 모델 (중첩 구조)  
```python 
class User(BaseModel):
    username: str

class Post(BaseModel):
    title: str
    author: User
```

### Response 모델 지정  
```python
@app.post("/items/", response_model=Item)
def create_item(item: Item):
    return item
```

### Field: 검증 조건 추가  
```python 
from pydantic import BaseModel, Field

class Item(BaseModel):
    name: str = Field(..., min_length=3, max_length=50)
    price: float = Field(..., gt=0)
```

### 필수/선택 필드 지정
```python
from pydantic import BaseModel

class Item(BaseModel):
    name: str   # 필수 필드 
    description: Optional[str]  # 또는 name: str | None 선택 필드
    price: float = Field(..., gt=0) # Field(...)은 필수 필드 
    store: str | None = Field(None, max_length=100)  # Field(None)은 선택 필드 
```

# 5. 라우터 정의  
  
```python
@app.post("/users/", response_model=schemas.UserOut)
def create_user(user: schemas.UserCreate, db: Session = Depends(get_db)):
    return crud.create_user(db, user)

@app.get("/users/", response_model=list[schemas.UserOut])
def read_users(skip: int = 0, limit: int = 10, db: Session = Depends(get_db)):
    return crud.get_users(db, skip=skip, limit=limit)

@app.get("/users/{user_id}", response_model=schemas.UserOut)
def read_user(user_id: int, db: Session = Depends(get_db)):
    db_user = crud.get_user(db, user_id)
    if not db_user:
        raise HTTPException(status_code=404, detail="User not found")
    return db_user

@app.put("/users/{user_id}", response_model=schemas.UserOut)
def update_user(user_id: int, user: schemas.UserUpdate, db: Session = Depends(get_db)):
    updated = crud.update_user(db, user_id, user)
    if not updated:
        raise HTTPException(status_code=404, detail="User not found")
    return updated

@app.delete("/users/{user_id}", response_model=schemas.UserOut)
def delete_user(user_id: int, db: Session = Depends(get_db)):
    deleted = crud.delete_user(db, user_id)
    if not deleted:
        raise HTTPException(status_code=404, detail="User not found")
    return deleted

```
- 경로 매개변수 : URL 안에 포함됨 "users/{user_id}" ex. /users/10  
- 쿼리 매개변수 : ?key=value 형태로 URL 뒤에 붙음. ex. /users?limit=10
- Depends(get_db) : 의존성 주입  
  - 함수의 파라미터로 사용시 해당 함수 실행 후 자동으로 결과 주입  
  - 이외에 여러 사례는 다음 주제로 정리

# 6. ORM(객체-관계 매핑) - SQLAlchemy
## 5.1 ORM 이란
: 어플리케이션과 데이터베이스 연결 시,  
SQL 언어가 아닌 어플리케이션 개발 언어로 데이터베이스에 접근할 수 있게 해주는 도구   

=> "따로 SQL문을 작성할 필요없이 객체를 통해 간접적으로 데이터베이스를 조작"   
=> "DB 종류에 종속되지 않음"  

- SQL query  
```
INSERT INTO user (name, nickname) VALUES ('kim', 'kimm');
```

- ORM  
```
user = User(name='kim', nickname='kimm')
db.session.add(user)
```

### Python ORM 종류  
: SQLAlchemy, Django ORM 등  

## 5.2 SQLAlchemy 사용법

### 초기 설정  
```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from dotenv import load_dotenv
import os

load_dotenv()

SQLALCHEMY_DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@localhost:5432/news_db")
# postgresql://<username>:<password>@<host>:<port>/<database_name>

engine = create_engine(SQLALCHEMY_DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()
```
- create_engine(): DB 연결 함수
- sessionmaker(): 데이터 저장 및 관리를 위한 세션 생성 
- declarative_base(): 매핑 선언
  - ORM 클래스 정의를 위한 기반 클래스 생성 -> ORM 모델 정의의 시작점으로 필수적으로 한번 선언해주어야 함  
  - metadata 관리 -> ```Base.metadata```는 테이블이나 컬럼 정보 접근 가능, ```Base.metadata.create_all(engine)```으로 테이블을 DB에 자동 생성  
  - 모든 서브 클래스(ex. Keyword)의 매핑 정보 기록   
ex  
```python
from sqlalchemy import Column, Integer, String, create_engine
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'user'
    id = Column(Integer, primary_key=True)
    name = Column(String)

class Post(Base):
    __tablename__ = 'post'
    id = Column(Integer, primary_key=True)
    title = Column(String)

# 이 시점에서 metadata에 2개의 테이블 정의가 들어가 있음
print(Base.metadata.tables.keys())  
# 출력: dict_keys(['user', 'post'])

# 특정 테이블 구조 확인
print(Base.metadata.tables['user'].columns.keys())
# 출력: ['id', 'name']

```

```python
from sqlalchemy import Column, Integer, String, create_engine
from sqlalchemy.ext.declarative import declarative_base

Base = declarative_base()

class User(Base):
    __tablename__ = 'user'
    id = Column(Integer, primary_key=True)
    name = Column(String)
    nickname = Column(String)

engine = create_engine('postgresql://postgres:postgres@localhost:5432/news_db')

# create DB tables
Base.metadata.create_all(engine)

```


### ORM 모델 클래스 정의  

models.py
```python
from sqlalchemy import Column, Integer, String, DateTime, Float
from .database import Base

class Keyword(Base):
    __tablename__ = "keywords"

    id = Column(Integer, primary_key=True, index=True)
    keyword = Column(String, index=True)
    score = Column(Float)
    news_id = Column(Integer, index=True)
    created_at = Column(DateTime) 
``` 
- primary_key 지정
- index=True : 인덱스 생성(검색 성능 높임)
 

```python
@app.get("/keywords/search/{keyword_text}", response_model=List[schemas.Keyword])
def search_keywords(keyword_text: str, db: Session = Depends(get_db)):
    keywords = db.query(models.Keyword).filter(
        models.Keyword.keyword.ilike(f"%{keyword_text}%")
    ).all()
    return keywords
```

database.py
```python
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker
from dotenv import load_dotenv
import os

load_dotenv()

SQLALCHEMY_DATABASE_URL = os.getenv("DATABASE_URL", "postgresql://postgres:postgres@localhost:5432/news_db")

engine = create_engine(SQLALCHEMY_DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close() 
```