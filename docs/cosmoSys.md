# cosmoSys

**cosmoSys is a free, open-source environment for organising engineering projects as models that teams can navigate, understand and document.**

Built on [Redmine](https://www.redmine.org/), it keeps Redmine's projects, users, roles, workflows, wikis, documents and collaboration tools. It adds engineering identifiers, navigable trees, diagrams, dependency matrices, document references, reports and tools for exchanging or reusing project data.

![From a project to a live model and its documentation](images/cosmosys-overview_en.png)

## A project you can read

Flat lists work for small projects. As a project grows, activities, decisions, documents and technical items start to mix, and it becomes difficult to tell where things belong and where to look for them.

cosmoSys arranges items in a tree. The same structure lets you navigate the project and read it as a book with chapters and subchapters. You can reorganise the hierarchy within the rules that govern which kinds of items can contain others.

The hierarchy determines where an item is presented. Relationships express a separate connection, such as blocking, precedence or a general association. Keeping them separate lets you reorganise the document and revise dependencies independently.

![Hierarchy and relationships as separate dimensions](images/cosmosys-hierarchy-relations_en.png)

## From a single task to an entire programme

Redmine and cosmoSys organise projects as a forest of trees. You can divide a large project into smaller subprojects, each with its own members, roles, permissions and content. One installation can host many independent project trees.

This fits organisations that use a work breakdown structure (WBS). A programme can be divided into work packages or areas of responsibility, and each unit can be given visibility into the packages it works on.

![Project forest and visibility by scope](images/cosmosys-project-forest_en.png)

## Stable identifiers

cosmoSys gives each item a **stable, readable CSID**, such as `M2-0027`, based on the code of the project that created it. Use it to cite an item in text, searches, reports or conversations. An item keeps its identity when it changes chapter or moves within the same project tree.

Chapter numbers follow the current hierarchy. Rearranging a book can change a chapter number while preserving the identity of the item.

![Stable identity and calculated chapter number](images/cosmosys-identity-and-chapter_en.png)

## Live diagrams

cosmoSys generates diagrams from the current project data.

- **Hierarchy diagrams** use nested boxes to show the structure.
- **Dependency diagrams** follow relationships and causal chains.
- **Combined diagrams** show hierarchy and dependencies together.

Choose which relationships to show and how far to follow them. Diagrams can stop at the project boundary or follow relationships into other projects. You can navigate them in the browser and include them in reports.

## A DSM for understanding dependencies

A Gantt chart shows a particular plan. A design structure matrix (DSM) helps you see which task sequences are compatible with the underlying dependencies.

A DSM places items in rows and columns and marks relationships at their intersections. Reordering them brings backward dependencies above the diagonal, making impossible sequences, feedback and potentially expensive cycles easier to spot.

The matrix helps distinguish a technical precedence constraint from a planning decision, such as scheduling two interchangeable tasks in sequence because they use the same resources. That distinction helps when an unexpected event forces the team to replan.

![Reordering a DSM to understand dependencies](images/cosmosys-dsm-reordering_en.png)

## Profiles that fit the domain

A task, a chapter, a project datum and a requirement each need different fields, rules and presentation.

**Item profiles** describe those capabilities independently of tracker names. They determine whether an item can have children, appear in diagrams, contribute metadata to reports or use particular validation rules. Trackers can be configured to use those profiles.

**Project profiles** prepare a project for a particular purpose. They select modules, item types, typical columns, templates and related options. Task and requirements projects can share an instance while retaining their own fields and workflows.

Extensions like [cosmoSys-Req](cosmoSys-Req.md) can define their own item profiles. Their code can use those profiles even when administrators rename or replace a tracker. Redmine's roles, permissions, workflows, custom fields and modules remain available.

![Domain profiles and configurable trackers](images/cosmosys-profiles_en.png)

## Shared data within a project tree

A `csDatum` defines a reusable datum with a stable key, a readable name and a text value that can include units or explain how to interpret it.

For example:

```text
The mirror system shall reach ${AverageThroughput.value} average throughput.
```

When cosmoSys renders the text, `${AverageThroughput}` displays the readable name and `${AverageThroughput.value}` displays the current value. An unknown key stays visible so the team can find and correct it. The value can be maintained in one place and reused anywhere it is needed.

![A project datum reused in a purchasing task](images/cosmosys-project-data_en.png)

## Document references

A project can catalogue reference, applicable and compliance documents, identified by labels such as `RD.1`, `AD.2` and `CD.1`. Each item can cite a document and explain its **purpose** and **location**, such as a chapter, page, table, clause or annex. This lets a single document be cited in several places with a different context each time.

![A document reference in an item](images/clipboard-202609221146-3imvd.png)
![The purpose and location of a citation](images/clipboard-202609221147-iqpd2.png)

[Example item](https://cosmobots.eu/issues/119)

References store a stable internal identifier. Display labels follow the order of the catalogue and update automatically when it is reordered. Documents also retain their title, external reference, date, version and attachments. Catalogues, citations, report tables and navigation all use the same information.

![Example document catalogue](images/clipboard-202609221142-qkbki.png)

[Browse the example catalogue](https://cosmobots.eu/projects/help-req-sample-cstick-req/cosmosys/document-catalog)

![From the document catalogue to a report citation](images/cosmosys-document-reference_en.png)

## Engineering reports

The report presents the project as a hierarchical document, with chapters, text, metadata, references and diagrams in an HTML preview. LibreOffice templates control styles, covers, headers, footers, logos and document properties. You can export the same content as ODT, DOCX or PDF.

![One model with several document outputs](images/cosmosys-documentation_en.png)

Item profiles control which metadata appears and how it is presented. An item can also act as a marker for an automatically generated chapter, such as a document catalogue, a project data table or a section of withdrawn items.

![Example of metadata and generated sections in a report](images/clipboard-202609221152-szwvi.png)

Each item can specify the diagram that accompanies it. If a diagram would have to shrink too far, cosmoSys can move it to a page with the opposite orientation when the template supports it and the change improves readability. The team reviews each delivery against the same model it uses for its day-to-day work.

![Example of engineering report layout](images/clipboard-202609221151-0smwd.png)

[Browse the example report](https://cosmobots.eu/help-req-sample-cstick-req/cosmosys/report)

## ODS exchange with review before import

cosmoSys exports items and metadata to editable ODS spreadsheets, optionally including descendant projects. This supports reviews, temporary offline work and collaboration with people who do not use the instance directly.

When you import the workbook, cosmoSys prepares a transfer, identifies new, changed and unchanged items, reports problems and asks for confirmation. The workbook retains row identities and an export lineage, so cosmoSys can detect concurrent changes, prevent duplicates and return a reconciled workbook with the final identifiers. The shared project remains the authoritative model.

## Snapshots, copies and templates

A snapshot captures the visible state of one or more selected projects in the same tree. A downloadable `.csys` package is a ZIP archive containing a JSON manifest and binary files organised by content to avoid duplicates.

Snapshots preserve the supported project data needed to reconstruct the project. Activity history is outside their scope, and support for some kinds of configuration is being added over time.

When you materialise a snapshot or copy a project, you can choose a faithful copy or a clean copy. A faithful copy preserves the project state and can retain CSIDs if there are no collisions. A clean copy resets work status and normally generates new identities, so it works well as a starting point for a new project. The review before applying shows the destination, identities, available components and possible conflicts.

![ODS exchange and portable csys packages](images/cosmosys-portable-transfers_en.png)

## Collaboration and control of your data

cosmoSys is a multi-user web application. Authorised team members work on shared data. Projects and subprojects distribute visibility and responsibility, and roles, permissions and workflows determine who can view, edit or approve content.

Redmine's wikis, news, forums, repositories and other modules work alongside engineering items. Open export formats and the API let teams integrate other processes and access their data outside the browser. Teams can audit, modify and deploy the code, with no per-seat licence fees.

![Collaboration and visibility on a shared project model](images/cosmosys-shared-collaboration_en.png)

## cosmoSys-Req

[cosmoSys-Req](cosmoSys-Req.md) adds requirements engineering to the same project model. Requirements use the same trees, relationships, documents, diagrams, reports, transfers and collaboration tools.

The extension adds its own attributes, profiles, workflows and checks for derivation, verification methods, compliance, maturity and evidence of what was approved. A requirements project can link to tasks and to requirements at other levels while keeping their respective scopes clear. The cosmoSys-Req introduction also explains the shared features it uses.

## Engineering review

cosmoSys helps a team find where a decision came from, understand its consequences, review what changed and produce a coherent account of the project as it stands. Engineers still judge the feasibility of plans, the validity of causal relationships and the readiness of documents for release.

The current generation reworks a system in use since 2019. It remains in active development, and teams can evaluate each deployment in a controlled setting.

## Free and open source

[cosmoBots.eu](https://cosmobots.eu) develops cosmoSys as free and open-source software. Organisations can use, study, adapt and improve it, keep control of their data, and automate their processes through the API. Teams can build their own variants on the same code.

The aim is to give scientific, educational, public-sector and engineering teams with limited resources a practical way to manage an engineering project alongside the work of building a laboratory, prototype or service.

## Code and resources

- [Source code](https://github.com/cosmoBots/cosmoSys)
- [Published releases](https://github.com/cosmoBots/cosmoSys/releases)
- [Installation and upgrade instructions](https://github.com/cosmoBots/cosmoSys#installation-classic-no-docker)
- [GNU General Public License v3.0](https://github.com/cosmoBots/cosmoSys/blob/main/LICENSE)
- [cosmoSys functional guide (in Spanish)](https://cosmobots.eu/projects/csys/wiki/Gu%C3%ADa_funcional_de_cosmoSys)

## Users of cosmoSys

- [Institutions and companies](https://cosmobots.eu/projects/csys/wiki/Instituciones_y_empresas_en) that use cosmoSys-based solutions.

## Professional support

- [Companies](https://cosmobots.eu/projects/csys/wiki/Empresas_en) offering services based on cosmoSys.

## Further reading

- [cosmoSys-Req](cosmoSys-Req.md) for requirements management.
- [cosmoSys functional guide (in Spanish)](https://cosmobots.eu/projects/csys/wiki/Gu%C3%ADa_funcional_de_cosmoSys) for a detailed explanation of the shared features.
- [cosmoBots.eu](https://cosmobots.eu/) is the non-profit association behind the project.
