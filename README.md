# AWS S3 MFA Delete — Protecting CloudTrail Audit Logs

## Project overview

This project documents a security control implemented as part of SOC 2 readiness and Vanta remediation. The objective was to protect CloudTrail audit logs stored in Amazon S3 against unauthorized permanent deletion.

## Security objective

S3 MFA Delete requires MFA to permanently delete object versions or change the bucket versioning state. It complements versioning and other retention controls, but does not prevent ordinary delete markers from being created.

## Technologies

- Amazon S3 and CloudTrail
- AWS IAM and MFA
- AWS CLI
- Vanta and SOC 2 security controls

## Implementation

The bucket-owning account's root user is required to enable MFA Delete. Because root access keys carry significant risk, this procedure used a dedicated temporary-use CLI profile and immediate credential cleanup. All identifiers below are placeholders. Perform only with authorization and an approved change plan.

### 1. Configure a dedicated CLI profile

```bash
aws configure --profile root-mfa-temp
aws sts get-caller-identity --profile root-mfa-temp
```

Confirm the expected account and root identity before proceeding. Never publish credentials or MFA codes.

### 2. Enable versioning and MFA Delete

```bash
aws s3api put-bucket-versioning \
  --profile root-mfa-temp \
  --bucket YOUR_LOGGING_BUCKET \
  --versioning-configuration Status=Enabled,MFADelete=Enabled \
  --mfa "MFA_DEVICE_ARN CURRENT_CODE"
```

Replace placeholders locally. Avoid retaining MFA codes in shell history. Check bucket compatibility and lifecycle requirements before applying changes.

### 3. Verify the configuration

```bash
aws s3api get-bucket-versioning \
  --profile root-mfa-temp \
  --bucket YOUR_LOGGING_BUCKET \
  --output json
```

Expected output:

```json
{
  "Status": "Enabled",
  "MFADelete": "Enabled"
}
```

### 4. Remove root credentials

Immediately delete the root access key in AWS, remove the dedicated profile entries from the local AWS credentials and config files, and securely remove any downloaded copies. Preserve unrelated profiles. Root access keys should not be retained for routine administration.

## Outcome

- MFA Delete enabled and verified.
- Vanta test for MFA Delete on logging buckets passed.
- Temporary-use root access key removed after verification.

## Key takeaway

Security remediation is not only about enabling a control. It also requires managing the risks introduced during implementation. Protecting audit evidence and minimizing root credential exposure were both essential to this project.

## References

- [AWS S3 MFA Delete documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/MultiFactorAuthenticationDelete.html)
- [AWS root user best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/root-user-best-practices.html)


