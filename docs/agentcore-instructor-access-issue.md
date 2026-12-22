# Access Denied: Amazon Bedrock AgentCore Permissions Missing for `instructor-01`

**Account ID:** `962804699607`
**Affected IAM User:** `arn:aws:iam::962804699607:user/instructor-01`
**Regions Tested:** `us-east-1` (N. Virginia) and `us-west-2` (Oregon)
**Service:** Amazon Bedrock AgentCore

## Summary

The `instructor-01` IAM user is blocked from viewing or creating Amazon Bedrock AgentCore resources (runtimes, harnesses, observability insights, browser tools/profiles, outbound auth token vault, payment managers, memory resources, batch evaluations, policy engines, gateways, capacity providers, and optimizations/continuous evaluations) in both `us-east-1` and `us-west-2`. Because the failures occur across regions, this is an IAM identity-based policy issue rather than a region mismatch.

Three separate IAM service namespaces are missing:
- **`bedrock-agentcore:*`** — covers `ListAgentRuntimes`, `ListHarnesses`, `CreateHarness`, `ListAgentInsights`, `CreateBrowserProfile`, `GetTokenVault`, `CreatePaymentManager`, `CreateMemory`, `ListBatchEvaluations`, `ListPolicyEngines`, `CreateGateway`, and `ListOnlineEvaluationConfigs`.
- **`s3files:ListFileSystems`** — separate from `s3:*`, triggered on the **Browser → Create browser tool** page.
- **`license-manager:ListLicenseConfigurations`** — separate from `bedrock-agentcore:*`, triggered on the **Capacity providers → Create capacity provider** page.

## Observed Errors

Opening pages under **Amazon Bedrock AgentCore** in the AWS Console returns the following access-denied errors:

1. **Agents — Banner error (`ListAgentRuntimes` — `us-west-2` and `us-east-1`):**
   ```text
   Access denied to bedrock-agentcore:ListAgentRuntimes
   You don't have permission to bedrock-agentcore:ListAgentRuntimes. To request permission, contact your AWS administrator.
   ```

2. **Agents — Inline error (`ListHarnesses`):**
   - In `us-west-2`:
     ```text
     User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListHarnesses on resource: arn:aws:bedrock-agentcore:us-west-2:962804699607:harness/* because no identity-based policy allows the bedrock-agentcore:ListHarnesses action
     ```
   - In `us-east-1`:
     ```text
     User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListHarnesses on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:harness/* because no identity-based policy allows the bedrock-agentcore:ListHarnesses action
     ```

3. **Playground — Quick-create error (`CreateHarness` — `us-east-1`):**
   ```text
   Failed to quick create Harness: User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:CreateHarness on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:harness/* because no identity-based policy allows the bedrock-agentcore:CreateHarness action
   ```

4. **Observability — Banner error (`ListAgentInsights` — `us-east-1`):**
   ```text
   User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListAgentInsights on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:* because no identity-based policy allows the bedrock-agentcore:ListAgentInsights action
   ```

5. **Browser — Create profile error (`CreateBrowserProfile` — `us-east-1`):**
   ```text
   Unable to successfully create browser profile: User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:CreateBrowserProfile on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:browser-profile/* because no identity-based policy allows the bedrock-agentcore:CreateBrowserProfile action.
   ```

6. **Browser → Create browser tool — Banner error (`s3files:ListFileSystems` — `us-east-1`):**
   ```text
   Unable to list S3 file systems: User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: s3files:ListFileSystems on the specified resource.
   ```

7. **Outbound Auth — Banner error (`GetTokenVault` — `us-east-1`):**
   ```text
   Failed to get token vault encryption: User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:GetTokenVault on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:/identities/get-token-vault because no identity-based policy allows the bedrock-agentcore:GetTokenVault action
   ```

8. **Payments → Create Payment Manager — Banner error (`CreatePaymentManager` — `us-east-1`):**
   ```text
   User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:CreatePaymentManager on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:payment-manager/* because no identity-based policy allows the bedrock-agentcore:CreatePaymentManager action
   ```

9. **Memory → Create memory — Banner error (`CreateMemory` — `us-east-1`):**
   ```text
   Failed to create memory resource
   User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:CreateMemory on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:memory/memory_fi2j0-* because no identity-based policy allows the bedrock-agentcore:CreateMemory action
   ```

10. **Evaluations — Banner error (`ListBatchEvaluations` — `us-east-1`):**
    ```text
    Failed to load batch evaluations
    User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListBatchEvaluations on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:batch-evaluate/* because no identity-based policy allows the bedrock-agentcore:ListBatchEvaluations action
    ```

11. **Policy — Banner error (`ListPolicyEngines` — `us-east-1`):**
    ```text
    Failed to load policy engines.
    User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListPolicyEngines on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:policy-engine/* because no identity-based policy allows the bedrock-agentcore:ListPolicyEngines action
    ```

12. **Gateways / Policy — Banner error (`CreateGateway` — `us-east-1`):**
    ```text
    User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:CreateGateway on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:gateway/* because no identity-based policy allows the bedrock-agentcore:CreateGateway action
    ```

13. **Capacity providers → Create capacity provider — Banner error (`license-manager:ListLicenseConfigurations` — `us-east-1`):**
    ```text
    Unable to list license configurations: User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: license-manager:ListLicenseConfigurations on resource: arn:aws:license-manager:us-east-1:962804699607:license-configuration:* because no identity-based policy allows the license-manager:ListLicenseConfigurations action.
    ```

14. **Optimizations — Banner error (`ListOnlineEvaluationConfigs` — `us-east-1`):**
    ```text
    Failed to update continuous evaluation
    Couldn't load continuous evaluations. User: arn:aws:iam::962804699607:user/instructor-01 is not authorized to perform: bedrock-agentcore:ListOnlineEvaluationConfigs on resource: arn:aws:bedrock-agentcore:us-east-1:962804699607:online-evaluation-config/* because no identity-based policy allows the bedrock-agentcore:ListOnlineEvaluationConfigs action
    ```

## Root Cause

No identity-based policy attached to `instructor-01` allows actions in the `bedrock-agentcore:`, `s3files:`, or `license-manager:` service namespaces.

- Amazon Bedrock AgentCore uses the **`bedrock-agentcore:`** namespace, which is separate from `bedrock:`.
- AWS's `AmazonBedrockFullAccess` managed policy does **not** grant `bedrock-agentcore:*` actions.
- The **Create browser tool** console page also queries **`s3files:ListFileSystems`**, which is a separate namespace from `s3:*` (so `AmazonS3FullAccess` / `s3:*` alone does not grant it).
- The **Create capacity provider** console page also queries **`license-manager:ListLicenseConfigurations`**, which is a separate namespace from `bedrock-agentcore:*`.
- `instructor-01` does not have `iam:PutUserPolicy` on itself, so an IAM administrator must attach the policy.
- The `bedrock-agentcore:` failure is the same root cause previously reported in `permission-request-agentcore.md` (which blocked `bedrock-agentcore:CreateAgentRuntime`).

> **Note:** The repository's provisioning scripts (`provision-instructor.py` and `provision-students.py`) do **not** create or modify `instructor-01`. They already include `bedrock-agentcore:*` on `Resource: "*"` for the execution roles and student sandbox users they create.

## Additional Broad Permissions Required for the 2-Day Java Course Labs

Based on the course outline (`v8-outline-Building-Production-Ready-Agents-with-Amazon-Bedrock-AgentCore.md`), both the instructor account and student sandboxes need broader permissions than just `bedrock-agentcore:*` so learners can complete Labs 1.1–7.1 without permission errors:

| Lab | Course Activity | IAM Namespace(s) | Why It Is Needed |
|-----|-----------------|------------------|------------------|
| **Lab 1.1** | Run starter agent locally against Bedrock models | `bedrock:*`, `bedrock-mantle:*` | Foundation model invocation and newer Bedrock model endpoints |
| **Lab 2.1** | Build ARM64 Java 21 image remotely & deploy to AgentCore Runtime (`BedrockAgentCoreControlClient` / `BedrockAgentCoreClient`) | `bedrock-agentcore:*`, `ecr:*`, `codebuild:*`, `s3:*`, `iam:PassRole` | Remote container build (CodeBuild), image push/pull (ECR), source artifacts (S3), and Runtime execution role assumption |
| **Lab 3.1** | Connect agent to live scheduling service via AgentCore Gateway | `bedrock-agentcore:*`, `lambda:*` | Gateway management/invocation and backing Lambda tool targets |
| **Lab 4.1** | Lock down agent identity & least-privilege permissions; inspect and replace policy | `iam:*` (scoped to `LabAgent-*`), `kms:*`, `secretsmanager:*`, `cognito-idp:*` | Updating/replacing execution role policies, Token Vault encryption/credentials, and OAuth 2.0/JWT authorizers |
| **Lab 5.1** | Short-term Memory per staff member (`spring-ai-agentcore` Memory module) | `bedrock-agentcore:*` | Creating and reading/writing Memory resources and events |
| **Lab 6.1** | Trace, debug, CloudWatch Transaction Search, and instructor-run Evaluations | `logs:*`, `cloudwatch:*`, `xray:*`, `application-signals:*`, `bedrock-agentcore:*` | Reading agent traces/spans (`aws/spans`), logs, metrics, insights, and running batch/online evaluations |
| **Lab 7.1** | Fix top gaps, redeploy, and rerun regression/evaluation pack | All of the above | Redeploying updated container images, policies, and running evaluations |
| **Console UI** | AgentCore Browser tool & Capacity Provider pages | `s3files:*`, `license-manager:ListLicenseConfigurations` | Prevents console banner errors on **Create browser tool** and **Create capacity provider** |

> **AWS Service-Linked Roles (SLRs):** Creating AgentCore resources for the first time in an account requires `iam:CreateServiceLinkedRole` for the AgentCore service principals (already listed in `access.json` under `AgentCoreServiceLinkedRoles`).

> **Note on `iam:PassRole` and `LabAgent-*`:** For student sandboxes, scope `iam:*` role/policy edits to `arn:aws:iam::*:role/LabAgent-*` and `arn:aws:iam::*:policy/LabAgent-*` so teams can complete Lab 4.1 safely without modifying other teams' roles.

## Resolution

Attach a broad policy covering `bedrock:*`, `bedrock-agentcore:*`, and the supporting lab services above to `instructor-01` (and mirror the same service permissions on student sandbox roles/users, keeping IAM edits scoped to each team's `LabAgent-*` prefix). Using `Resource: "*"` for the service statements ensures coverage across both `us-east-1` and `us-west-2`.

### Option 1: AWS CLI (recommended)

For the **quick fix** covering only the `bedrock-agentcore:*` and `bedrock:*` errors using the tracked file `env/agentcore-inline-policy.json`:

```bash
aws iam put-user-policy \
  --user-name instructor-01 \
  --policy-name AgentCoreInstructorPolicy \
  --policy-document file://env/agentcore-inline-policy.json
```

To apply the **full broad policy** covering all course labs (Labs 1.1–7.1) and all 14 console errors, save the JSON from Option 2 to a file (e.g. `agentcore-broad-policy.json`) and run:

```bash
aws iam put-user-policy \
  --user-name instructor-01 \
  --policy-name AgentCoreInstructorPolicy \
  --policy-document file://agentcore-broad-policy.json
```

### Option 2: AWS IAM Console

1. Open **IAM → Users → `instructor-01`**.
2. Under **Permissions policies**, click **Add permissions → Create inline policy**.
3. Switch to the **JSON** tab and paste the following broad policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "BedrockAndAgentCoreFullAccess",
      "Effect": "Allow",
      "Action": [
        "bedrock:*",
        "bedrock-agentcore:*",
        "bedrock-mantle:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "StorageAndConsoleSupport",
      "Effect": "Allow",
      "Action": [
        "s3:*",
        "s3files:*",
        "license-manager:ListLicenseConfigurations"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ContainerBuildAndDeployForLabs",
      "Effect": "Allow",
      "Action": [
        "ecr:*",
        "codebuild:*",
        "lambda:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "ObservabilityAndTraces",
      "Effect": "Allow",
      "Action": [
        "logs:*",
        "cloudwatch:*",
        "xray:*",
        "application-signals:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "IdentitySecretsAndAuth",
      "Effect": "Allow",
      "Action": [
        "kms:*",
        "secretsmanager:*",
        "cognito-idp:*"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AssumeAndManageLabRoles",
      "Effect": "Allow",
      "Action": [
        "sts:AssumeRole",
        "iam:CreateRole",
        "iam:DeleteRole",
        "iam:GetRole",
        "iam:UpdateAssumeRolePolicy",
        "iam:PutRolePolicy",
        "iam:DeleteRolePolicy",
        "iam:GetRolePolicy",
        "iam:AttachRolePolicy",
        "iam:DetachRolePolicy",
        "iam:TagRole",
        "iam:UntagRole",
        "iam:ListRolePolicies",
        "iam:ListAttachedRolePolicies",
        "iam:CreatePolicy",
        "iam:DeletePolicy",
        "iam:CreatePolicyVersion",
        "iam:DeletePolicyVersion",
        "iam:GetPolicy",
        "iam:GetPolicyVersion"
      ],
      "Resource": [
        "arn:aws:iam::*:role/LabAgent-*",
        "arn:aws:iam::*:policy/LabAgent-*"
      ]
    },
    {
      "Sid": "PassRoleToAgentCoreAndBuildServices",
      "Effect": "Allow",
      "Action": "iam:PassRole",
      "Resource": "arn:aws:iam::*:role/LabAgent-*",
      "Condition": {
        "StringEquals": {
          "iam:PassedToService": [
            "bedrock-agentcore.amazonaws.com",
            "bedrock.amazonaws.com",
            "codebuild.amazonaws.com",
            "lambda.amazonaws.com"
          ]
        }
      }
    },
    {
      "Sid": "AgentCoreServiceLinkedRoles",
      "Effect": "Allow",
      "Action": "iam:CreateServiceLinkedRole",
      "Resource": [
        "arn:aws:iam::*:role/aws-service-role/network.bedrock-agentcore.amazonaws.com/AWSServiceRoleForBedrockAgentCoreNetwork",
        "arn:aws:iam::*:role/aws-service-role/runtime-identity.bedrock-agentcore.amazonaws.com/AWSServiceRoleForBedrockAgentCoreRuntimeIdentity",
        "arn:aws:iam::*:role/aws-service-role/bedrock-agentcore.amazonaws.com/AWSServiceRoleForBedrockAgentCoreGatewayNetwork",
        "arn:aws:iam::*:role/aws-service-role/identity-network.bedrock-agentcore.amazonaws.com/AWSServiceRoleForBedrockAgentCoreIdentity",
        "arn:aws:iam::*:role/aws-service-role/runtime-instances.bedrock-agentcore.amazonaws.com/AWSServiceRoleForBedrockAgentCoreRuntimeInstances"
      ],
      "Condition": {
        "StringEquals": {
          "iam:AWSServiceName": [
            "network.bedrock-agentcore.amazonaws.com",
            "runtime-identity.bedrock-agentcore.amazonaws.com",
            "bedrock-agentcore.amazonaws.com",
            "identity-network.bedrock-agentcore.amazonaws.com",
            "runtime-instances.bedrock-agentcore.amazonaws.com"
          ]
        }
      }
    }
  ]
}
```

4. Name the policy `AgentCoreInstructorPolicy` and click **Create policy**.

> **Note on `env/agentcore-inline-policy.json`:** The tracked file in this repo currently grants only `["bedrock:*", "bedrock-agentcore:*"]` (covering errors 1–5, 7–12, and 14). The broader policy above also clears errors 6 (`s3files:*`) and 13 (`license-manager:ListLicenseConfigurations`) and prevents missing-permission blockers during Labs 1.1–7.1 (ECR, CodeBuild, Lambda, CloudWatch/X-Ray, KMS, Secrets Manager, Cognito, and scoped IAM).

> **Note on Student Sandboxes:** Apply the same broad service statements to student sandboxes (or use `LabAgent-TeamXX-*` prefixes on the IAM role/policy ARNs). Keep `bedrock-agentcore:*` broad for the 2-day workshop, while noting that Lab 4.1 explicitly asks learners to replace the broad execution role policy on *their* agent with a scoped least-privilege policy.

### Quick Check for Existing Policies

If you manage `instructor-01` via a group or custom policy template (such as `access.json` in this repo), confirm that:

- The policy is actually attached to `instructor-01` (or to a group `instructor-01` belongs to).
- The `AgentCoreFullAccess` statement (`"Action": "bedrock-agentcore:*"`, `"Resource": "*"`) is present.
- No explicit `Deny` (inline, group, managed policy, permissions boundary, or SCP) blocks `bedrock-agentcore:*`.

## Verification

After the policy is attached:

1. **AWS Console:**
   - Refresh **Amazon Bedrock AgentCore → Agents** in `us-east-1` and `us-west-2`. Both the `ListAgentRuntimes` banner and the `ListHarnesses` message should be gone.
   - Open **Amazon Bedrock AgentCore → Playground** and click **Create new Harness** to confirm `CreateHarness` succeeds without an access-denied error.
   - Open **Amazon Bedrock AgentCore → Observability** and confirm the `ListAgentInsights` banner is gone.
   - Open **Amazon Bedrock AgentCore → Browser** and confirm **Create profile** (`CreateBrowserProfile`) succeeds and **Create browser tool** no longer shows the `s3files:ListFileSystems` banner.
   - Open **Amazon Bedrock AgentCore → Outbound Auth**, **Payments → Create Payment Manager**, **Memory → Create memory**, **Evaluations**, **Policy**, **Gateways**, **Capacity providers → Create capacity provider**, and **Optimizations** to confirm `GetTokenVault`, `CreatePaymentManager`, `CreateMemory`, `ListBatchEvaluations`, `ListPolicyEngines`, `CreateGateway`, `license-manager:ListLicenseConfigurations`, and `ListOnlineEvaluationConfigs` are no longer denied.
2. **AWS CLI (optional):** Confirm with `instructor-01` credentials:
   ```bash
   aws bedrock-agentcore-control list-agent-runtimes --region us-east-1
   aws bedrock-agentcore-control list-agent-runtimes --region us-west-2
   ```
   Both commands should return HTTP 200 (an empty list is expected if no runtimes exist yet) rather than `AccessDeniedException`.
3. **IAM Self-Check (optional):** Verify the attached policy is visible:
   ```bash
   aws iam list-user-policies --user-name instructor-01
   aws iam get-user-policy --user-name instructor-01 --policy-name AgentCoreInstructorPolicy
   ```
