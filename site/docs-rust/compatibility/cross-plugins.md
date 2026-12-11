---
title: Cross-Plugin Compatibility
---

This page is part of the [Compatibility Guide](../compatibility) and explains compatibility between plugins. Combining plugins in one configuration is normal, but some plugins do not work correctly together, either because of a design constraint, a logical conflict, or because the combination is meaningless.

Legend: ✅ compatible · ❌ not compatible · a numbered footnote `[^n]` links to the reason in [Notes](#notes) · — same plugin

This is a lower-triangular matrix: **each plugin pair is shown only once.** To keep it compact, a pair appears in just one place — so a **blank cell does not mean "unknown."** If a cell is blank, find that pair the other way around: look up the *other* plugin's row and scan across to this plugin's column. Because the plugins are split across more than one table for width, the other orientation of a pair may also be in a different table below. Read a row against the columns; any reason a pair is incompatible is given as a numbered footnote in [Notes](#notes).


**Columns: `failover`, `gdb_failover`, `iam`, `aws_secrets_manager`**

| Plugin | `failover` | `gdb_failover` | `iam` | `aws_secrets_manager` | 
| --- | --- | --- | --- | --- | 
| [`failover`](../enhanced-failover) | — |  |  |  | 
| [`gdb_failover`](../using-plugins/gdb-failover) | ❌ [^1] | — |  |  | 
| [`iam`](../using-plugins/iam-authentication) | ✅ | ✅ | — |  | 
| [`aws_secrets_manager`](../using-plugins/aws-secrets-manager) | ✅ | ✅ | ❌ [^2] | — | 
| [`federated_auth`](../using-plugins/federated-auth) | ✅ | ✅ | ❌ [^2] | ❌ [^2] | 
| [`okta`](../using-plugins/okta-auth) | ✅ | ✅ | ❌ [^2] | ❌ [^2] | 
| [`initial_connection`](../using-plugins/initial-connection-strategy) | ✅ | ✅ | ✅ | ✅ | 
| [`bg`](../using-plugins/blue-green) | ✅ | ❌ [^3] | ✅ | ✅ | 
| [`auto_read_write_splitting`](../using-plugins/read-write-splitting) | ✅ | ✅ | ✅ | ✅ | 
| [`kms_encryption`](../using-plugins/kms-encryption) | ✅ | ✅ | ✅ | ✅ | 
| [`connection_lifetime`](../using-plugins/connection-lifetime) | ✅ | ✅ | ✅ | ✅ | 

**Columns: `federated_auth`, `okta`, `initial_connection`, `bg`**

| Plugin | `federated_auth` | `okta` | `initial_connection` | `bg` | 
| --- | --- | --- | --- | --- | 
| [`federated_auth`](../using-plugins/federated-auth) | — |  |  |  | 
| [`okta`](../using-plugins/okta-auth) | ❌ [^2] | — |  |  | 
| [`initial_connection`](../using-plugins/initial-connection-strategy) | ✅ | ✅ | — |  | 
| [`bg`](../using-plugins/blue-green) | ✅ | ✅ | ✅ | — | 
| [`auto_read_write_splitting`](../using-plugins/read-write-splitting) | ✅ | ✅ | ✅ | ✅ | 
| [`kms_encryption`](../using-plugins/kms-encryption) | ✅ | ✅ | ✅ | ✅ | 
| [`connection_lifetime`](../using-plugins/connection-lifetime) | ✅ | ✅ | ✅ | ✅ | 

**Columns: `auto_read_write_splitting`, `kms_encryption`, `connection_lifetime`**

| Plugin | `auto_read_write_splitting` | `kms_encryption` | `connection_lifetime` | 
| --- | --- | --- | --- | 
| [`auto_read_write_splitting`](../using-plugins/read-write-splitting) | — |  |  | 
| [`kms_encryption`](../using-plugins/kms-encryption) | ✅ | — |  | 
| [`connection_lifetime`](../using-plugins/connection-lifetime) | ✅ | ✅ | — | 

## Notes

[^1]: Both drive cluster failover; `gdb_failover` is the region-aware superset, so running both means two components contend over reconnection and topology.

[^2]: Only one authentication plugin may be enabled per connection. The `iam`, `aws_secrets_manager`, `federated_auth`, and `okta` plugins each set the connection credential, so enabling more than one conflicts.

[^3]: Meaningless: Blue/Green deployments are not supported on Aurora global databases.

