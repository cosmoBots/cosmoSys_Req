# cosmoSys-Req

**cosmoSys-Req is a free, open-source [requirements management tool (in Spanish)](https://cosmobots.eu/projects/csys-req/wiki/Gestor_de_requisitos) for systems engineering.**

It builds on [cosmoSys](cosmoSys.md) and Redmine. Requirements share projects, users, documents and collaboration tools with the rest of the engineering work, while retaining their own identifiers, attributes and review lifecycle. The [introduction to requirements management (in Spanish)](https://cosmobots.eu/projects/csys-req/wiki/Gestor_de_requisitos) explains what these tools manage and why spreadsheets become harder to use as systems grow.

![The cosmoSys-Req model](images/cosmosys-req-overview_en.png)

## Requirements and their context

Each requirement gets a **stable, readable CSID**, such as `M2-0027`, which it can keep when it changes chapter or moves within the project tree. Alongside the text, you can record the type and level, rationale, derivation source, verification methods and description, and relevant compliance and implementation information.

- **Hierarchy** determines where the requirement appears in the specification.
- **Relationships** show what it depends on, blocks or is associated with.
- **Derivation** records its source requirement.
- **Workflow** records its authoring and review maturity.
- **Verification and compliance** describe how it will be assessed and what the assessment found.

You can reorganise a requirement in the specification without losing its origin or changing its dependencies.

![Stable identity and calculated chapter number](images/cosmosys-identity-and-chapter_en.png)

## Deriving requirements

The **Derive** action creates derived requirements, places the new items, records their source and creates the causal relationships. You can focus on naming and describing the new requirements.

![Deriving requirements for different disciplines](images/requirements-derivation_en.png)

![Example dependency diagram for a derived requirement](https://cosmobots.eu/help-req-sample-cstick-req/cosmosys/diagrams/dependency/svg?issue_id=108&visible_layers%5B%5D=blocks&visible_layers%5B%5D=precedes&visible_layers_present=1)

[Explore the example project](https://cosmobots.eu/projects/help-req-sample-cstick-req)

## Shared project data

A `csDatum` definition is an entry in a data dictionary shared by the project tree. It has a stable key, a readable name and a text value with any units or interpretation.

A requirement can store this text:

```text
The mirror system shall reach ${AverageThroughput.value} average throughput.
```

When rendered, `${AverageThroughput}` displays the readable name and `${AverageThroughput.value}` displays the current value, for example *85%*. Unknown expressions remain visible. Reports can list the data used, and approval evidence can reveal when a changed datum alters a requirement. `csDatum` currently holds text. Formula evaluation and typed quantities are future work.

![Related elements of an engineering model](images/cosmosys-req-engineering-model_en.png)

## Requirement lifecycle

The basic lifecycle distinguishes `Draft`, `Stable` and `Approved`. These represent writing, readiness for review and acceptance. `Rejected` and `Erased` are negative closures. Their identity, content, history, position and relationships remain available for traceability and authorised recovery, even when current-content views hide them by default.

An approved requirement remains in the tree and the specification as accepted content. cosmoSys-Req distinguishes successful closure from withdrawal or rejection.

![Requirement lifecycle](images/cosmosys-req-lifecycle_en.png)

## Consistency checks

A blocking relationship can express a causal dependency. When a system requirement gives rise to a more specific requirement, the source blocks the derived requirement. The derived requirement should not be treated as more mature than its source.

cosmoSys-Req assigns maturity levels to statuses and checks the blocking chain. If an `Approved` requirement depends on one that goes back to `Draft`, the diagrams highlight the inconsistency and the requirement view explains it. The reviewer decides how to resolve it.

### Checking what was actually approved

A requirement can keep its status even when a datum it uses changes. The same can happen if an upstream requirement is revised and approved again. To catch these changes, cosmoSys-Req records the text reviewed and the transitive context of the requirements that blocked it each time maturity increases.

When the requirement is displayed, cosmoSys-Req compares the current text and context with that evidence. Changes to a referenced datum, an upstream requirement or the structure of the dependency chain can all trigger a warning.

![Changes in approved context](images/cosmosys-req-consistency_en.png)

The view shows a warning and, for the requirement's own text, a diff between the approved and current versions. The usual way to accept a change is to lower maturity, review it and raise maturity again, for example `Approved → Stable → Draft → Stable → Approved`. Workflows, roles and permissions control who can make those transitions.

If the changes are reverted and the current evidence matches the baseline again, the warning clears. These checks support review. The team remains responsible for the engineering content of each delivery.

## Traceability you can explore

cosmoSys generates hierarchy, dependency and combined diagrams from the current items and relationships. You can follow a causal chain in the browser and include the diagrams in documents.

![Hierarchy and relationships as separate dimensions](images/cosmosys-hierarchy-relations_en.png)

![Combined requirement diagram](https://cosmobots.eu/help-req-sample-epb/cosmosys/diagrams/combined/svg?combined_layout_mode=dot&issue_id=4&render_variant=v1&visible_layers%5B%5D=blocks&visible_layers%5B%5D=precedes&visible_layers_present=1)

[Explore the EPB example project](https://cosmobots.eu/projects/help-req-sample-epb)

## Document references

Standards, higher-level specifications, manuals and evidence can be catalogued as reference, applicable or compliance documents. The report uses labels such as `RD.1`, `AD.1` and `CD.1`.

![An item citing documents](images/clipboard-202609221146-3imvd.png)
![Details of a citation](images/clipboard-202609221147-iqpd2.png)

An item can cite several documents and record the **purpose** and **location** of each citation, such as a clause, chapter, page, table or annex.

![Example document catalogue](images/clipboard-202609221142-qkbki.png)
![From catalogue entry to report citation](images/cosmosys-document-reference_en.png)

Each citation keeps a stable identity. Display labels follow catalogue order, so reordering the catalogue updates the labels while preserving the destinations and the stored Markdown. A numbering change alone does not change what was reviewed.

## Engineering reports

The HTML report presents the project as a book with chapters, requirements, metadata, references and diagrams. LibreOffice templates control the final presentation and allow export to editable documents or PDF. The specification and the project are drawn from the same data. Teams still review each delivery and establish baselines where needed.

![From a requirements model to documentation](images/cosmosys-req-documentation_en.png)

Requirements can be assigned to project versions. The Roadmap shows the version in which each requirement is expected to be consolidated and how many are still pending. The report shows the configured default version.

![Report with requirement metadata](images/clipboard-202609221152-szwvi.png)
![Example specification layout](images/clipboard-202609221151-0smwd.png)

You can present metadata in a table or in the body of the requirement. Markers in the tree can generate chapters for document catalogues, withdrawn items and project data at a position you choose. Each requirement can include a hierarchy, dependency or combined diagram, or omit it. Where a diagram would be difficult to read at the normal orientation, the report can use an alternative page orientation supplied by its template.

## ODS exchange with review before import

Requirements can be exported to ODS for review or offline work and imported again. The requirements template includes domain fields and DSM sheets. Before applying an import, cosmoSys compares the workbook with the project, identifies new and changed items, reports problems and asks for confirmation. The workbook lineage helps detect concurrent changes and prevents two branches of the same workbook from silently overwriting the project.

## Requirement profiles and delivery tracking

Some teams track both acceptance of the requirement text and whether the requirement has been included in a delivery and validated. Others also assign an author, track effort or set dates. The supplied item types cover these workflows.

- `csRq` provides the standard requirements workflow.
- `csRqm` adds assignment, dates, effort and work progress.
- `csRqr` adds tracking for inclusion and validation in a delivery.
- `csRqmr` combines both extensions.

![Supplied requirement profiles](images/cosmosys-req-variants_en.png)

## Working together on one model

Redmine's projects, subprojects, roles, permissions and workflows let teams share a specification while giving each participant access to the right scope. Organisations can run their own instances with no per-seat licence fees. Open formats, snapshots and Redmine's API provide ways to exchange and inspect the data.

![Shared model access](images/cosmosys-shared-collaboration_en.png)

The current generation reworks a system in use since 2019. It remains in active development and should be evaluated in the context of each engineering deployment.

## Scaling across a project tree

The [large requirements example](https://cosmobots.eu/projects/help-req-sample-oon) was loaded from a snapshot. At import it contained 30 projects, 2,287 items, including 1,780 requirements, 1,987 relationships, 36 documents and 366 citations from items to documents. You can inspect an [example requirement](https://cosmobots.eu/issues/2329), follow its relationships and move around its hierarchy.

Diagrams load asynchronously and are cached. The first render of a large diagram can take longer. By default, a relationship chain stops just outside the current project. You can expand the scope when needed. Splitting a system into a tree of subsystem projects keeps specifications and diagrams manageable, while leaving derivation across project boundaries visible.

- [Dependency diagram for the full project tree](https://cosmobots.eu/attachments/download/72/cosmosys-dependency-help-req-sample-oon.svg)
- [Combined diagram for the full project tree](https://cosmobots.eu/attachments/download/73/cosmosys-combined-help-req-sample-oon.svg)

A [medium-sized example](https://cosmobots.eu/projects/sql0fumgq7) contained 21 projects, 1,050 items, including 840 requirements, 290 relationships, 123 documents and 106 citations from items to documents.

## Who owns the data?

The organisation controls its installation and data. It can audit the code and choose how it hosts and administers the service. Requirements can be exchanged as ODS, reports use open document formats, and `.csys` snapshots are ZIP packages containing a JSON manifest and the original files. Redmine's API is another way to access the data programmatically.

![Recovering data from a closed tool](images/cosmosys-data-ownership-without_en.png)
![Recovering data with cosmoSys-Req](images/cosmosys-data-ownership-with_en.png)

## Snapshots, copies and templates

You can capture the state of one or more selected projects in an immutable snapshot. The downloadable `.csys` package groups binary files by content to avoid duplicates.

When you restore a snapshot or copy a project directly, a faithful copy preserves project state and can retain CSIDs where there are no collisions. A clean copy resets work status and normally creates new identities. This lets you turn a reference project into a starting point for another one. A review before applying shows the scope and planned changes.

![ODS exchange and portable project packages](images/cosmosys-portable-transfers_en.png)

## Engineering judgement

cosmoSys-Req records evidence and makes inconsistencies visible. The team decides whether a requirement is well written, how to demonstrate compliance and whether a relationship reflects the engineering intent. The aim is a specification the team can read and a connected model it can navigate and review.

![Project traceability chain](images/cosmosys-req-traceability_en.png)

## Published examples

- European Solar Telescope. [Conducting the construction of a large solar facility](https://est-east.eu/?option=com_content&view=article&id=968&Itemid=622&lang=en) · [EST System Specifications worked out by EST Project Office](https://est-east.eu/component/content/article/44-newsletter/956-est-system-specifications-worked-out-by-est-project-office?highlight=WyJjb3Ntb3N5cy1yZXEiXQ==&Itemid=659)
- The Instituto de Astrofísica de Canarias MICAL project and the NRT telescope. [CosmoSys-Req: a free open-source requirements management tool](https://www.iac.es/es/ciencia-y-tecnologia/publicaciones/cosmosys-req-free-open-source-requirements-management-tool)

## Code and resources

- [Source code](https://github.com/cosmoBots/cosmoSys_Req)
- [Published releases](https://github.com/cosmoBots/cosmoSys_Req/releases)
- [Installation and upgrade instructions](https://github.com/cosmoBots/cosmoSys_Req#installation-classic-no-docker)
- [GNU General Public License v3.0](https://github.com/cosmoBots/cosmoSys_Req/blob/main/LICENSE)
- [cosmoSys-Req functional guide (in Spanish)](https://cosmobots.eu/projects/csys-req/wiki/Gu%C3%ADa_funcional_de_cosmoSys-Req)
- [cosmoSys source code](https://github.com/cosmoBots/cosmoSys)

## Users and professional support

- [Institutions and companies](https://cosmobots.eu/projects/csys/wiki/Instituciones_y_empresas_en) that use cosmoSys-Req.
- [Companies](https://cosmobots.eu/projects/csys/wiki/Empresas_en) offering services based on cosmoSys-Req.

## Further reading

- [Requirements management tools (in Spanish)](https://cosmobots.eu/projects/csys-req/wiki/Gestor_de_requisitos) and the information they manage.
- [cosmoSys](cosmoSys.md) for trees, diagrams, reports, documents, ODS and project reuse.
- [cosmoSys-Req functional guide (in Spanish)](https://cosmobots.eu/projects/csys-req/wiki/Gu%C3%ADa_funcional_de_cosmoSys-Req) for domain concepts, fields, workflows and checks.
- [cosmoSys functional guide (in Spanish)](https://cosmobots.eu/projects/csys/wiki/Gu%C3%ADa_funcional_de_cosmoSys) for a detailed explanation of the shared features.
- [cosmoBots.eu](https://cosmobots.eu/) is the non-profit association behind the project.
