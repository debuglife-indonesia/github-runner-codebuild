# Specification Documentation

Folder ini berisi specification documentation untuk implementasi GitHub Runner dengan AWS CodeBuild.

## Files

1. **github-runner-codebuild-integration.md** - Main specification document
   - Overview dan architecture
   - Requirements dan implementation details
   - Configuration dan security considerations
   - Usage dan testing strategy

2. **buildspec-example.yml** - Example buildspec file
   - Reference implementation untuk CodeBuild buildspec
   - Menunjukkan flow lengkap dari setup hingga cleanup

## Quick Reference

### Key Components

1. **CodeBuild Project**
   - Build environment: Ubuntu 22.04
   - Compute: Small (3 GB, 2 vCPUs)
   - Privileged mode: Enabled

2. **Secrets Manager**
   - Secret name: `github-runner/pat`
   - Contains: GitHub Personal Access Token

3. **IAM Role**
   - Permissions untuk Secrets Manager
   - Permissions untuk CloudWatch Logs

### Prerequisites

1. GitHub Personal Access Token dengan scopes:
   - `repo` (untuk repository-level runner)
   - `admin:org` (untuk organization-level runner)

2. AWS Profile: `debuglife`

3. AWS Secrets Manager secret sudah dibuat dengan GitHub PAT

### Implementation Order

1. Baca `github-runner-codebuild-integration.md` untuk memahami architecture
2. Review `buildspec-example.yml` untuk memahami runner setup flow
3. Implement CDK stack sesuai specification
4. Deploy dan test

## Notes

- Specification ini menggunakan CDK best practices
- Semua resources mengikuti naming conventions
- Security considerations sudah dipertimbangkan
- Cost optimization sudah dipertimbangkan


