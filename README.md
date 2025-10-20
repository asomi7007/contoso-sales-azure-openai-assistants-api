# Contoso Sales Assistant Built with the Azure OpenAI Assistant API and Chainlit

이 프로젝트는 Azure OpenAI Assistant API와 Chainlit을 사용하여 구축된 Contoso 영업 어시스턴트입니다. GPT-4o 모델을 활용하여 영업 데이터 분석 및 질의응답 서비스를 제공합니다.

## � 학습 가이드

이 프로젝트는 다음 실습 가이드를 따라 진행할 수 있습니다:

- **📖 전체 문서**: [Contoso Sales Assistant 문서](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/)
- **💬 실습 가이드**: [대화형 Assistant 구축하기](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/conversation/)

### 주요 실습 코드 위치

실습에서 다루는 주요 코드 파일들:

- **`src/app.py`**: Chainlit 기반 채팅 인터페이스 구현
- **`src/event_handler.py`**: Azure OpenAI Assistant API 이벤트 처리
- **`src/create_assistant.py`**: Assistant 생성 및 구성
  - `instructions`: 시스템 프롬프트 정의 (라인 67-80)
  - `tools_list`: Function Calling 도구 정의 (라인 82-108)
  - `ask_database` 함수 스키마 정의 포함
- **`src/instructions.txt`**: 📝 상세 시스템 프롬프트 (배포용)
  - Assistant의 역할 및 행동 가이드라인
  - SQL 쿼리 제약 조건 (최대 30행 제한 등)
  - 시각화 및 응답 형식 지침
- **`src/sales_data.py`**: 🔧 Function Calling 구현
  - `ask_database()`: SQL 쿼리 실행 함수 (라인 94-115)
  - `get_database_info()`: DB 스키마 정보 반환 (라인 69-92)
  - SQLite 쿼리 및 결과 처리 로직
- **`src/database/`**: SQLite 데이터베이스 및 샘플 데이터
  - `contoso-sales.db`: 영업 데이터 DB
  - `data-generator/populate_sales_data.sql`: 샘플 데이터 생성 스크립트

## �🚀 빠른 시작 (Quick Start)

### ⚠️ 중요: Azure 로그인 사전 준비

배포 스크립트를 실행하기 전에 **반드시** 다음 단계를 먼저 수행하세요:

1. **시크릿/프라이빗 브라우저 창을 엽니다** (Chrome 시크릿 모드, Edge InPrivate 등)
2. **Azure Portal에 로그인합니다**: https://portal.azure.com
3. **2단계 인증(MFA)을 완료합니다**
4. **브라우저 창을 열어둔 채로** 배포 스크립트를 실행합니다

이렇게 하면 디바이스 코드 로그인 시 2단계 인증이 이미 완료된 상태로 진행됩니다.

### GitHub Codespaces에서 배포

이 프로젝트는 GitHub Codespaces에서 원클릭 배포가 가능하도록 설정되어 있습니다.

1. **Codespaces 시작**: GitHub에서 "Code" → "Codespaces" → "Create codespace on main"
2. **자동 설정**: 개발 환경이 자동으로 설정됩니다 (Azure CLI, Azure Developer CLI, GitHub CLI 포함)
3. **Azure 배포**: 다음 명령어를 실행하세요:

```bash
./deploy-to-azure.sh
```

4. **디바이스 코드 인증**:
   - 스크립트가 디바이스 코드를 제공합니다 (예: `ABCD1234`)
   - 위에서 열어둔 **시크릿 브라우저 창**에서 https://microsoft.com/devicelogin 을 방문
   - 코드를 입력하고 인증을 완료합니다
   - 2단계 인증이 이미 완료되어 있어 빠르게 진행됩니다

### 수동 배포

Codespaces가 아닌 환경에서 배포하는 경우:

```bash
# 1. 먼저 시크릿/프라이빗 브라우저에서 Azure Portal에 2단계 인증 로그인
#    https://portal.azure.com

# 2. Azure CLI 로그인 (디바이스 코드 사용)
az login --use-device-code

# 3. Azure Developer CLI 로그인 (디바이스 코드 사용)
azd auth login --use-device-code

# 4. 배포 실행
azd up
```

### 배포 중 문제 해결

**"RequestConflict" 오류가 발생하는 경우:**
```bash
# Azure OpenAI 리소스가 프로비저닝 중일 수 있습니다
# 30초~1분 대기 후 다시 실행
azd up
```

**구독이 없다는 오류가 발생하는 경우:**
- Azure Portal에서 구독을 생성하거나 액세스 권한을 요청하세요
- 무료 평가판: https://azure.microsoft.com/free/

## 📋 배포 후 접속 정보

배포가 완료되면 다음과 같은 정보를 받게 됩니다:

- **🌐 애플리케이션 URL**: `https://[앱이름].azurecontainerapps.io/sales`
- **👤 사용자명**: `sales@contoso.com`  
- **🔑 비밀번호**: `password` (코드에 고정됨, `src/app.py`에서 변경 가능)

⚠️ **중요**: 
- URL 끝에 `/sales` 경로를 반드시 포함해야 합니다.
- 프로덕션 환경에서는 `src/app.py`의 비밀번호를 변경하세요!

## 🎮 데모 테스트 시나리오

배포 후 다음 시나리오를 따라 애플리케이션을 테스트할 수 있습니다.

### 1. 애플리케이션 접속 및 로그인

1. **브라우저에서 애플리케이션 URL 접속**
   ```
   https://[앱이름].azurecontainerapps.io/sales
   ```

2. **로그인 정보 입력**
   - 사용자명: `sales@contoso.com`
   - 비밀번호: `password`

3. **UI 설정 (선택사항)**
   - 우측 상단 사용자 아이콘 클릭
   - Light Mode 선택 (프레젠테이션 시 권장)
   - 대화 기록 닫기로 시작

### 2. 기본 기능 테스트

#### 📌 도움말 확인
```
Help
```
또는 다국어 지원 테스트:
```
Help in Korean
(한국어로 도움말)

Help in French
(프랑스어로 도움말)
```
→ Assistant가 사용 가능한 예제 질문 목록을 제공합니다.

#### 📊 시각화: 지역별 매출
```
Create a vivid pie chart of sales by region.
(지역별 매출의 생생한 파이 차트를 만들어줘.)
```
**예상 동작:**
1. LLM이 SQL 쿼리 생성
2. `ask_database` 함수로 데이터베이스 쿼리 실행
3. Code Interpreter가 Python 코드로 파이 차트 생성
4. "Chain of Thought" 드롭다운에서 SQL 쿼리와 Python 코드 확인 가능

### 3. 고급 기능 테스트

#### 🏕️ 제품 정보 조회
```
What beginner-friendly tents does Contoso sell?
(Contoso에서 판매하는 초보자 친화적인 텐트는 무엇인가요?)
```
→ 데이터베이스의 제한된 정보로 기본 응답 제공

#### 📄 컨텍스트 확장: PDF 업로드
1. **`resources/contoso-tents-datasheet.pdf`** 파일을 채팅 창에 드래그 앤 드롭
2. 동일한 질문 재시도:
   ```
   What beginner-friendly tents does Contoso sell?
   (Contoso에서 판매하는 초보자 친화적인 텐트는 무엇인가요?)
   ```
   → Assistants API의 File Search 기능으로 PDF에서 상세 정보 제공

#### 🔗 데이터 통합 분석
```
Show sales of BACKPACKING TENTS by region and include a brief description in the table about each tent.
(지역별 백패킹 텐트 매출을 보여주고, 각 텐트에 대한 간단한 설명을 표에 포함해줘.)
```
→ 데이터베이스 + PDF 정보를 결합한 상세 분석 제공

#### 📥 Excel 파일 생성
```
Create an excel file
(엑셀 파일을 만들어줘)
```
**예상 동작:**
1. Code Interpreter가 Python 코드로 Excel 파일 생성
2. 다운로드 링크 제공
3. Excel에서 열어 확인 가능

### 4. 추가 테스트 질문

```
What are the top 5 products by sales?
(매출 기준 상위 5개 제품은 무엇인가요?)
```

```
Sales by region?
(지역별 매출은?)
```

```
Sales by category?
(카테고리별 매출은?)
```

```
What are the top 5 products by sales for travel?
(여행 카테고리에서 매출 기준 상위 5개 제품은 무엇인가요?)
```

```
Total shipping costs by region?
(지역별 총 배송 비용은?)
```

### 💡 테스트 팁

- **Chain of Thought 확인**: 각 응답의 드롭다운을 클릭하여 SQL 쿼리, 함수 호출 결과, Python 코드 확인
- **다국어 지원**: 한국어, 영어, 프랑스어 등 다양한 언어로 질문 가능
- **시각화**: 파이 차트, 테이블 등 다양한 형식으로 데이터 표현
- **파일 생성**: Excel, PDF, PowerPoint 등 다양한 형식의 파일 생성 가능

## 🏗️ 아키텍처

이 솔루션은 다음 Azure 서비스를 사용합니다:

- **Azure OpenAI Service**: GPT-4o 모델로 AI 어시스턴트 제공
- **Azure Container Apps**: Python/Chainlit 애플리케이션 호스팅
- **Azure Container Registry**: 컨테이너 이미지 저장
- **Azure Log Analytics**: 로깅 및 모니터링
- **Azure Resource Group**: 리소스 관리

### 주요 기능 및 특징

1. **🧠 컨텍스트 관리**: Azure OpenAI Assistants API로 대화 컨텍스트 관리
2. **📊 데이터 분석**: SQL 쿼리 생성 및 실행, 읽기 전용 데이터베이스 액세스
3. **📈 시각화**: Code Interpreter로 파이 차트, 테이블 등 다양한 시각화 생성
4. **📥 파일 생성**: Excel, PDF, PowerPoint 등 다양한 형식의 파일 생성
5. **🔒 보안**: 읽기 전용 데이터베이스로 SQL Injection 방지
6. **🔗 데이터 통합**: 데이터베이스 + 업로드된 문서(PDF)를 결합한 분석
7. **🌍 다국어 지원**: 한국어, 영어, 프랑스어 등 다양한 언어로 대화 가능

## 🛠️ 로컬 개발

### 필요 조건

- Python 3.12+
- Azure 구독
- Docker (선택사항)

### 환경 설정

1. **저장소 복제**:
```bash
git clone <repository-url>
cd contoso-sales-azure-openai-assistants-api
```

2. **Python 의존성 설치**:
```bash
pip install -r requirements-dev.txt
```

3. **환경 변수 설정**:
`.env` 파일을 생성하고 다음 변수들을 설정하세요:

```env
AZURE_OPENAI_ENDPOINT=your-openai-endpoint
AZURE_OPENAI_API_KEY=your-api-key
AZURE_OPENAI_API_VERSION=2024-05-01-preview
AZURE_OPENAI_DEPLOYMENT=gpt-4o
AZURE_OPENAI_ASSISTANT_ID=your-assistant-id
ASSISTANT_PASSWORD=your-password
```

4. **로컬 실행**:
```bash
cd src
chainlit run app.py
```

## 📁 프로젝트 구조

```
├── .devcontainer/          # GitHub Codespaces 설정
│   ├── devcontainer.json   # 개발 컨테이너 구성
│   └── setup.sh           # 자동 설정 스크립트
├── docs/                   # 실습 문서 (MkDocs)
│   ├── docs/
│   │   ├── conversation.md # 💬 대화형 Assistant 구축 실습
│   │   ├── deployment.md   # 배포 가이드
│   │   └── development.md  # 개발 가이드
│   └── mkdocs.yml         # 문서 설정
├── infra/                  # Azure 인프라 (Bicep)
│   ├── main.bicep         # 메인 인프라 템플릿
│   ├── aca.bicep          # Container Apps 리소스
│   └── main.parameters.json # 배포 파라미터
├── src/                    # 🎯 실습 코드 (주요 파일)
│   ├── app.py             # Chainlit 채팅 인터페이스
│   ├── event_handler.py   # Assistant API 이벤트 처리
│   ├── create_assistant.py # Assistant 생성 스크립트
│   ├── instructions.txt   # Assistant 시스템 프롬프트
│   ├── sales_data.py      # Function Calling 구현
│   ├── main.py            # FastAPI 백엔드
│   ├── Dockerfile         # 컨테이너 이미지
│   └── database/          # SQLite DB 및 샘플 데이터
│       └── data-generator/
│           └── populate_sales_data.sql
├── public/                 # UI 커스터마이징
│   └── custom.css         # 스타일시트
├── azure.yaml             # Azure Developer CLI 설정
├── deploy-to-azure.sh     # 원클릭 배포 스크립트
└── README.md              # 이 파일
```

## 🔧 설정 및 사용자 정의

### 환경 변수

배포 시 다음 환경 변수들이 자동으로 설정됩니다:

- `CHAINLIT_AUTH_SECRET`: Chainlit 인증용 시크릿 (자동 생성)
- `LITERAL_API_KEY`: Literal AI API 키 (자동 생성)
- `ASSISTANT_PASSWORD`: 애플리케이션 접속 비밀번호 (자동 생성)

### 사용자 정의 가이드

#### 1. **시스템 프롬프트 수정**

**파일**: `src/instructions.txt` 또는 `src/create_assistant.py`

```python
# src/create_assistant.py의 instructions 변수 (라인 67-80)
instructions = {
    "You are a polite, professional assistant...",
    "Use the `ask_database` function for sales data queries...",
    # 여기에 새로운 지침 추가 가능
}
```

**수정 가능한 항목:**
- Assistant 역할 및 톤
- 쿼리 제약 조건 (예: 최대 행 수)
- 응답 형식 (테이블, 차트 등)
- 예제 쿼리 제안

#### 2. **Function Calling 함수 추가**

**파일**: `src/sales_data.py`

새로운 비즈니스 로직 함수를 추가하려면:

```python
async def get_top_customers(self, limit: int = 10) -> QueryResults:
    """상위 고객 목록을 반환하는 사용자 정의 함수"""
    query = f"""
        SELECT customer_id, SUM(revenue) as total_revenue 
        FROM sales_data 
        GROUP BY customer_id 
        ORDER BY total_revenue DESC 
        LIMIT {limit}
    """
    return await self.ask_database(query)
```

그리고 `src/create_assistant.py`의 `tools_list`에 함수 스키마 추가:

```python
{
    "type": "function",
    "function": {
        "name": "get_top_customers",
        "description": "상위 고객 목록 조회",
        "parameters": {
            "type": "object",
            "properties": {
                "limit": {"type": "integer", "description": "반환할 고객 수"}
            }
        }
    }
}
```

#### 3. **SQL 쿼리 및 데이터베이스 스키마**

**데이터베이스**: `src/database/contoso-sales.db`
**스키마 정보**: `src/sales_data.py`의 `get_database_info()` 함수에서 자동 생성

주요 테이블 및 컬럼:
- `sales_data`: 영업 데이터 (region, product_type, main_category, year, revenue 등)

샘플 데이터 생성: `src/database/data-generator/populate_sales_data.sql`

#### 4. **UI 커스터마이징**

- **스타일**: `public/custom.css` 또는 `src/public/custom.css`
- **로고**: `public/` 폴더에 이미지 추가
- **Chainlit 설정**: `src/chainlit.md` (채팅 시작 메시지 등)

## 🚨 문제 해결

### 일반적인 문제

1. **"Not Found" 오류**: URL 끝에 `/sales` 경로가 포함되었는지 확인
2. **로그인 실패**: 사용자명이 `sales@contoso.com`이고 올바른 비밀번호를 사용하는지 확인
3. **배포 실패**: Azure 구독 권한과 리전 할당량을 확인

### 로그 확인

Azure Portal에서 Container Apps의 로그를 확인하거나 다음 명령어를 사용:

```bash
# 애플리케이션 로그 확인
azd logs

# Azure CLI로 로그 확인  
az containerapp logs show --name <app-name> --resource-group <resource-group>
```

## 📖 상세 문서 및 실습 가이드

### 온라인 문서
- **📘 메인 문서**: [Contoso Sales Assistant 문서](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/)
- **💬 실습 가이드**: [대화형 Assistant 구축하기](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/conversation/)
- **🚀 배포 가이드**: [Azure 배포하기](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/deployment/)
- **💻 개발 가이드**: [로컬 개발 환경](https://azure-samples.github.io/contoso-sales-azure-openai-assistants-api/development/)

### 로컬 문서 빌드 및 실행

프로젝트의 `docs/` 폴더에 전체 실습 문서가 포함되어 있습니다:

```bash
# 문서 의존성 설치
cd docs
pip install -r requirements.txt

# 문서 서버 실행 (http://localhost:8000)
mkdocs serve

# 정적 사이트 빌드
mkdocs build
```

## 🎓 실습 학습 경로

1. **기본 설정** (이 README)
   - Azure 배포 및 환경 설정
   - 애플리케이션 실행 확인

2. **대화형 Assistant 구축** ([conversation.md](docs/docs/conversation.md))
   - Assistant API 기본 개념
   - Function Calling 구현
   - 스트리밍 응답 처리
   - 실습 코드: `src/app.py`, `src/event_handler.py`, `src/sales_data.py`

3. **커스터마이징 및 확장**
   - 시스템 프롬프트 수정: `src/instructions.txt`
   - 함수 추가: `src/sales_data.py`
   - UI 커스터마이징: `public/custom.css`

## 📄 라이센스

이 프로젝트는 MIT 라이센스 하에 있습니다. 자세한 내용은 [LICENSE](LICENSE) 파일을 참조하세요.
