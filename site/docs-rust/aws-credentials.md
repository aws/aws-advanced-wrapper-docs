---
title: AWS Credentials
---

Five plugins need AWS credentials, either to sign a token or to call an AWS service:

| Plugin | Uses AWS credentials to | Cargo feature | Where the credentials come from |
|---|---|---|---|
| [IAM Authentication](using-plugins/iam-authentication) (`iam`) | sign an RDS authentication token, locally | `iam` | the `App` credentials handler, then the default chain (`aws_profile` applies) |
| [AWS Secrets Manager](using-plugins/aws-secrets-manager) (`aws_secrets_manager`) | call Secrets Manager to retrieve the secret | `aws-secrets-manager` | the default chain only |
| [KMS Encryption](using-plugins/kms-encryption) (`kms_encryption`) | call KMS to decrypt data keys | `kms` | the default chain only |
| [Federated Authentication](using-plugins/federated-auth) (`federated_auth`) | sign an RDS authentication token, after AWS STS exchanges the SAML assertion | `federated-auth` | the SAML assertion from ADFS |
| [Okta Authentication](using-plugins/okta-auth) (`okta`) | sign an RDS authentication token, after AWS STS exchanges the SAML assertion | `okta` | the SAML assertion from Okta |

The AWS Advanced Rust Driver Wrapper does not implement its own credential handling. It uses the
AWS SDK for Rust (`aws-config`) default credential provider chain, so anything that works
for the SDK works here. The two SAML plugins are the exception: they get temporary
credentials from AWS STS `AssumeRoleWithSAML` and need no credentials of their own.

## Where credentials are looked for

The default chain searches these sources in order, and the first one that yields
credentials wins:

1. Environment variables: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_SESSION_TOKEN`
2. The shared configuration and credentials files, `~/.aws/config` and `~/.aws/credentials`,
   including profiles that use assume role, IAM Identity Center (SSO), or a credential process
3. Web identity token credentials: `AWS_WEB_IDENTITY_TOKEN_FILE`
4. Container credentials: ECS task roles and EKS Pod Identity
5. EC2 instance profile credentials

For the IAM plugin, set `aws_profile` to choose a named profile from the shared files
instead of the default one. The Secrets Manager and KMS Encryption plugins do not read
`aws_profile`; use the `AWS_PROFILE` environment variable for them.

## Supplying a provider directly

To control which credentials the IAM plugin signs with, give the `App` a credentials
handler. The handler is called for every connection that needs a token, and returns a
`SharedCredentialsProvider`, or `None` to fall back to the default chain:

```rust
use aws_advanced_rust_wrapper_core::{HostSpec, Properties};
use aws_advanced_rust_wrapper_tokio_postgres::{App, Credentials, FnCredentialsHandler, SharedCredentialsProvider};

// Static keys keep the example short; any provider from aws-config or
// aws-credential-types works, including ones that refresh themselves.
let provider = SharedCredentialsProvider::new(Credentials::new(
    "AKIAIOSFODNN7EXAMPLE",
    "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY",
    None, // session token
    None, // expiry
    "example",
));

// The closure is called for every connection, so it hands back a clone.
let app = App::new().with_credentials_handler(FnCredentialsHandler(
    move |_host_spec: &HostSpec, _props: &Properties| Some(provider.clone()),
));
```

`with_credentials_handler` also accepts your own type that implements the
`AwsCredentialsProviderHandler` trait. Both are available with the `iam` feature. The
handler applies to the IAM plugin; the Secrets Manager and KMS Encryption plugins always
use the default chain.

## Long-term and temporary credentials

**Long-term credentials**, IAM user access keys, never expire and need no refresh. They
are convenient for local development and are not recommended for production.

**Temporary credentials**, from IAM roles, STS, SSO, or a credential process, carry a
session token and an expiration. They are the right choice for production, with one
condition attached: the SDK only refreshes them automatically for *some* sources.

## Automatic refresh is not universal

A mistake here does not show up at deploy time. It shows up later, as an outage, at the
moment the credentials expire.

:::tip Refreshed automatically
- **IAM roles**: EC2 instance profiles and Lambda execution roles; the SDK fetches fresh
  credentials from the instance metadata service
- **ECS task roles**: fetched from the container metadata endpoint
- **Assume role**: configured in `~/.aws/config` with `role_arn` and `source_profile`; the
  SDK calls STS again as needed
- **SSO**: configured in `~/.aws/config`
- **Web identity tokens**: from an OIDC provider
- **Credential process**: configured in `~/.aws/config`; the SDK re-runs the process
:::

:::danger Not refreshed
- **Environment variables**: even when they hold temporary credentials complete with a
  session token, they are static values and nothing will refresh them
- **Credentials pasted into `~/.aws/credentials` or `~/.aws/config`**: likewise static,
  even though they carry an expiration
:::

Operations fail with authentication errors the moment temporary credentials expire without
having been refreshed.

## Common pitfalls

**Putting temporary credentials in environment variables.** Exporting the output of
`aws sts assume-role` as `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, and
`AWS_SESSION_TOKEN` works until they expire, and then stops working. Configure assume-role
in `~/.aws/config`, or use an IAM role, so the SDK can refresh.

**Mixing credential sources.** Environment variables sit at the top of the chain, so
setting them alongside a credential process or assume-role configuration silently bypasses
that configuration entirely.

**Hardcoding the result of `aws sso login`.** Copying those credentials into
`~/.aws/credentials` turns refreshable credentials into static ones. Configure SSO in
`~/.aws/config` instead.

**Omitting the session token.** Temporary credentials need all three values; the access key
and secret alone will fail authentication even when both are correct.

## Recommendation

For production, use IAM roles (EC2 instance profiles, ECS task roles, or Lambda execution
roles) rather than long-term access keys or temporary credentials you place by hand. They
refresh without any configuration on your part, and there is no secret to leak.

For more detail, see the
[AWS SDK for Rust developer guide](https://docs.aws.amazon.com/sdk-for-rust/latest/dg/credproviders.html)
and the
[AWS credentials reference](https://docs.aws.amazon.com/sdkref/latest/guide/standardized-credentials.html).
