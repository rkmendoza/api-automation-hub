# 🔗 API Automation Hub

## 📊 Live Dashboard
| Framework | Repository | Status | Coverage | Build | Last Run |
|:---|:---|:---|:---|:---|:---|
| **🔷 Java** | [api-rest-assured-java](https://github.com/rkmendoza/api-rest-assured-java.git) | ![Build](badge) | ![Coverage](badge) | ![CI](badge) | 2h ago |
| **🟦 TypeScript** | [api-playwright-ts](link) | ![Build](badge) | ![Coverage](badge) | ![CI](badge) | 5h ago |
| **🟨 JavaScript** | [api-js-mocha](link) | ![Build](badge) | ![Coverage](badge) | ![CI](badge) | 1d ago |

## 📈 Consolidated Metrics
- **Total API Tests**: 150+
- **Average Response Time**: < 500ms
- **Success Rate**: 99.8%
- **Last Incident**: None

## 🏗️ Architecture
```mermaid
graph TD
    A[API Automation Hub] --> B[Java Stack]
    A --> C[TypeScript Stack]
    A --> D[JavaScript Stack]
    
    B --> B1[CI/CD: GitHub Actions]
    B --> B2[Quality: SonarCloud]
    B --> B3[Reports: Allure]
    B --> B4[Perf: K6]
    B --> B5[Notify: Telegram]
    
    C --> C1[CI/CD: GitHub Actions]
    C --> C2[Quality: SonarCloud]
    C --> C3[Reports: HTML]
    C --> C4[Perf: K6]
    C --> C5[Notify: Telegram]
    
    D --> D1[CI/CD: GitHub Actions]
    D --> D2[Quality: SonarCloud]
    D --> D3[Reports: Mocha]
    D --> D4[Perf: K6]
    D --> D5[Notify: Telegram]
