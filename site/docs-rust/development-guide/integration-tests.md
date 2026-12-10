---
title: Integration Tests
---

# Integration Tests

## Prerequisites

- Docker Desktop:
  - [Docker Desktop for Mac](https://docs.docker.com/desktop/install/mac-install/)
  - [Docker Desktop for Windows](https://docs.docker.com/desktop/install/windows-install/)
- [Environment variables](#environment-variables)
- A JDK to run Gradle (CI uses [Amazon Corretto 17](https://aws.amazon.com/corretto/)).

### Aurora Test Requirements

- An AWS account with:
  - RDS permissions to create, describe, and delete Aurora clusters and instances used by the tests — for example `rds:CreateDBCluster`, `rds:CreateDBInstance`, `rds:DescribeDBClusters`, `rds:DescribeDBInstances`, `rds:DeleteDBCluster`, `rds:DeleteDBInstance`, and (for global-database tests) `rds:CreateGlobalCluster` / `rds:DescribeGlobalClusters` / `rds:DeleteGlobalCluster`.
  - `rds-db:connect` for the database user when exercising the IAM authentication suite.
  - EC2 permissions so integration tests can add the current IP address to the Aurora cluster's security group — `ec2:DescribeSecurityGroups` and `ec2:AuthorizeSecurityGroupIngress`.
  - For more information, see: [Setting Up for Amazon RDS User Guide](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/CHAP_SettingUp.html).
- An available Aurora PostgreSQL or MySQL DB cluster is required if you're running the tests against an existing DB cluster.

## Aurora Integration Tests

The Aurora integration tests exercise connections and plugins against a real Aurora cluster or RDS deployment. The tests run in Docker but connect to the provisioned databases. PostgreSQL (through `aws-advanced-rust-wrapper-tokio-postgres` and `aws-advanced-rust-wrapper-sqlx-postgres`) and MySQL (through `aws-advanced-rust-wrapper-sqlx-mysql`) are supported.

## Environment Variables

If the environment variable `REUSE_RDS_DB` is set to true, the integration tests will use the existing cluster defined by your environment variables. Otherwise, the integration tests will create a new Aurora cluster and then delete it automatically when the tests are done. Note that you will need a valid Docker environment to run any of the integration tests because they are run using a Docker environment as a host. The appropriate Docker containers will be created automatically when you run the tests, so you will not need to execute any Docker commands manually.

| Environment Variable Name | Required | Description                                                                                                | Example Value                                 |
|---------------------------|----------|------------------------------------------------------------------------------------------------------------|-----------------------------------------------|
| `DB_USERNAME`             | Yes      | The username to access the database.                                                                       | `admin`                                       |
| `DB_PASSWORD`             | Yes      | The database cluster password.                                                                             | `password`                                    |
| `DB_DATABASE_NAME`        | No       | Name of the database that will be used by the tests.                                                       | `test_db_name`                                |
| `RDS_DB_NAME`             | Yes      | The database identifier for your Aurora or RDS cluster. Must be a unique value to avoid conflicts.          | `db-identifier`                               |
| `RDS_DB_DOMAIN`           | If running against an existing database, yes; otherwise, no.       | The existing database connection suffix. Use this variable to run against an existing database.            | `xyz.us-east-1.rds.amazonaws.com`             |
| `RDS_DB_REGION`           | Yes      | The database region.                                                                                       | `us-east-1`                                   |
| `REUSE_RDS_DB`            | Yes      | Set to true if you would like to use an existing cluster for your tests.                                   | `false`                                       |
| `PG_VERSION`              | No       | PostgreSQL engine version to provision: `latest`, `default`, or a version number. Unset uses the default version. | `16.4`                                 |
| `MYSQL_VERSION`           | No       | MySQL engine version to provision: `latest`, `default`, or a version number. Unset uses the default version. | `8.0.39`                                  |
| `IAM_USER`                | No       | User within the database that is identified for AWS IAM Authentication.                                    | `example_user_name`                           |
| `AWS_ACCESS_KEY_ID`       | Yes      | An AWS access key associated with an IAM user or role with RDS permissions.                                | `ABCDEFGH12345EXAMPLE`                        |
| `AWS_SECRET_ACCESS_KEY`   | Yes      | The secret key associated with the provided AWS_ACCESS_KEY_ID.                                             | `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`    |
| `AWS_SESSION_TOKEN`       | No       | AWS Session Token for CLI, SDK, & API access. This value is for MFA credentials only.                      | `AQoDYXdzEJr...<remainder of session token>`  |
| `FILTER`                  | No       | Runs only the tests whose name contains this string. It is passed to `cargo test` as a test-name filter. When unset, every test runs. | `iam` |
| `AWS_KMS_KEY_ARN`         | For the KMS encryption tests | ARN of a symmetric encrypt/decrypt KMS key used by the KMS encryption tests. The tests run in the `aws-advanced-rust-wrapper-tokio-postgres` tasks; the AWS credentials must allow `kms:GenerateDataKey` and `kms:Decrypt`. When unset, the KMS tests are skipped. | `arn:aws:kms:us-east-1:123456789012:key/abcd` |

## Running the Integration Tests

To run the integration tests, you can select from a number of tasks:

- `test-all-aurora-tokio-postgres`, `test-all-aurora-sqlx-postgres`, `test-all-aurora-sqlx-mysql`: run the Aurora tests for one driver crate, including the failover tests, against a 1-instance and a 5-instance cluster
- `test-all-multi-az-instance-tokio-postgres`, `test-all-multi-az-instance-sqlx-postgres`, `test-all-multi-az-instance-sqlx-mysql`: run the RDS Multi-AZ DB instance tests for one driver crate
- `test-all-pg-multi-az-cluster`, `test-all-mysql-multi-az-cluster`: run the RDS Multi-AZ DB cluster tests, without the failover tests
- `test-bgd-aurora-tokio-postgres`, `test-bgd-aurora-sqlx-postgres`, `test-bgd-aurora-sqlx-mysql`: run the Blue/Green Deployment tests against Aurora
- `test-bgd-multi-az-instance-tokio-postgres`, `test-bgd-multi-az-instance-sqlx-postgres`, `test-bgd-multi-az-instance-sqlx-mysql`: run the Blue/Green Deployment tests against an RDS Multi-AZ DB instance

Run the tasks from `test/integration/host`. For example, to run the Aurora tests for `aws-advanced-rust-wrapper-tokio-postgres`:

```bash
cd test/integration/host
./gradlew --no-parallel --no-daemon test-all-aurora-tokio-postgres --info
```

You can configure which test environments a task runs against by editing the system properties it sets in `test/integration/host/build.gradle.kts` (for example, `systemProperty("test-no-iam", "true")` skips the IAM tests).

To run only the tests whose name contains a string, set the `FILTER` environment variable:

```bash
FILTER=iam ./gradlew --no-parallel --no-daemon test-all-aurora-tokio-postgres --info
```

Test results can be found at the Gradle console output, which streams the `cargo test` output from the test container; Gradle also writes JUnit XML results under `test/integration/host/build/test-results`.

### Unit vs integration tests

Unit tests run with `cargo test` against each crate's own sources. The integration
tests live under `test/integration` and have two parts. The Gradle project in
`test/integration/host` provisions the databases, starts Toxiproxy containers to
simulate network outages, and starts a `rust:1-bookworm` test container with the
repository mounted at `/app`. Inside that container, the Rust crate in
`test/integration/container` runs with `cargo test`, one test at a time, and reads a
description of the environment from `TEST_ENV_INFO_JSON`.

The test crate enables the `iam` and `aws-secrets-manager` features on every driver
crate. Its suites are in `test/integration/container/tests`: a cluster preflight check,
connectivity (direct and through Toxiproxy), failover, IAM authentication, Secrets
Manager, the initial connection strategy plugin, and the Blue/Green switchover.

### Managing environment variables

Gradle reads the variables from your shell. One way to manage them is to keep them in
a `.env` file at the repository root and load it on demand:

1. Define your environment variables in a `.env` file in the repository root.
2. Add this helper function to your `~/.zshrc`:
   ```bash
   loadenv() { set -a; source "${1:-.env}"; set +a; }
   ```
3. Reload your shell configuration: `source ~/.zshrc`.
4. Run `loadenv` from the repository root to export the variables into your shell.

After editing `.env`, run `loadenv` again.
