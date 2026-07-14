# MCP MySQL Change Script Generator

## Expectations and Design Plan

Status: Initial planning  
Target: A working first iteration that can inspect a MySQL database and generate a reviewable, safety-oriented SQL change package from a natural-language use case.

## 1. Purpose

This project will provide an MCP server that helps an AI client create MySQL data-change scripts using the schema of an accessible database.

Given a use case such as:

> Deactivate expired customer subscriptions and add a corresponding history record.

the server should inspect the relevant database objects and produce a coherent SQL package containing:

1. Pre-validation
2. Optional temporary-table preparation
3. Backup of affected data
4. Actual `INSERT`, `UPDATE`, or `DELETE` operations
5. Post-validation
6. Automatic rollback on failure
7. A guarded manual rollback script

The first iteration must be runnable end to end. It will connect to a real MySQL instance, expose MCP tools, inspect schema metadata, accept a structured change request, and generate SQL files. It will not automatically apply generated data changes.

## 2. First-Iteration Outcome

At the end of iteration one, a developer should be able to:

1. Configure a MySQL connection through environment variables.
2. Start the MCP server locally over standard input/output.
3. Ask an MCP client to list schemas and inspect tables.
4. Submit a natural-language use case with expected outcomes and constraints.
5. Receive a structured change plan based on actual database metadata.
6. Generate a complete, consistently formatted SQL change package.
7. Run deterministic safety validation against the generated package.
8. Save the package locally for database-administrator review.
9. Run automated tests against a disposable or dedicated test database.

The generated SQL must be useful and executable after human review. A mock-only demonstration does not satisfy the first-iteration goal.

## 3. Scope

### Included in iteration one

- Python-based MCP server
- MySQL 8.x as the initial database target
- Read-only schema discovery
- Table, column, primary-key, unique-key, index, and foreign-key discovery
- Limited, explicitly requested sample-row retrieval
- Generation of data-change packages for `INSERT`, `UPDATE`, and `DELETE`
- Single-table and straightforward multi-table changes
- Transactional stored procedures for the actual data change
- Pre-validation and post-validation assertions
- Optional temporary tables
- Persistent typed backup tables
- Automatic rollback through a MySQL exception handler
- Separate guarded manual rollback SQL
- Change identifiers and basic execution audit metadata
- Static safety checks
- Unit and MySQL integration tests
- Documentation and one working example

### Excluded from iteration one

- Automatic execution of generated change packages
- Automatic manual rollback execution
- Production credential management
- DDL migrations against application tables
- Cross-database or cross-server transactions
- Stored functions and triggers as generated change mechanisms
- Support for databases other than MySQL
- A browser-based user interface
- Fully autonomous interpretation of vague business rules
- Guaranteed optimization for very large datasets

These exclusions keep the first version safe while still producing a genuinely usable model.

## 4. Safety Expectations

The server must follow these rules:

- Schema discovery uses a read-only MySQL account.
- Generated SQL is never executed by the first-iteration MCP server.
- Secrets must come from environment variables or a local uncommitted environment file.
- Connection details and sampled values must not be logged by default.
- Sample-data tools require an explicit table, column list, and small row limit.
- Sensitive columns can be denied or masked through configuration.
- Every generated `UPDATE` and `DELETE` must have a constrained predicate.
- Expected row counts or bounded row-count conditions must be declared.
- Post-validation must occur before `COMMIT`.
- Any validation failure must raise `SIGNAL SQLSTATE '45000'`.
- Every procedure must declare an `EXIT HANDLER FOR SQLEXCEPTION` that rolls back and rethrows the error.
- DDL for permanent objects must not appear inside the transactional procedure.
- A unique change ID must prevent accidental duplicate backup or application.
- Multi-table operations must respect foreign-key dependency order.

## 5. Important MySQL Transaction Constraint

MySQL DDL operations such as normal `CREATE TABLE`, `ALTER TABLE`, and `DROP TABLE` cause implicit commits. Therefore, a permanent backup table cannot safely be created inside the same atomic transaction as the data mutation.

The generated package will separate backup-table setup from the stored procedure:

1. `01_backup_setup.sql` creates any required permanent backup and audit tables.
2. The procedure starts a transaction.
3. It locks and validates the target rows.
4. It inserts before-images into the already existing backup table.
5. It performs the actual DML.
6. It performs post-validation.
7. It commits the backup rows and data mutation together.

If the procedure fails, both the mutation and the backup inserts are rolled back. If it succeeds, the backup remains available for a later manual rollback.

Temporary tables may be created inside the procedure when they simplify a repeated target set. They must be session-local and must not replace persistent backups.

## 6. System Architecture

```text
MCP client / AI host
        |
        | MCP tool calls
        v
Python MCP server
  +-- Configuration and policy
  +-- MySQL metadata repository (read-only)
  +-- Change request models
  +-- Change planner
  +-- SQL package generator
  +-- Static safety validator
  +-- Local package writer
        |
        | read-only SQL
        v
MySQL information_schema + selected application tables
```

The model interprets the use case, but deterministic application code owns:

- Metadata retrieval
- Input and output schemas
- Required SQL sections
- File naming
- Transaction scaffolding
- Safety-policy enforcement
- Template rendering

This division prevents the model from silently omitting critical safety components.

## 7. Proposed Project Layout

```text
.
+-- planning/
|   +-- expectations-and-design.md
+-- src/
|   +-- mysql_change_mcp/
|       +-- __init__.py
|       +-- server.py
|       +-- config.py
|       +-- models.py
|       +-- db/
|       |   +-- connection.py
|       |   +-- metadata.py
|       +-- planning/
|       |   +-- planner.py
|       +-- generation/
|       |   +-- generator.py
|       |   +-- templates/
|       +-- validation/
|       |   +-- policies.py
|       |   +-- validator.py
|       +-- storage/
|           +-- package_writer.py
+-- tests/
|   +-- unit/
|   +-- integration/
|   +-- fixtures/
+-- examples/
|   +-- subscription_deactivation/
+-- generated/
|   +-- .gitkeep
+-- .env.example
+-- .gitignore
+-- pyproject.toml
+-- README.md
```

The exact package name may change during scaffolding, but component boundaries should remain.

## 8. Core Data Models

### Change request

The MCP boundary should accept a structured request even when the user begins with natural language:

```json
{
  "change_id": "CHG_20260714_001",
  "use_case": "Deactivate expired subscriptions and create history rows",
  "database": "application_db",
  "candidate_tables": ["subscription", "subscription_history"],
  "operation_types": ["update", "insert"],
  "expected_effect": {
    "minimum_rows": 1,
    "maximum_rows": 1000
  },
  "business_invariants": [
    "Only active expired subscriptions are changed",
    "Every changed subscription receives one history row"
  ],
  "requested_by": "developer"
}
```

### Change plan

Before SQL generation, the server should produce a reviewable plan:

```json
{
  "change_id": "CHG_20260714_001",
  "target_tables": ["subscription", "subscription_history"],
  "target_keys": ["subscription.subscription_id"],
  "selection_predicate": "status = 'ACTIVE' AND expires_at < CURRENT_TIMESTAMP",
  "lock_strategy": "SELECT target primary keys FOR UPDATE",
  "backup_tables": ["ops_backup.subscription_before_image"],
  "operations": [
    "Insert subscription history rows",
    "Update subscription status"
  ],
  "pre_validations": [],
  "post_validations": [],
  "manual_rollback_strategy": "Restore only rows still matching the expected post-change state",
  "assumptions": [],
  "warnings": []
}
```

Generation should stop if required keys, predicates, expected outcomes, or rollback information cannot be determined safely.

## 9. MCP Tool Contract

Iteration one should expose these tools.

### `list_schemas`

Returns schemas visible to the configured read-only account, excluding system schemas by default.

### `list_tables`

Returns tables and views in an allowed schema.

### `describe_tables`

Returns columns, data types, nullability, defaults, keys, indexes, foreign keys, and relevant table metadata for one or more tables.

### `get_table_relationships`

Returns foreign-key relationships for the requested tables and their immediate dependencies.

### `get_sample_rows`

Returns a small, policy-controlled sample for explicitly requested columns. This tool is optional at deployment time and disabled by default.

### `create_change_plan`

Accepts a structured request plus referenced schema metadata and returns a normalized plan, assumptions, and unresolved safety questions.

In the first implementation, the AI client may formulate parts of the plan. The server must validate the resulting structure against real metadata.

### `generate_change_package`

Accepts an approved change plan and renders the SQL package. It must reject incomplete or metadata-inconsistent plans.

### `validate_change_package`

Parses and checks a generated package, returning errors, warnings, and a machine-readable validation report.

### `write_change_package`

Writes a validated package under `generated/<change_id>/`. It must reject unsafe paths and must not overwrite an existing package unless explicitly requested.

## 10. Generated Package Contract

Each generated change should contain:

```text
generated/<change_id>/
+-- manifest.json
+-- 00_review.md
+-- 01_backup_setup.sql
+-- 02_procedure.sql
+-- 03_execute.sql
+-- 04_post_validation.sql
+-- 05_manual_rollback.sql
+-- validation-report.json
```

### `manifest.json`

Contains the change ID, database, referenced schema snapshot or hash, target tables, expected row bounds, generated timestamp, generator version, file checksums, assumptions, and warnings.

### `00_review.md`

Explains the requested change, target rows, operation order, locks, backups, validations, known risks, and manual review checklist.

### `01_backup_setup.sql`

Creates typed persistent backup tables and supporting indexes outside the change transaction. It must be idempotent where practical.

### `02_procedure.sql`

Creates the stored procedure with the complete transactional workflow.

### `03_execute.sql`

Contains the explicit `CALL` statement. Keeping execution separate makes accidental application less likely.

### `04_post_validation.sql`

Contains read-only validation queries that an operator can run after successful execution. Equivalent critical checks must also occur inside the procedure before commit.

### `05_manual_rollback.sql`

Contains a separate, commented-by-default rollback transaction. It must verify the current post-change state before restoring backup rows so that it does not overwrite later legitimate changes.

## 11. Stored Procedure Template

The generator should follow this logical structure:

```sql
DELIMITER $$

DROP PROCEDURE IF EXISTS apply_CHG_20260714_001$$
CREATE PROCEDURE apply_CHG_20260714_001()
BEGIN
    DECLARE v_target_count BIGINT DEFAULT 0;
    DECLARE v_affected_count BIGINT DEFAULT 0;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        RESIGNAL;
    END;

    START TRANSACTION;

    -- Guard against duplicate successful application.
    -- Materialize and lock the exact target set.
    -- Run pre-validation assertions.
    -- Insert typed before-images into persistent backup tables.
    -- Perform ordered INSERT/UPDATE/DELETE operations.
    -- Compare affected row counts with the target set.
    -- Run business-invariant post-validation.
    -- Record successful execution metadata.

    COMMIT;
END$$

DELIMITER ;
```

`DROP PROCEDURE IF EXISTS` is deployment DDL and therefore remains outside the procedure transaction.

## 12. Backup and Rollback Design

Iteration one will use typed backup tables rather than a single generic JSON-only backup table.

Each before-image should include:

- Backup row identifier
- Change ID
- Backup timestamp
- Original primary key
- Original values required for restoration
- Optional JSON copy of the complete original row
- Unique constraint on change ID plus original key

The manual rollback must:

1. Start its own transaction.
2. Verify that the change audit record exists and is marked successful.
3. Lock the currently affected rows.
4. Verify that those rows still match the expected post-change state.
5. Refuse rollback if later changes are detected.
6. Optionally capture the current state as a rollback-before-image.
7. Restore or delete rows in foreign-key-safe order.
8. Validate counts and business invariants.
9. Commit only after all checks pass.
10. Roll back and rethrow on any error.

## 13. Static Validation Policy

The validator should report errors for:

- Unknown schemas, tables, or columns
- Missing or ambiguous primary keys on mutated rows
- Unconstrained `UPDATE` or `DELETE`
- Missing row-count expectations
- Missing pre-validation or post-validation
- Missing exception handler, rollback, or commit
- Post-validation placed after commit
- Permanent DDL inside the transactional procedure
- Backup columns insufficient for restoration
- Duplicate or invalid change identifiers
- Unsafe dynamic SQL
- Multi-table order that conflicts with foreign keys
- Manual rollback without a current-state guard
- A generated script that attempts to modify a disallowed schema

Warnings should cover:

- Predicates without supporting indexes
- Large allowed row ranges
- Use of nullable matching columns
- Tables with triggers
- Possible lock escalation or long transaction duration
- Time-dependent predicates
- Incomplete sample-data evidence

For iteration one, validation can combine structured-plan checks, targeted SQL parsing, and conservative text/AST policies. A parser alone must not be treated as proof that a database change is safe.

## 14. Configuration

Expected environment variables:

```dotenv
MYSQL_HOST=127.0.0.1
MYSQL_PORT=3306
MYSQL_USER=mcp_schema_reader
MYSQL_PASSWORD=change-me
MYSQL_DATABASE=application_db
MYSQL_ALLOWED_SCHEMAS=application_db,ops_backup
MYSQL_CONNECT_TIMEOUT_SECONDS=5
MCP_ENABLE_SAMPLE_ROWS=false
MCP_SAMPLE_ROW_LIMIT=10
MCP_OUTPUT_DIRECTORY=generated
MCP_LOG_LEVEL=INFO
```

The implementation must validate configuration at startup and display actionable errors without printing secrets.

## 15. Implementation Plan

### Phase 1: Project skeleton and runnable server

- Create Python package and dependency configuration.
- Add environment-based configuration.
- Start an MCP server over stdio.
- Implement a health/version tool.
- Add structured logging that is safe for stdio MCP transport.
- Add unit-test setup.

Deliverable: an MCP client can start the server and call a basic tool.

### Phase 2: MySQL metadata access

- Implement pooled or managed MySQL connections.
- Enforce allowed-schema policy.
- Add schema, table, column, index, and foreign-key queries.
- Add optional masked sampling.
- Create integration-test schema and fixtures.

Deliverable: MCP tools return accurate metadata from a test MySQL database.

### Phase 3: Change models and planning validation

- Define typed request and plan models.
- Validate referenced objects against discovered metadata.
- Derive dependency order where deterministic.
- Identify missing decisions and unsafe assumptions.
- Serialize an approved plan reproducibly.

Deliverable: a representative use case becomes a valid, reviewable plan.

### Phase 4: SQL package generation

- Add deterministic templates for backup setup, procedure, execution, validation, and rollback.
- Support single-table update first.
- Add insert, delete, and straightforward multi-table patterns.
- Generate manifest and review documentation.
- Add local package writer with path protections.

Deliverable: the example use case produces all required files.

### Phase 5: Safety validator

- Implement required-section and transaction checks.
- Validate identifiers against the schema snapshot.
- Check row guards, backups, rollback coverage, and operation ordering.
- Emit machine-readable and human-readable reports.
- Block package writing when errors remain.

Deliverable: intentionally unsafe fixtures are rejected and valid fixtures pass.

### Phase 6: End-to-end proof

- Start a disposable MySQL 8 instance or use a dedicated integration database.
- Install backup setup and generated procedure.
- Verify a successful change.
- Force a post-validation failure and verify automatic rollback.
- Run the guarded manual rollback after a successful change.
- Verify refusal when a row has changed after application.
- Document local setup and MCP-client configuration.

Deliverable: repeatable demonstration of success, automatic rollback, and safe manual rollback.

## 16. Acceptance Criteria for Iteration One

Iteration one is complete only when all of the following are demonstrated:

- The server starts through a documented command.
- An MCP client can call every documented iteration-one tool.
- Metadata comes from a live MySQL 8 database, not hard-coded fixtures.
- A natural-language use case can be represented as a validated change request and plan.
- The generator produces all files defined by the package contract.
- Generated SQL uses actual tables, columns, keys, and relationships.
- A successful procedure commits the expected changes and backups.
- A forced SQL or post-validation error leaves application data unchanged.
- Manual rollback restores a successful change when the current-state guard passes.
- Manual rollback refuses to overwrite a later change.
- Unsafe update/delete fixtures are rejected by static validation.
- Unit tests and integration tests run through documented commands.
- No database password or sampled sensitive value is written to logs or generated files.

## 17. Testing Strategy

### Unit tests

- Configuration parsing and secret-safe errors
- Identifier quoting and validation
- Schema allow-list enforcement
- Metadata-to-model mapping
- Change-plan validation
- Template rendering
- Required SQL-section detection
- Unsafe predicate detection
- Backup and rollback coverage
- Output-path protections

### Integration tests

- MySQL connection lifecycle
- Metadata discovery
- Single-table update success
- Insert plus update across related tables
- Delete with backup and restore
- Pre-validation failure
- Post-validation failure and automatic rollback
- Duplicate change-ID rejection
- Manual rollback success
- Manual rollback refusal after intervening modification

### Golden-file tests

Representative approved plans should render stable expected SQL packages. Golden files make template changes visible during review.

## 18. Operational Expectations

- Generated changes should be reviewed and version-controlled before use.
- The operator should run the package against a staging database first.
- Execution should use a different database identity from the MCP schema reader.
- Long-running or high-row-count changes require an explicit operational plan.
- Backup retention and cleanup are operator-controlled; iteration one will not automatically delete backups.
- Generated timestamps and IDs must use an unambiguous convention, preferably UTC for audit data.

## 19. Deferred Design Decisions

The following should be revisited after the working model is proven:

- Adding an approval-gated execution tool
- Separating reader, deployer, and executor identities in MCP configuration
- Generic JSON backup storage versus typed backups
- Database-native dry-run or `EXPLAIN` integration
- Large-table batching and resumable changes
- Richer trigger and generated-column analysis
- Schema drift detection immediately before execution
- Signed manifests and approval records
- Additional database engines
- A user interface for reviewing and approving generated plans

## 20. Initial Technical Choices

Unless implementation reveals a blocker, iteration one should begin with:

- Python 3.12+
- The current supported Python MCP SDK
- Pydantic models for MCP inputs, plans, and reports
- `mysql-connector-python` for MySQL connectivity
- Jinja-based SQL templates with strict undefined-variable handling
- `pytest` for unit and integration tests
- A MySQL 8 container or developer-provided test instance for end-to-end verification
- `sqlglot` only where its MySQL parsing behavior is verified, supplemented by explicit safety policies

Dependency versions should be selected and pinned during scaffolding after checking current SDK compatibility.

## 21. Definition of the Working Model

The first iteration is not merely a prompt that emits SQL. It is a running MCP server backed by live schema discovery and deterministic safeguards.

Its minimum demonstration scenario is:

1. Discover `subscription` and `subscription_history` from MySQL.
2. Build a plan to deactivate eligible subscriptions and insert history records.
3. Generate the full change package.
4. Validate the package.
5. Install and call it on the test database under operator control.
6. Show correct commit on success.
7. Show automatic rollback on forced failure.
8. Show guarded manual rollback after success.

Once this works repeatably, execution automation and more complex change patterns can be designed from evidence rather than assumptions.
