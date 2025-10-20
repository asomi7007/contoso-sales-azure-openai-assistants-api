# Contoso 영업 어시스턴트

## Contoso 영업 어시스턴트 소개

여러분은 야외 장비를 판매하는 다국적 소매 회사인 Contoso의 영업 관리자입니다. 영업 데이터를 분석하여 트렌드를 찾고, 고객 선호도를 파악하고, 정보에 기반한 비즈니스 의사결정을 내려야 합니다. 이를 도와드리기 위해 Contoso는 영업 데이터에 대한 질문에 답할 수 있는 대화형 어시스턴트를 개발했습니다.

![Contoso 영업 어시스턴트](media/persona.png)

## 솔루션 개요

Contoso 영업 어시스턴트는 영업 데이터에 대한 질문에 답하고, 차트를 생성하고, 추가 분석을 위한 Excel 파일을 생성할 수 있는 대화형 에이전트입니다.

이 앱은 [Azure OpenAI GPT-4o](https://learn.microsoft.com/azure/ai-services/openai/concepts/models){:target="_blank"}, [Azure OpenAI Assistants API](https://learn.microsoft.com/azure/ai-services/openai/concepts/assistants){:target="_blank"}, 그리고 [Chainlit](https://docs.chainlit.io/){:target="_blank"} 대화형 AI 웹 프레임워크로 구축되었습니다.

이 앱은 4만 개 행의 합성 데이터를 포함하는 읽기 전용 SQLite Contoso 영업 데이터베이스를 사용합니다. 앱 시작 시 영업 데이터베이스 스키마, 상품 카테고리, 상품 유형, 보고 연도를 읽은 후 이 정보를 Azure OpenAI Assistants API 명령 컨텍스트에 추가합니다.

Contoso 영업 어시스턴트 앱은 Azure Container Apps를 사용하여 Azure에 배포됩니다. 앱은 완전히 비동기이며, FastAPI 프레임워크를 사용하고, 모든 응답을 사용자에게 실시간으로 스트리밍합니다.

![앱 아키텍처의 높은 수준의 보기](media/Architecture.png)

<!-- The Contoso Sales Assistant integrates Azure OpenAI Assistants API with Chainlit to deliver a streamlined conversational experience. The Azure OpenAI Assistants API manages conversation flow, orchestrates tools, and generates responses, while Chainlit provides the conversational web interface for users. The LLM generates SQL queries, Python code, and other responses based on user input, and the app uses the Azure OpenAI Assistants API to execute these tasks. -->

## Azure OpenAI Assistants API를 오케스트레이터로 사용

OpenAI Assistants API는 오케스트레이터 역할을 하며, 사용자 입력에 따라 여러 도구와 함수를 관리합니다. tool_choice와 같은 매개변수를 사용하여 단일 요청 내에서 작업을 적절한 도구로 원활하게 지시하며, 워크플로 전체에서 컨텍스트를 유지합니다. 이러한 오케스트레이션은 백엔드 복잡성을 줄이므로 개발자는 핵심 기능에 집중할 수 있으며, API는 다중 도구 자동화를 동적으로 처리하므로 정교한 애플리케이션에 이상적입니다.

## Azure OpenAI Assistants API를 사용하는 이유?

Azure OpenAI Assistants API는 주요 작업을 단순화하여 생성형 AI 앱을 더 쉽게 구축할 수 있게 합니다:

1. **상태 유지**: 기본 제공 대화 상태 관리
2. **개발 노력 감소**: AI 통합의 복잡성을 추상화하여 개발자가 AI 모델 상호작용 관리가 아닌 기능 구축에 집중할 수 있음
3. **컨텍스트 관리**: API가 자동으로 대화 컨텍스트를 처리하여 AI가 상호작용 전체에서 관련성 있고 일관된 응답을 제공하도록 함
4. **강력한 기본 도구 및 제3자 확장성**: 함수, 코드 인터프리터, 파일 검색을 포함한 최대 128개의 도구에 병렬로 액세스
5. **확장성**: 작업 부하와 리소스를 자동으로 관리하여 소규모 및 대규모 사용자 기반을 모두 처리할 수 있도록 간편하게 확장 가능
6. **컨텍스트 실행**: API를 통해 LLM에 대해 컨텍스트를 정의하고 실행할 수 있으므로 데이터 쿼리나 특정 지침 기반 코드 생성과 같은 작업을 더 쉽게 수행할 수 있음

다음 표는 Azure OpenAI Assistants API와 Chat Completions API를 비교합니다.

| Chat Completions API | Assistants API |
|---|---|
| 상태 비저장 | 지속성 있는 스레드를 가진 상태 저장 |
| 가볍고 강력함 | 자동 컨텍스트 관리 |
| 작업 도구<br>- Function Calling | 병렬 다중 도구 |
| | 작업 도구<br>- 코드 인터프리터<br>- Function Calling |
| | 지식 도구<br>- 다양한 형식의 파일 검색 |

## Assistants 구성 요소

Azure OpenAI Assistants API의 구성 요소에 대한 자세한 정보는 [Azure OpenAI Assistants API 문서](https://learn.microsoft.com/azure/ai-services/openai/concepts/assistants){:target="_blank"}를 참조하세요.

![](media/assistants-overview.png)

| 구성 요소 | 설명 |
|---|---|
| **Assistant** | Azure OpenAI 모델을 도구와 함께 사용하는 커스텀 AI |
| **Thread** | Assistant와 사용자 간의 대화 세션. 스레드는 메시지를 저장하고 모델의 컨텍스트에 맞추기 위해 자동으로 잘라내기를 처리합니다. |
| **Message** | Assistant 또는 사용자가 생성한 메시지. 메시지에는 텍스트, 이미지 및 기타 파일이 포함될 수 있습니다. 메시지는 스레드에 목록으로 저장됩니다. |
| **Run** | Assistant를 활성화하여 스레드의 내용을 기반으로 실행하기 시작합니다. Assistant는 자신의 구성과 스레드의 메시지를 사용하여 모델과 도구를 호출하여 작업을 수행합니다. 실행의 일부로 Assistant는 스레드에 메시지를 추가합니다. |
| **Run Step** | Assistant가 실행의 일부로 수행한 단계의 상세 목록입니다. Assistant는 실행 중에 도구를 호출하거나 메시지를 생성할 수 있습니다. 실행 단계를 검토하면 Assistant가 최종 결과에 도달하는 방식을 이해할 수 있습니다. |

### OpenAI 도구

이 앱은 다음 Azure OpenAI 도구를 사용합니다:

1. **[Function Calling](https://learn.microsoft.com/azure/ai-services/openai/how-to/function-calling){:target="_blank"}**: LLM이 생성한 SQL 쿼리를 읽기 전용 SQLite 데이터베이스에 대해 실행
2. **[Code Interpreter](https://learn.microsoft.com/azure/ai-services/openai/how-to/code-interpreter?tabs=python){:target="_blank"}**: Python 코드를 실행하여 파이 차트 및 막대 차트와 같은 시각화를 생성하고 사용자가 더 깊이 있는 분석을 위해 다운로드할 수 있는 Excel 파일 생성
3. **[File Search](https://learn.microsoft.com/azure/ai-services/openai/how-to/file-search?tabs=python){:target="_blank"}**: 사용자가 로드한 Contoso 제품 데이터시트로 어시스턴트의 지식을 확장

### 모범 사례

이 앱은 Azure OpenAI Assistants API로 대화형 에이전트를 만들기 위한 모범 사례를 보여줍니다. 앱은 완전히 비동기이며, FastAPI 프레임워크를 사용하고, 모든 응답을 사용자에게 실시간으로 스트리밍합니다.

### 확장

이 솔루션은 데이터베이스를 변경하고 Azure OpenAI Assistants API 지침을 새로운 사용 사례에 맞게 조정하여 고객 지원과 같은 다른 시나리오를 쉽게 지원하도록 적응할 수 있습니다.

## Contoso 영업 어시스턴트 소스 코드

소스 코드는 [Azure OpenAI Assistant API 및 Chainlit으로 구축된 Contoso 영업 어시스턴트](https://github.com/Azure-Samples/contoso-sales-azure-openai-assistants-api){:target="_blank"} 저장소에서 사용할 수 있습니다.

## Azure OpenAI Assistants API as an Orchestrator

The OpenAI Assistants API acts as an orchestrator, managing multiple tools and functions based on user input. Using parameters like tool_choice, it directs tasks to the right tools seamlessly within a single request, maintaining context across workflows. This orchestration reduces backend complexity, allowing developers to focus on core functionality while the API dynamically handles multi-tool automation, making it ideal for sophisticated applications.

## Why use the Azure OpenAI Assistants API?

The Azure OpenAI Assistants API makes it easier to build Generative AI apps by simplifying key tasks:

1. **Stateful**: builtin conversation state management.
2. **Reduced development effort**: Abstracts the complexities of integrating AI allowing developers to focus on building features rather than managing the AI model interaction.
3. **Context Management**: The API automatically handles conversation context, ensuring the AI provides relevant, coherent responses throughout interactions.
4. **Powerful native tools and 3rd Party extensibility**: Access up to 128 tools in parallel including functions, code interpreter, and file search.
5. **Scalability**: It scales effortlessly, managing workloads and resources automatically to handle both small and large user bases.
6. **Context Execution**: The API lets you define and run context against an LLM, making it easier to perform tasks like data queries or code generation based on specific instructions.

The following table compares the Azure OpenAI Assistants API with the Chat Completions API.

| Chat Completions API              | Assistants API                               |
|----------------------------------|----------------------------------------------|
| Stateless            | Stateful with persistant threads                                     |
| Lightweight and powerful            | Automatic context management                |
| Action Tools<br>- Function calling                | Multiple tools in parallel                  |
|                                   | Action Tools<br>- Code Interpreter<br>- Function calling                                 |
|                                   | Knowledge tools<br>- File Search in multiple formats                              |

## Assistants components

For more information on the components of the Azure OpenAI Assistants API, see the [Azure OpenAI Assistants API documentation](https://learn.microsoft.com/azure/ai-services/openai/concepts/assistants){:target="_blank"}.

![](media/assistants-overview.png)

| Component | Description |
|-----------|-------------|
| **Assistant** | Custom AI that uses Azure OpenAI models in conjunction with tools. |
| **Thread** | A conversation session between an Assistant and a user. Threads store Messages and automatically handle truncation to fit content into a model's context. |
| **Message** | A message created by an Assistant or a user. Messages can include text, images, and other files. Messages are stored as a list on the Thread. |
| **Run** | Activation of an Assistant to begin running based on the contents of the Thread. The Assistant uses its configuration and the Thread’s Messages to perform tasks by calling models and tools. As part of a Run, the Assistant appends Messages to the Thread. |
| **Run Step** | A detailed list of steps the Assistant took as part of a Run. An Assistant can call tools or create Messages during its run. Examining Run Steps allows you to understand how the Assistant is getting to its final results. |

### OpenAI Tools

The app uses the following Azure OpenAI tools:

1. **[Function Calling](https://learn.microsoft.com/azure/ai-services/openai/how-to/function-calling){:target="_blank"}**: To execute LLM generated SQL queries against the read-only SQLite database.
2. **[Code Interpreter](https://learn.microsoft.com/azure/ai-services/openai/how-to/code-interpreter?tabs=python){:target="_blank"}**: To run Python code to create visualizations like pie charts and bar charts, and generate Excel files for users to download for deeper analysis.
3. **[File Search](https://learn.microsoft.com/azure/ai-services/openai/how-to/file-search?tabs=python){:target="_blank"}**: To extend the assistant's knowledge with user loaded Contoso product datasheets.

### Best Practices

The app demonstrates best practices for creating a conversational agent with the Azure OpenAI Assistants API. The app is fully asynchronous, uses the FastAPI framework, and streams all responses to users in real-time.

### Extending

This solution can be easily adapted to support other scenarios, such as customer support, simply by changing the database and adjusting the Azure OpenAI Assistants API instructions to fit the new use case.

## The Contoso Sales Assistant Source Code

The source code is available in the [Contoso Sales Assistant built with the Azure OpenAI Assistant API and Chainlit](https://github.com/Azure-Samples/contoso-sales-azure-openai-assistants-api){:target="_blank"}  repository.
