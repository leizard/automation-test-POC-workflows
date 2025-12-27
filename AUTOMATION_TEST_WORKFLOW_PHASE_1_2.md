# Automation Test Workflow (Phase 1 +2)
## KiwiTCMS + Keploy + LLM Integration

**Concept Presentation** | **Version:** 2.0

---

## 📋 Overview

**A complete API testing framework** combining test management (KiwiTCMS), zero-code automation (Keploy), and AI-powered test generation (LLM).

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','primaryBorderColor':'#1e3a8a','lineColor':'#334155','secondaryColor':'#475569','tertiaryColor':'#cbd5e1','tertiaryTextColor':'#000'}}}%%
graph LR
    A[API to Test] --> B{Choose Approach}
    B -->|Manual| C[Phase 1<br/>5 tests]
    B -->|AI-Powered| D[Phase 2<br/>20-30 tests]
    C --> E[Production Ready]
    D --> E
    
    style A fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style B fill:#f59e0b,stroke:#d97706,stroke-width:3px,color:#000000
    style C fill:#8b5cf6,stroke:#6d28d9,stroke-width:3px,color:#ffffff
    style D fill:#eab308,stroke:#ca8a04,stroke-width:3px,color:#000000
    style E fill:#10b981,stroke:#059669,stroke-width:4px,color:#ffffff
```

### Key Benefits

| Feature | Phase 1 | Phase 2 |
|---------|---------|---------|
| **Test Cases** | 5 | 20-30+ |
| **Coverage** | Basic | Comprehensive |
| **Automation** | 70% | 95% |
| **Maintenance** | Manual | Regenerate |

---

## System Architecture

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','primaryBorderColor':'#1e3a8a','lineColor':'#334155','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
graph TB
    subgraph Management["Test Management Layer"]
        KiwiTCMS[KiwiTCMS<br/>Test Documentation]
        DB[(PostgreSQL<br/>Database)]
    end
    
    subgraph Automation["Test Automation Layer"]
        Keploy[Keploy<br/>Record & Replay]
        Tests[YAML Test Files]
    end
    
    subgraph Application["System Under Test"]
        API[User API<br/>REST Endpoints]
    end
    
    subgraph AI["AI Layer - Phase 2"]
        LLM[LLM<br/>Test Generator]
    end
    
    KiwiTCMS --> DB
    LLM -.Generates Test Cases.-> KiwiTCMS
    LLM -.Generates Test Scripts.-> Automation
    Keploy <--> API
    Keploy --> Tests
    
    style Management fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
    style Automation fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style Application fill:#f59e0b,stroke:#d97706,stroke-width:3px,color:#000000
    style AI fill:#eab308,stroke:#ca8a04,stroke-width:3px,color:#000000
    style LLM fill:#facc15,stroke:#ca8a04,stroke-width:4px,color:#000000
    style Keploy fill:#60a5fa,stroke:#1e40af,stroke-width:3px,color:#000000
    style KiwiTCMS fill:#34d399,stroke:#059669,stroke-width:3px,color:#000000
```

**Components:**
- **KiwiTCMS:** Test case documentation and execution tracking
- **Keploy:** Records API calls as automated tests (YAML)
- **PostgreSQL:** Data persistence for test management
- **LLM:** Generates test cases and test scripts (Phase 2)

---

## Phase 1: Manual Foundation

**Goal:** Establish testing infrastructure with manual test creation  
**Output:** 5 automated tests

### Workflow

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
sequenceDiagram
    participant User
    participant KiwiTCMS
    participant Keploy
    participant API
    
    rect rgb(59, 130, 246)
        Note right of User: <br/>1. Setup Infrastructure<br/><br/>
        User->>KiwiTCMS: Start Docker containers
        User->>API: Start User API server
    end
    
    rect rgb(245, 158, 11)
        Note right of User: <br/>2. Create Test Cases<br/><br/>
        User->>KiwiTCMS: Run Python script
        KiwiTCMS-->>User: 5 test cases created
    end
    
    rect rgb(16, 185, 129)
        Note right of User: <br/>3. Record Tests<br/><br/>
        User->>Keploy: Start recording mode
        User->>API: Make API calls manually
        API-->>Keploy: Capture traffic
        Keploy->>Keploy: Save as YAML files
        Keploy-->>User: 5 tests recorded
    end
    
    rect rgb(139, 92, 246)
        Note right of User: <br/>4. Execute Tests<br/><br/>
        User->>Keploy: Run test mode
        Keploy->>API: Replay recorded calls
        API-->>Keploy: Responses
        Keploy->>Keploy: Compare with saved YAML
        Keploy-->>User: ✅ All tests passed
    end
```

### Steps

**1. Setup Infrastructure**
```bash
# Start KiwiTCMS + PostgreSQL
docker compose up -d

# Start User API
cd user-api && node server.js &
```

**2. Create Test Cases**
```bash
# Generate 5 test cases in KiwiTCMS
docker compose exec web python /tmp/create_test_cases.py
```

**Test Cases Created:**
- GET /api/users → 200 OK
- GET /api/users/1 → 200 OK  
- POST /api/users → 201 Created
- GET /api/users/9999 → 404 Not Found
- POST invalid data → 400 Bad Request

**3. Record Tests**
```bash
# Start Keploy recording
cd user-api
keploy record -c "npm start" &

# Make API calls (Keploy captures these as YAML)
curl http://localhost:3001/api/users
curl http://localhost:3001/api/users/1
curl -X POST http://localhost:3001/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com"}'
# ... make remaining calls
```

**4. Execute Tests**
```bash
# Replay tests and validate
keploy test -c "npm start"
```

### Output

✅ 5 test cases documented in KiwiTCMS  
✅ 5 YAML test files in `keploy/test-set-0/tests/`  
✅ Ready for regression testing  

---

## Phase 2: AI-Powered

**Goal:** Generate comprehensive tests using LLM  
**Output:** 20-30+ automated tests

### Workflow

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
sequenceDiagram
    participant User
    participant APISpec as API Spec
    participant LLM
    participant TestCases as Test Cases JSON
    participant KiwiTCMS
    participant Script
    participant Keploy
    participant API
    
    rect rgb(234, 179, 8)
        Note right of User: <br/>1. Prepare API Specification<br/><br/>
        User->>APISpec: Create Swagger/OpenAPI spec
    end
    
    rect rgb(249, 115, 22)
        Note right of User: <br/>2. Generate Test Cases with LLM<br/><br/>
        User->>LLM: Generate test cases<br/>(attach api_spec.yaml)
        Note over LLM: Analyzes API<br/>Creates comprehensive<br/>test scenarios
        LLM-->>User: Test cases JSON
        User->>TestCases: Save test cases
    end
    
    rect rgb(16, 185, 129)
        Note right of User: <br/>3. Import to KiwiTCMS<br/><br/>
        User->>KiwiTCMS: Import test cases JSON
        KiwiTCMS-->>User: 20-30 tests documented
    end
    
    rect rgb(139, 92, 246)
        Note right of User: <br/>4. Generate Test Script with LLM<br/><br/>
        User->>LLM: Generate executable script<br/>(attach api_spec.yaml + test_cases.json)
        Note over LLM: Maps test cases to<br/>curl commands<br/>Creates aligned script
        LLM-->>User: Bash script
        User->>Script: Save as executable
    end
    
    rect rgb(59, 130, 246)
        Note right of User: <br/>5. Record with Keploy<br/><br/>
        User->>Keploy: Start recording mode
        User->>Script: Execute test script
        Script->>API: Make all API calls
        API-->>Keploy: Capture all traffic
        Keploy->>Keploy: Save as YAML files
        Keploy-->>User: 20-30 tests recorded
    end
    
    rect rgb(220, 38, 38)
        Note right of User: <br/>6. Execute Tests<br/><br/>
        User->>Keploy: Run test mode
        Keploy->>API: Replay all calls
        API-->>Keploy: Responses
        Keploy->>Keploy: Validate against YAML
        Keploy-->>User: ✅ All tests passed
    end
```

### Steps

**1. Prepare API Specification**
```yaml
# api_spec.yaml
openapi: 3.0.0
info:
  title: User Management API
  version: 1.0.0
paths:
  /api/users:
    get:
      summary: Get all users
      responses:
        '200':
          description: Success
    post:
      summary: Create user
      responses:
        '201':
          description: Created
```

**2. Generate Test Cases with LLM**

Prompt the LLM with the API specification:
```
Using the attached API specification (api_spec.yaml), generate comprehensive 
test cases in JSON format.

Include:
- Positive scenarios (happy paths)
- Negative scenarios (error handling)
- Edge cases (boundary values)
- Security tests (injection, unauthorized access)

For each test case, provide:
- Clear test ID (TC001, TC002, etc.)
- Test description
- Test steps
- Expected results

Output format:
{
  "test_cases": [
    {
      "summary": "TC001: Get all users returns 200 OK",
      "text": "Step 1: Send GET request to /api/users\nStep 2: Verify status code is 200\nStep 3: Verify response is JSON array",
      "expected": "HTTP 200 OK\nResponse body: Array of user objects",
      "priority": "high",
      "is_automated": true,
      "tags": ["api", "users", "get", "positive"]
    },
    {
      "summary": "TC002: Create user with valid data returns 201",
      "text": "Step 1: Send POST to /api/users with valid user data\nStep 2: Verify status code is 201\nStep 3: Verify user object is returned",
      "expected": "HTTP 201 Created\nResponse body: Created user object with ID",
      "priority": "high",
      "is_automated": true,
      "tags": ["api", "users", "post", "positive"]
    },
    {
      "summary": "TC003: Create user with invalid email returns 400",
      "text": "Step 1: Send POST to /api/users with invalid email format\nStep 2: Verify status code is 400\nStep 3: Verify error message",
      "expected": "HTTP 400 Bad Request\nResponse body: Error message about email format",
      "priority": "medium",
      "is_automated": true,
      "tags": ["api", "users", "post", "negative", "validation"]
    }
    // ... 17-27 more test cases
  ]
}
```

Save the output:
```bash
cat > test_cases.json
# Paste LLM output
```

**3. Import to KiwiTCMS**
```bash
# Import test cases to KiwiTCMS
docker compose cp test_cases.json web:/tmp/
docker compose exec web python /tmp/create_test_cases.py /tmp/test_cases.json
```

**4. Generate Test Script with LLM**

Now use **BOTH** the API spec AND test cases as inputs:

Prompt the LLM:
```
Using the attached files:
1. API specification (api_spec.yaml)
2. Test cases (test_cases.json)

Generate a bash script with curl commands that executes ALL the test cases.

Requirements:
- Map each test case ID to a corresponding curl command
- Include comments showing test case ID and description
- Use the exact test scenarios from test_cases.json
- Maintain the same order as test cases
- Handle all HTTP methods (GET, POST, PUT, DELETE)
- Include proper headers and request bodies

Output as executable bash script.
```

LLM generates:
```bash
#!/bin/bash
BASE_URL="http://localhost:3001"

echo "Executing test scenarios from test_cases.json..."
echo "================================================"

# TC001: Get all users returns 200 OK
echo -e "\nTC001: Get all users returns 200 OK"
curl -s "$BASE_URL/api/users"
echo ""

# TC002: Create user with valid data returns 201
echo -e "\nTC002: Create user with valid data returns 201"
curl -s -X POST "$BASE_URL/api/users" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice Johnson","email":"alice@test.com"}'
echo ""

# TC003: Create user with invalid email returns 400
echo -e "\nTC003: Create user with invalid email returns 400"
curl -s -X POST "$BASE_URL/api/users" \
  -H "Content-Type: application/json" \
  -d '{"name":"Bob Smith","email":"invalid-email"}'
echo ""

# TC004: Get user by ID returns 200 OK
echo -e "\nTC004: Get user by ID returns 200 OK"
curl -s "$BASE_URL/api/users/1"
echo ""

# ... all remaining test cases mapped to curl commands
```

Save the script:
```bash
cat > test_script.sh
# Paste LLM output

chmod +x test_script.sh
```

**Key Benefits of This Approach:**
- ✅ **Perfect alignment**: Script is generated FROM test cases
- ✅ **Single source of truth**: Test cases define what to test
- ✅ **Easy maintenance**: Update test cases, regenerate script
- ✅ **Clear traceability**: TC001 → script line → YAML test → KiwiTCMS
- ✅ **Phase 3 ready**: Foundation for unified integration

**5. Record with Keploy**
```bash
# Start Keploy recording
cd user-api
keploy record -c "npm start" &

# Execute LLM-generated script (Keploy captures all calls)
chmod +x ../test_script.sh
../test_script.sh
```

**6. Execute Tests**
```bash
# Replay and validate all tests
keploy test -c "npm start"
```

### Output

✅ 20-30+ test cases documented in KiwiTCMS  
✅ Comprehensive coverage (positive, negative, edge, security)  
✅ 20-30+ YAML test files  
✅ Ready for CI/CD integration  

---

## How It Works

### Keploy Recording & Testing

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
graph TB
    subgraph Recording["RECORD Mode - Development"]
        R1[API Call Made] --> R2[Keploy Proxy]
        R2 --> R3[Capture Request<br/>method, URL, headers, body]
        R2 --> R4[Forward to API]
        R4 --> R5[API Response]
        R5 --> R6[Capture Response<br/>status, headers, body]
        R6 --> R7[Save as YAML]
    end
    
    subgraph Testing["TEST Mode - Any Environment"]
        T1[Load YAML] --> T2[Replay Request]
        T2 --> T3[Get Actual Response]
        T3 --> T4{Compare}
        T4 -->|Match| T5[✅ PASS]
        T4 -->|Differ| T6[❌ FAIL<br/>Show diff]
    end
    
    Recording -.YAML Files.-> Testing
    
    style Recording fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style Testing fill:#f59e0b,stroke:#d97706,stroke-width:3px,color:#000000
    style R7 fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
    style T5 fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
    style T6 fill:#dc2626,stroke:#991b1b,stroke-width:3px,color:#ffffff
```

**Key Concept:**
- **Development:** Record real API traffic as YAML tests
- **Production/Staging:** Replay YAML tests to validate behavior
- **Smart Comparison:** JSON structure, data types, ignores dynamic fields (timestamps, UUIDs)

### YAML Test File Structure

```yaml
# Example: test-1.yaml
version: api.keploy.io/v1beta2
kind: Http
name: test-1
spec:
  req:
    method: GET
    url: http://localhost:3001/api/users
    headers:
      Accept: application/json
  resp:
    status_code: 200
    body: |
      [
        {"id": 1, "name": "Alice", "email": "alice@example.com"},
        {"id": 2, "name": "Bob", "email": "bob@example.com"}
      ]
```

---

## Comparison

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
graph TB
    subgraph Phase1["Phase 1: Manual"]
        P1A[Setup Infrastructure]
        P1B[Create Test Cases<br/>Python Script]
        P1C[Record Tests<br/>Manual API Calls]
        P1D[Execute Tests]
        P1E[Result: 5 Tests<br/>Basic Coverage]
        
        P1A --> P1B --> P1C --> P1D --> P1E
    end
    
    subgraph Phase2["Phase 2: AI-Powered"]
        P2A[Prepare API Spec<br/>Swagger/OpenAPI]
        P2B[LLM Request 1<br/>Generate Test Cases]
        P2C[Test Cases JSON]
        P2D[Import to KiwiTCMS]
        P2E[LLM Request 2<br/>Generate Script from Test Cases]
        P2F[Record with Keploy<br/>Run Script]
        P2G[Execute Tests]
        P2H[Result: 20-30 Tests<br/>Aligned Coverage]
        
        P2A --> P2B
        P2B --> P2C
        P2C --> P2D
        P2C --> P2E
        P2A --> P2E
        P2E --> P2F
        P2D --> P2G
        P2F --> P2G
        P2G --> P2H
    end
    
    Phase1 -.Can Upgrade To.-> Phase2
    
    style Phase1 fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style Phase2 fill:#eab308,stroke:#ca8a04,stroke-width:3px,color:#000000
    style P1E fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
    style P2H fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
    style P2B fill:#facc15,stroke:#ca8a04,stroke-width:2px,color:#000000
    style P2E fill:#facc15,stroke:#ca8a04,stroke-width:2px,color:#000000
    style P2C fill:#fb923c,stroke:#ea580c,stroke-width:2px,color:#000000
    style P2A fill:#fb923c,stroke:#ea580c,stroke-width:2px,color:#000000
```

### Metrics

| Metric | Phase 1 | Phase 2 | Improvement |
|--------|---------|---------|-------------|
| **Tests Created** | 5 | 20-30 | 4-6x more |
| **Coverage** | Basic | Comprehensive | 3x better |
| **Test Types** | 2-3 | 8-10 | 4x more variety |
| **Edge Cases** | 1-2 | 8-12 | 5x more |
| **Security Tests** | 0 | 3-5 | Added |
| **Maintenance** | Manual update | Regenerate | 90% easier |
| **Scalability** | Limited | Unlimited | ♾️ |

---

## Workflow Summary

### Phase 1: Manual Foundation

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
flowchart LR
    A[Setup] --> B[Create<br/>5 Cases]
    B --> C[Record<br/>Manual]
    C --> D[Execute]
    
    style A fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style B fill:#8b5cf6,stroke:#6d28d9,stroke-width:3px,color:#ffffff
    style C fill:#06b6d4,stroke:#0891b2,stroke-width:3px,color:#000000
    style D fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
```

**Best for:**
- Quick setup and proof of concept
- Small APIs (5-10 endpoints)
- Learning the system

### Phase 2: AI-Powered

```mermaid
%%{init: {'theme':'base', 'themeVariables': { 'primaryColor':'#1e3a8a','primaryTextColor':'#fff','secondaryColor':'#475569','tertiaryColor':'#cbd5e1'}}}%%
flowchart TB
    A[API Spec] --> B[LLM Request 1<br/>Generate Test Cases]
    B --> C[Test Cases JSON]
    C --> D[Import to<br/>KiwiTCMS]
    A --> E[LLM Request 2<br/>Generate Script]
    C --> E
    E --> F[Test Script]
    F --> G[Keploy<br/>Records]
    G --> H[Execute]
    D --> H
    
    style A fill:#3b82f6,stroke:#1e40af,stroke-width:3px,color:#ffffff
    style B fill:#facc15,stroke:#ca8a04,stroke-width:3px,color:#000000
    style E fill:#facc15,stroke:#ca8a04,stroke-width:3px,color:#000000
    style C fill:#8b5cf6,stroke:#6d28d9,stroke-width:3px,color:#ffffff
    style D fill:#06b6d4,stroke:#0891b2,stroke-width:3px,color:#000000
    style F fill:#8b5cf6,stroke:#6d28d9,stroke-width:3px,color:#ffffff
    style G fill:#06b6d4,stroke:#0891b2,stroke-width:3px,color:#000000
    style H fill:#10b981,stroke:#059669,stroke-width:3px,color:#ffffff
```

**Best for:**
- Production use
- Large APIs (20+ endpoints)
- Comprehensive test coverage
- Continuous testing

---

## Success Criteria

### Phase 1 Complete
✅ KiwiTCMS accessible  
✅ 5 test cases documented  
✅ 5 YAML tests recorded  
✅ All tests passing  

### Phase 2 Complete
✅ 20-30+ test cases documented  
✅ Comprehensive coverage achieved  
✅ All tests automated  
✅ CI/CD ready  

---

## Key Concepts

### What Keploy Does
- **Records** real API traffic (request + response)
- **Saves** as YAML files (portable, version-controllable)
- **Replays** tests in any environment
- **Validates** responses automatically

### What KiwiTCMS Does
- **Documents** test cases and requirements
- **Tracks** test execution history
- **Organizes** test plans and runs
- **Reports** test results

### What LLM Does (Phase 2)
- **Analyzes** API specifications
- **Generates** comprehensive test cases
- **Creates** test execution scripts
- **Suggests** edge cases and security tests

### What You Do
- **Phase 1:** Create API spec, make API calls
- **Phase 2:** Provide API spec, run generated scripts
- **Both:** Review results, maintain tests

---

**Presentation Version** | **Focus:** Concept & Workflow  
**For Installation:** See PHASE_1_FINAL_REFACTORED.md and PHASE_2_FINAL.md
