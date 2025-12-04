# GitHub Runner dengan AWS CodeBuild Integration - Specification

## 1. Overview

### 1.1 Tujuan
Membuat demo integrasi GitHub Actions Self-Hosted Runner yang berjalan di AWS CodeBuild menggunakan **Lambda Runner Environment**. Solusi ini memungkinkan GitHub Actions workflows untuk menggunakan runner yang dijalankan sebagai CodeBuild project dengan Lambda execution environment, memberikan fleksibilitas, skalabilitas, dan cost-efficiency tanpa perlu manage EC2 instances secara manual.

**Pendekatan:**
- Menggunakan CodeBuild dengan **Lambda Runner Environment** (bukan standard Ubuntu)
- Runner dibuat on-demand dengan nama unik per job execution
- Serverless dan pay-per-use model

### 1.2 Use Cases
- Menjalankan GitHub Actions workflows menggunakan AWS CodeBuild sebagai runner
- Memanfaatkan managed build service AWS tanpa perlu manage infrastructure
- Skalabilitas otomatis berdasarkan workload
- Cost-effective untuk intermittent CI/CD workloads

### 1.3 AWS Profile & CodeConnections
- **Profile Name**: `debuglife`
- Semua resources akan dibuat menggunakan profile ini
- **CodeConnections ARN**: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
  - Connection sudah dikonfigurasi dan siap digunakan
  - Digunakan untuk autentikasi ke GitHub (menggantikan PAT untuk source access)
  - Region: `ap-southeast-1`

## 2. Architecture

### 2.1 High-Level Architecture

```
GitHub Repository
    │
    ├── GitHub Actions Workflow
    │       │
    │       └──> Triggers job with label: "codebuild-runner"
    │
    └──> GitHub Runner Registration Token (via GitHub API)
            │
            │
AWS CodeConnections
    │
    └──> Connection ARN (pre-configured)
            │
            │
AWS CodeBuild Project
    │
    ├── Source Configuration
    │   └──> CodeConnections (untuk GitHub access)
    │
    ├── Build Environment
    │   ├── Lambda Runner Environment
    │   ├── Operating System: Amazon Linux 2
    │   ├── Runtime: AWS Lambda
    │   ├── Compute: Lambda Execution Environment
    │   └── Max Timeout: 15 minutes
    │
    ├── Buildspec
    │   ├── Download GitHub Runner binary
    │   ├── Configure runner
    │   ├── Register runner dengan GitHub (via PAT/GitHub App)
    │   └── Run runner service
    │
    └── IAM Role
        ├── CodeConnections access
        ├── Secrets Manager access (untuk PAT/GitHub App token)
        ├── CloudWatch Logs access
        └── VPC access (jika diperlukan)
```

### 2.2 Components

1. **AWS CodeConnections** (Pre-configured)
   - Connection ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
   - Sudah dikonfigurasi dan siap digunakan
   - Digunakan untuk autentikasi ke GitHub (menggantikan PAT untuk source access)
   - Region: `ap-southeast-1`

2. **CodeBuild Project**
   - Build environment: **Lambda Runner Environment** (bukan standard Ubuntu)
   - Source configuration menggunakan CodeConnections
   - Buildspec untuk setup dan run GitHub Runner
   - IAM role dengan permissions untuk Lambda dan CodeConnections
   - Runner dibuat on-demand dengan nama unik per job

3. **AWS Secrets Manager** (Stack Terpisah)
   - Menyimpan GitHub Personal Access Token (PAT) atau GitHub App token
   - Digunakan untuk mendapatkan registration token via GitHub API
   - Stack terpisah yang di-deploy secara manual
   - Tidak termasuk dalam main stack untuk security dan lifecycle management
   - **Note**: Untuk registration token, masih perlu PAT atau GitHub App token karena CodeConnections tidak bisa digunakan langsung untuk GitHub API calls

4. **CloudWatch Logs**
   - Log group untuk CodeBuild logs
   - Monitoring dan debugging

5. **IAM Roles & Policies**
   - CodeBuild service role
   - Permissions untuk CodeConnections, Secrets Manager, CloudWatch, dll

## 3. Requirements

### 3.1 Functional Requirements

1. **FR-1**: CodeBuild project harus bisa download dan setup GitHub Runner binary
2. **FR-2**: Runner harus bisa register ke GitHub repository/organization
3. **FR-3**: Runner harus bisa menerima dan menjalankan jobs dari GitHub Actions
4. **FR-4**: Runner harus cleanup setelah job selesai
5. **FR-5**: Logs harus tersedia di CloudWatch untuk monitoring

### 3.2 Non-Functional Requirements

1. **NFR-1**: Runner harus bisa handle multiple jobs secara sequential
2. **NFR-2**: Build timeout harus cukup untuk menjalankan typical CI/CD jobs
3. **NFR-3**: Security: Runner token harus disimpan dengan aman
4. **NFR-4**: Cost: Build harus terminate setelah job selesai

### 3.3 GitHub Requirements

1. **AWS CodeConnections** (Pre-configured)
   - Connection ARN sudah tersedia: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
   - Digunakan untuk source code access dari GitHub
   - Tidak perlu PAT untuk source access

2. **Autentikasi untuk Registration Token** (Masih Diperlukan)
   
   **Pilihan:**
   
   **Option A - PAT (Personal Access Token):**
   - Scope: `repo`, `admin:org` (untuk organization) atau `admin:repo_hook` (untuk repository)
   - Token digunakan untuk generate runner registration token via GitHub API
   - **Masih diperlukan** karena CodeConnections hanya untuk source access, bukan GitHub API calls
   
   **Option B - GitHub App Installation Token (Recommended):**
   - Jika CodeConnections dikonfigurasi dengan GitHub App
   - Permission: `actions:write` untuk generate registration token
   - Lebih aman dari PAT (token berumur pendek, auto-rotate)
   - Bisa menggunakan installation token dari GitHub App yang sama dengan CodeConnections
   
   **Option C - OAuth Token (Jika Didukung):**
   - Jika CodeConnections menggunakan OAuth, mungkin bisa digunakan untuk API calls
   - Perlu verifikasi apakah OAuth token dari CodeConnections bisa digunakan untuk GitHub API
   
   **Kesimpulan:** 
   - **PAT masih diperlukan** jika tidak ada GitHub App
   - **GitHub App token lebih recommended** jika CodeConnections sudah menggunakan GitHub App
   - CodeConnections **tidak bisa langsung** digunakan untuk GitHub REST API calls

3. **GitHub Repository/Organization**
   - Repository atau organization target untuk runner registration

## 4. Implementation Details

### 4.1 CDK Stack Structure

```
lib/
├── stacks/
│   ├── github-runner-codebuild-stack.ts      # Main stack (CodeBuild, IAM, CloudWatch)
│   └── github-runner-secrets-stack.ts        # Secrets stack (terpisah, manual deploy)
├── resources/
│   ├── codebuild-project.ts                  # CodeBuild dengan CodeConnections source
│   ├── secrets.ts                            # Reference ke existing secret
│   └── iam-roles.ts                          # IAM dengan CodeConnections permissions
├── buildspecs/
│   └── github-runner-buildspec.yml
└── config/
    └── index.ts
```

**Stack Separation:**
- **Secrets Stack**: Stack terpisah untuk Secrets Manager. Deploy secara manual sekali, tidak perlu di-deploy ulang setiap kali main stack diupdate.
- **Main Stack**: Stack utama yang berisi CodeBuild project (dengan CodeConnections source), IAM roles, dan CloudWatch logs. Stack ini akan reference ke secret yang sudah ada dan menggunakan CodeConnections ARN yang sudah dikonfigurasi.

**CodeConnections:**
- Connection sudah pre-configured dengan ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
- Tidak perlu dibuat via CDK, hanya reference ARN yang sudah ada
- Digunakan sebagai source untuk CodeBuild project

### 4.2 CodeBuild Project Configuration

**Source Configuration:**
- Source Type: `GITHUB` via CodeConnections
- Connection ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
- Repository: Configurable via environment variables
- Branch: `main` (default, configurable)

**Build Environment:**
- **Environment Type**: Lambda Runner Environment (bukan standard Ubuntu)
- **Operating System**: Amazon Linux 2
- **Runtime**: AWS Lambda
- **Compute Type**: Lambda Execution Environment
- **Image**: Managed Image dengan Lambda runtime
- **Privileged Mode**: Tidak tersedia untuk Lambda environment
- Environment Variables:
  - `GITHUB_OWNER`: Repository owner atau organization name
  - `GITHUB_REPO`: Repository name (optional, jika organization-level runner)
  - `RUNNER_LABELS`: Labels untuk runner (default: "codebuild-runner")
  - `RUNNER_NAME`: Unique name untuk runner instance (format: `codebuild-gha-runner-{prefix}-{run_id}-{run_attempt}`)

**Buildspec:**
- Phase 1: Install dependencies (curl, jq, unzip) - jika diperlukan
- Phase 2: Download GitHub Runner binary untuk Linux x64
- Phase 3: Generate registration token via GitHub API
- Phase 4: Configure runner dengan unique name (menggunakan `$CODEBUILD_BUILD_ID` atau environment variables)
- Phase 5: Register runner ke GitHub
- Phase 6: Run runner service (wait for job dari GitHub)
- Phase 7: Cleanup (unregister runner setelah job selesai)

**Timeout:**
- **Maximum**: 15 minutes (900 seconds) - Lambda limitation
- Default: 15 minutes
- **Important**: Lambda-based runners memiliki hard limit 15 minutes per execution

**Runner Naming:**
- Format: `codebuild-gha-runner-{prefix}-{run_id}-{run_attempt}`
- Contoh: `codebuild-gha-runner-lambda-test-1234567890-1`
- Menggunakan GitHub context variables: `${{ github.run_id }}` dan `${{ github.run_attempt }}`

### 4.3 IAM Permissions

**CodeBuild Service Role:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codeconnections:UseConnection"
      ],
      "Resource": "arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf"
    },
    {
      "Effect": "Allow",
      "Action": [
        "lambda:InvokeFunction"
      ],
      "Resource": "arn:aws:lambda:*:*:function:*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "codebuild:StartBuild"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:github-runner-*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/aws/codebuild/*"
    }
  ]
}
```

**Note:** Lambda-related permissions diperlukan karena menggunakan Lambda Runner Environment.

### 4.4 CodeConnections Configuration

**Pre-configured Connection:**
- Connection ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
- Region: `ap-southeast-1`
- Connection sudah dikonfigurasi dan siap digunakan
- Tidak perlu dibuat via CDK, hanya reference ARN yang sudah ada

**Usage in CodeBuild:**
- CodeBuild project menggunakan CodeConnections sebagai source
- Source type: `GITHUB` via CodeConnections
- Connection ARN di-reference langsung di CodeBuild project configuration
- CodeBuild akan menggunakan connection untuk autentikasi ke GitHub repository

**IAM Permissions:**
- CodeBuild service role memerlukan permission `codeconnections:UseConnection`
- Permission scoped ke specific connection ARN (tidak wildcard)
- Connection sudah dikonfigurasi dengan proper IAM access

**Benefits:**
- ✅ Tidak perlu PAT untuk source code access
- ✅ Token management handled by AWS CodeConnections
- ✅ IAM-based access control
- ✅ More secure than storing PAT in Secrets Manager
- ✅ Token rotation handled automatically

**Untuk Registration Token (GitHub API Call):**
- CodeConnections digunakan untuk **source code access** (git clone, dll)
- **Untuk GitHub REST API calls** (seperti `POST /repos/{owner}/{repo}/actions/runners/registration-token`), kita masih perlu token untuk autentikasi
- **Opsi autentikasi:**
  1. **PAT (Personal Access Token)** - Jika CodeConnections tidak menggunakan GitHub App
  2. **GitHub App Installation Token** - **Recommended** jika CodeConnections menggunakan GitHub App (lebih aman, auto-rotate)
  3. **OAuth Token** - Jika CodeConnections menggunakan OAuth (perlu verifikasi support untuk API calls)

**Kesimpulan:**
- ✅ **CodeConnections menggantikan PAT untuk source access**
- ⚠️ **PAT atau GitHub App token masih diperlukan untuk GitHub API calls** (registration token)
- ✅ **Jika CodeConnections menggunakan GitHub App, gunakan GitHub App token** (lebih aman dari PAT)

### 4.5 Secrets Manager

**Stack Terpisah:**
- Secrets dibuat di stack terpisah (`github-runner-secrets-stack.ts`)
- Stack ini di-deploy secara manual sekali di awal
- Tidak perlu di-deploy ulang setiap kali main stack diupdate
- Alasan pemisahan:
  - Security: Secret lifecycle terpisah dari infrastructure
  - Flexibility: Secret bisa diupdate tanpa mengubah main stack
  - Best Practice: Secret management terpisah dari application infrastructure

**Secret Structure:**
- Secret Name: `github-runner/pat` (configurable)
- Secret Value: JSON dengan structure:
  ```json
  {
    "token": "ghp_xxxxxxxxxxxxxxxxxxxx"
  }
  ```

**Deployment:**
```bash
# Deploy secrets stack (sekali, manual)
cdk deploy GitHubRunnerSecretsStack --profile debuglife

# Main stack akan reference ke secret yang sudah ada
cdk deploy GitHubRunnerCodeBuildStack --profile debuglife
```

**Main Stack Reference:**
- Main stack menggunakan `secretsmanager.Secret.fromSecretNameV2()` untuk reference ke existing secret
- Tidak membuat secret baru, hanya reference
- Secret harus sudah ada sebelum main stack di-deploy

**Alternative:** Bisa juga store registration token langsung jika tidak ingin generate on-the-fly.

### 4.6 Runner Naming Strategy

**Critical for Lambda Runner:**
- Runner name **MUST** match dengan format yang digunakan di GitHub workflow
- Format: `{prefix}-{run_id}-{run_attempt}`
- Contoh: `codebuild-gha-runner-lambda-test-1234567890-1`

**How it works:**
1. GitHub workflow triggered dengan `runs-on: codebuild-gha-runner-lambda-test-${{ github.run_id }}-${{ github.run_attempt }}`
2. GitHub akan mencari runner dengan nama tersebut
3. CodeBuild project harus membuat runner dengan nama yang **exact match**
4. Runner name di-generate dari environment variables atau build ID

**Implementation Options:**
- **Option A**: Pass runner name via environment variables saat trigger CodeBuild
- **Option B**: Use CodeBuild build ID dan match dengan pattern
- **Option C**: Use webhook dari GitHub untuk trigger CodeBuild dengan runner name

**Recommended Approach:**
- GitHub workflow → Webhook → Lambda/EventBridge → Trigger CodeBuild dengan runner name
- Atau: GitHub workflow → Manual trigger → CodeBuild dengan runner name dari environment

### 4.7 Buildspec Flow

1. **Pre-build:**
   - Install dependencies (jika diperlukan)
   - Retrieve GitHub PAT from Secrets Manager
   - Set environment variables
   - **Extract runner name** dari environment variables (harus match dengan GitHub workflow)

2. **Build:**
   - Download GitHub Runner binary untuk Linux x64
   - Generate registration token via GitHub API menggunakan PAT
   - Configure runner dengan:
     - Labels: dari environment variable
     - Name: dari environment variable (format: `{prefix}-{run_id}-{run_attempt}`)
   - Register runner ke GitHub dengan nama yang exact match

3. **Post-build:**
   - Run `./run.sh` untuk start runner service
   - Runner akan listen untuk job dari GitHub dengan nama yang match
   - GitHub akan assign job ke runner ini
   - Setelah job selesai, runner akan exit
   - Cleanup: Unregister runner (optional, karena runner akan auto-cleanup)

**Important:**
- Runner name synchronization antara GitHub workflow dan CodeBuild adalah **critical**
- Jika nama tidak match, GitHub tidak akan menemukan runner dan job akan hang

## 5. Configuration

### 5.1 Environment Configuration

File: `config/index.ts`

```typescript
export interface GitHubRunnerCodeBuildConfig {
  github: {
    owner: string; // GitHub username atau organization name
    repo?: string; // Optional, jika kosong berarti organization-level runner
    patSecretName: string; // Secrets Manager secret name untuk PAT/GitHub App token
  };
  codeconnections: {
    connectionArn: string; // CodeConnections ARN untuk GitHub access
    region: string; // Region dari connection
  };
  codebuild: {
    projectName: string;
    computeType: codebuild.ComputeType; // LAMBDA_1GB untuk Lambda environment
    buildImage: codebuild.LinuxLambdaBuildImage; // Lambda build image
    timeout?: Duration; // Max 15 minutes untuk Lambda
    privileged?: boolean; // Tidak tersedia untuk Lambda (always false)
    sourceType?: codebuild.SourceType; // GITHUB via CodeConnections
  };
  runner: {
    labels: string[]; // Labels untuk runner
    namePrefix: string; // Prefix untuk runner name
  };
}
```

### 5.2 Example Configuration

```typescript
export const devConfig: GitHubRunnerCodeBuildConfig = {
  github: {
    owner: "your-org",
    repo: "your-repo", // Optional
    patSecretName: "github-runner/pat",
  },
  codeconnections: {
    connectionArn: "arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf",
    region: "ap-southeast-1",
  },
  codebuild: {
    projectName: "github-runner-dev",
    computeType: codebuild.ComputeType.LAMBDA_1GB, // Lambda execution environment
    buildImage: codebuild.LinuxLambdaBuildImage.STANDARD_7_0, // Lambda build image
    timeout: Duration.minutes(15), // Maximum for Lambda
    privileged: false, // Not available for Lambda
    sourceType: codebuild.SourceType.GITHUB,
  },
  runner: {
    labels: ["codebuild-runner", "lambda", "linux"],
    namePrefix: "codebuild-gha-runner-lambda-test",
  },
};
```

## 6. Security Considerations

### 6.1 Secrets Management
- ✅ GitHub PAT/GitHub App token disimpan di AWS Secrets Manager (encrypted at rest)
- ✅ CodeConnections digunakan untuk source code access (lebih aman dari PAT)
- ✅ IAM role dengan least privilege access
- ✅ Secrets hanya diakses oleh CodeBuild service role
- ✅ CodeConnections connection dengan IAM-based access control

### 6.2 Network Security
- ✅ CodeBuild bisa diisolasi dalam VPC jika diperlukan
- ✅ Security groups untuk control network access

### 6.3 IAM Security
- ✅ Service role dengan minimal required permissions
- ✅ CodeConnections access scoped ke specific connection ARN
- ✅ Tidak ada wildcard permissions yang tidak perlu
- ✅ Resource-based policies untuk Secrets Manager

### 6.4 Runner Security
- ✅ Runner registration token di-generate on-the-fly (tidak disimpan)
- ✅ Runner name menggunakan unique identifier (timestamp/UUID)
- ✅ Runner cleanup setelah job selesai

## 7. Usage

### 7.1 Setup Steps

1. **Verify CodeConnections:**
   - CodeConnections sudah dikonfigurasi dengan ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
   - Connection sudah siap digunakan untuk source code access
   - Tidak perlu setup tambahan untuk CodeConnections

2. **Setup Autentikasi untuk Registration Token:**
   
   **Pilih salah satu opsi:**
   
   **Option A - PAT (Jika CodeConnections tidak menggunakan GitHub App):**
   - Go to GitHub Settings > Developer settings > Personal access tokens
   - Create token dengan scopes: `repo`, `admin:org` (untuk organization) atau `admin:repo_hook` (untuk repository)
   - Simpan token untuk digunakan di step berikutnya
   
   **Option B - GitHub App Installation Token (Recommended, jika CodeConnections menggunakan GitHub App):**
   - Jika CodeConnections sudah dikonfigurasi dengan GitHub App
   - Gunakan installation token dari GitHub App yang sama
   - Token bisa di-generate via GitHub API atau dari GitHub App settings
   - Lebih aman karena token berumur pendek dan auto-rotate
   
   **Note**: 
   - Token ini **hanya** digunakan untuk mendapatkan registration token via GitHub API (`POST /repos/{owner}/{repo}/actions/runners/registration-token`)
   - **Tidak** digunakan untuk source access (sudah handled oleh CodeConnections)
   - Jika CodeConnections menggunakan GitHub App, **disarankan** menggunakan GitHub App token daripada PAT

3. **Deploy Secrets Stack (Manual, Sekali):**
   ```bash
   export AWS_PROFILE=debuglife
   npm install
   npm run build
   
   # Deploy secrets stack terlebih dahulu
   cdk deploy GitHubRunnerSecretsStack --profile debuglife
   ```
   - Stack ini akan membuat Secrets Manager secret
   - Setelah deploy, update secret value dengan GitHub PAT (via AWS Console atau CLI)
   - Atau bisa langsung set value saat deploy menggunakan CDK (lihat section 7.4)

4. **Update Secret Value:**
   ```bash
   # Via AWS CLI
   aws secretsmanager put-secret-value \
     --secret-id github-runner/pat \
     --secret-string '{"token":"ghp_your_token_here"}' \
     --profile debuglife \
     --region ap-southeast-1
   ```

5. **Deploy Main Stack:**
   ```bash
   # Deploy main stack (CodeBuild, IAM, CloudWatch)
   cdk deploy GitHubRunnerCodeBuildStack --profile debuglife
   ```

6. **Start Runner:**
   - **Option A - Manual Trigger**: Trigger CodeBuild project secara manual dengan runner name
     ```bash
     aws codebuild start-build \
       --project-name github-runner-dev \
       --environment-variables-override \
         name=RUNNER_NAME,value=codebuild-gha-runner-lambda-test-1234567890-1 \
       --profile debuglife
     ```
   - **Option B - Webhook Trigger**: Setup webhook dari GitHub ke CodeBuild (via EventBridge/Lambda)
   - **Option C - Scheduled**: Trigger via EventBridge schedule (untuk testing)
   - Runner akan register ke GitHub dengan nama yang match
   - GitHub workflow akan menemukan runner dan assign job
   - CodeBuild akan menggunakan CodeConnections untuk source access (jika diperlukan)

**Important:** Runner name yang di-pass ke CodeBuild **MUST** match dengan nama yang digunakan di GitHub workflow `runs-on` field.

### 7.4 Secrets Stack Details

**Secrets Stack (`github-runner-secrets-stack.ts`):**
- Membuat Secrets Manager secret dengan structure yang sesuai
- Secret dibuat dengan encryption at rest (default AWS KMS)
- Secret name: `github-runner/pat` (configurable)
- Stack ini bisa di-deploy sekali dan tidak perlu di-deploy ulang kecuali ada perubahan struktur secret

**Update Secret Value:**
- Bisa dilakukan via AWS Console: Secrets Manager > Update secret value
- Atau via AWS CLI (lihat step 3 di atas)
- Atau via CDK dengan menggunakan `SecretValue.unsafePlainText()` (tidak recommended untuk production)

**Note:** Secret value tidak bisa di-set via CDK secara secure. Gunakan AWS Console atau CLI untuk set actual token value setelah stack di-deploy.

### 7.2 GitHub Workflow Example

```yaml
name: CI with CodeBuild Lambda Runner

on:
  push:
    branches: [ main ]
  pull_request:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    # Runner name menggunakan format: {prefix}-{run_id}-{run_attempt}
    runs-on: codebuild-gha-runner-lambda-test-${{ github.run_id }}-${{ github.run_attempt }}
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: |
          echo "Running tests on Lambda-based runner..."
          npm test
      - name: Run a multi-line script
        run: |
          echo "Add other actions to build,"
          echo "test, and deploy your project."
```

**Important Notes:**
- Runner name **MUST** match the format: `{prefix}-{run_id}-{run_attempt}`
- `github.run_id` dan `github.run_attempt` adalah context variables dari GitHub Actions
- Runner akan dibuat on-demand saat workflow triggered
- Setiap job execution akan menggunakan runner dengan nama unik

### 7.3 Manual Trigger

```bash
aws codebuild start-build \
  --project-name github-runner-dev \
  --profile debuglife
```

## 8. Monitoring & Logging

### 8.1 CloudWatch Logs
- Log group: `/aws/codebuild/github-runner-*`
- Logs include:
  - Runner setup process
  - Registration status
  - Job execution logs
  - Error messages

### 8.2 Metrics
- CodeBuild metrics available di CloudWatch:
  - Build duration
  - Build success/failure rate
  - Concurrent builds

### 8.3 Alarms (Optional)
- Build failure alarm
- Build timeout alarm
- Runner registration failure alarm

## 9. Cost Optimization

### 9.1 Compute Type
- Use `LAMBDA_1GB` untuk Lambda execution environment
- Lambda-based runners optimized untuk speed dan cost
- Pay-per-execution model (no idle costs)

### 9.2 Timeout
- **Maximum**: 15 minutes (Lambda hard limit)
- Set timeout sesuai kebutuhan job
- Default: 15 minutes (maximum available)

### 9.3 On-Demand Execution
- Runner hanya berjalan saat ada job dari GitHub
- No idle costs (pure serverless)
- Each job creates new runner instance
- Fast startup dengan Lambda optimization

## 10. Limitations & Considerations

### 10.1 Known Limitations (Lambda Runner Environment)

Berdasarkan [tutorial AWS](https://dev.to/aws-builders/streamline-your-development-workflow-with-codebuild-hosted-github-actions-runner-307k), Lambda Runner Environment memiliki beberapa limitations:

1. **Maximum Timeout: 15 minutes**
   - Lambda memiliki hard limit 15 minutes per execution
   - Tidak bisa di-extend lebih dari 15 minutes
   - Cocok untuk short-running jobs, bukan long-running builds

2. **No Reserved Capacity**
   - Tidak bisa reserve capacity untuk faster startup
   - Setiap execution adalah cold start

3. **No Caching Across Builds**
   - Tidak support build cache
   - Setiap build adalah fresh environment
   - Dependencies harus di-download setiap kali

4. **No Root User Permissions**
   - Lambda environment tidak support root permissions
   - Tools yang memerlukan root access tidak bisa digunakan
   - Privileged mode tidak tersedia

5. **Ephemeral Runners**
   - Setiap build adalah runner baru dengan nama unik
   - Tidak persistent antara executions
   - Runner name harus match dengan format: `{prefix}-{run_id}-{run_attempt}`

6. **Cold Start Time**
   - Setup time ~1-2 minutes untuk download dan configure runner
   - Termasuk dalam total execution time (max 15 min)

### 10.2 When to Use Lambda Runner vs Standard Runner

**Use Lambda Runner (Current Spec):**
- ✅ Short-running jobs (< 15 minutes)
- ✅ Cost-effective untuk intermittent workloads
- ✅ Serverless, no infrastructure management
- ✅ Fast startup dengan Lambda optimization
- ✅ Pay-per-execution model

**Use Standard CodeBuild Runner:**
- ✅ Long-running jobs (> 15 minutes)
- ✅ Need caching across builds
- ✅ Need root permissions
- ✅ Need reserved capacity
- ✅ Complex builds dengan banyak dependencies

### 10.3 Alternatives
- **Standard CodeBuild runners**: Untuk long-running jobs dan features yang tidak tersedia di Lambda
- **EC2-based runners**: Untuk persistent runners dengan lower cost per hour
- **ECS-based runners**: Untuk containerized workloads dengan longer timeout

## 11. Testing Strategy

### 11.1 Unit Tests
- Test CDK stack synthesis
- Test IAM policies
- Test configuration validation

### 11.2 Integration Tests
- Deploy stack ke dev environment
- Trigger CodeBuild manually
- Verify runner registration
- Run sample GitHub workflow

### 11.3 Manual Testing Checklist
- [ ] CodeBuild project created successfully
- [ ] IAM role has correct permissions
- [ ] Secrets Manager secret accessible
- [ ] Runner downloads and configures correctly
- [ ] Runner registers to GitHub
- [ ] GitHub workflow can use runner
- [ ] Runner executes job successfully
- [ ] Logs available in CloudWatch
- [ ] Cleanup works correctly

## 12. Future Enhancements

1. **Auto-scaling**: Multiple CodeBuild projects untuk handle concurrent jobs
2. **Scheduled runners**: Keep runner alive for certain time periods
3. **Custom images**: Pre-built images dengan dependencies untuk faster startup
4. **VPC integration**: Isolate runners dalam VPC
5. **Cost tracking**: CloudWatch dashboard untuk cost monitoring
6. **Multi-region**: Runners di multiple regions untuk latency optimization

## 13. References

- [CodeBuild Meets GitHub Actions: A Serverless CI Workflow with Lambda](https://dev.to/aws-builders/streamline-your-development-workflow-with-codebuild-hosted-github-actions-runner-307k) - Tutorial utama yang menjadi referensi
- [GitHub Actions Self-Hosted Runners](https://docs.github.com/en/actions/hosting-your-own-runners)
- [AWS CodeBuild Documentation](https://docs.aws.amazon.com/codebuild/)
- [AWS CodeBuild Lambda Runner Environment](https://docs.aws.amazon.com/codebuild/latest/userguide/build-env-ref-lambda.html)
- [AWS CodeConnections Documentation](https://docs.aws.amazon.com/codeconnections/)
- [CodeBuild with CodeConnections](https://docs.aws.amazon.com/codebuild/latest/userguide/access-tokens.html)
- [GitHub REST API - Actions](https://docs.github.com/en/rest/actions)
- [AWS CDK CodeBuild Constructs](https://docs.aws.amazon.com/cdk/api/v2/docs/aws-cdk-lib.aws_codebuild-readme.html)

## 14. Implementation Checklist

### Phase 0: Secrets Stack (Manual Deploy)
- [ ] Create secrets stack (`github-runner-secrets-stack.ts`)
- [ ] Implement Secrets Manager secret resource
- [ ] Deploy secrets stack: `cdk deploy GitHubRunnerSecretsStack --profile debuglife`
- [ ] Update secret value dengan GitHub PAT/GitHub App token (via Console/CLI)
- [ ] Verify secret exists dan accessible

### Phase 1: Infrastructure Setup
- [ ] Create CDK project structure
- [ ] Verify CodeConnections connection ARN accessible
- [ ] Create IAM roles and policies (include CodeConnections permissions)
- [ ] Reference existing secret di main stack (tidak membuat baru)
- [ ] Configure CodeBuild source dengan CodeConnections
- [ ] Create CodeBuild project
- [ ] Create CloudWatch log groups

### Phase 2: Buildspec Implementation
- [ ] Create buildspec file
- [ ] Implement runner download logic
- [ ] Implement token generation via GitHub API
- [ ] Implement runner configuration
- [ ] Implement runner registration
- [ ] Implement runner execution
- [ ] Implement cleanup logic

### Phase 3: Configuration
- [ ] Create configuration interface
- [ ] Create dev environment config
- [ ] Add environment variables to CodeBuild

### Phase 4: Testing
- [ ] Verify secret accessible dari CodeBuild service role
- [ ] Deploy main stack to dev environment
- [ ] Test runner registration
- [ ] Test GitHub workflow execution
- [ ] Verify logs and monitoring

### Phase 5: Documentation
- [ ] Update README with setup instructions
- [ ] Document GitHub PAT creation
- [ ] Document usage examples
- [ ] Document troubleshooting guide

---

## 15. Alternative Specification: EC2-Based Runner Project

### 15.1 Overview

Specification alternatif untuk CodeBuild Runner Project menggunakan **EC2 compute** dengan **Managed Image** environment. Pendekatan ini berbeda dari Lambda-based runner di section sebelumnya dan menggunakan fitur native CodeBuild untuk GitHub Actions runners.

**Pendekatan:**
- Menggunakan CodeBuild **Runner Project** (project type khusus untuk GitHub Actions runners)
- Compute: **EC2** (bukan Lambda)
- Environment: **Managed Image** (standard CodeBuild images)
- Runner provider: **GitHub**
- Credentials: **CodeConnections** (connection yang sudah ada)
- Runner location: **Repository** (repository-level runner)

### 15.2 Requirements

1. **CodeBuild Project**
   - Project Type: **Runner project**
   - Runner provider: **GitHub**
   - Credentials: **CodeConnections** (menggunakan connection ARN yang sudah ada)
   - Runner location: **Repository** (bukan organization-level)

2. **Environment Configuration**
   - Environment: **Managed image**
   - Compute: **EC2**
   - Image: Standard CodeBuild managed images (Ubuntu, Amazon Linux, dll)
   - Compute type: EC2-based (BUILD_GENERAL1_SMALL, BUILD_GENERAL1_MEDIUM, dll)

3. **Source Configuration**
   - Source: GitHub via CodeConnections
   - Connection ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
   - Repository: Configurable
   - Branch: `main` (default)

### 15.3 Architecture

```
GitHub Repository
    │
    ├── GitHub Actions Workflow
    │       │
    │       └──> Triggers job with runner label
    │
AWS CodeConnections
    │
    └──> Connection ARN (pre-configured)
            │
            │
AWS CodeBuild Runner Project
    │
    ├── Project Type: Runner Project
    │
    ├── Source Configuration
    │   └──> CodeConnections (untuk GitHub access)
    │
    ├── Build Environment
    │   ├── Environment: Managed Image
    │   ├── Operating System: Ubuntu/Amazon Linux
    │   ├── Compute: EC2
    │   ├── Compute Type: BUILD_GENERAL1_SMALL/MEDIUM/LARGE
    │   └── Image: Standard CodeBuild managed images
    │
    ├── Runner Configuration
    │   ├── Runner Provider: GitHub
    │   ├── Runner Location: Repository
    │   ├── Credentials: CodeConnections
    │   └── Labels: Configurable
    │
    └── IAM Role
        ├── CodeConnections access
        ├── EC2 permissions (untuk CodeBuild compute)
        ├── CloudWatch Logs access
        └── VPC access (jika diperlukan)
```

### 15.4 CodeBuild Project Configuration

**Project Type:**
- **Runner Project**: CodeBuild project type khusus untuk GitHub Actions runners
- Native integration dengan GitHub Actions
- Automatic runner registration dan management

**Source Configuration:**
- Source Type: `GITHUB` via CodeConnections
- Connection ARN: `arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf`
- Repository: Configurable via environment variables
- Branch: `main` (default, configurable)

**Build Environment:**
- **Environment Type**: Managed Image (bukan Lambda)
- **Operating System**: 
  - Ubuntu (STANDARD_7_0, STANDARD_6_0, dll)
  - Amazon Linux 2
  - Windows (jika diperlukan)
- **Compute Type**: EC2-based
  - `BUILD_GENERAL1_SMALL` (3 GB memory, 2 vCPUs)
  - `BUILD_GENERAL1_MEDIUM` (7 GB memory, 4 vCPUs)
  - `BUILD_GENERAL1_LARGE` (15 GB memory, 8 vCPUs)
  - `BUILD_GENERAL1_2XLARGE` (145 GB memory, 72 vCPUs)
- **Image**: Standard CodeBuild managed images
- **Privileged Mode**: Available (optional, untuk Docker builds)
- **Timeout**: Configurable (tidak ada 15-minute limit seperti Lambda)

**Runner Configuration:**
- **Runner Provider**: GitHub
- **Runner Location**: Repository (bukan organization-level)
- **Credentials**: CodeConnections (connection ARN)
- **Labels**: Configurable (default: "codebuild-runner", "ec2", "linux")
- **Runner Name**: Auto-generated atau configurable

**Environment Variables:**
- `GITHUB_OWNER`: Repository owner
- `GITHUB_REPO`: Repository name
- `RUNNER_LABELS`: Labels untuk runner (comma-separated)
- `RUNNER_NAME`: Optional, custom runner name

### 15.5 IAM Permissions

**CodeBuild Service Role:**
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "codeconnections:UseConnection"
      ],
      "Resource": "arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf"
    },
    {
      "Effect": "Allow",
      "Action": [
        "ec2:CreateNetworkInterface",
        "ec2:DescribeNetworkInterfaces",
        "ec2:DeleteNetworkInterface",
        "ec2:DescribeSubnets",
        "ec2:DescribeSecurityGroups"
      ],
      "Resource": "*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:log-group:/aws/codebuild/*"
    }
  ]
}
```

**Note:** EC2 permissions diperlukan untuk CodeBuild EC2 compute instances.

### 15.6 CDK Implementation

**Stack Structure:**
```
lib/
├── stacks/
│   └── github-runner-ec2-stack.ts      # EC2-based runner stack
├── resources/
│   ├── codebuild-runner-project.ts     # CodeBuild Runner Project
│   └── iam-roles.ts                    # IAM dengan EC2 permissions
└── config/
    └── index.ts                         # Configuration
```

**CodeBuild Runner Project:**
- Menggunakan `codebuild.Project` dengan konfigurasi runner project
- Source: CodeConnections
- Environment: EC2 dengan managed image
- Runner configuration: GitHub, repository-level

### 15.7 Configuration Example

```typescript
export interface GitHubRunnerEC2Config {
  github: {
    owner: string;
    repo: string; // Required untuk repository-level runner
  };
  codeconnections: {
    connectionArn: string;
    region: string;
  };
  codebuild: {
    projectName: string;
    computeType: codebuild.ComputeType; // BUILD_GENERAL1_SMALL, dll
    buildImage: codebuild.LinuxBuildImage; // STANDARD_7_0, dll
    timeout?: Duration; // No 15-minute limit
    privileged?: boolean; // Available untuk EC2
  };
  runner: {
    labels: string[];
    name?: string; // Optional
  };
}

export const devEC2Config: GitHubRunnerEC2Config = {
  github: {
    owner: "your-org",
    repo: "your-repo",
  },
  codeconnections: {
    connectionArn: "arn:aws:codeconnections:ap-southeast-1:934596540722:connection/ccdf9267-7410-4e6b-a371-bc0fcc7e9fbf",
    region: "ap-southeast-1",
  },
  codebuild: {
    projectName: "github-runner-ec2-dev",
    computeType: codebuild.ComputeType.BUILD_GENERAL1_MEDIUM,
    buildImage: codebuild.LinuxBuildImage.STANDARD_7_0,
    timeout: Duration.hours(1), // No Lambda limit
    privileged: false, // Set true jika perlu Docker
  },
  runner: {
    labels: ["codebuild-runner", "ec2", "linux"],
  },
};
```

### 15.8 Advantages vs Lambda Runner

**EC2-Based Runner Advantages:**
- ✅ **No 15-minute timeout limit** - bisa run long-running jobs
- ✅ **More compute resources** - pilihan compute type yang lebih besar
- ✅ **Privileged mode available** - untuk Docker builds
- ✅ **Better for complex builds** - lebih banyak memory dan CPU
- ✅ **Native runner project type** - built-in support untuk GitHub Actions runners
- ✅ **Caching support** - bisa cache dependencies antara builds

**Lambda Runner Advantages:**
- ✅ **Faster startup** - Lambda cold start lebih cepat
- ✅ **Cost-effective** - pay-per-execution, no idle costs
- ✅ **Serverless** - no infrastructure management
- ✅ **Auto-scaling** - unlimited concurrent executions

### 15.9 Usage

**Deploy Stack:**
```bash
export AWS_PROFILE=debuglife
npm install
npm run build
cdk deploy GitHubRunnerEC2Stack --profile debuglife
```

**GitHub Workflow:**
```yaml
name: CI with CodeBuild EC2 Runner

on:
  push:
    branches: [ main ]
  workflow_dispatch:

jobs:
  build:
    runs-on: codebuild-runner  # Label dari runner
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm test
      - name: Build
        run: npm run build
```

### 15.10 Implementation Checklist

- [ ] Create CDK stack untuk EC2-based runner project
- [ ] Configure CodeBuild Runner Project type
- [ ] Setup source dengan CodeConnections
- [ ] Configure EC2 compute environment
- [ ] Setup IAM role dengan EC2 permissions
- [ ] Configure runner untuk repository-level
- [ ] Test runner registration
- [ ] Test GitHub workflow execution
- [ ] Verify logs dan monitoring

