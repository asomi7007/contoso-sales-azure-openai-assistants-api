# Contoso 영업 어시스턴트와 대화하기

## 실습 개요

1. 아래는 데모 스크립트이지만, 애플리케이션이 대규모 언어 모델(LLM)을 기반으로 하므로 대화는 다양합니다. **받는 응답에 따라 조정할 준비를 하세요.**

      스크립트는 엄격한 규칙이 아닌 가이드입니다. **그러나 일부 프롬프트는 대량의 데이터를 생성할 수 있어 어시스턴트에 스트리밍될 때 지루할 수 있음을 인식하세요.** 참여도를 유지하려면 간결한 응답을 생성하는 프롬프트를 사용하는 것이 좋습니다. 어시스턴트 지침은 데이터베이스에서 반환되는 데이터를 줄이기 위해 데이터 집계를 선호합니다.

2. 채팅 창은 LLM [Chain of Thought](https://en.wikipedia.org/wiki/Prompt_engineering#Chain-of-thought){:target="_blank"}를 표시합니다. 이는 대화의 맥락을 이해하는 데 도움이 되기 위해 활성화됩니다. **각각의 드롭다운을 클릭하여 "Function" 도구의 SQL 쿼리 및 결과와 "Code Interpreter" 도구가 생성한 Python 코드를 볼 수 있습니다.** "Chain of Thought"는 컨텍스트를 채팅 창으로 스트리밍해야 하므로 오버헤드가 있습니다. 프로덕션에서는 "Chain of Thought"를 비활성화할 것입니다.

3. Code Interpreter 성능 실행 시간은 코드 복잡성, 위치, 시간에 따라 다를 수 있으므로 Python 코드 실행을 기다릴 때 인내심을 갖고 시간을 채울 대화 포인트를 준비하세요.

## 데모 스크립트

### 애플리케이션 접속

1. **브라우저에서 애플리케이션 URL 접속**
   ```
   https://[앱이름].azurecontainerapps.io/sales
   ```

2. **로그인**
   - 사용자명: `sales@contoso.com`
   - 비밀번호: `password`

3. **UI 설정**
   - 우측 상단 사용자 아이콘 클릭
   - Light Mode 선택
   - 대화 기록 닫기로 시작

![ux-intro](media/ux-intro.png)

### 대화 시작하기

#### 도움말 (Help)

채팅 창 중앙에 프롬프트 스타터가 있습니다. 이들 중 하나를 선택하여 대화를 시작할 수 있습니다.

1. 채팅 창 스타터에서 **Help**를 선택합니다.

      이렇게 하면 어시스턴트가 답할 수 있는 샘플 질문 목록이 표시됩니다. 시작 시 어시스턴트가 데이터베이스 스키마, 상품 카테고리, 상품 유형, 보고 연도를 로드했으므로 도움말을 제공할 때 이 컨텍스트를 사용합니다.

2. **Help (선호하는 언어로)**를 입력합니다. 예: **`Help in Korean` (한국어로 도움말), `Help in French` (프랑스어로 도움말)** 등. 이렇게 하면 어시스턴트가 답할 수 있는 샘플 질문 목록이 선호하는 언어로 표시됩니다.

!!! Note
      Contoso 영업 어시스턴트와 선택한 언어로 채팅할 수 있지만 먼저 테스트하세요. Code Interpreter가 시각화에 모든 언어 글꼴을 지원하지 않을 수 있음을 기억하세요.

#### 지역별 매출 (Sales by Region)

1. **Start new chart**를 선택합니다.
2. 왼쪽에서 두 번째 스타터 선택: **`Create a vivid pie chart of sales by region.`** (지역별 매출의 생생한 파이 차트를 만들어줘.)

      LLM은 먼저 SQL 쿼리를 생성합니다. 그런 다음 ask_database 함수를 호출하여 쿼리를 실행하고 결과를 반환합니다. 그 후 LLM은 쿼리 결과에 따라 파이 차트를 생성하는 Python 코드를 생성합니다. "Chain of Thought"를 보면 SQL 쿼리, 결과, Code Interpreter에서 실행한 파이 차트 생성 Python 코드를 볼 수 있습니다.

      ![cot](media/cot.png)

#### 초보자 친화적인 텐트 (Tents for Beginners)

1. 다음으로 초보자 친화적인 텐트에 대해 물어봅시다. 판매 데이터베이스는 데이터베이스의 초점이 판매 데이터이므로 제품에 대한 제한된 지식을 갖고 있으므로 LLM은 사용 가능한 데이터에 따라 **제한된** 응답을 생성합니다.

      질문 제출: **`What beginner-friendly tents does Contoso sell?`** (Contoso에서 판매하는 초보자 친화적인 텐트는 무엇인가요?)

#### 어시스턴트의 지식 확장 (Extend the Assistant's Knowledge)

1. 이제 Contoso Tents Datasheet를 Assistants API에 업로드할 것입니다. 이를 통해 어시스턴트가 텐트에 대한 더 자세한 정보를 제공할 수 있습니다. Assistants API는 PDF를 벡터화하고 데이터를 벡터 저장소에 저장하며 LLM은 하이브리드(의미 및 키워드) 쿼리를 사용하여 데이터에 액세스할 수 있습니다.

   1. **contoso-tents-datasheet.pdf**를 Contoso 영업 어시스턴트로 드래그 앤 드롭합니다. 어시스턴트가 이제 텐트 데이터에 액세스할 수 있습니다. PDF 파일은 이 저장소의 **resources** 폴더에서 찾을 수 있습니다.
   2. 질문 추가: **`What beginner-friendly tents does Contoso sell?`** (초보자 친화적인 텐트는 무엇인가요?)
   3. 질문을 다시 제출합니다.

      ![Add the pdf to the prompt](media/extending-context.png)

   이제 어시스턴트는 텐트 데이터에 액세스할 수 있고 더 자세한 정보를 제공할 수 있습니다.

2. 이제 판매 데이터베이스와 텐트 데이터시트의 데이터를 결합하여 더 자세한 분석을 제공할 것입니다.

   질문 제출: **`Show sales of BACKPACKING TENTS by region and include a brief description in the table about each tent.`** (지역별 백패킹 텐트 매출을 보여주고, 각 텐트에 대한 간단한 설명을 표에 포함해줘.)

#### Excel 파일 생성 (Create an Excel File)

1. 마지막으로 Assistants API, LLM 및 코드 인터프리터를 사용하여 초보자 친화적인 텐트의 매출 보고서를 Excel 형식으로 생성합시다.

   질문 제출: **`Create an excel file`** (엑셀 파일을 만들어줘)

   LLM이 Excel 파일을 생성하는 Python 코드를 생성합니다. 다운로드 링크를 선택하여 파일을 다운로드하고 Excel에서 열 수 있습니다.

   ![](media/download-as-excel.png)

<!-- ![chat-window](media/chat-window.png) -->

## 추가 질문 예시

어시스턴트는 판매 데이터에 대한 광범위한 질문에 답할 수 있습니다. 다음은 물어볼 수 있는 추가 질문입니다:

1. **`What are the top 5 products by sales?`** (매출 기준 상위 5개 제품은 무엇인가요?)
2. **`Sales by region?`** (지역별 매출은?)
3. **`Sales by category?`** (카테고리별 매출은?)
4. **`What are the top 5 products by sales for travel?`** (여행 카테고리에서 매출 기준 상위 5개 제품은 무엇인가요?)
