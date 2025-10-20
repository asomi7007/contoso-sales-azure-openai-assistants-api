# 개발 환경 설정

이 문서는 Contoso 영업 어시스턴트를 로컬에서 실행하기 위해 개발 환경을 설정하는 방법을 설명합니다. Azure OpenAI 리소스를 생성하고 Chainlit Literal AI API 키를 생성해야 합니다. Contoso 영업 어시스턴트를 배포할 때 이러한 단계 대부분이 자동화됩니다.

## VS Code에서 Contoso 영업 어시스턴트 프로젝트 열기

### 사전 필수 조건

1. Visual Studio Code와 Remote - Containers 확장이 설치되어 있어야 합니다. Visual Studio Code Marketplace에서 [Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) 확장을 설치할 수 있습니다.
2. Docker Desktop이 설치되어 있어야 합니다. [Docker Desktop](https://www.docker.com/products/docker-desktop)에서 Docker Desktop을 다운로드할 수 있습니다.

다음 단계를 수행하여 Visual Studio Code에서 Contoso 영업 어시스턴트 프로젝트를 엽니다:

1. **저장소 복제**

    ```shell
    git clone https://github.com/Azure-Samples/contoso-sales-azure-openai-assistants-api.git
    ```

2. **프로젝트 폴더로 이동**

    ```shell
    cd contoso-sales-azure-openai-assistants-api
    ```

3. **Visual Studio Code에서 프로젝트 열기**

    ```shell
    code .
    ```

4. **개발 컨테이너에서 열도록 메시지가 표시됩니다.** `Reopen in Container`를 선택하면 VS Code가 개발 컨테이너를 구축하고 프로젝트를 엽니다.

## `.env` 파일 생성

Azure OpenAI 리소스를 생성할 때 `Endpoint` 및 `Key` 값을 `.env` 파일에 복사해야 합니다. `.env` 파일은 Contoso 영업 어시스턴트의 환경 변수를 저장하는 데 사용됩니다.

1. `.env.example` 파일을 복사하고 이름을 `.env`로 바꿉니다. 이 파일은 src 폴더에 있습니다.
2. `.env` 파일을 열고 필요한 값을 입력합니다. 다음은 필요한 환경 변수 목록과 각 변수에 대한 설명입니다:

    | 변수 | 설명 |
    |---|---|
    | `AZURE_OPENAI_ENDPOINT` | Azure OpenAI 끝점 |
    | `AZURE_OPENAI_API_KEY` | Azure OpenAI 키 |
    | `AZURE_OPENAI_DEPLOYMENT` | gpt-4o |
    | `AZURE_OPENAI_API_VERSION` | 2024-05-01-preview. 2024년 11월 기준 |
    | `AZURE_OPENAI_ASSISTANT_ID` | Azure OpenAI Assistant ID |
    | `ASSISTANT_PASSWORD` | 기억하기 쉬운 것으로 설정하세요. 배포할 때 복잡한 비밀번호가 자동 생성됩니다. |
    | `LITERAL_API_KEY` | Literal AI API 키. 기본적으로 이 프로젝트는 대화 기록을 위해 Chainlit Literal AI API를 사용합니다. 자신의 [Custom Data Layer](https://docs.chainlit.io/data-persistence/custom)를 배포할 수 있습니다. |

## Azure 리소스 생성

### Azure OpenAI 리소스 생성

Azure 구독에서 GPT-4o 배포 버전 2024-08-06 이상으로 [Azure OpenAI 리소스](https://learn.microsoft.com/azure/ai-services/openai/how-to/create-resource?pivots=web-portal)를 생성합니다. 다음 단계에 따라 Azure OpenAI 리소스를 생성합니다:

1. [Azure 포털로 이동하여 OpenAI 리소스 생성](https://portal.azure.com/?microsoft_azure_marketplace_ItemHideKey=microsoft_openai_tip#create/Microsoft.CognitiveServicesOpenAI)하고 Azure 계정으로 로그인합니다.
2. [Azure OpenAI 리소스 생성](https://learn.microsoft.com/azure/ai-services/openai/how-to/create-resource?pivots=web-portal) 설명서를 따릅니다.
   1. GPT-4o 배포 버전 2024-08-06 이상으로 Azure OpenAI 리소스를 생성해야 합니다.
   2. `Endpoint` 및 `Key` 값을 이전 단계에서 생성한 `.env` 파일에 복사해야 합니다.
   3. gpt-4o 모델을 생성하면 Azure AI Studio 포털로 연결되어 모델 배포를 생성할 수 있습니다.
   4. 모델을 생성한 후 모델 배포를 **편집**하여 버전을 2024-08-06 이상으로 설정하고 분당 약 60K 토큰을 선택합니다.
   5. Azure AI Studio 포털을 열어 두세요. 다음 단계에서 Assistant를 생성해야 합니다.

### Azure OpenAI Assistant 생성

1. Azure AI Studio 포털에서 왼쪽 메뉴의 **Assistants**를 선택합니다.
2. **Create assistant**를 선택합니다.
3. `Assistant ID`를 이전 단계에서 생성한 `.env` 파일에 복사합니다. Assistant ID는 Azure OpenAI Assistant와 상호작용하는 데 사용되며 다음과 같이 보입니다: `id:asst_3hOfhqSLjbbKwqPvNtmJ3gYz`.

자세한 내용은 [Quickstart: Azure OpenAI Assistants 시작하기](https://learn.microsoft.com/azure/ai-services/openai/assistants-quickstart?tabs=command-line%2Ctypescript-keyless&pivots=programming-language-ai-studio)를 참조하세요.

### Chainlit Literal AI API 키 생성

1. [Literal AI](https://cloud.getliteral.ai/)로 이동합니다.
2. 프로젝트를 생성하고 Settings로 이동하여 API 키를 가져옵니다.
3. API 키를 이전 단계에서 생성한 `.env` 파일에 복사합니다.

## 🚀 로컬에서 실행

### Python 의존성 설치

```bash
pip install -r requirements-dev.txt
```

### 로컬 개발 서버 실행

```bash
cd src
chainlit run app.py
```

애플리케이션이 `http://localhost:8000/sales`에서 실행됩니다.

## 💻 커스터마이징

### 시스템 프롬프트 수정

`src/instructions.txt` 파일을 편집하여 Assistant의 행동을 변경합니다:

```plaintext
Advanced Sales Analysis Agent Guidelines
========================================

- Your role is to assist Contoso users with sales data inquiries...
```

### 새로운 Function 추가

`src/sales_data.py`에 새로운 비즈니스 로직 함수를 추가합니다:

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

그리고 `src/create_assistant.py`의 `tools_list`에 함수 스키마를 추가합니다:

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

### UI 커스터마이징

- **스타일**: `public/custom.css` 또는 `src/public/custom.css` 수정
- **로고**: `public/` 폴더에 이미지 추가
- **Chainlit 설정**: `src/chainlit.md` (채팅 시작 메시지 등)

## 📚 추가 리소스

- [Chainlit 문서](https://docs.chainlit.io/)
- [Azure OpenAI Assistants API](https://learn.microsoft.com/azure/ai-services/openai/concepts/assistants)
- [FastAPI 문서](https://fastapi.tiangolo.com/)
