# 보안 주의사항

## 악성 SQL 공격

LLM이 동적으로 생성한 SQL에 대한 일반적인 우려는 보안, 특히 SQL 인젝션 또는 데이터베이스 삭제 시도의 위험입니다. 이러한 우려는 타당하지만 데이터베이스 액세스 권한을 올바르게 구성하여 효과적으로 완화할 수 있습니다.

SQLite의 경우 데이터베이스를 읽기 전용으로 구성하는 것을 의미합니다. Postgres 또는 Azure SQL과 같은 데이터베이스 서비스의 경우 애플리케이션에 읽기 전용(Select) 역할을 할당해야 합니다. 보안 환경에서 애플리케이션을 실행하면 추가 보호 계층이 추가됩니다.

엔터프라이즈 시나리오에서는 트랜잭션 시스템에서 데이터를 추출하고 변환하여 사용자 친화적인 스키마를 가진 읽기 전용 데이터베이스 또는 데이터 웨어하우스에 저장합니다. 이 방식은 데이터가 안전하고, 성능에 최적화되어 있으며, 애플리케이션이 데이터에 대한 읽기 전용 액세스 권한을 갖도록 보장합니다.

## Azure OpenAI Assistants API

[Azure RBAC](https://learn.microsoft.com/training/modules/secure-azure-resources-with-rbac/)를 사용하여 앱에서 사용하는 Azure OpenAI 리소스를 보호하여 무단 액세스를 방지하는 것이 중요합니다. 적절한 보안이 없으면 Azure OpenAI Assistants API에 액세스할 수 있는 모든 사람이 어시스턴트와 상호작용하고 잠재적으로 민감한 데이터에 액세스할 수 있습니다.

<!-- ## Azure AI Proxy

[Azure AI Proxy](https://github.com/microsoft/azure-openai-service-proxy/)는 Azure OpenAI Assistants API와 상호작용하는 안전한 방법을 제공합니다. 이것은 앱과 Azure OpenAI Assistants API 사이의 중개자 역할을 하여 API가 권한이 있는 사용자만 액세스할 수 있도록 보장하고 앱과 API 사이에 교환되는 데이터가 안전하도록 합니다. -->
