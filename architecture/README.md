# Architecture Artifacts

This directory contains the architectural artifacts associated with **Figures 1 and 2** of the paper, which represent the reference architecture used to support the STRIDE-based threat modeling of the **results transmission phase** in an electronic voting context.

## What the figure represents

The figure depicts the logical architecture adopted as the basis for the threat-modeling exercise presented in the article. It shows the main components involved in the transmission pipeline, the relevant communication flows between them, and the interfaces through which files, metadata, credentials, and validation steps are exchanged.

The diagram was used to identify assets, data flows, entry points, dependencies, and trust boundaries that are necessary for systematic threat elicitation under the STRIDE model.

## Files

| File | Content | Labels |
| --- | --- | --- |
| `figure-1-reference-architecture-en` | Figure 1 of the article: origin of the result files and electoral management body | English |
| `figure-2-reference-architecture-en` | Figure 2 of the article: cloud reception environment and external user workstation | English |
| `figure-01-result-transmission-architecture-highres` | Complete architecture in a single figure, with trust boundaries B1 to B11 | Portuguese |

Each file is available as `.png` (image) and `.excalidraw` (editable source).

The two figures in English were prepared for revision 2 of the article. They show the same components and data flows as the complete figure. Red labels are the identifiers of the 23 threats listed in Charts 1 and 2 of the article, placed on the corresponding component or flow, and dashed outlines delimit the trust domains. The originally published version of the article has earlier versions of both figures.

## About the complete figure

The complete figure is a revised version, prepared after the paper was published. Because it is a reference architecture, components are named by the function they perform rather than by product, internal system, or institution. The labels are in Portuguese.

Compared with the figures of the paper as originally published, this version:

- uses a vertical layout that follows the path of the files;
- keeps trust boundaries B1 to B8 and adds B9 (cloud reception environment and electoral management body), B10 (validator and native libraries), and B11 (submission API and reception queue);
- shows the voting device, the tabulation stage, and the administrator as context for the flows;
- groups the cloud reception environment into edge, API, functions, and data layers, and shows the submission query function, the function permissions (IAM), and the audit records of authentication and administration, all of which are cited in the threat catalog;
- leaves security controls out, because they result from the threat analysis and are not part of the baseline architecture.

The paper remains the reference for the figures as originally published.

### Mapping to the component names used in the threat catalog

The cloud reception environment is modeled on Amazon Web Services. The choice is didactic: it gives each function a concrete, publicly documented example, which helps threat elicitation. It is not a product recommendation.

| Function in the figures (Portuguese label) | Name in the threat catalog |
| --- | --- |
| API gateway (*Gateway de API*) | API Gateway |
| Authorizer (*Autorizador*) | Authorizer |
| Content delivery network (*Rede de distribuição de conteúdo*) | CDN |
| Signature validation (*Validação da assinatura*) | ValidationService, functions (Lambda) |
| Submission query (*Consulta dos envios*) | Submission and query endpoints |
| Function permissions (*Permissões das funções*) | IAM |
| Object storage (*Armazenamento de objetos*) | StorageService, S3 |
| Metadata store (*Base de metadados*) | DynamoDB |
| Message queue (*Fila de mensagens*) | SQS |
| Secrets vault (*Cofre de segredos*) | Secrets Manager |
| Key management (*Gestão de chaves*) | KMS |

## Architectural scope covered

The architectural scope is intentionally limited to the **results transmission stage**, rather than the entire electronic voting ecosystem. Accordingly, the diagram focuses on the subset of components and interactions required to move result-related artifacts from the generation and submission points to the collection, validation, storage, and processing services involved in this phase.

The figure includes, at a high level:

- user-side and institutional interaction points;
- application and API layers;
- cloud and storage services;
- validation and processing components;
- supporting services for authentication, secrets, metadata, and messaging;
- trust boundaries relevant to the security analysis.

This scoped representation was designed to support a focused security analysis of a critical operational stage, where authenticity, integrity, availability, traceability, and chain of custody are especially important.

## Editable source for legibility and reuse

An editable `.excalidraw` source file is provided for each figure to improve **legibility**, **transparency**, and **reuse**.

Because the complete architecture contains multiple components, flows, and annotations, the static figure embedded in the paper may not always offer sufficient readability in the final PDF layout. Making the editable `.excalidraw` source available allows reviewers and readers to:

- zoom in without loss of semantic structure;
- inspect labels, flows, and component names more comfortably;
- verify trust boundaries and architectural relationships in detail;
- adapt or reuse the diagram structure in future academic or technical analyses, subject to repository terms.

## Preferred artifact for detailed inspection

For reviewers and readers who need to inspect the architecture in detail, the preferred artifact is the high-resolution version of the complete figure:

`figure-01-result-transmission-architecture-highres`

Readers who want to locate the threats of the catalog should use the two figures in English. The high-resolution files should be used when the goal is to closely examine:

- components and their roles;
- communication flows and interaction paths;
- storage and processing points;
- authentication and validation steps;
- trust boundaries relevant to threat modeling.

The high-resolution artifact is the recommended reference for visual inspection, while the `.excalidraw` file is the recommended reference for editable access and deeper exploration of the diagram structure.
