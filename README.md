# TEST-APP

Application source and delivery workflows for the Online Boutique microservices.

## Delivery flow

~~~mermaid
flowchart LR
    A["Pull request or main push"] --> B["CI"]
    B --> C["Language tests"]
    B --> D["12 container builds"]
    B --> E["CodeQL and dependency review"]
    C --> F["CI success"]
    D --> F
    E --> F

    G["Version tag vX.Y.Z"] --> H["Release reruns CI"]
    H --> I["GitHub OIDC to AWS"]
    I --> J["Versioned images in ECR"]
    J --> K["Production environment approval"]
    K --> L["Update existing EKS deployments"]
    L --> M{"Rollouts healthy?"}
    M -->|yes| N["Release complete"]
    M -->|no| O["Restore previous images"]
~~~

The application repository builds artifacts and deploys them. Terraform,
Kubernetes manifests, EKS provisioning, ECR repository creation, and AWS IAM
configuration remain in the infrastructure repository.

## Workflows

### CI

File: [`.github/workflows/ci.yml`](.github/workflows/ci.yml)

CI runs for pull requests, pushes to `main`, manual dispatches, and as a
reusable workflow before releases.

It performs:

- Go unit tests for checkout, frontend, product catalog, and shipping.
- Java/Gradle validation for the ad service.
- .NET tests for the cart service.
- locked dependency installation and JavaScript syntax checks for currency
  and payment.
- Python compilation checks for email, load generator, recommendation, and
  shopping assistant.
- independent BuildKit builds for all 12 service images.
- dependency-change review on pull requests, failing on high-severity
  vulnerabilities or disallowed GPL-3.0/AGPL-3.0 licenses.
- CodeQL analysis for C#, Go, Java, JavaScript, and Python.

The final `CI success` job is the single status check to require in the
`main` branch protection rule.

### Release

File: [`.github/workflows/release.yml`](.github/workflows/release.yml)

A tag such as `v1.2.3` starts a release:

~~~bash
git tag v1.2.3
git push origin v1.2.3
~~~

The workflow reruns CI, assumes an AWS role through GitHub OIDC, and pushes
each image to its own ECR repository with two immutable tags:

- the release tag, such as `v1.2.3`;
- the source tag, such as `sha-<full-git-commit>`.

BuildKit also publishes an SBOM and a maximum-mode provenance attestation.
The workflow never creates ECR repositories; missing repositories fail with a
clear message because repository lifecycle belongs to infrastructure code.

### Deployment

File: [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml)

Deployment can be called automatically by `release.yml` or manually with an
existing image tag. It:

1. receives short-lived AWS credentials through OIDC;
2. verifies every requested image exists in ECR;
3. verifies the role can patch deployments in the configured namespace;
4. records every currently deployed image;
5. updates the existing EKS deployments;
6. waits for every Kubernetes rollout;
7. restores the exact previous images if an update or rollout fails.

The default application deploys 11 images. `shoppingassistantservice` is built
and released, but not deployed by default because it is an optional GCP
extension requiring AlloyDB, Vertex AI, Secret Manager, and Google
credentials.

## GitHub configuration

Create these repository or organization Actions variables under
`Settings -> Secrets and variables -> Actions -> Variables`:

| Variable | Example | Purpose |
| --- | --- | --- |
| `AWS_REGION` | `eu-west-1` | Region containing ECR and EKS |
| `AWS_RELEASE_ROLE_ARN` | `arn:aws:iam::123456789012:role/test-app-release` | Role allowed to push to ECR |
| `AWS_DEPLOY_ROLE_ARN` | `arn:aws:iam::123456789012:role/test-app-deploy` | Role mapped to the EKS cluster |
| `ECR_REPOSITORY_PREFIX` | `test-app/` | Optional prefix before each service name |
| `EKS_CLUSTER_NAME` | `terraform-eks-learning` | Existing EKS cluster |
| `EKS_NAMESPACE` | `online-boutique` | Existing Kubernetes namespace; defaults to `default` |

No AWS access-key secrets are required.

Create a GitHub environment named `production`. Add required reviewers to
make the release-to-production transition an approval gate. Environment-level
variables can override repository variables for production.

## AWS prerequisites

### GitHub OIDC provider

Configure the AWS IAM OIDC provider:

- provider URL: `https://token.actions.githubusercontent.com`
- audience: `sts.amazonaws.com`

Use two least-privilege roles rather than one broad CI/CD role.

The release role trust policy should accept release tags and, if manual
releases are needed, the `main` branch:

~~~json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::123456789012:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com"
        },
        "StringLike": {
          "token.actions.githubusercontent.com:sub": [
            "repo:DevSecOps-inpt/TEST-APP:ref:refs/tags/v*",
            "repo:DevSecOps-inpt/TEST-APP:ref:refs/heads/main"
          ]
        }
      }
    }
  ]
}
~~~

The deployment role is protected by the GitHub `production` environment, so
its subject is:

~~~text
repo:DevSecOps-inpt/TEST-APP:environment:production
~~~

The release role needs `ecr:GetAuthorizationToken` plus ECR layer-upload and
`PutImage` permissions limited to this application's repositories. The
deployment role needs `eks:DescribeCluster`; an EKS access entry and
Kubernetes RBAC must separately permit `get` and `patch` on deployments in
the target namespace.

### ECR repositories

Create these repositories, optionally preceded by `ECR_REPOSITORY_PREFIX`:

~~~text
adservice
cartservice
checkoutservice
currencyservice
emailservice
frontend
loadgenerator
paymentservice
productcatalogservice
recommendationservice
shippingservice
shoppingassistantservice
~~~

Enable ECR enhanced scanning or scan-on-push and configure lifecycle policies
in the infrastructure repository.

### Existing EKS resources

The CD workflow intentionally does not apply manifests. It expects these
deployments to already exist:

~~~text
adservice
cartservice
checkoutservice
currencyservice
emailservice
frontend
loadgenerator
paymentservice
productcatalogservice
recommendationservice
shippingservice
~~~

Their application container is named `server`, except for the load-generator
container, which is named `main`.

## Security decisions

- Third-party actions are pinned to full commit SHAs.
- Dependabot checks pinned Actions weekly using
  [`.github/dependabot.yml`](.github/dependabot.yml).
- AWS authentication uses short-lived OIDC sessions, not stored access keys.
- CI permissions are explicit and minimal.
- Checkout does not persist Git credentials.
- Releases use immutable semantic-version and commit tags.
- Production uses a non-canceling concurrency lock and an environment gate.
- Failed rollouts restore captured previous images.

## Expected first setup sequence

1. Commit and push these workflow files.
2. Configure the GitHub variables and `production` environment.
3. Create the AWS OIDC provider and the two IAM roles.
4. Create the ECR repositories with scanning enabled.
5. Map the deployment role into EKS and configure namespace RBAC.
6. Confirm the 11 Kubernetes deployments and expected container names exist.
7. Open a pull request and make `CI success` a required status check.
8. Create a semantic version tag to perform the first release.

NO security checks were added for now

Official references:

- [GitHub OIDC with AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws)
- [AWS credentials action](https://github.com/aws-actions/configure-aws-credentials)
- [CodeQL build modes](https://docs.github.com/en/code-security/reference/code-scanning/codeql/build-options-for-compiled-languages)
