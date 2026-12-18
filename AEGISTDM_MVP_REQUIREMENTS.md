# AegisTDM --- Product Requirements Document (MVP)

**Document type:** Product Requirements Document (PRD)\
**Version:** 1.0\
**Status:** Consolidated MVP baseline --- decisions confirmed during
product requirements review\
**Date:** 18 December 2026\
**Product:** AegisTDM\
**Category:** AI-powered Test Data Management (TDM) platform\
**Initial industry context:** Banking\
**Primary AI assistant:** Mira

------------------------------------------------------------------------

## 1. Purpose of this document

This document records the agreed product requirements and scope for the
AegisTDM Minimum Viable Product (MVP). It is the reference baseline for
product design, engineering, implementation planning, testing and future
scope decisions.

The MVP consists of **six connected workflow stages**, supported by
Mira, reusable configuration libraries, dataset management, delivery
integrations, collaboration, security and governance.

This document distinguishes:

-   **Confirmed MVP requirements:** explicitly agreed product behaviour.
-   **Future scope:** intentionally excluded from the current MVP.
-   **Open implementation decisions:** details that still require
    technical definition. These must not be silently guessed by an
    implementation agent.

The requirements describe intended product behaviour. They do not claim
that every capability is already implemented or verified in the current
application.

## 2. Product vision and objectives

AegisTDM helps teams understand requirements, design test scenarios,
configure data schemas, generate realistic relational test data,
validate the data and deliver it to test environments and CI/CD
workflows.

The product must make complex test-data workflows understandable and
configurable without requiring users to write code.

### 2.1 Core objectives

1.  Convert requirements and business scenarios into structured,
    editable test scenarios.
2.  Use Mira to assist with requirement understanding, scenario design,
    schema analysis, business-rule recommendations and explanations.
3.  Generate realistic multi-table relational test data.
4.  Support positive, negative and boundary data conditions.
5.  Validate generated data and automatically repair noncompliant
    positive records.
6.  Support both synthetic data generation and production-data
    masking/anonymisation.
7.  Save, version, reuse and govern schemas, business rules, project
    templates and datasets.
8.  Deliver validated datasets to configured test environments and CI/CD
    pipelines.
9.  Display delivery and external test-execution results.
10. Support collaboration and controlled access within one company.

### 2.2 Product principles

-   **One integrated workflow:** the six stages share project context
    and persisted data.
-   **Mira-powered intelligence:** Mira is an intelligence layer across
    the product, not merely a standalone chatbot.
-   **User control:** Mira recommends and explains; users decide whether
    to apply recommendations or configuration changes.
-   **No-code configuration:** business users and QA users must not need
    to write code to create custom business rules.
-   **Deterministic data operations:** actual record generation,
    relationship enforcement and validation use controlled application
    logic, not free-form LLM output.
-   **Traceability:** requirements, scenarios, schemas, rules, datasets,
    versions, validation results, deliveries and test executions remain
    linked.
-   **Security by design:** sensitive data, credentials, project
    permissions and delivery destinations are protected.
-   **MVP discipline:** do not introduce future-phase features or
    unnecessary enterprise complexity into the current MVP.

## 3. Users and initial operating model

### 3.1 Initial organisation scope

-   The MVP is for **one company/organisation**.
-   Multiple users within that company are supported.
-   Project-level access and Role-Based Access Control (RBAC) are
    required.
-   Multi-tenancy, organisation switching and multi-company
    administration are out of scope for the MVP.
-   The architecture should avoid unnecessary choices that would prevent
    future expansion, but future multi-tenancy must not delay the MVP.

### 3.2 Initial roles

  -----------------------------------------------------------------------
  Role                                Intended responsibility
  ----------------------------------- -----------------------------------
  Admin                               Manage users, roles, permissions,
                                      integrations and global settings

  Project Manager                     Manage assigned projects, project
                                      configuration, members and
                                      resources

  QA Engineer                         Work with requirements, scenarios,
                                      schemas, rules, generation,
                                      validation and delivery

  Viewer                              View authorised projects, datasets,
                                      reports and execution results
  -----------------------------------------------------------------------

RBAC must be enforced by the backend/service layer, not only by hiding
frontend controls. Project-level permissions must be respected by Mira,
search, notifications, reports, exports and integrations.

Administrators may need configurable permissions beyond the initial role
presets. The precise permission matrix remains an implementation-design
item.

## 4. Product workflow overview

AegisTDM's primary workflow is:

1.  Scenario Input
2.  Scenario Design
3.  Schema Discovery & Configuration
4.  Data Generation
5.  Data Validation
6.  Dataset Delivery

The workflow is connected. Information created or confirmed in one stage
must be available to downstream stages without requiring users to
re-enter it.

### 4.1 Banking-first MVP context

-   Banking is the default and only predefined industry context exposed
    in the initial MVP.
-   Do not show an industry-selection or industry-preview screen during
    project creation.
-   Banking schemas, presets and examples are available by default.
-   Users may still create, upload, edit and reuse custom schemas and
    custom business rules.
-   Additional predefined industry packs and industry selection are
    future enhancements.
-   The longer-term product direction may support other industries; the
    MVP must not be presented as a permanent BFSI-only product.

------------------------------------------------------------------------

# 5. Functional requirements --- six workflow stages

## 5.1 Stage 1 --- Scenario Input

### Objective

Allow users to provide business requirements and feature context to Mira
so that it can understand the requested behaviour, identify missing
information and prepare structured input for scenario design.

### Functional requirements

Users must be able to:

-   Enter business scenarios, feature descriptions, user stories or
    requirement text manually.
-   Upload requirement documents.
-   Upload multiple documents in one input session.
-   Combine uploaded document content with additional manual
    instructions.
-   See the names of uploaded files.
-   Remove files before analysis.
-   Review which input sources were included in the analysis.
-   Ask Mira to analyse the combined input.
-   Review Mira's analysis and identified information gaps.

### Document handling

The initial supported requirement-document formats are:

-   PDF (`.pdf`)
-   Microsoft Word (`.docx`)
-   Plain text (`.txt`)
-   Markdown (`.md`)

The application must extract the actual text from each supported file.
Mira must receive and analyse extracted document content, not merely
filenames or file metadata.

The system must:

-   Validate file type and size.
-   Apply reasonable configurable file-size and input-length limits.
-   Handle unsupported, empty, malformed, encrypted or unreadable files
    with clear messages.
-   Report extraction failures without silently omitting content.
-   Allow users to remove an unsuccessful file and continue with other
    valid inputs.
-   Combine successfully extracted document text with manually entered
    context.
-   Persist the requirement context and Mira analysis for downstream
    workflow stages.

### Mira analysis output

Mira should structure its analysis to include, where supported by the
input:

-   Requirement summary.
-   Business objective and scope.
-   Identified entities and data concepts.
-   Business rules and constraints.
-   Explicit assumptions found in the input.
-   Missing information and clarification questions.
-   Potential ambiguities or contradictions.
-   Candidate positive, negative and boundary conditions.
-   Data conditions relevant to later schema and generation stages.

Mira must distinguish facts stated in the source from assumptions or
recommendations. It must not invent missing business requirements.

### Acceptance criteria

-   A user can provide manual input without uploading a file.
-   A user can upload supported documents without manually copying their
    contents.
-   A user can combine documents and manual instructions.
-   The extracted content---not only the filenames---is used in Mira
    analysis.
-   Invalid or unreadable files produce actionable errors.
-   The analysed requirement context is saved and available in Stage 2
    and later stages.
-   Mira's output is not a hardcoded demo response or simulated
    timer-based result.

## 5.2 Stage 2 --- Scenario Design

### Objective

Generate and manage test scenarios based on the requirement context and
Mira's analysis.

### Functional requirements

Mira must generate scenarios in three categories:

-   Positive scenarios.
-   Negative scenarios.
-   Boundary scenarios.

Users must be able to:

-   Review generated scenarios.
-   Edit scenarios.
-   Add scenarios manually.
-   Delete scenarios.
-   Select one or more scenarios for data generation.
-   See each scenario's category and relevant details.
-   Retain scenario context when moving to schema discovery and data
    generation.

Scenario details should support, where relevant:

-   Scenario title.
-   Description.
-   Category.
-   Preconditions.
-   Input/data conditions.
-   Expected result.
-   Source requirement or traceability reference.

### Workflow rules

-   Scenario selection is a user decision.
-   There is no formal scenario approval workflow in the MVP.
-   Do not add approval statuses, approval queues or mandatory approver
    roles.
-   Mira-generated scenarios must become editable application data, not
    remain only in a transient chat response.
-   Selected scenarios must be persisted and passed to Stage 3 and Stage
    4.

### Acceptance criteria

-   Positive, negative and boundary scenarios can be generated.
-   All generated scenarios can be edited, added to or deleted.
-   Users can select multiple scenarios.
-   Only selected scenarios are used as the intended input for
    subsequent generation.
-   No formal approval workflow blocks progression.

## 5.3 Stage 3 --- Schema Discovery & Configuration

### Objective

Allow users to select, create, upload and configure schemas, then use
Mira to identify the data structures needed for selected scenarios.

### Schema sources

Users must be able to:

1.  Select predefined Banking schemas.
2.  Create a custom schema from scratch.
3.  Upload an existing schema.
4.  Edit an existing predefined schema or custom schema.
5.  Save custom schemas to the reusable Schema Library.
6.  Reuse saved schemas in different projects.

### Practical schema upload formats

The product should support practical schema inputs, including:

-   SQL DDL (`.sql`)
-   JSON (`.json`)
-   Excel (`.xlsx`, `.xls`)
-   CSV (`.csv`)
-   XML (`.xml`)
-   YAML (`.yaml`, `.yml`)

A format should be advertised as supported only when its parser is
implemented and tested. Different formats may express different levels
of schema detail. The application must report unsupported constructs or
incomplete parsing rather than silently discarding information.

### Multiple-file upload and schema combination

Users must be able to upload multiple schema files and combine their
discovered structures into one schema configuration.

The system must:

-   Parse files independently.
-   Identify tables, fields/columns and data types.
-   Identify primary keys and foreign keys where represented.
-   Identify relationships where represented or reliably inferable.
-   Detect duplicate tables.
-   Detect conflicting table or column definitions.
-   Detect inconsistent or unresolved relationships.
-   Present conflicts for user review.
-   Never silently overwrite conflicting definitions.
-   Allow users to edit the combined schema before saving it.

### Mira schema analysis

Mira must analyse the selected scenarios against the selected schema
and:

-   Identify relevant tables.
-   Identify relevant fields/columns.
-   Identify primary keys and foreign keys.
-   Identify relationships between tables.
-   Explain why each identified table, field or relationship is required
    for the selected scenarios.
-   Identify missing or ambiguous schema information.
-   Explain potential schema gaps or incompatibilities.
-   Recommend a configuration for user review.

Users must be able to review and modify the proposed configuration.

Mira's recommendations must not silently change the schema. No manual
field-to-field mapping workflow is required as a product concept; the
intended experience is scenario-aware schema discovery and
configuration.

### Schema Library and versioning

The Schema Library must support:

-   Save and reuse custom schemas across projects.
-   Name and describe schemas.
-   Edit, duplicate and manage saved schemas.
-   Version history.
-   Change summaries.
-   Version comparison.
-   Restore an earlier version.
-   Preserve version history when restoring; restoration creates a new
    version rather than deleting later history.
-   Preserve existing project configurations when a library schema
    changes.
-   Require an explicit user action to update a project to a newer
    schema version.

### Acceptance criteria

-   Preset, custom-created and uploaded schemas can be selected for a
    project.
-   Multiple uploaded schema files can be combined.
-   Conflicts are visible and user-resolvable.
-   Mira explains why tables, fields and relationships are relevant.
-   The user can edit and save the final schema configuration.
-   The same custom schema can be reused in another project.
-   Schema version restoration does not silently alter existing
    projects.

## 5.4 Stage 4 --- Data Generation

### Objective

Generate realistic, configurable, multi-table relational test datasets
from selected scenarios, schema configuration and business rules.

### Record-count model --- confirmed decision

**The requested record count and the default 25% buffer apply to
root-table records only.**

Example:

  -----------------------------------------------------------------------
  Calculation                                                       Count
  ------------------------------ ----------------------------------------
  Requested root records                                              100

  Default buffer                                                      25%

  Target root records                                                 125

  Child-table records                   Generated according to configured
                                          relationships and cardinalities
  -----------------------------------------------------------------------

Rules:

-   The user configures the requested root-record count.
-   The default buffer is 25%.
-   The target root-record count is the requested count plus the
    configured buffer.
-   The buffer is not independently applied to every child table.
-   Child records are generated according to schema relationships,
    configured cardinalities and applicable business rules.
-   Child-table counts may be greater than or less than root-table
    counts.
-   Do not force every table to contain the same number of records.
-   Do not validate the flattened total row count as if it were the
    root-record target.
-   The product must identify the root table for a generation
    configuration.

The exact rounding rule for fractional buffer calculations remains to be
defined.

### Distribution model --- confirmed decision

Positive, negative and boundary percentages apply to the **target
root-record count after the buffer**.

Example: 100 requested root records, 25% buffer, and a 60/20/20
distribution:

  Category     Percentage   Root records
  ---------- ------------ --------------
  Positive            60%             75
  Negative            20%             25
  Boundary            20%             25
  Total              100%            125

Rules:

-   Users configure positive, negative and boundary percentages.
-   Percentages apply to root records, not independently to every child
    table.
-   The three percentages must total 100%.
-   Child records are generated in accordance with their parent records,
    relationships and applicable rules.
-   The application must make the distribution basis clear in the UI.

### Business-rule sources

Users must be able to:

-   Select preset business rules.
-   Create custom business rules using a no-code builder.
-   Apply custom rules to positive, negative and boundary data.
-   Save reusable business-rule templates.
-   Reuse saved templates across projects.
-   Edit, duplicate, enable/disable and manage rules.
-   Review Mira's rule recommendations before applying them.

### No-code custom business-rule builder

Users must never be required to write code to create a custom business
rule.

The rule builder should provide visual controls for:

-   Rule name and description.
-   Data category: positive, negative or boundary.
-   Table selection.
-   Field/column selection based on the selected schema.
-   Condition/operator selection appropriate to the field data type.
-   Comparison value, range or other supported parameter.
-   Multiple conditions using AND/OR combinations where supported.
-   Rule activation/deactivation.
-   Rule validation and clear error messages.
-   Save, edit, duplicate and delete actions.

Example:

  Setting     Example
  ----------- ----------------------------
  Category    Positive
  Table       Customer
  Field       CIBIL Score
  Condition   Greater than or equal to
  Value       750
  Rule name   Eligible for personal loan

The available operators must depend on data type. For example, numeric
fields should support numeric comparisons, dates should support date
comparisons and text fields should support appropriate text conditions.

The exact first-release operator catalogue and supported nesting depth
for compound rules remain implementation details to define.

### Positive, negative and boundary rule behaviour

-   **Positive rules:** Generated records must comply with applicable
    positive rules. Noncompliant records are corrected or regenerated by
    the validation workflow.
-   **Negative rules:** Apply intentional conditions that violate the
    selected target business rule. These violations must be identified
    as expected negative conditions.
-   **Boundary rules:** Generate edge-case values or conditions at,
    immediately below or immediately above relevant boundaries as
    configured.
-   A rule must clearly identify its intended category and target.
-   Preserve unrelated schema constraints and PK/FK integrity unless a
    rule explicitly and intentionally targets a relationship or
    integrity condition.

### Mira's business-rule intelligence

Mira must:

-   Recommend relevant preset business rules.
-   Recommend relevant saved custom business rules.
-   Base recommendations on selected scenarios and schema.
-   Categorise recommendations as positive, negative or boundary.
-   Explain why each recommendation is relevant.
-   Identify affected tables and fields.
-   Allow users to accept, reject or modify each recommendation.
-   Never apply a recommendation without user confirmation.

Before generation, Mira must identify:

-   Potentially missing business rules.
-   Conflicting rules.
-   Rules that may be incompatible with selected scenarios.
-   Rules that may be incompatible with the selected schema.
-   Potential effects on generated data.

Mira must explain the issue and recommend possible resolutions. Users
decide how to resolve it. Mandatory configuration checks must pass
before generation proceeds; warnings and advisory findings must be
distinguished from blocking issues.

### Business Rule Library and versioning

The Business Rule Library must support:

-   Saving individual custom rules and/or grouped rule templates.
-   Categorising rules as positive, negative or boundary.
-   Reuse across projects.
-   Editing, duplication, renaming, enabling/disabling and deletion.
-   Version history.
-   Change summaries.
-   Version comparison.
-   Restore previous versions without erasing later history.
-   Preservation of existing project configurations when a library rule
    changes.
-   Explicit user action when updating a project to a newer rule
    version.

### Acceptance criteria

-   User can configure root record count and buffer.
-   Child counts are relationship-driven and reported separately.
-   Positive, negative and boundary percentages total 100% and apply to
    target root records.
-   Users can create custom rules without code.
-   Custom rules support all three data categories.
-   Mira recommendations require user confirmation.
-   Conflicts and missing rules are visible before generation.
-   Generated relational data respects the selected schema and rules.

## 5.5 Stage 5 --- Data Validation

### Objective

Verify generated data against the selected schema, relationships,
business rules and intended positive/negative/boundary behaviour.
Automatically repair noncompliant positive data while preserving
intentional test conditions.

### Validation coverage

Validate:

-   Schema compliance.
-   Data types.
-   Required fields.
-   Primary-key uniqueness and validity.
-   Foreign-key integrity.
-   Relationship/cardinality constraints.
-   Preset business rules.
-   Custom business rules.
-   Positive-data compliance.
-   Expected negative conditions.
-   Boundary conditions.
-   Applicable privacy/masking requirements for transformed production
    data.

### Automatic correction and retry behaviour --- confirmed decisions

-   Noncompliant positive records must be corrected or regenerated
    automatically.
-   Validation must repeat after correction.
-   Default retry limit: **5 attempts per failed positive record**.
-   Users can configure the retry limit.
-   The retry limit is applied independently to each failed record, not
    to the dataset as a whole.
-   Passing records must not be regenerated unnecessarily.
-   If a correction affects related child records, the system must
    update/regenerate the necessary related records while preserving
    relationship integrity.
-   One record reaching its retry limit must not prevent other failed
    records from continuing their own retries.
-   After the configured limit is reached, unresolved records must be
    reported clearly.
-   A dataset with unresolved positive-data failures must not be marked
    fully compliant or allowed through normal delivery.

### Expected negative and boundary exceptions

-   Intentional negative and boundary conditions are not automatically
    corrected.
-   Expected violations must be distinguished from unexpected defects.
-   The validator must know which rule or condition was intentionally
    targeted.
-   Unrelated schema constraints and relationships must remain valid
    unless explicitly targeted by a selected test condition.
-   Validation must report missed negative conditions where a requested
    negative rule was not actually injected.

### Validation results

For each finding, provide where applicable:

-   Record identifier.
-   Table.
-   Field/column.
-   Violated rule or constraint.
-   Data category.
-   Expected or unexpected classification.
-   Attempt count.
-   Correction/regeneration outcome.
-   Remaining failure details.

The overall result must distinguish:

-   Fully compliant positive data with expected negative/boundary
    exceptions.
-   Unexpected validation failures.
-   Unresolved positive-data failures.
-   Incomplete or unavailable validation.

### Acceptance criteria

-   All required validation categories execute.
-   Positive-data failures enter per-record correction/retry.
-   Retry count is configurable and defaults to five.
-   Expected negative/boundary findings are not "fixed" automatically.
-   Unresolved positive failures block normal delivery.
-   Results identify the exact table, field and rule involved.
-   Root and child table counts are validated using their respective
    semantics.

## 5.6 Stage 6 --- Dataset Delivery

### Objective

Allow users to preview, save, version, export, reuse and deliver
validated datasets to configured test environments and CI/CD systems.

### Dataset management

Users must be able to:

-   Preview datasets.
-   Save datasets.
-   Export datasets.
-   Reuse saved datasets.
-   Search and open saved datasets.
-   View dataset metadata and validation status.
-   Compare dataset versions.
-   Restore or reuse an earlier version.
-   Link datasets to their project, scenarios, schema, business rules
    and generation configuration.

The existing product reference includes flat CSV and JSON output.
Relational JSON should be supported without removing required flat CSV
compatibility. Additional export formats should be added only when
defined and tested.

### Dataset version history

Dataset Version History is included.

The system must:

-   Create a version when a new dataset is generated or an existing
    dataset is intentionally updated.
-   Assign version identifiers.
-   Record generation date/time and source configuration.
-   Record relevant changes.
-   Compare two dataset versions.
-   Show added, removed and modified records where technically
    supportable.
-   Track schema, business-rule and distribution changes.
-   Restore or reuse an earlier version without deleting newer history.
-   Preserve historical validation, privacy, delivery and execution
    references.
-   Link each version to its project and configuration.
-   Avoid silently overwriting a previously delivered dataset.
-   Recheck delivery eligibility before a saved dataset is delivered
    again.

### Manual environment delivery

Scheduled delivery is **out of scope** for the current MVP.

Manual delivery must support:

-   Multiple saved delivery destinations.
-   Environment types such as Development, QA, Staging and UAT.
-   Destination name and connection configuration.
-   Connection testing before use.
-   Editing, disabling and removing destinations.
-   Explicit destination selection for each delivery.
-   Explicit user confirmation before data is sent.
-   Delivery status, result and error details.
-   Delivery history.
-   Secure storage and handling of credentials.

Only eligible, validated and saved datasets may be delivered through the
normal workflow. Datasets with unresolved positive-data validation
failures must be blocked.

### Delivery methods

Multiple delivery methods must be available, subject to destination
compatibility:

-   Direct database insertion.
-   API delivery.
-   File export.
-   Secure file transfer.
-   CI/CD pipeline integration.

The UI must show which methods are supported by each destination. Users
select the destination and method. The system must check compatibility
and connection status before delivery.

### CI/CD integration --- Push and Pull

Both approaches are required.

**Push:** - AegisTDM sends the selected dataset directly to the
configured CI/CD integration or pipeline hand-off mechanism.

**Pull:** - AegisTDM provides a secure dataset endpoint/reference and
controlled access mechanism so the pipeline can retrieve the selected
dataset when required.

Requirements:

-   Configure multiple CI/CD connections.
-   Save and reuse connections for different environments or pipelines.
-   Test connections before use.
-   Support both Push and Pull.
-   Secure credentials, tokens and dataset access.
-   Record delivery requests, outcomes and errors.
-   Distinguish successful dataset delivery from successful test
    execution.
-   Do not claim a pipeline executed successfully merely because dataset
    transfer succeeded.

The exact supported CI/CD products, protocol/API contracts, payload
formats, authentication methods and retry/idempotency behaviour remain
technical decisions. Do not assume that GitHub Actions, Jenkins or
GitLab CI are the only supported products until confirmed.

### Regression and sanity test-suite integration

Both execution-control approaches are required:

1.  **AegisTDM-controlled:** The user selects a regression or sanity
    suite in AegisTDM. AegisTDM passes the appropriate dataset reference
    and execution parameters to the connected pipeline/environment.
2.  **Pipeline-controlled:** AegisTDM delivers or exposes the dataset,
    and the pipeline independently decides which test suite to execute.

AegisTDM manages test data and integration/orchestration. Actual
automated test execution takes place in the connected test environment
or CI/CD system. AegisTDM must not be represented as containing its own
general-purpose test execution engine.

### Test Environment Management

Users must be able to:

-   Configure multiple test environments.
-   Identify environments such as Development, QA, Staging and UAT.
-   Save and reuse environment connections.
-   Test environment connections.
-   Select a target environment for dataset delivery.
-   Deliver eligible datasets to the selected environment.
-   Initiate or hand off regression and sanity test execution through
    connected systems.
-   View execution status and returned results.
-   Maintain delivery and execution history.

### Execution results

AegisTDM must display information returned by connected test
environments or CI/CD systems, where the integration provides it:

-   Execution summary.
-   Total, passed, failed and skipped tests.
-   Overall execution status.
-   Failed test names and details.
-   Error messages and stack traces where available.
-   Execution logs where available.
-   Viewable/downloadable reports where available.
-   Execution history.

Every execution should be linked to its dataset/version, project,
environment, suite and pipeline/run reference where available.

Important distinctions:

-   Dataset delivery status is separate from test execution status.
-   A successful transfer does not mean tests passed.
-   A failed test run does not mean dataset delivery failed.
-   Partial results must be labelled as partial.
-   Do not invent or infer results that the external system did not
    return.

### Acceptance criteria

-   Users can preview, save, export and reuse datasets.
-   Dataset versions can be compared and restored.
-   Multiple environment and CI/CD connections can be saved.
-   Users can select delivery method and destination.
-   Push and Pull CI/CD workflows are supported.
-   Both AegisTDM-controlled and pipeline-controlled suite execution are
    supported.
-   Actual test execution occurs externally.
-   Execution results are displayed only when returned by the
    integration.
-   Scheduled delivery is not present in the MVP.

------------------------------------------------------------------------

# 6. Production data masking and anonymisation

## 6.1 Two supported data strategies

AegisTDM supports both:

1.  Synthetic test-data generation.
2.  Production-data-based masking and anonymisation.

Users may upload an existing dataset for a privacy transformation
workflow. Production data must be handled with strict access,
processing, retention and delivery safeguards.

## 6.2 PII detection

When users upload a schema or dataset, AegisTDM should identify
potentially sensitive fields using available metadata, field names, data
types and permitted sample inspection.

Examples include:

-   Customer names.
-   Email addresses.
-   Phone numbers.
-   National identification numbers.
-   Bank account numbers.
-   Payment-card numbers.
-   Addresses.
-   Dates of birth.
-   Other configured sensitive data categories.

Detection is a recommendation, not a guarantee. Users must be able to
correct false positives and add fields that were missed.

## 6.3 Mira-assisted privacy recommendations

Mira should recommend suitable masking or anonymisation methods based on
detected data categories, schema structure and relationships.

-   Users review and confirm recommendations.
-   Mira must not apply privacy transformations without user
    confirmation.
-   Mira must not receive raw production values through an external LLM
    by default.
-   Sensitive values should be processed locally or through controlled
    application services wherever possible.
-   If an external AI service is proposed for sensitive processing, that
    requires an explicit security and product decision.

## 6.4 Masking and anonymisation distinction

The product must clearly distinguish:

-   **Data masking:** transformation that may be reversible or
    irreversible depending on the chosen method and controls.
-   **Data anonymisation:** irreversible transformation intended to
    prevent reasonable re-identification of individuals.

The UI and reports must not label reversible masking as anonymisation.

Transformations should preserve required data types, relationships and
constraints where possible. If a privacy transformation cannot preserve
a constraint, the system must report the conflict for review.

## 6.5 Privacy presets and custom privacy rules

Provide predefined privacy presets for the initial Banking context and a
General-purpose/Cross-industry option where applicable. The product
direction also anticipates future industry-specific presets such as
Healthcare, Insurance, Retail/E-commerce, Telecommunications and
Government; additional packs should not delay the Banking MVP.

Users must be able to create no-code custom privacy rules, save and
reuse them, and manage their versions. Mira can recommend presets and
custom rules, but users confirm application.

## 6.6 Privacy & Compliance Report

After masking or anonymisation, generate a report containing:

-   Source dataset reference and transformed dataset reference.
-   Data inventory.
-   Detected PII categories and affected fields.
-   Transformations applied.
-   Coverage of detected sensitive fields.
-   Unresolved or uncertain risks.
-   Validation results.
-   Relevant user and timestamp references.
-   Transformation/audit history.

Report capabilities:

-   Preview before export.
-   Export PDF, CSV and JSON.
-   Compare reports across dataset versions.
-   Link reports to source and transformed datasets.
-   Restrict access through RBAC.
-   Never expose raw sensitive values in the report.

The report must distinguish technical validation from legal compliance
certification. AegisTDM must not claim that a dataset or organisation is
legally compliant merely because masking or anonymisation was performed.

------------------------------------------------------------------------

# 7. Mira --- central intelligence layer

Mira is the AI assistant integrated across the AegisTDM workflow.

## 7.1 Mira capabilities by stage

  -----------------------------------------------------------------------
  Stage/area                          Mira responsibility
  ----------------------------------- -----------------------------------
  Scenario Input                      Understand requirements, summarise
                                      input and identify gaps

  Scenario Design                     Generate and refine positive,
                                      negative and boundary scenarios

  Schema Discovery                    Analyse scenarios against schema
                                      and explain relevant tables,
                                      fields, keys and relationships

  Data Generation                     Interpret requirements/rules and
                                      recommend generation configuration

  Data Validation                     Explain failures and recommend
                                      corrections

  Dataset Delivery                    Explain dataset contents, delivery
                                      status and integration errors

  Privacy                             Recommend PII classifications and
                                      masking/anonymisation approaches

  Project Assistant                   Answer questions using authorised
                                      saved project context
  -----------------------------------------------------------------------

## 7.2 Real LLM requirement

Mira must use a real LLM integration. Simulated responses, hardcoded
demo outputs or timer-based fake analysis must not be presented as real
AI.

Implementation requirements:

-   Provider integration must be configurable.
-   API credentials must remain server-side and must never be exposed in
    frontend bundles.
-   Use structured request/response contracts for workflow operations.
-   Validate and safely parse LLM responses.
-   Handle provider errors, timeouts, rate limits and malformed
    responses.
-   Persist useful Mira analysis and link it to the project/workflow
    state.
-   Provide clear user-facing error and retry behaviour.
-   Do not invent API keys, credentials or provider access.

The final provider choice, backend hosting approach, model selection and
budget/usage limits remain implementation decisions to confirm before
integration.

## 7.3 LLM versus deterministic application logic

Use Mira/LLM for:

-   Requirement understanding.
-   Gap identification.
-   Scenario generation and refinement.
-   Schema reasoning and explanation.
-   Business-rule interpretation and recommendations.
-   Privacy recommendations.
-   Explanation of validation, delivery and execution findings.

Use deterministic, testable application logic for:

-   Record generation.
-   Data type enforcement.
-   PK/FK creation and integrity.
-   Relationship/cardinality enforcement.
-   Rule evaluation where rules are formally configured.
-   Validation and retry counting.
-   Data masking transformations.
-   Dataset persistence and delivery eligibility.

Mira must not be the authority that silently marks data valid or
bypasses deterministic validation.

## 7.4 Project-aware Mira assistant

Team members can ask Mira questions using the project's saved context,
subject to their permissions.

Mira should answer questions about:

-   Requirements.
-   Scenarios and coverage.
-   Schemas, fields, keys and relationships.
-   Business rules and conflicts.
-   Generated datasets and distributions.
-   Validation results.
-   Privacy transformations.
-   Delivery status.
-   Test execution results.

Requirements:

-   Use the selected project's authorised saved context.
-   Respect RBAC and project membership.
-   Retain project conversation history for authorised users.
-   Identify missing information instead of inventing answers.
-   Distinguish recommendations from actual configuration changes.
-   Require user confirmation before making configuration changes.
-   Do not expose information from projects the user cannot access.

------------------------------------------------------------------------

# 8. Reusable libraries and project templates

AegisTDM includes three reusable, version-controlled asset types.

## 8.1 Schema Library

Supports saving, reuse, editing, duplication, version history, change
summaries, version comparison and restoration.

## 8.2 Business Rule Library

Supports reusable individual rules and grouped templates,
positive/negative/boundary categories, editing, duplication, version
history, comparison and restoration.

## 8.3 Project Template Library

A project template can include:

-   Scenario definitions and selected scenarios.
-   Schema configuration and relationships.
-   Preset and custom business rules.
-   Positive/negative/boundary distributions.
-   Record count and buffer settings.
-   Validation and retry settings.
-   Other relevant generation configuration.

Users can save a project configuration as a template and create a new
project from it. The new project receives an independent copy of the
configuration.

Project templates support version history, change summaries, comparison
and restoration.

## 8.4 Versioning rules shared by all three libraries

-   Updates create new versions.
-   Change summaries and timestamps are retained.
-   Users can compare versions.
-   Restoring an older version creates a new version; it does not erase
    later history.
-   Existing projects retain their current configuration.
-   A library update must not silently overwrite existing project
    configurations.
-   Users explicitly choose when to update a project to a newer library
    version.
-   Changes and restorations are auditable.

------------------------------------------------------------------------

# 9. Project management and collaboration

## 9.1 Project creation

-   Banking is the default industry context.
-   Do not show an industry selector or industry-preview screen.
-   Users can create a project and optionally start from a reusable
    project template.
-   Project creation should not require completing every optional
    configuration step.
-   Project details, members and configuration can be managed after
    creation.

The exact required project metadata fields remain a UX/implementation
decision.

## 9.2 Project-level collaboration

Users must be able to:

-   Add and remove authorised project members.
-   Assign and transfer project ownership.
-   Assign responsibilities to project members.
-   Add comments to relevant resources such as scenarios, schemas, rules
    and datasets.
-   Mention team members in comments.
-   View a project activity feed.
-   Receive relevant in-app notifications for assignments and
    collaboration events.

Safeguards:

-   Only authorised users can invite or remove members.
-   Ownership changes are auditable.
-   Comments retain author and timestamp.
-   Project permissions apply to comments and activity.
-   Users cannot view project content they are not authorised to access.

------------------------------------------------------------------------

# 10. Dashboard, search and notifications

## 10.1 Project Dashboard

The dashboard is the user's landing experience and should display real
system/project data.

Expected sections:

-   My Projects.
-   Recent Datasets.
-   Generation Activity.
-   Validation Status.
-   Delivery History.
-   Test Execution.
-   Mira Insights.
-   Recent Activity.

Users should be able to:

-   Open existing projects.
-   Create a project.
-   Resume the six-stage workflow.
-   Open saved datasets.
-   Review failed validations.
-   Track deliveries and test executions.
-   Access Mira with relevant project context.

Do not use hardcoded demo metrics or static statuses as if they were
live system data.

## 10.2 Global Search

Search across authorised resources:

-   Projects.
-   Requirements and scenarios.
-   Schemas and schema versions.
-   Business rules and templates.
-   Datasets and dataset versions.
-   Validation reports.
-   Delivery history.
-   CI/CD connections.
-   Test execution results.
-   Privacy and compliance reports.

Search requirements:

-   Search by name, keyword or identifier.
-   Filter by resource type, project, date and status where applicable.
-   Display useful result metadata.
-   Open the selected resource.
-   Respect RBAC and project-level permissions.
-   Never reveal unauthorised resources in results.

## 10.3 In-app notifications

In-app notifications are included for relevant events:

-   Generation completed or failed.
-   Validation passed, failed or reached retry limit.
-   Dataset delivery succeeded or failed.
-   CI/CD dataset hand-off or execution status changed.
-   Regression/sanity execution completed or failed.
-   Comments, mentions and assignments.
-   Project invitations and ownership changes.
-   PII detection, masking completion and unresolved privacy risks.
-   Important Mira recommendations or configuration warnings.

Notification capabilities:

-   Notification centre.
-   Read/unread status.
-   Notification preferences.
-   Timestamp and event details.
-   Direct links to relevant projects/resources.
-   Respect RBAC and project permissions.

**Email notifications are out of scope for the current MVP** and
reserved for future consideration.

------------------------------------------------------------------------

# 11. Audit Trail

A complete audit trail is required.

## 11.1 Activities to record

-   User login/logout and important user activity.
-   Scenario creation, editing, deletion and selection changes.
-   Schema upload, creation, editing, versioning and restoration.
-   Business-rule creation, modification, application and deletion.
-   Generation configuration and generation/regeneration activity.
-   Validation results, corrections, retries and unresolved failures.
-   Dataset save, export, reuse, version and restore activity.
-   Delivery destination, method, user, timestamp and outcome.
-   CI/CD connection changes and Push/Pull activity.
-   Test execution requests, environments, suites and returned results.
-   Privacy uploads, PII review, masking/anonymisation and report
    generation.
-   User, role, permission and configuration changes.
-   Project membership and ownership changes.

## 11.2 Audit record fields

Where applicable, capture:

-   Actor/user.
-   Action.
-   Timestamp.
-   Affected project/resource.
-   Previous and updated values.
-   Outcome/status.
-   Relevant error details.
-   Correlation/reference IDs for connected operations.

## 11.3 Audit safeguards

-   Audit records must be tamper-resistant.
-   Normal users must not modify or delete audit records.
-   Credentials, passwords, access tokens and raw sensitive values must
    never be written to logs.
-   Audit access and export must be permission-controlled.
-   Audit records must be searchable/filterable for authorised users.

------------------------------------------------------------------------

# 12. Security and data governance

Security applies to the full lifecycle: upload, storage, AI processing,
generation, transformation, export, delivery and deletion.

## 12.1 Confirmed security requirements

-   Secure authentication and session handling.
-   Backend-enforced RBAC and project-level authorisation.
-   Encryption in transit and at rest.
-   Secure credential and secret storage.
-   Project-level data access controls.
-   Protection of PII and sensitive production data.
-   Secure dataset delivery.
-   Audit logging.
-   Configurable retention and secure deletion policies.
-   Backup and recovery for important saved configurations and datasets.
-   No sensitive credentials or raw PII in logs.
-   No raw production values sent to an external LLM by default.

## 12.2 One-company MVP boundary

-   One company/organisation only.
-   Multiple users are supported.
-   No multi-tenant organisation separation or organisation switching.
-   Keep the implementation appropriately simple for the MVP.
-   Future multi-tenancy is a later expansion, not an MVP deliverable.

## 12.3 Deployment scope

The detailed deployment model is intentionally not being expanded into
multiple enterprise deployment options during this MVP definition.
Choose a practical deployment approach that supports the agreed
functionality and security requirements. Do not introduce complex
multi-tenant or multi-deployment administration unless required for the
MVP.

------------------------------------------------------------------------

# 13. Explicitly out of scope for the current MVP

The following items are not to be added to the current MVP without a new
product decision:

-   Multi-tenancy or multiple-company administration.
-   Industry-selection or industry-preview screen.
-   Additional predefined industry packs beyond the Banking-first
    baseline.
-   Scheduled or recurring dataset delivery.
-   Automatic dataset regeneration triggered by a scheduled delivery.
-   Email notifications.
-   Formal scenario approval workflow.
-   A separate built-in automated test execution engine.
-   Unconfirmed enterprise deployment modes or complex organisation
    administration.

Future expansion may include these capabilities, but they must not delay
the agreed MVP.

------------------------------------------------------------------------

# 14. Cross-stage data and traceability requirements

The workflow must preserve relationships between:

-   Project.
-   Requirement sources and extracted text.
-   Mira requirement analysis.
-   Scenarios and scenario selection.
-   Schema and schema version.
-   Business rules and rule-template versions.
-   Generation configuration.
-   Root-record target and buffer.
-   Positive/negative/boundary distribution.
-   Generated dataset and dataset version.
-   Validation results and per-record retries.
-   Privacy detection and transformations.
-   Delivery destination and method.
-   CI/CD connection and pipeline reference.
-   Test environment, suite and execution result.
-   Audit events and project activity.

Users should be able to navigate from a dataset to the configuration and
sources that produced it, subject to permissions.

Internal metadata required for traceability, scenario categorisation,
negative-data classification and validation must not be lost when
datasets are saved or reopened. Internal metadata should be separated
from normal business columns and omitted from standard exports unless
the user explicitly selects an appropriate technical export.

------------------------------------------------------------------------

# 15. Non-functional requirements

The following are product-quality requirements. Exact numerical targets
should be established during technical planning rather than invented
here.

## 15.1 Reliability

-   Generation and validation operations must report accurate status.
-   Failed operations must provide actionable errors.
-   Long-running operations must not appear successful before
    completion.
-   Retry behaviour must avoid unintended duplicate records or
    deliveries.
-   Saved data and version history must remain consistent.

## 15.2 Performance and scalability

-   Support practical multi-table datasets for the intended MVP usage.
-   Provide progress/status feedback for long-running generation,
    validation, upload and delivery operations.
-   Avoid unnecessary full-dataset regeneration when only selected
    records require correction.
-   Define file-size, record-count and execution limits during
    implementation planning.

## 15.3 Usability

-   Use clear enterprise SaaS interaction patterns.
-   Make the source of requirements and data provenance understandable.
-   Clearly distinguish preset schemas/rules from custom schemas/rules.
-   Explain multi-table relationships and root-versus-child record
    counts.
-   Make positive, negative and boundary behaviour explicit.
-   Avoid generic AI-template UI and decorative complexity.
-   Keep configuration no-code wherever the user-facing requirement
    specifies no-code.

## 15.4 Observability

-   Record operation status and relevant diagnostic information.
-   Provide useful errors for LLM, parsing, generation, validation and
    integration failures.
-   Correlate delivery and external execution records.
-   Keep secrets and sensitive data out of diagnostic logs.

## 15.5 Accessibility and compatibility

Define and test the supported browsers, accessibility baseline and
responsive behaviour as part of implementation planning. These details
are not yet fixed in this requirements baseline.

------------------------------------------------------------------------

# 16. Key business rules and calculation examples

## 16.1 Root record calculation

For requested root count `N` and buffer percentage `B`:

`Target root records = N + buffer records`

For the default 25% buffer:

`Target root records = N × 1.25`

Example: 100 requested root records produce a target of 125 root
records, subject to the final rounding rule.

## 16.2 Distribution calculation

The positive, negative and boundary percentages apply to the target
root-record count.

`Positive % + Negative % + Boundary % = 100%`

Example:

-   Target root records: 125.
-   Positive: 60% = 75.
-   Negative: 20% = 25.
-   Boundary: 20% = 25.

The exact rounding and remainder-allocation strategy for percentages
that produce fractional record counts must be specified before
implementation.

## 16.3 Child records

Child record counts are derived from configured schema relationships and
cardinalities. They are not assigned the root distribution percentages
independently and are not forced to equal the root count.

## 16.4 Validation retry

-   Default: five attempts.
-   User-configurable.
-   Applied independently to each failed positive record.
-   Passing records are not regenerated unnecessarily.
-   Related child records may need coordinated correction to preserve
    integrity.
-   Negative and boundary expected exceptions are not automatically
    corrected.

------------------------------------------------------------------------

# 17. Open implementation decisions

These are not reasons to change the approved product scope. They are
technical/product details that must be specified before the relevant
feature is implemented.

  -----------------------------------------------------------------------
  Area                                Detail to define
  ----------------------------------- -----------------------------------
  Mira provider                       LLM provider, model, credentials,
                                      server-side backend/API approach
                                      and usage limits

  Document uploads                    Maximum file size, total upload
                                      size, page limits and extraction
                                      library

  Schema parsers                      Exact supported SQL dialects and
                                      supported constructs for JSON,
                                      Excel, CSV, XML and YAML

  Schema conflicts                    Detailed merge precedence and
                                      conflict-resolution UI

  Root table                          How a schema identifies or lets the
                                      user select the root table

  Buffer rounding                     How fractional buffer counts are
                                      rounded

  Distribution rounding               How fractional category counts are
                                      rounded while ensuring totals match

  Cardinalities                       Defaults and configurable
                                      minimum/maximum child counts for
                                      relationships

  Rule builder                        First-release operator catalogue,
                                      compound-condition limits and rule
                                      execution semantics

  Retry configuration                 Allowed minimum/maximum retry
                                      values and whether zero retries is
                                      allowed

  Production data                     Upload limits, allowed formats,
                                      retention defaults and supported
                                      masking algorithms

  Anonymisation                       Methods and criteria for evaluating
                                      re-identification risk

  Privacy presets                     Initial Banking preset contents and
                                      supported General-purpose rules

  Delivery                            Initial database types, API
                                      contract, secure file-transfer
                                      options and supported formats

  CI/CD                               Initial provider integrations,
                                      authentication, Push/Pull protocol,
                                      payload and idempotency

  Test environments                   Initial environment/database types
                                      and connection mechanisms

  Test execution                      Integration contract for suite
                                      selection, run status, logs and
                                      reports

  Notifications                       Event preferences and retention

  Audit                               Retention period, export format and
                                      access policy

  Backup                              Backup frequency, recovery
                                      objectives and restore procedure

  Scale                               Maximum practical project, file,
                                      record and dataset sizes for MVP
  -----------------------------------------------------------------------

No implementation agent should silently invent these decisions where
they materially affect security, data correctness or integration
compatibility. It should identify the decision and request confirmation
or propose a clearly labelled option.

------------------------------------------------------------------------

# 18. MVP acceptance checklist

The MVP should not be declared complete solely because screens or
buttons exist. The end-to-end behaviours below must work and be tested.

## Workflow

-   [ ] Manual requirement input works.
-   [ ] Supported requirement document upload and actual text extraction
    work.
-   [ ] Mira performs real LLM analysis.
-   [ ] Mira analysis is persisted and passed to scenario design.
-   [ ] Positive, negative and boundary scenarios can be managed and
    selected.
-   [ ] Preset, custom-created and uploaded schemas work.
-   [ ] Multiple schema files can be combined with conflict review.
-   [ ] Mira explains schema relevance and relationships.
-   [ ] No-code business rules work for all three data categories.
-   [ ] Root count and buffer calculation follow the agreed model.
-   [ ] Child records are generated from relationships.
-   [ ] Positive, negative and boundary distribution applies to root
    records.
-   [ ] Relational data generation preserves configured PK/FK integrity.
-   [ ] Validation checks schema, relationships and business rules.
-   [ ] Positive-data correction/retry works per failed record.
-   [ ] Expected negative/boundary conditions are preserved.
-   [ ] Unresolved positive failures block normal delivery.
-   [ ] Dataset preview, save, export, reuse and version history work.

## Libraries and collaboration

-   [ ] Schema Library supports reuse and versioning.
-   [ ] Business Rule Library supports reuse and versioning.
-   [ ] Project templates support reuse and versioning.
-   [ ] Restoring versions preserves history.
-   [ ] Existing projects are not silently changed by library updates.
-   [ ] RBAC is enforced.
-   [ ] Project members, ownership, comments and activity work.
-   [ ] Mira respects project permissions.

## Delivery and execution

-   [ ] Multiple delivery destinations can be configured and tested.
-   [ ] Multiple delivery methods are available where compatible.
-   [ ] Manual delivery requires explicit destination confirmation.
-   [ ] CI/CD Push works.
-   [ ] CI/CD Pull works.
-   [ ] Multiple CI/CD connections can be saved and reused.
-   [ ] Both AegisTDM-controlled and pipeline-controlled test-suite
    approaches are supported.
-   [ ] Test environments can be configured and selected.
-   [ ] Actual test execution occurs in connected systems.
-   [ ] Returned execution results are displayed accurately.
-   [ ] Delivery and execution statuses are separate.
-   [ ] Scheduled delivery is not included.

## Privacy, governance and platform

-   [ ] Synthetic generation and production-data transformation
    workflows are supported.
-   [ ] PII detection is reviewable and correctable.
-   [ ] Mira privacy recommendations require confirmation.
-   [ ] Raw production values are not sent to external LLMs by default.
-   [ ] Masking and anonymisation are clearly distinguished.
-   [ ] Privacy reports do not expose raw sensitive values.
-   [ ] Audit trail captures required operations and protects sensitive
    information.
-   [ ] Dashboard uses actual system data.
-   [ ] Global search respects permissions.
-   [ ] In-app notifications work.
-   [ ] Email notifications are not included.
-   [ ] One-company scope is enforced; multi-tenancy is not included.

------------------------------------------------------------------------

# 19. Product decisions register

This section provides a concise record of the key decisions confirmed
during requirements review.

  ----------------------------------------------------------------------------
  ID                      Decision                Confirmed baseline
  ----------------------- ----------------------- ----------------------------
  D-01                    Workflow                Six connected stages

  D-02                    Initial industry        Banking by default; no
                                                  industry selector

  D-03                    Requirement input       Manual input plus document
                                                  upload

  D-04                    Requirement files       PDF, DOCX, TXT and MD

  D-05                    Scenario categories     Positive, negative and
                                                  boundary

  D-06                    Scenario approval       No formal approval workflow

  D-07                    Schema input            Preset, create from scratch
                                                  and upload

  D-08                    Schema formats          SQL, JSON, Excel, CSV, XML
                                                  and YAML as practical
                                                  supported formats

  D-09                    Multiple schema files   Upload and combine with
                                                  conflict review

  D-10                    Root count              Requested count plus buffer
                                                  applies to root records only

  D-11                    Buffer                  25% default

  D-12                    Distribution            Positive/negative/boundary
                                                  percentages apply to target
                                                  root records and total 100%

  D-13                    Negative configuration  Percentage-based

  D-14                    Custom rules            No-code builder for
                                                  positive, negative and
                                                  boundary

  D-15                    Rule libraries          Reusable custom
                                                  business-rule templates

  D-16                    Mira recommendations    Recommend rules; user
                                                  accepts/rejects/modifies

  D-17                    Pre-generation analysis Identify missing,
                                                  conflicting and incompatible
                                                  rules

  D-18                    Validation retry        Five attempts by default,
                                                  user-configurable

  D-19                    Retry scope             Per failed positive record

  D-20                    Schema library          Reusable across projects
                                                  with version history

  D-21                    Project templates       Reusable with version
                                                  history

  D-22                    Library versioning      Compare, restore and
                                                  preserve existing projects

  D-23                    Delivery destinations   Multiple saved destinations

  D-24                    Delivery methods        Multiple methods, selected
                                                  per compatible destination

  D-25                    Scheduled delivery      Excluded from MVP

  D-26                    CI/CD                   Both Push and Pull

  D-27                    CI/CD connections       Multiple saved connections

  D-28                    Test suites             Both AegisTDM-controlled and
                                                  pipeline-controlled

  D-29                    Test environments       Multiple configured
                                                  environments

  D-30                    Test execution          Runs externally; AegisTDM
                                                  orchestrates and displays
                                                  returned results

  D-31                    Dataset versions        Version history, compare and
                                                  restore

  D-32                    Audit                   Complete audit trail

  D-33                    RBAC                    Admin, Project Manager, QA
                                                  Engineer and Viewer initial
                                                  roles

  D-34                    Collaboration           Project members, ownership,
                                                  assignments, comments,
                                                  mentions and activity

  D-35                    Mira assistant          Project-aware and
                                                  permission-controlled

  D-36                    Data strategy           Synthetic generation plus
                                                  production-data
                                                  masking/anonymisation

  D-37                    PII                     Automatic detection and Mira
                                                  recommendations with user
                                                  review

  D-38                    Privacy presets         Banking-first presets and
                                                  custom privacy rules

  D-39                    Privacy reports         Preview/export PDF, CSV and
                                                  JSON; no raw sensitive
                                                  values

  D-40                    Organisation scope      One company; no
                                                  multi-tenancy

  D-41                    Dashboard               Project dashboard with real
                                                  data

  D-42                    Search                  Global search with RBAC

  D-43                    Notifications           In-app only

  D-44                    Email                   Future scope

  D-45                    Project setup           Banking default; no industry
                                                  selection
  ----------------------------------------------------------------------------

------------------------------------------------------------------------

# 20. Existing project context and reference links

The following links were included in the prior AegisTDM project
handover. They are retained here as project references; their current
availability and deployment state have not been independently verified
as part of this document.

-   **AegisTDM GitHub repository:**
    https://github.com/ramzani77/2.-aegistdm-mvp.git
-   **AegisTDM Netlify preview:** https://aegistdm.netlify.app/
-   **Banking source dataset repository:**
    https://github.com/ahsan084/Banking-Dataset
-   **Banking source CSV:**
    https://raw.githubusercontent.com/ahsan084/Banking-Dataset/main/Comprehensive_Banking_Database.csv
-   **Public APIs reference:**
    https://github.com/public-apis/public-apis

The prior handover described a React, TypeScript, Vite and
Tailwind-based application and browser localStorage persistence. Those
are existing project-context notes, not a final architecture mandate for
all new MVP capabilities. New backend, persistence, LLM and integration
requirements need an implementation design that preserves existing
working functionality and saved data.

------------------------------------------------------------------------

# 21. Guidance for using this document

1.  Treat this document as the consolidated product requirements
    baseline.
2.  Review it before creating implementation prompts or changing product
    scope.
3.  Implement one bounded milestone at a time.
4.  Inspect the existing application before modifying it.
5.  Preserve working features, saved datasets and backward
    compatibility.
6.  Do not replace real functionality with mock data, hardcoded results
    or placeholder controls.
7.  Do not claim an integration works until it has been exercised and
    verified.
8.  Keep Mira's LLM responsibilities separate from deterministic
    generation and validation logic.
9.  Ask for confirmation when an open implementation decision affects
    correctness, privacy, security or external integration.
10. Report what changed, what was tested, what passed, what remains
    incomplete and which files were modified.

**This document defines the agreed MVP product scope. It is not a claim
that all requirements have already been implemented.**
