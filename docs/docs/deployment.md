# 배포 가이드

Contoso 영업 어시스턴트 배포는 [azd](https://learn.microsoft.com/azure/developer/azure-developer-cli/)를 사용한 간단한 프로세스입니다.

## ⚠️ 사전 준비사항

### Azure 2단계 인증 준비

배포를 시작하기 전에 **반드시** 수행해야 할 작업:

1. **시크릿/프라이빗 브라우저 창 열기**
   - Chrome: Ctrl+Shift+N (시크릿 모드)
   - Edge: Ctrl+Shift+N (InPrivate 모드)
   - Firefox: Ctrl+Shift+P (사생활 보호 모드)

2. **Azure Portal 로그인**
   - URL: [https://portal.azure.com](https://portal.azure.com)
   - 계정으로 로그인
   - 2단계 인증(MFA) 완료

3. **브라우저 창 유지**
   - 로그인된 상태로 브라우저 창을 열어두세요
   - 디바이스 코드 입력 시 이 창을 사용합니다

### Azure 구독 확인

- Azure 구독이 있는지 확인
- 없다면 [무료 평가판](https://azure.microsoft.com/free/) 생성
- 조직 구독의 경우 권한 확인

## 🚀 배포 단계

### 1단계: VS Code에서 프로젝트 열기

1. [개발 가이드](./development.md)에 설명된 대로 VS Code 개발 컨테이너에서 프로젝트를 엽니다.
2. 상단 메뉴에서 `Terminal` > `New Terminal`을 선택하여 VS Code에서 터미널을 엽니다.

### 2단계: Chainlit 인증 시크릿 생성

Chainlit 인증에 사용할 시크릿을 생성합니다. 다음 명령어를 실행합니다:

```bash
chainlit create-secret
```

클립보드에 시크릿을 복사하세요. 다음 단계에서 필요합니다.

### 3단계: Azure 로그인 및 배포

1. **Azure 계정으로 인증**합니다:

```bash
az login --use-device-code
```

   - 디바이스 코드가 표시됩니다
   - 위에서 열어둔 시크릿 브라우저 창에서 [https://microsoft.com/devicelogin](https://microsoft.com/devicelogin) 접속
   - 디바이스 코드 입력
   - 계정 선택 (이미 로그인되어 있음)
   - 권한 승인

2. **배포 시작**합니다:

```bash
azd up
```

   다음 정보를 입력하라는 메시지가 표시됩니다:

   1. **환경 이름**: 예) `contoso-sales-assistant`
   2. **구독 선택**: 사용할 Azure 구독 선택
   3. **위치 선택**: gpt-4o 모델을 지원하는 지역 선택 (예: 스웨덴 중부)
   4. **chainlitAuthSecret**: 위에서 생성한 시크릿 입력
   5. **literalApiKey**: Literal AI API 키 입력 (선택사항)

   배포는 약 5분 정도 걸립니다.

### 4단계: 배포 진행 상황 확인

배포 중 다음과 같은 단계가 진행됩니다:

```
Packaging services (azd package)
  ✓ Done: Packaging service aca

Provisioning Azure resources (azd provision)
  ✓ Done: Resource group
  ✓ Done: Log Analytics workspace
  ✓ Done: Azure OpenAI Service
  ✓ Done: Container Registry
  ✓ Done: Container Apps Environment
  ✓ Done: Container App

Deploying services (azd deploy)
  ✓ Done: Deploying service aca

SUCCESS: Your up workflow completed successfully.
```

## 📋 배포 후 접속 정보 확인

배포가 완료되면 애플리케이션에 접속하기 위해 URL과 비밀번호가 필요합니다.

1. **VS Code에서 `.azure` 폴더 열기**
   - 프로젝트의 `.azure` 폴더 확인

2. **환경 파일 열기**
   - `.env` 파일에서 다음 값 복사:
   - `SERVICE_ACA_URI`: 애플리케이션 URL
   - `assistantPassword`: 로그인 비밀번호

3. **브라우저에서 접속**
   ```
   https://[SERVICE_ACA_URI]/sales
   ```

4. **로그인**
   - 이메일: `sales@contoso.com`
   - 비밀번호: `assistantPassword` 값

5. **테스트 시작**
   - [대화 가이드](./conversation.md)의 샘플 질문 참조
   - 어시스턴트와 상호작용하여 영업 정보 조회

## 🔧 배포 문제 해결

### RequestConflict 오류

```
RequestConflict: Cannot modify resource...
because the resource entity provisioning state is not terminal
```

**해결 방법**:
```bash
# 30초~1분 대기 후 재실행
azd up
```

### 구독 없음 오류

```
No subscriptions found for [email]
```

**해결 방법**:
1. Azure Portal에서 구독 확인
2. 구독 생성 또는 권한 요청
3. 다시 로그인 시도

### 2단계 인증 오류

```
AADSTS50076: Due to a configuration change made by your administrator...
you must use multi-factor authentication
```

**해결 방법**:
1. 시크릿 브라우저에서 Azure Portal 먼저 로그인
2. 2단계 인증 완료
3. 디바이스 코드로 다시 인증

### 로그인 세션 정리

```bash
# 기존 세션 정리
az logout
azd auth logout

# 캐시 정리 (필요시)
rm -rf ~/.azure
rm -rf ~/.azd

# 다시 로그인
az login --use-device-code
azd auth login --use-device-code
```

## 🔍 로그 확인

### Container Apps 로그

```bash
# Azure Developer CLI
azd logs

# Azure CLI
az containerapp logs show \
  --name [앱이름] \
  --resource-group rg-ContosoSalesAssistant* \
  --follow
```

## 🔄 재배포

### 코드 변경 후 재배포

```bash
# 전체 재배포
azd up

# 앱만 재배포
azd deploy
```

### 환경 변수 업데이트

```bash
# 환경 변수 설정
azd env set ASSISTANT_PASSWORD "new-password"

# 재배포
azd up
```

## 🗑️ 리소스 정리

테스트 완료 후 리소스 정리:

```bash
# 모든 Azure 리소스 삭제
azd down

# 또는 Portal에서 리소스 그룹 삭제
az group delete --name rg-ContosoSalesAssistant* --yes
```

## ✅ 배포 체크리스트

- [ ] Azure 구독 준비
- [ ] 시크릿 브라우저에서 Azure Portal 로그인
- [ ] 2단계 인증 완료
- [ ] VS Code 또는 로컬 환경 준비
- [ ] Chainlit 시크릿 생성
- [ ] `az login --use-device-code` 실행
- [ ] `azd up` 실행
- [ ] 배포 완료 (5-10분)
- [ ] 애플리케이션 접속 테스트

## 📝 배포 후 테스트

1. **접속 테스트**
   ```
   https://[앱이름].azurecontainerapps.io/sales
   ```

2. **로그인**
   - 사용자명: `sales@contoso.com`
   - 비밀번호: `.env` 파일의 `assistantPassword`

3. **기본 기능 테스트**
   ```
   Help
   ```

4. **데이터 조회**
   ```
   What are the top 5 products by sales?
   (매출 기준 상위 5개 제품은?)
   ```

자세한 테스트 시나리오는 [대화 가이드](./conversation.md)를 참조하세요.
