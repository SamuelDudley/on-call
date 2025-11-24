# AWS Connect On-Call System - MVP Plan

## Table of Contents
1. [MVP Scope](#mvp-scope)
2. [Architecture Overview](#architecture-overview)
3. [Component Details](#component-details)
4. [Data Models](#data-models)
5. [API Design](#api-design)
6. [Contact Flow Design](#contact-flow-design)
7. [Project Structure](#project-structure)
8. [Implementation Sequence](#implementation-sequence)
9. [Testing Strategy](#testing-strategy)
10. [Deployment Process](#deployment-process)

---

## MVP Scope

### What's Included
- ✅ Single on-call team support
- ✅ Simple weekly rotation schedule
- ✅ AWS Connect contact flow (call routing)
- ✅ 2-level escalation (primary → secondary)
- ✅ Lambda function to lookup current on-call
- ✅ DynamoDB for schedule storage
- ✅ Basic call logging
- ✅ REST API for schedule management
- ✅ Manual phone number configuration

### What's Excluded (Future Phases)
- ❌ Multiple teams
- ❌ Web dashboard UI
- ❌ CloudWatch/PagerDuty integration
- ❌ SMS/Slack notifications
- ❌ Override/swap functionality
- ❌ Advanced analytics
- ❌ Timezone handling (assume UTC)

### Success Criteria
1. Call arrives at AWS Connect number
2. System identifies current on-call engineer
3. Call transfers to engineer's phone
4. If no answer in 30s, escalates to secondary
5. All attempts logged to DynamoDB
6. API allows viewing/updating schedule

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                     External Caller                          │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │   AWS Connect         │
                │   Phone Number        │
                │   +1-XXX-XXX-XXXX    │
                └───────────┬───────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │   Contact Flow        │
                │   - Greeting          │
                │   - Invoke Lambda     │
                │   - Transfer Call     │
                └───────────┬───────────┘
                            │
            ┌───────────────┴───────────────┐
            │                               │
            ▼                               ▼
┌───────────────────────┐       ┌──────────────────────┐
│  Lambda: Get On-Call  │       │  Lambda: Log Call    │
│  - Query DynamoDB     │       │  - Store attempt     │
│  - Return phone #     │       │  - Track outcome     │
└───────────┬───────────┘       └──────────┬───────────┘
            │                               │
            └───────────────┬───────────────┘
                            │
                            ▼
                ┌───────────────────────┐
                │   DynamoDB Tables     │
                │   - schedules         │
                │   - users             │
                │   - call_logs         │
                └───────────────────────┘
                            ▲
                            │
                ┌───────────┴───────────┐
                │                       │
                ▼                       │
    ┌──────────────────────┐           │
    │   API Gateway        │           │
    │   REST API           │           │
    └──────────┬───────────┘           │
               │                       │
               ▼                       │
    ┌──────────────────────┐          │
    │  Lambda: API Handler │──────────┘
    │  - CRUD schedules    │
    │  - Get on-call       │
    │  - View logs         │
    └──────────────────────┘
```

---

## Component Details

### 1. AWS Connect Instance

**Configuration:**
- Instance alias: `oncall-system-mvp`
- Telephony: Inbound calls only
- Data storage: Call recordings disabled (MVP)
- Contact flow: `MainOnCallFlow`

**Required Resources:**
- 1 x Phone number (toll-free or DID)
- 1 x Contact flow
- 1 x Lambda integration

### 2. Lambda Functions

#### Function 1: `get-current-oncall`
**Purpose:** Determine who is on-call right now

**Inputs (from Connect):**
```json
{
  "teamId": "default",
  "currentTime": "2025-11-24T10:30:00Z"
}
```

**Logic:**
1. Query DynamoDB `schedules` table for team
2. Calculate current on-call based on rotation
3. Query `users` table for phone numbers
4. Return primary + secondary contact info

**Outputs:**
```json
{
  "primary": {
    "userId": "user-001",
    "name": "Alice Smith",
    "phoneNumber": "+1-555-0101"
  },
  "secondary": {
    "userId": "user-002",
    "name": "Bob Jones",
    "phoneNumber": "+1-555-0102"
  }
}
```

**Error Handling:**
- No schedule found → Return error, Connect plays apology message
- Invalid team → Return error
- Network error → Retry with exponential backoff

---

#### Function 2: `log-call-attempt`
**Purpose:** Record every call attempt and outcome

**Inputs:**
```json
{
  "callId": "abc-123-def",
  "teamId": "default",
  "callerId": "+1-555-9999",
  "attempts": [
    {
      "userId": "user-001",
      "phoneNumber": "+1-555-0101",
      "timestamp": "2025-11-24T10:30:00Z",
      "answered": false,
      "ringDuration": 30
    },
    {
      "userId": "user-002",
      "phoneNumber": "+1-555-0102",
      "timestamp": "2025-11-24T10:30:35Z",
      "answered": true,
      "ringDuration": 8
    }
  ],
  "outcome": "answered",
  "totalDuration": 38
}
```

**Logic:**
1. Write to DynamoDB `call_logs` table
2. Update metrics (optional for MVP)
3. Return success confirmation

---

#### Function 3: `api-handler`
**Purpose:** Handle REST API requests for schedule management

**Endpoints Handled:**
- `GET /schedules/{teamId}` - Get schedule
- `POST /schedules` - Create/update schedule
- `GET /oncall/{teamId}` - Get current on-call
- `GET /logs` - Get call history

**Logic:**
- Parse API Gateway event
- Route to appropriate handler
- Perform DynamoDB operations
- Return formatted response

---

### 3. DynamoDB Tables

#### Table: `schedules`

**Schema:**
```
{
  "teamId": "default",           # Partition Key (PK)
  "rotation": "weekly",          # daily | weekly
  "startDate": "2025-11-24",     # ISO date
  "participants": [              # Ordered list
    {
      "userId": "user-001",
      "weekOffset": 0            # Week 0, 1, 2... for weekly rotation
    },
    {
      "userId": "user-002",
      "weekOffset": 1
    },
    {
      "userId": "user-003",
      "weekOffset": 2
    }
  ],
  "createdAt": "2025-11-24T10:00:00Z",
  "updatedAt": "2025-11-24T10:00:00Z"
}
```

**Indexes:**
- Primary: `teamId` (PK)

---

#### Table: `users`

**Schema:**
```
{
  "userId": "user-001",           # Partition Key (PK)
  "name": "Alice Smith",
  "phoneNumber": "+1-555-0101",
  "email": "alice@example.com",
  "createdAt": "2025-11-24T10:00:00Z"
}
```

**Indexes:**
- Primary: `userId` (PK)

---

#### Table: `call_logs`

**Schema:**
```
{
  "callId": "abc-123-def",        # Partition Key (PK)
  "timestamp": "2025-11-24T10:30:00Z",  # Sort Key (SK)
  "teamId": "default",
  "callerId": "+1-555-9999",
  "attempts": [
    {
      "userId": "user-001",
      "phoneNumber": "+1-555-0101",
      "timestamp": "2025-11-24T10:30:00Z",
      "answered": false,
      "ringDuration": 30
    }
  ],
  "outcome": "answered",          # answered | missed | escalated
  "totalDuration": 45,
  "answeredBy": "user-002"
}
```

**Indexes:**
- Primary: `callId` (PK), `timestamp` (SK)
- GSI: `teamId-timestamp-index` for querying logs by team

---

### 4. API Gateway

**Configuration:**
- Type: REST API
- Authentication: IAM (for MVP, can add Cognito later)
- Throttling: 100 requests/second
- CORS: Enabled for future dashboard

**Endpoints:**

| Method | Path | Lambda Function | Description |
|--------|------|-----------------|-------------|
| GET | `/schedules/{teamId}` | api-handler | Get team schedule |
| POST | `/schedules` | api-handler | Create/update schedule |
| GET | `/oncall/{teamId}` | api-handler | Get current on-call |
| GET | `/logs` | api-handler | Get call logs (paginated) |

---

## Data Models

### Schedule Calculation Logic

**Weekly Rotation Example:**
- Start date: 2025-11-24 (Week 0)
- Participants: [Alice, Bob, Charlie]
- Current date: 2025-12-08

**Calculation:**
```python
from datetime import datetime, timedelta

start_date = datetime(2025, 11, 24)
current_date = datetime(2025, 12, 8)
participants = ["Alice", "Bob", "Charlie"]

# Calculate weeks elapsed
delta = current_date - start_date
weeks_elapsed = delta.days // 7

# Determine current on-call
current_index = weeks_elapsed % len(participants)
current_oncall = participants[current_index]  # Bob (week 2)

# Secondary is next in rotation
secondary_index = (current_index + 1) % len(participants)
secondary_oncall = participants[secondary_index]  # Charlie
```

---

## API Design

### API Specification

#### 1. Get Schedule
```
GET /schedules/{teamId}

Response 200:
{
  "teamId": "default",
  "rotation": "weekly",
  "startDate": "2025-11-24",
  "participants": [
    {
      "userId": "user-001",
      "name": "Alice Smith",
      "phoneNumber": "+1-555-0101",
      "weekOffset": 0
    }
  ]
}
```

#### 2. Create/Update Schedule
```
POST /schedules

Request Body:
{
  "teamId": "default",
  "rotation": "weekly",
  "startDate": "2025-11-24",
  "participants": [
    "user-001",
    "user-002",
    "user-003"
  ]
}

Response 200:
{
  "message": "Schedule created successfully",
  "teamId": "default"
}
```

#### 3. Get Current On-Call
```
GET /oncall/{teamId}

Response 200:
{
  "teamId": "default",
  "currentTime": "2025-11-24T10:30:00Z",
  "primary": {
    "userId": "user-001",
    "name": "Alice Smith",
    "phoneNumber": "+1-555-0101"
  },
  "secondary": {
    "userId": "user-002",
    "name": "Bob Jones",
    "phoneNumber": "+1-555-0102"
  }
}
```

#### 4. Get Call Logs
```
GET /logs?teamId=default&limit=50

Response 200:
{
  "logs": [
    {
      "callId": "abc-123",
      "timestamp": "2025-11-24T10:30:00Z",
      "callerId": "+1-555-9999",
      "outcome": "answered",
      "answeredBy": "user-002",
      "totalDuration": 45
    }
  ],
  "nextToken": "eyJsYXN0S2V5..."
}
```

---

## Contact Flow Design

### AWS Connect Contact Flow: `MainOnCallFlow`

```
┌─────────────────────┐
│   Entry Point       │
│   (Call arrives)    │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│   Play Greeting     │
│   "You've reached   │
│    the on-call      │
│    system"          │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐
│  Invoke Lambda      │
│  get-current-oncall │
│  Input: {teamId}    │
└──────────┬──────────┘
           │
      ┌────┴────┐
      │         │
   Success    Error
      │         │
      ▼         ▼
┌──────────┐  ┌────────────────┐
│ Transfer │  │ Play Error Msg │
│ to       │  │ "System error" │
│ Primary  │  │ → Disconnect   │
│ Phone    │  └────────────────┘
└────┬─────┘
     │
     │ (Wait 30s)
     │
  ┌──┴──┐
  │     │
Answered  No Answer
  │     │
  ▼     ▼
┌────┐  ┌─────────────────┐
│Log │  │  Invoke Lambda  │
│Call│  │  (Escalation)   │
│    │  │  Transfer to    │
│    │  │  Secondary      │
└────┘  └────────┬────────┘
                 │
                 │ (Wait 30s)
                 │
             ┌───┴───┐
             │       │
         Answered  No Answer
             │       │
             ▼       ▼
          ┌────┐  ┌──────────────┐
          │Log │  │ Play Voicemail│
          │Call│  │ "No one       │
          └────┘  │  available"   │
                  │ → Disconnect  │
                  └───────────────┘
```

### Contact Flow Configuration (JSON Structure)

```json
{
  "Version": "2019-10-30",
  "StartAction": "greeting",
  "Actions": [
    {
      "Identifier": "greeting",
      "Type": "MessageParticipant",
      "Parameters": {
        "Text": "You have reached the on-call system. Please wait while we connect you to the on-call engineer."
      },
      "Transitions": {
        "NextAction": "get-oncall"
      }
    },
    {
      "Identifier": "get-oncall",
      "Type": "InvokeLambdaFunction",
      "Parameters": {
        "LambdaFunctionARN": "arn:aws:lambda:REGION:ACCOUNT:function:get-current-oncall",
        "InvocationTimeLimitSeconds": 8,
        "LambdaInvocationAttributes": {
          "teamId": "default"
        }
      },
      "Transitions": {
        "NextAction": "check-success",
        "Errors": [
          {
            "ErrorType": "NoMatchingError",
            "NextAction": "error-message"
          }
        ]
      }
    },
    {
      "Identifier": "transfer-primary",
      "Type": "TransferParticipantToPhoneNumber",
      "Parameters": {
        "PhoneNumber": "$.External.primary.phoneNumber",
        "TimeoutSeconds": 30
      },
      "Transitions": {
        "NextAction": "log-answered",
        "Errors": [
          {
            "ErrorType": "CallFailure",
            "NextAction": "transfer-secondary"
          }
        ]
      }
    },
    {
      "Identifier": "transfer-secondary",
      "Type": "TransferParticipantToPhoneNumber",
      "Parameters": {
        "PhoneNumber": "$.External.secondary.phoneNumber",
        "TimeoutSeconds": 30
      },
      "Transitions": {
        "NextAction": "log-escalated",
        "Errors": [
          {
            "ErrorType": "CallFailure",
            "NextAction": "voicemail-message"
          }
        ]
      }
    },
    {
      "Identifier": "voicemail-message",
      "Type": "MessageParticipant",
      "Parameters": {
        "Text": "We're sorry, no on-call engineer is available. Please try again later or send an email to oncall@example.com"
      },
      "Transitions": {
        "NextAction": "disconnect"
      }
    }
  ]
}
```

---

## Project Structure

```
on-call/
├── README.md
├── MVP_PLAN.md
├── requirements.txt
│
├── pulumi/
│   ├── __main__.py              # Main Pulumi program
│   ├── Pulumi.yaml              # Pulumi project config
│   ├── Pulumi.dev.yaml          # Dev stack config
│   ├── requirements.txt         # Pulumi dependencies
│   │
│   └── infrastructure/
│       ├── __init__.py
│       ├── dynamodb.py          # DynamoDB table definitions
│       ├── lambda_functions.py  # Lambda resource definitions
│       ├── api_gateway.py       # API Gateway setup
│       ├── connect.py           # AWS Connect configuration
│       ├── iam.py               # IAM roles and policies
│       └── config.py            # Configuration constants
│
├── lambda/
│   ├── shared/
│   │   ├── __init__.py
│   │   ├── dynamodb_client.py  # DynamoDB helper functions
│   │   ├── models.py           # Data models
│   │   └── utils.py            # Utility functions
│   │
│   ├── get_current_oncall/
│   │   ├── handler.py          # Main Lambda handler
│   │   ├── requirements.txt
│   │   └── README.md
│   │
│   ├── log_call_attempt/
│   │   ├── handler.py
│   │   ├── requirements.txt
│   │   └── README.md
│   │
│   └── api_handler/
│       ├── handler.py
│       ├── routes/
│       │   ├── __init__.py
│       │   ├── schedules.py
│       │   ├── oncall.py
│       │   └── logs.py
│       ├── requirements.txt
│       └── README.md
│
├── connect/
│   └── contact_flows/
│       └── main_oncall_flow.json
│
├── tests/
│   ├── unit/
│   │   ├── test_get_oncall.py
│   │   ├── test_log_call.py
│   │   └── test_api_handler.py
│   │
│   └── integration/
│       ├── test_end_to_end.py
│       └── test_contact_flow.py
│
├── scripts/
│   ├── seed_data.py            # Populate initial schedule/users
│   ├── test_call.py            # Simulate incoming call
│   └── cleanup.py              # Remove test data
│
└── docs/
    ├── SETUP.md
    ├── API.md
    └── OPERATIONS.md
```

---

## Implementation Sequence

### Phase 1: Foundation (Days 1-2)

**Step 1.1: Initialize Pulumi Project**
- Create Pulumi project with Python
- Configure AWS provider
- Set up dev stack

**Step 1.2: Create DynamoDB Tables**
- Define tables in `pulumi/infrastructure/dynamodb.py`
- Deploy: schedules, users, call_logs
- Verify tables created in AWS Console

**Step 1.3: Seed Initial Data**
- Write script to add test users
- Create sample schedule
- Verify data in DynamoDB

**Deliverable:** ✅ DynamoDB tables with test data

---

### Phase 2: Lambda Functions (Days 3-4)

**Step 2.1: Implement `get-current-oncall`**
- Write handler logic
- Implement rotation calculation
- Add error handling
- Write unit tests

**Step 2.2: Implement `log-call-attempt`**
- Write handler to log calls
- Add DynamoDB write logic
- Write unit tests

**Step 2.3: Deploy Lambda Functions**
- Define Lambda resources in Pulumi
- Configure IAM roles
- Deploy functions
- Test manually via AWS Console

**Deliverable:** ✅ Working Lambda functions

---

### Phase 3: API Gateway (Days 5-6)

**Step 3.1: Implement `api-handler`**
- Create routing logic
- Implement schedule endpoints
- Implement on-call lookup endpoint
- Implement logs endpoint
- Write unit tests

**Step 3.2: Deploy API Gateway**
- Define API in Pulumi
- Configure routes and integrations
- Deploy API
- Test with curl/Postman

**Deliverable:** ✅ Working REST API

---

### Phase 4: AWS Connect (Days 7-8)

**Step 4.1: Create Connect Instance**
- Manual setup in AWS Console (can't fully automate)
- Claim phone number
- Configure instance settings

**Step 4.2: Create Contact Flow**
- Design flow in Connect console
- Add Lambda integrations
- Configure transfer logic
- Add error handling

**Step 4.3: Test End-to-End**
- Call the Connect number
- Verify call routes to on-call
- Test escalation path
- Verify logging

**Deliverable:** ✅ Working end-to-end system

---

### Phase 5: Documentation & Cleanup (Day 9)

**Step 5.1: Documentation**
- Write setup guide
- Document API endpoints
- Create operations runbook
- Add inline code comments

**Step 5.2: Testing**
- Run full test suite
- Load testing (optional)
- Security review

**Step 5.3: Polish**
- Clean up debug code
- Optimize Lambda memory/timeout
- Review IAM permissions

**Deliverable:** ✅ Production-ready MVP

---

## Testing Strategy

### Unit Tests

**Lambda: `get-current-oncall`**
```python
# Test cases:
- Valid schedule, within rotation period
- No schedule found for team
- Empty participants list
- Date before start date
- Weekly rotation boundary (week transitions)
- User not found in users table
```

**Lambda: `log-call-attempt`**
```python
# Test cases:
- Successful log write
- Missing required fields
- DynamoDB write failure
- Invalid outcome value
```

**Lambda: `api-handler`**
```python
# Test cases:
- GET /schedules/{teamId} - success
- GET /schedules/{teamId} - not found
- POST /schedules - create new
- POST /schedules - update existing
- GET /oncall/{teamId} - success
- GET /logs - with pagination
```

### Integration Tests

**End-to-End Call Flow**
```python
# Test scenario:
1. Seed schedule with test users
2. Trigger test call via Connect
3. Verify Lambda invoked
4. Verify call transferred
5. Check call log created
```

**API Integration**
```python
# Test scenario:
1. Create schedule via API
2. Query /oncall endpoint
3. Verify correct person returned
4. Query /logs endpoint
5. Verify pagination works
```

### Manual Testing Checklist

- [ ] Call Connect number, verify greeting plays
- [ ] Verify call transfers to primary on-call
- [ ] Hang up before answering, verify escalation to secondary
- [ ] Let escalation timeout, verify voicemail message
- [ ] Check DynamoDB for call logs
- [ ] Test API with curl/Postman
- [ ] Verify rotation changes at week boundary
- [ ] Test with multiple participants
- [ ] Test error handling (invalid team, no schedule)

---

## Deployment Process

### Prerequisites

**Tools Required:**
- Python 3.9+
- Pulumi CLI
- AWS CLI configured with credentials
- pip (Python package manager)

**AWS Permissions Required:**
- DynamoDB: CreateTable, PutItem, GetItem, Query
- Lambda: CreateFunction, UpdateFunction
- API Gateway: CreateRestApi, CreateDeployment
- IAM: CreateRole, AttachRolePolicy
- Connect: DescribeInstance (manual setup)
- CloudWatch Logs: CreateLogGroup

---

### Deployment Steps

#### 1. Initial Setup
```bash
# Clone repository
git clone <repo-url>
cd on-call

# Install dependencies
pip install -r requirements.txt

# Configure Pulumi
cd pulumi
pulumi login
pulumi stack init dev
pulumi config set aws:region us-east-1
```

#### 2. Deploy Infrastructure
```bash
# Deploy DynamoDB tables
pulumi up --target "urn:pulumi:dev::oncall::aws:dynamodb*"

# Review and confirm
# Wait for completion
```

#### 3. Seed Data
```bash
# Run seed script
cd ../scripts
python seed_data.py --stack dev

# Verify data
aws dynamodb scan --table-name oncall-users-dev
```

#### 4. Deploy Lambda Functions
```bash
# Package Lambda code
cd ../lambda/get_current_oncall
pip install -r requirements.txt -t .
zip -r function.zip .

# Deploy via Pulumi
cd ../../pulumi
pulumi up --target "urn:pulumi:dev::oncall::aws:lambda*"
```

#### 5. Deploy API Gateway
```bash
pulumi up --target "urn:pulumi:dev::oncall::aws:apigateway*"

# Get API endpoint
pulumi stack output api-endpoint
# Output: https://abc123.execute-api.us-east-1.amazonaws.com/dev
```

#### 6. Configure AWS Connect (Manual)
```bash
# 1. Go to AWS Connect Console
# 2. Create instance: oncall-system-dev
# 3. Claim phone number
# 4. Go to Contact Flows
# 5. Import contact_flows/main_oncall_flow.json
# 6. Update Lambda ARNs in flow
# 7. Publish flow
# 8. Assign flow to phone number
```

#### 7. Test System
```bash
# Test API
curl https://abc123.execute-api.us-east-1.amazonaws.com/dev/oncall/default

# Test call
# Dial Connect phone number
# Verify routing works
```

---

### Rollback Plan

**If deployment fails:**
```bash
# Rollback to previous stack
pulumi stack select dev
pulumi refresh
pulumi cancel

# Or destroy and redeploy
pulumi destroy
# Fix issue
pulumi up
```

**If Connect flow breaks:**
- Revert to previous contact flow version in console
- Contact flows are versioned automatically

---

## Configuration Management

### Environment Variables

**Lambda Functions:**
```bash
DYNAMODB_SCHEDULES_TABLE=oncall-schedules-dev
DYNAMODB_USERS_TABLE=oncall-users-dev
DYNAMODB_LOGS_TABLE=oncall-call-logs-dev
LOG_LEVEL=INFO
AWS_REGION=us-east-1
```

**Pulumi Stack Config:**
```yaml
# Pulumi.dev.yaml
config:
  aws:region: us-east-1
  oncall:environment: dev
  oncall:defaultTeamId: default
  oncall:connectPhoneNumber: +1-555-0100
```

---

## Monitoring & Observability

### CloudWatch Metrics (MVP)

**Lambda Metrics:**
- Invocations
- Errors
- Duration
- Throttles

**API Gateway Metrics:**
- Count (requests)
- Latency
- 4XXError
- 5XXError

**Custom Metrics (Future):**
- Call volume per day
- Escalation rate
- Average response time

### Logging

**Log Groups:**
- `/aws/lambda/get-current-oncall`
- `/aws/lambda/log-call-attempt`
- `/aws/lambda/api-handler`
- `/aws/connect/oncall-system-dev`

**Log Retention:** 7 days (MVP), 30 days (production)

---

## Security Considerations

### IAM Roles

**Lambda Execution Role:**
```
Permissions:
- DynamoDB: Read/Write on oncall-* tables
- CloudWatch Logs: Create log groups/streams, write logs
- VPC: (if needed) Create network interfaces
```

**API Gateway Execution Role:**
```
Permissions:
- Lambda: InvokeFunction on api-handler
```

**Connect Service Role:**
```
Permissions:
- Lambda: InvokeFunction on get-current-oncall, log-call-attempt
```

### Data Encryption

- **DynamoDB:** Encryption at rest (AWS managed keys)
- **Lambda env vars:** Encrypted with AWS managed keys
- **API Gateway:** TLS 1.2+ for data in transit
- **Connect:** Call recordings disabled (MVP)

### Network Security

- **Lambda:** No VPC required (MVP)
- **API Gateway:** Public endpoint with IAM auth
- **DynamoDB:** VPC endpoints (optional for security)

---

## Cost Estimate (Monthly)

| Service | Usage | Cost |
|---------|-------|------|
| AWS Connect | 1 phone number | $0.09/day = $2.70 |
| AWS Connect | 100 minutes/month | 100 * $0.018 = $1.80 |
| Lambda | 1000 invocations | Free tier |
| DynamoDB | On-demand, ~1000 ops | $0.25 |
| API Gateway | 1000 requests | Free tier |
| CloudWatch Logs | 1 GB | $0.50 |
| **Total** | | **~$5.25/month** |

**Note:** Costs scale with call volume. 1000 minutes/month ≈ $18/month for Connect.

---

## Success Metrics

### MVP Launch Criteria
- [ ] Call routes to correct on-call person
- [ ] Escalation works within 30 seconds
- [ ] Call logs appear in DynamoDB
- [ ] API returns current on-call accurately
- [ ] Schedule updates via API work
- [ ] System handles 10 concurrent calls
- [ ] All unit tests pass
- [ ] Documentation complete

### Performance Targets
- **Lambda cold start:** < 3 seconds
- **Lambda warm execution:** < 500ms
- **API response time:** < 1 second
- **Call transfer time:** < 5 seconds
- **Escalation time:** < 35 seconds (30s ring + 5s transfer)

---

## Known Limitations (MVP)

1. **Single Team Only:** Can't route to multiple teams
2. **No Overrides:** Can't temporarily change on-call
3. **No Notifications:** No SMS/Slack/email alerts
4. **No UI:** Must use API or AWS Console
5. **UTC Only:** No timezone handling
6. **Manual Connect Setup:** Can't fully automate Connect instance
7. **No Analytics:** Basic logging only
8. **Simple Escalation:** Only 2 levels (primary → secondary)

---

## Future Enhancements (Post-MVP)

### Phase 2
- Multiple teams support
- Override/swap functionality
- SMS notifications via SNS
- Web dashboard (React)

### Phase 3
- Slack integration
- PagerDuty sync
- Advanced analytics
- Mobile app

### Phase 4
- AI-driven routing
- Predictive escalation
- Integration marketplace
- Multi-region support

---

## Appendix

### Useful Commands

```bash
# Pulumi
pulumi stack select dev
pulumi up
pulumi destroy
pulumi stack output

# AWS CLI
aws dynamodb get-item --table-name oncall-users-dev --key '{"userId": {"S": "user-001"}}'
aws lambda invoke --function-name get-current-oncall output.json

# Testing
pytest tests/unit/
pytest tests/integration/

# Logs
aws logs tail /aws/lambda/get-current-oncall --follow
```

### References
- [AWS Connect Developer Guide](https://docs.aws.amazon.com/connect/)
- [Pulumi AWS Python Docs](https://www.pulumi.com/registry/packages/aws/api-docs/)
- [DynamoDB Best Practices](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/best-practices.html)

---

**Document Version:** 1.0
**Last Updated:** 2025-11-24
**Author:** Claude Code Assistant
