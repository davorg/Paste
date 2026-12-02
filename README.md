# Paste

A pastebin written in Perl using Dancer2.

Based on a seemingly-abandoned Dancer version found at
https://github.com/djanatyn/perlpaste

## Database options for cloud deployment

Paste currently connects to `paste.db` using SQLite. The `pastes` table has
an automatically assigned integer key, a title and paste text; the application
creates records and looks them up by key. A container's local filesystem
should not be assumed to survive replacement or be shared between replicas,
so a deployment would need persistent shared storage or an external database.

| | Managed PostgreSQL (e.g. Neon) | Managed NoSQL (e.g. Amazon DynamoDB) |
| --- | --- | --- |
| Fit | SQL and DBIx::Class are close to the current model. PostgreSQL supports generated integer keys, constraints and transactions. | Key-based reads and writes fit the current access pattern. A managed service can scale without managing database servers. |
| Changes | Requires a PostgreSQL driver, configurable connection, PostgreSQL schema and data migration. Connection limits, pooling and idle compute behaviour need consideration. | Requires replacing the DBIx::Class storage operations with a service client and designing a key-generation strategy. Preserving numeric URLs requires concurrency-safe allocation or a separate mapping. |
| Constraints | An external SQL connection adds network latency and provider availability and cost considerations. | DynamoDB limits each item to 400 KB, including attribute names and values, so large pastes would need rejection or separate object storage. Different query patterns can require indexes and data-model changes. |
| Operations | Neon offers PostgreSQL, connection pooling and backups; its scale-to-zero behaviour and plan limits should be checked for the expected workload. The team already uses Neon for AdServer. | DynamoDB offers managed capacity and backups, but capacity mode, request and storage charges, IAM permissions and AWS coupling need consideration. |

Both options require credentials to be kept outside the image and source
tree, transport security, access controls, monitoring, and a tested backup
and restore process. Compare current pricing and limits against expected
paste sizes, traffic and retention before choosing a plan.

**Recommendation:** investigate Neon/PostgreSQL first. It keeps the existing
relational model and numeric URL scheme with fewer application changes, and
there is already team experience with the provider. DynamoDB is a plausible
alternative for simple key-value access, but its item-size limit and key
allocation require explicit design decisions. This is a recommendation, not
an implemented migration.

A PostgreSQL migration should create the table, copy existing rows while
preserving `pastekey` values, and advance the generated-key sequence beyond
the largest copied key. Verify existing links, new inserts, Unicode and large
pastes, and backup/restore before switching over. Plan a write freeze or
other consistent cutover, and retain a rollback copy of the SQLite database.
Configure and protect the connection separately for each environment rather
than embedding credentials in the container.

References: [Neon connection pooling](https://neon.com/docs/connect/connection-pooling),
[Neon scale to zero](https://neon.com/docs/introduction/scale-to-zero),
[DynamoDB constraints](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Constraints.html),
and [DynamoDB pricing](https://aws.amazon.com/dynamodb/pricing/).
Provider documentation and pricing could not be independently checked during
this investigation; confirm current details before committing to a provider.
