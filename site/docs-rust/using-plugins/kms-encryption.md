---
title: KMS Encryption Plugin
---

The KMS Encryption Plugin provides transparent client-side, column-level
encryption using [AWS Key Management Service (KMS)](https://aws.amazon.com/kms/).
It encrypts values written to encrypted columns before they leave the
application, and decrypts them when they are read back, based on metadata
configured in the database rather than in application code. The server never
sees a plaintext data key: only a KMS-encrypted copy of each data key is stored.

:::warning Known limitation in version 1.0.0
In this version, the KMS Encryption Plugin supports only **PostgreSQL**, through
**`aws-advanced-rust-wrapper-tokio-postgres`**. MySQL is not supported, and neither are the
`aws-advanced-rust-wrapper-sqlx-postgres` and `aws-advanced-rust-wrapper-sqlx-mysql` crates. See
[Prerequisites](#prerequisites).
:::

:::warning
**A database-side HMAC-validation trigger is required on every encrypted
column.** On its own, the plugin cannot guarantee that an encrypted column never
holds a plaintext value: it only sees statements sent over a connection with the
plugin enabled, and it identifies encrypted columns by SQL parsing. The
server-side trigger is what guarantees an encrypted column never holds
plaintext. See [Server-side enforcement is required](#server-side-enforcement-is-required)
and [Enforce encryption in the database](#enforce-encryption-in-the-database) below.
:::


:::info Available since
Version 1.0.0
:::

## Prerequisites

:::warning
The plugin is behind the `kms` Cargo feature of `aws-advanced-rust-wrapper-tokio-postgres`:

```toml
aws-advanced-rust-wrapper-tokio-postgres = { version = "1.0.0", features = ["kms"] }
```

Without the feature, `kms_encryption` is an unknown plugin code and the
connection fails to open.
:::

:::warning
The plugin encrypts and decrypts only through `aws-advanced-rust-wrapper-tokio-postgres`, against
PostgreSQL. `aws-advanced-rust-wrapper-sqlx-postgres` and `aws-advanced-rust-wrapper-sqlx-mysql` accept the `kms` feature so
that features unify across crates, but they do not encrypt or decrypt: a
statement that writes an encrypted column, or compares a parameter against one,
fails with `a parameter maps an encrypted column but no parameter encoder is
attached`, and reads return the stored ciphertext. Do not enable
`kms_encryption` on those crates.
:::

:::warning
The plugin reads the SQL analysis that the `sql_parser` plugin produces, so list
both: `wrapper_plugins=sql_parser,kms_encryption`. With `auto_sort_wrapper_plugin_order`
on (the default), `sql_parser` is placed first. If it is missing, or placed after
`kms_encryption` with sorting turned off, the connection fails with
`kms_encryption requires sql_parser to be present and ordered ahead of it in the plugin chain`.
:::

:::warning
The plugin calls KMS with credentials from the AWS SDK for Rust default
credential chain. It does not use the `App` credentials handler or the
`aws_profile` property, which apply only to IAM database authentication on the
plugin's metadata connection. Temporary credentials (AWS STS, IAM roles, SSO)
expire, so make sure the source you use refreshes them. See
[AWS Credentials](../aws-credentials).
:::

The plugin expects two tables in the schema named by
`encryption_metadata_schema`: `encryption_metadata`, which records the
encrypted columns, and `key_storage`, which holds each KMS-encrypted data key
alongside the HMAC key that signs its values. The plugin does not create them.
It checks that they exist on the first statement a connection runs, and fails
that statement with `metadata table key_storage is missing` (or the name of
another missing table or column) if they do not. Every encrypted column must
be a `bytea` column.

### Create the metadata tables

Create the schema and both tables once, before setting up any encrypted
column. The statements below use the default schema name `encrypt`; replace
it if `encryption_metadata_schema` is set to something else.

```sql
CREATE SCHEMA IF NOT EXISTS encrypt;

CREATE TABLE IF NOT EXISTS encrypt.key_storage (
    id SERIAL PRIMARY KEY,
    key_id TEXT UNIQUE NOT NULL,
    name TEXT NOT NULL,
    master_key_arn TEXT NOT NULL,
    encrypted_data_key TEXT NOT NULL,
    hmac_key BYTEA NOT NULL,
    key_spec TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    last_used_at TIMESTAMPTZ
);

CREATE TABLE IF NOT EXISTS encrypt.encryption_metadata (
    table_name TEXT NOT NULL,
    column_name TEXT NOT NULL,
    encryption_algorithm TEXT NOT NULL,
    key_id INTEGER NOT NULL REFERENCES encrypt.key_storage(id),
    created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    PRIMARY KEY (table_name, column_name)
);
```

`encryption_metadata.key_id` references `key_storage.id`, not
`key_storage.key_id`. `encryption_metadata.table_name` holds the bare table
name, without a schema, so two tables with the same name in different schemas
cannot be told apart: give encrypted tables names that are unique across
schemas.

### Set up an encrypted column

The admin functions in `aws_advanced_rust_wrapper_core::encryption` set
up columns and keys. They run over a plain admin connection that you open
yourself, not over a wrapper connection:

- `create_master_key` and `validate_master_key` create and check a KMS key.
- `initialize_encryption_for_column` generates a data key for an existing
  `bytea` column and records the column in `encryption_metadata`.
- `rotate_data_key` gives a column a new data key, optionally under a new
  master key. Rows written before the rotation stay readable.
- `remove_encryption_for_column` and `columns_using_key` remove and list
  columns.
- `install_enforcement_function` and `install_column_trigger` install the
  server-side trigger; see [Enforce encryption in the database](#enforce-encryption-in-the-database).

The functions that touch data keys take a `KeyManager`, built from an
`SdkKmsClient`, a `DataKeyCache`, and your implementation of the `KeyStorage`
trait over the admin connection. They take an executor for the metadata
tables; `WrapperSchemaExecutor` wraps a plain `aws-advanced-rust-wrapper-tokio-postgres` connection
for that:

```rust
use std::sync::Arc;
use aws_advanced_rust_wrapper_core::encryption::{
    DataKeyCache, EncryptionAlgorithm, EncryptionConfig, KeyManager, SchemaName,
    SdkKmsClient, WrapperSchemaExecutor, initialize_encryption_for_column,
    install_column_trigger,
};
use aws_advanced_rust_wrapper_core::Properties;
use aws_advanced_rust_wrapper_tokio_postgres::{TokioDriverDialect, TokioPgClientWrapper};

let sdk_config = aws_config::defaults(aws_config::BehaviorVersion::latest())
    .region(aws_config::Region::new("us-east-1"))
    .load()
    .await;
let config = EncryptionConfig::from_properties(&Properties::new(), |_| {
    Some("us-east-1".to_string())
})?;
let mut keys = KeyManager::new(
    SdkKmsClient::from_conf(&sdk_config, None),
    my_key_storage, // your KeyStorage implementation over the admin connection
    DataKeyCache::new(config.data_key_cache_max_size, config.data_key_cache_expiration),
    config.key_management_max_retries,
    config.key_management_retry_backoff_base,
);

let admin_conn = TokioPgClientWrapper::connect(&admin_conn_str, tls.clone()).await?;
let mut exec = WrapperSchemaExecutor::new(admin_conn, Arc::new(TokioDriverDialect::new(tls)));
let schema = SchemaName::new("encrypt")?;

initialize_encryption_for_column(
    &mut keys, &mut exec, &schema, "users", "ssn",
    "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab",
    EncryptionAlgorithm::Aes256Gcm,
)
.await?;
install_column_trigger(&mut exec, &schema, "users", "ssn").await?;
```

A wrapper connection picks up the change on its next background refresh
(`encryption_metadata_cache_refresh_interval`). Call
`client.refresh_encryption_metadata().await?` to make an open `AwsClient` use it
immediately.

:::warning
`initialize_encryption_for_column` only generates the column's data key and
records the column in `encryption_metadata`. It does **not** create the
database-side HMAC-validation trigger. Create that trigger for every
encrypted column yourself, as described in
[Enforce encryption in the database](#enforce-encryption-in-the-database).
Without it, a write that does not go through the plugin stores a plaintext
value without any error.
:::


## How to enable

Add the plugin code `kms_encryption` to the `wrapper_plugins` parameter.

```rust
let conn_str = "host=my-cluster.cluster-xyz.us-east-1.rds.amazonaws.com port=5432 \
                user=<username> password=<password> dbname=mydb sslmode=require \
                wrapper_plugins=sql_parser,kms_encryption \
                encryption_kms_region=us-east-1 encryption_audit_logging_enabled=true";
let mut client = connect(&app, conn_str, tls).await?;

```

Verify plugin compatibility within your Rust configuration using the [compatibility guide](../compatibility).

## Configuration parameters

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `encryption_kms_region` | String | Yes, unless AWS_REGION or AWS_DEFAULT_REGION is set | AWS_REGION, then AWS_DEFAULT_REGION env var | AWS region for KMS encryption operations. When unset, the `AWS_REGION` and then the `AWS_DEFAULT_REGION` environment variable is used; if none of the three is set, the connection is rejected.<br/><br/>Example: `us-east-1` |
| `encryption_kms_endpoint` | String | No | none | Endpoint URL override for KMS.<br/><br/>Example: `http://localhost:4566` |
| `encryption_metadata_schema` | String | No | `encrypt` | Schema holding the `encryption_metadata` and `key_storage` tables. Must be a plain PostgreSQL identifier (a letter or `_`, then letters, digits, or `_`, at most 63 bytes); it is quoted when used, so it is case-sensitive.<br/><br/>Example: `app_encrypt` |
| `encryption_metadata_cache_enabled` | Boolean | No | `true` | Cache the encryption metadata in memory. Leave enabled in production; when disabled, the metadata is reloaded over a short-lived connection before every statement. If you need fresher metadata, lower `encryption_metadata_cache_refresh_interval` rather than disabling the cache.<br/><br/>Example: `true` |
| `encryption_metadata_cache_expiration` | Integer | No | `3600000` | How long cached encryption metadata stays valid. A statement that finds the cache older than this reloads it first, and fails if the reload fails. *(ms)*<br/><br/>Example: `600000` |
| `encryption_metadata_cache_refresh_interval` | Integer | No | `300000` | How often the encryption metadata is refreshed in the background. Set to `0` to disable background refresh. *(ms)*<br/><br/>Example: `60000` |
| `encryption_data_key_cache_enabled` | Boolean | No | `true` | Cache decrypted data keys in memory. Leave enabled in production; when disabled, a KMS `Decrypt` call is made for every statement that touches an encrypted column, which adds latency and cost and can hit KMS request-rate limits. Disabling it does shorten how long a plaintext data key stays in memory, so treat it as a deliberate trade-off between throughput and key exposure.<br/><br/>Example: `true` |
| `encryption_data_key_cache_max_size` | Integer | No | `1000` | Maximum number of decrypted data keys held in memory.<br/><br/>Example: `100` |
| `encryption_data_key_cache_expiration` | Integer | No | `300000` | How long a decrypted data key stays cached. *(ms)*<br/><br/>Example: `600000` |
| `encryption_key_management_max_retries` | Integer | No | `3` | Maximum number of retries for throttled or failed key-management (KMS) operations. When retries run out, a throttled request fails with `kms request throttled; retries exhausted`, and any other failure with `kms error: retries exhausted: <last failure>`, which names the cause, for example a DNS failure for `encryption_kms_endpoint`.<br/><br/>Example: `5` |
| `encryption_key_management_retry_backoff_base` | Integer | No | `100` | Base delay for the exponential backoff between key-management (KMS) retries. *(ms)*<br/><br/>Example: `250` |
| `encryption_audit_logging_enabled` | Boolean | No | `false` | Log an audit record, at `info` level, for every value the plugin encrypts (`operation=ENCRYPT`) and every value it decrypts (`operation=DECRYPT`). The record names the column, algorithm, and data key id. `NULL` values and failed decrypts are not logged.<br/><br/>Example: `true` |
| `encryption_return_unverified_data` | Boolean | No | `false` | **Do not enable in production.** On read, return a value as stored when it cannot be confirmed to be this column's encrypted data, instead of an error. Intended only for reading data written before the column was encrypted.<br/><br/>Example: `false` |
| `encryption_write_mapping` | String | No | `ast_with_annotation_override` | How a write statement's bind parameters are matched to the columns they are written to: `ast_with_annotation_override` reads the statement and lets an annotation override it, `ast_only` ignores annotations, and `annotations_only` uses only annotations. Values are case-sensitive; any other value fails the connection. See [Paths that are covered](#paths-that-are-covered).<br/><br/>Example: `annotations_only` |

## Server-side enforcement is required

:::warning
A database-side HMAC-validation trigger is **required** on every encrypted
column to prevent plaintext writes, because the plugin alone cannot guarantee
an encrypted column never holds a plaintext (see the intro above). The
server-side trigger, not the plugin's SQL parsing, is what provides that
guarantee. See [Enforce encryption in the database](#enforce-encryption-in-the-database)
to set it up, and [Paths that are not covered](#paths-that-are-not-covered)
for exactly where the plugin relies on it.
:::


## Paths that are covered

Encryption applies to **bind parameters**, so a value can be encrypted only
when it is bound rather than written into the SQL text. The plugin works on
`execute`, `query`, `query_one`, and `query_opt`, on an `AwsClient` and inside
an `AwsTransaction`, for SQL text and for statements from `prepare` and
`prepare_typed`:

```rust
client
    .execute("INSERT INTO users (name, ssn) VALUES ($1, $2)", &[&"Jo", &"123-45-6789"])
    .await?;

let row = client
    .query_one("SELECT ssn FROM users WHERE name = $1", &[&"Jo"])
    .await?;
let ssn: String = row.try_get("ssn")?;
```

A bind parameter is encrypted when it is the whole value written to an
encrypted column, in:

- an `INSERT`, including a multi-row `VALUES` list and the assignments of an
  `ON CONFLICT ... DO UPDATE`
- an `UPDATE ... SET`
- a `MERGE`'s `UPDATE` and `INSERT` clauses
- a data-modifying common table expression, for example
  `WITH w AS (INSERT INTO users (ssn) VALUES ($1) RETURNING id) SELECT * FROM w`

Seven Rust types can be written to an encrypted column: `String`/`&str`,
`i32`, `i64`, `bool`, `f64`, `f32`, and `Vec<u8>`/`&[u8]`. Any other type is
refused with `unsupported parameter type; only text, int4, int8, float4,
float8, bool, and bytea can be encrypted`. A `NULL` stays `NULL`.

A column named explicitly with an annotation is the escape hatch for a
statement the plugin cannot read, such as an `INSERT ... SELECT`. Put
`/*@encrypt:<target>*/` directly before the `$N` it applies to, where the
target is `column` (when the statement writes one table), `table.column`,
`alias.column`, or `schema.table.column`. The annotation is removed before the
SQL reaches the server:

```rust
client
    .execute(
        "INSERT INTO users (name, ssn) SELECT $1, /*@encrypt:users.ssn*/ $2",
        &[&"Jo", &"123-45-6789"],
    )
    .await?;
```

With `encryption_write_mapping=ast_with_annotation_override` (the default), an
annotation overrides what the plugin read from the statement for that
parameter. When the qualifier in `qualifier.column` is neither a table the
statement writes nor an alias of one, the annotation applies to the written
table if the statement writes exactly one. A malformed annotation, a bare
column name that matches more than one table, or an unknown qualifier in a
statement that writes several tables is ignored with a warning, and the value
is sent unencrypted.

**Reads** return each value as the type it was written with: a value written as
`i64` reads back with `row.try_get::<_, i64>(...)`. `query`, `query_one`, and
`query_opt` return `aws_advanced_rust_wrapper_tokio_postgres::Row`, the wrapper's row type, rather
than `tokio_postgres::Row`. The plugin
decrypts a result when it arrives, and identifies encrypted columns by the
table and column they come from, so an alias, `SELECT *`, a self-join, or a
pass-through subquery decrypts normally.

Reading a value as a type it was not written with returns a `RowError::Decode`
(`error decoding decrypted column: ...`) instead of reinterpreting the bytes. A
`NULL` reads as `None` for any `Option<T>`, and as a `WasNull` error for a
non-`Option` type, so read nullable encrypted columns as `Option<T>`.

A **read fails closed**: a value read from an encrypted column that does not
verify (it is not a valid encrypted payload, or its integrity tag does not
match) is not handed back. The query itself succeeds, and the failure surfaces
when you read that column: `try_get` returns a `RowError::Encryption`, and
`get` panics. A value that reached an encrypted column outside the plugin,
including data that predates the column being encrypted, fails in the same
way, so encrypt existing data before it is read through the plugin (or, only
for a controlled migration, see
[reading data written before encryption](#reading-data-written-before-encryption)).
A failure to fetch a column's data key from KMS fails the whole query.

A **write** fails closed in one case: when the plugin can confirm a column is
encrypted and sees the statement write it with something other than a bind
parameter. Everything else on a write it cannot fully read, it passes through,
relying on the trigger. See [paths that are not covered](#paths-that-are-not-covered).

:::caution
A bind parameter **compared** against an encrypted column (`=`, `IN`,
`BETWEEN`, `LIKE`, `ILIKE`, `= ANY`, in a `SELECT`, `UPDATE`, or `DELETE`) is
encrypted before it is sent, so the plaintext does not reach the server. But
encryption is randomized, with a fresh IV per value, so the comparison never
matches stored data: the statement silently returns no rows or changes none,
and the plugin logs a warning. Filter, look up, and enforce uniqueness on a
column that is not encrypted instead.
:::


## Reading data written before encryption

When you enable encryption on a column that already holds plaintext, those
existing rows are not encrypted payloads, so reading them back through the
plugin fails closed. The supported way to handle this is to
**encrypt the existing data** (read each value and write it back through the
plugin so it is stored encrypted) before the application reads the column
normally.

For a controlled migration where that is not yet possible,
`encryption_return_unverified_data` (default `false`) makes the read
**lenient**: a value that cannot be confirmed to be this column's encrypted
data (too short to be a payload, or a failed HMAC) is returned exactly as the
database holds it instead of an error, so legacy plaintext reads back
untouched while genuinely encrypted values still decrypt.

:::warning
**Do not enable `encryption_return_unverified_data` in production.** It lets
unverified data reach the application and removes the read path's tamper
detection: a value that fails its integrity check can no longer be told apart
from a value that was never encrypted, so a tampered or corrupted value is
returned silently. Use it only for a bounded migration of pre-existing data,
then turn it off. Even when it is enabled, a value that verifies but cannot
be decrypted (a wrong or mismatched data key) still fails, because that
indicates a real key fault rather than legacy plaintext.
:::


## Paths that are not covered

Only the required
[server-side enforcement](#enforce-encryption-in-the-database) guarantees an
encrypted column never holds a plaintext. The plugin encrypts what it can
confidently identify and, apart from the refusals below, leaves everything
else to that enforcement.

### Refused, so the plaintext is not stored

These fail with `Error::Encryption(EncryptionError::UnsupportedStatement(..))`
before anything reaches the database:

- A value in the SQL text, an expression, a sub-query, or a `COPY ... FROM`
  that names the column, written to an encrypted column:
  `a non-parameter value is written to an encrypted column`.
- One parameter written to several columns, at least one of them encrypted.
- A `batch_execute` that writes an encrypted column with values in the SQL
  text.
- A statement that could not be parsed, in a multi-statement string where
  another statement writes an encrypted table.

`simple_query` cannot describe its result columns, so a `simple_query` whose
SQL names a table with encrypted columns is refused with `result columns could
not be described, so encrypted columns cannot be identified`.

### Passed through, relying on the database

When the plugin can see a statement writes but cannot establish which columns,
it lets the statement through and leaves any plaintext for the trigger to
reject. This covers an `INSERT` that does not name its columns, an
`INSERT ... SELECT` without an annotation, `DEFAULT VALUES`, and a statement
that cannot be parsed on its own. It is logged at `warn` when the target table
is known to have encrypted columns.

A computed select-list item over an encrypted column, such as `length(ssn)`,
`COALESCE`, `CASE`, `||`, an aggregate, or a set operation, is evaluated by the
database on the ciphertext. The statement runs, the value comes back as the
database computed it, and the plugin logs a warning. `count(...)`, `IS NULL`, and
`IS NOT NULL` do not log a warning.

:::warning
Views are not supported. A column read through a view returns the stored
ciphertext, without an error, and a write through a view is not encrypted by
the plugin. Read and write the base table directly.
:::

### Not seen at all, so a plaintext is stored silently

:::warning
On the paths below the plugin never sees the write at all, so a plaintext
goes to the server and is stored, with nothing raised and nothing logged at
write time. The server-side HMAC-validation trigger (see
[enforce encryption in the database](#enforce-encryption-in-the-database)) is
what stops these paths from storing a plaintext.
:::

- `AwsClient::execute_with`, which hands you the raw `tokio-postgres` client.
  Writes through it are not encrypted, and reads are not decrypted.
- Anything the server runs on the application's behalf: `CALL`, `DO`, a
  function, a stored routine, a trigger.
- Everything that reaches the column without passing through a connection
  that has the plugin enabled: `psql`, a migration tool, another service, a
  wrapper connection whose `wrapper_plugins` does not include `kms_encryption`,
  an `aws-advanced-rust-wrapper-sqlx-postgres` connection, and whatever was already in the table
  before the column was configured.


## Enforce encryption in the database

A database-side HMAC-validation trigger is required on every encrypted
column. The trigger needs no help from the application, because the HMAC key
that signs each value is stored unencrypted in `key_storage`: the server can
verify that a value carries a valid integrity tag without holding the data
key.

The wrapper generates the trigger SQL for you. Install it with the admin
functions in `aws_advanced_rust_wrapper_core::encryption`, over a
connection that is allowed to create functions and triggers:

```rust
use std::sync::Arc;
use aws_advanced_rust_wrapper_core::encryption::{
    SchemaName, WrapperSchemaExecutor, install_column_trigger, install_enforcement_function,
};
use aws_advanced_rust_wrapper_tokio_postgres::{TokioDriverDialect, TokioPgClientWrapper};

let admin_conn = TokioPgClientWrapper::connect(&admin_conn_str, tls.clone()).await?;
let mut exec = WrapperSchemaExecutor::new(admin_conn, Arc::new(TokioDriverDialect::new(tls)));
let schema = SchemaName::new("encrypt")?;

// Once per database: the pgcrypto extension and the trigger function.
install_enforcement_function(&mut exec, &schema).await?;
// Once per encrypted column.
install_column_trigger(&mut exec, &schema, "users", "ssn").await?;
```

### PostgreSQL

`install_enforcement_function` installs the `pgcrypto` extension in the
`public` schema if it is not already installed, and creates the
`enforce_encrypted_column()` trigger function **in the metadata schema**, for
example `encrypt.enforce_encrypted_column()`. The function runs with
`search_path` set to `pg_catalog, pg_temp` and calls `public.hmac`, so if
`pgcrypto` is already installed in another schema, install the function from
the SQL below with `public.hmac` changed to that schema.

`install_column_trigger` creates one `BEFORE INSERT OR UPDATE` trigger per
column, named `<table>_<column>_encrypted`. It is the equivalent of:

```sql
-- Create the trigger for every column that you want to encrypt.
CREATE TRIGGER "users_ssn_encrypted"
BEFORE INSERT OR UPDATE ON "users"
FOR EACH ROW EXECUTE FUNCTION "encrypt".enforce_encrypted_column('ssn');
```

The trigger takes a bare table name, so it cannot target a schema-qualified
table. A write that fails the check is rejected with SQLSTATE `P0001` and the
message `Column users.ssn does not carry a valid HMAC tag (plaintext or tampered value)`.

To install the function by hand instead, run this SQL, replacing `encrypt`
with the value of `encryption_metadata_schema`:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto WITH SCHEMA public;

CREATE OR REPLACE FUNCTION "encrypt".enforce_encrypted_column() RETURNS trigger
SET search_path = pg_catalog, pg_temp
AS $enforce$
DECLARE
  col_name  text := TG_ARGV[0];
  col_value bytea;
  hmac_key  bytea;
  unchanged boolean;
BEGIN
  -- An UPDATE that leaves the encrypted value as it was is not re-checked, so a
  -- row written before a key rotation can still have its other columns updated.
  IF TG_OP = 'UPDATE' THEN
    EXECUTE format('SELECT ($1).%I IS NOT DISTINCT FROM ($2).%I', col_name, col_name)
      INTO unchanged USING NEW, OLD;
    IF unchanged THEN
      RETURN NEW;
    END IF;
  END IF;

  EXECUTE format('SELECT ($1).%I', col_name) INTO col_value USING NEW;
  IF col_value IS NULL THEN
    RETURN NEW;
  END IF;

  -- Read the column's current HMAC key from key_storage.
  SELECT ks.hmac_key INTO hmac_key
    FROM "encrypt".encryption_metadata em
    JOIN "encrypt".key_storage ks ON em.key_id = ks.id
   WHERE em.table_name = TG_TABLE_NAME AND em.column_name = col_name;

  IF hmac_key IS NULL THEN
    RAISE EXCEPTION 'No HMAC key is configured for %.%', TG_TABLE_NAME, col_name;
  END IF;

  IF length(col_value) < 65
     OR substring(col_value from 1 for 32) <> public.hmac(substring(col_value from 33), hmac_key, 'sha256'::text) THEN
    RAISE EXCEPTION 'Column %.% does not carry a valid HMAC tag (plaintext or tampered value)', TG_TABLE_NAME, col_name;
  END IF;

  RETURN NEW;
END;
$enforce$ LANGUAGE plpgsql;

COMMENT ON FUNCTION "encrypt".enforce_encrypted_column() IS 'aws-advanced-rust-driver-wrapper kms_encryption trigger v1';
```

### Updates after a key rotation

The trigger checks a value against the column's **current** HMAC key, and
rotating a column's data key also gives it a new HMAC key. Values written
before the rotation keep the previous key's HMAC tag, which is still valid
for them: the plugin reads them with the key they were written with.

So the trigger skips the check when an `UPDATE` leaves the encrypted value
unchanged. Without that, every update to a row written before the rotation,
even one that only changes another column, would be rejected until the row's
encrypted values were re-encrypted. A value that is new to the row (an
`INSERT`, or an `UPDATE` that changes the encrypted column) is still checked,
and must carry the current key's tag. The plugin always writes new values
with the current key it knows about.

A connection learns about a rotation when its metadata cache next refreshes.
Until then, it encrypts with the previous key, and the trigger rejects those
writes. Call `AwsClient::refresh_encryption_metadata()` on a connection to make
it pick up the new key immediately; other connections pick it up on their next
background refresh (`encryption_metadata_cache_refresh_interval`).

### Checking the installed version

The function records its version in a database comment:

```sql
SELECT obj_description('encrypt.enforce_encrypted_column'::regproc, 'pg_proc');
```

The current version is `aws-advanced-rust-driver-wrapper kms_encryption trigger v1`.


## Hardening the deployment

Three access-control boundaries do most of the work of keeping the encryption
meaningful: which KMS keys the application can reach, who can write the
metadata schema, and who can change the server-side trigger.

### Restrict the KMS keys the application can use

The plugin does not take the master key for a column from its own
configuration: it reads it from the column's `key_storage` row and asks KMS
to decrypt the data key under it. The plugin has no list of permitted master
keys, so it calls KMS with whatever master key the row names. The
application's IAM policy is therefore the control that keeps a changed row from
pointing the plugin at a key it should not use.

**Scope the application's IAM permissions to the keys your columns use.** Grant
the credentials the plugin runs under only the KMS actions they need, on the
specific master key ARN(s) the columns use, never `Resource: "*"`. Use a
distinct key per environment. This also blocks a key in another AWS account:
using one requires permission in your own account's policy as well as in that
key's policy.

At runtime the plugin only decrypts stored data keys, so the application's
role needs just `kms:Decrypt` on those keys:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "kms:Decrypt",
      "Resource": "arn:aws:kms:us-east-1:123456789012:key/1234abcd-12ab-34cd-56ef-1234567890ab"
    }
  ]
}
```

The administrative side (`aws_advanced_rust_wrapper_core::encryption`: creating master keys, turning
encryption on for a column, rotating data keys) additionally calls
`kms:GenerateDataKey`, `kms:CreateKey`, `kms:CreateAlias`, and
`kms:DescribeKey`. Run it under a separate, admin-only credential rather than
granting those actions to the application's runtime role.

Do not add a `kms:ViaService` condition to these policies. That condition
only matches requests an AWS service makes to KMS on your behalf, and the
plugin calls KMS directly from the application, so every `Decrypt` would be
denied.

### Restrict write access to the metadata schema

`encryption_metadata` records which columns are encrypted, and `key_storage`
holds each column's KMS-encrypted data key alongside its HMAC key (in the
clear). Anyone who can **write** those tables can defeat the protection:
substituting a known HMAC key lets them forge values that pass the
server-side trigger, and repointing a column at another master key the
application can use makes the plugin use that key. Whether the column holds
only ciphertext is only as strong as who can change `key_storage`.

At runtime the plugin only reads the metadata schema, so grant the
application's database role `SELECT` on it and nothing more. Reserve
`INSERT`/`UPDATE`/`DELETE` for the administrative role that runs
`aws_advanced_rust_wrapper_core::encryption`.

```sql
GRANT USAGE ON SCHEMA encrypt TO app_role;
GRANT SELECT ON ALL TABLES IN SCHEMA encrypt TO app_role;
REVOKE INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA encrypt FROM app_role;
```

The application's role does still need `SELECT` on `key_storage`, both to
read key material and because the server-side trigger reads the HMAC key as
the invoking user.

### Keep the application from turning off the trigger

The server-side trigger only protects a column while it stays in place and
unchanged. Some roles can switch it off, or get around it, without touching the
metadata schema:

- **The owner of a table** can disable or drop its triggers.
  `ALTER TABLE users DISABLE TRIGGER users_ssn_encrypted` turns the check off
  and needs no other privilege.
- **A role with the `TRIGGER` privilege on a table** can add a trigger of its
  own. One that runs after the HMAC check can replace the checked value with
  plaintext; PostgreSQL runs `BEFORE` triggers in name order.
- **The owner of the trigger function** can replace it with a version that
  accepts any value.
- **A superuser**, including the RDS master user (`rds_superuser`), can do all
  of the above, and can skip triggers for a whole session with
  `SET session_replication_role = replica`.

So create the encrypted tables, the trigger function, and the triggers as an
administrative role, and give the application's role only the data privileges
it needs on those tables. Do not run the application as the master user, and
run schema migrations under a different role from the application, because the
role that runs `CREATE TABLE` owns the table it creates.

```sql
-- The administrative role owns the table, and the application role can only use it.
GRANT SELECT, INSERT, UPDATE, DELETE ON users TO app_role;
GRANT USAGE ON SEQUENCE users_id_seq TO app_role;
```

### Encrypted values are not tied to their row

Each stored value is checked against its column's keys: its HMAC tag and its
AES-GCM authentication tag must both verify before it is decrypted. Nothing in
the value identifies the row it belongs to, though. An encrypted value copied
from one row into another row of the **same column** still verifies, is
accepted by the server-side trigger, and decrypts normally.

So anyone who can `UPDATE` a table with encrypted columns can move encrypted
values between its rows without holding any key. For example, they could copy
another user's encrypted SSN into their own row and then read it through the
application in plaintext, or overwrite a value with an older one. This
includes the application's own database role, and so any SQL injection in
the application. Moving a value into a **different** column does not work:
each column has its own data key and HMAC key, so the server-side trigger
refuses the write.

To limit the exposure:

- Grant `UPDATE` on tables with encrypted columns only to the roles that
  need it, and treat that privilege as sensitive.
- Keep SQL injection out of the application. Binding values, which the plugin
  already requires for writes to encrypted columns, does most of this.
- Where a value must provably belong to its row, have the application tie them
  together itself. For example, write the row's key as part of the value (such
  as `format!("{user_id}:{ssn}")`) and check it after reading.

