# Installing dependencies - Twiin Workflow v0.5.0-draft

* [**Table of Contents**](toc.md)
* **Installing dependencies**

## Installing dependencies

One dependency of this implementation guide is not on the FHIR package registry (packages.fhir.org), so SUSHI, the IG Publisher and the validator cannot download it:

| | | |
| :--- | :--- | :--- |
| `nl.twiin.fhir.r4.notifications#0.2.0-draft` | https://fhir.twiin.nl/ig/notifications/0.2.0-draft/package.tgz | `041cb3d7b5f4fad02d46dec47c1f6e350a9441f522c394776269ff6fddc1f995` |

This is the URL and checksum used in the CI of this guide. The other dependencies are on the registry, including `nl.generiekefuncties.fhir#26.2.0` ([Generic Functions for data exchange – Implementation Guide, version 26.2.0](https://fhir.generiekefuncties.nl/26.2.0/index.html)).

### Putting the packages in the local package cache

The tools read packages from the local FHIR package cache, `<home directory>/.fhir/packages`. A package sits in a folder `<id>#<version>`, with the contents of the tarball in a subfolder `package`. For the package:

```
curl -sSfL -o package.tgz <URL>
echo "<sha-256>  package.tgz" | shasum -a 256 -c -
mkdir -p ~/.fhir/packages/<id>#<version>
tar xzf package.tgz -C ~/.fhir/packages/<id>#<version>

```

For example, for `nl.twiin.fhir.r4.notifications#0.2.0-draft` the result is `~/.fhir/packages/nl.twiin.fhir.r4.notifications#0.2.0-draft/package/package.json`. Do not continue when the checksum differs.

SUSHI, the IG Publisher and the validator find the packages in the cache without further configuration, as long as the version in the dependency of the guide equals the folder name.

The source repository of this guide has a script that does this, including the checksum check: `.github/scripts/install-packages.sh`.

### Dependencies of this guide
















### IP statements

This publication includes IP covered under the following statements.

* Copyright 2026 Twiin. Licensed under CC BY-SA 4.0.

* [TA Workflow Codes](CodeSystem-ta-workflow.md): [TAWorkflowBusinessStatusVS](ValueSet-ta-workflow-business-status.md), [TAWorkflowStatusReasonVS](ValueSet-ta-workflow-status-reason.md)... Show 31 more, [TAWorkflowTaskCodeVS](ValueSet-ta-workflow-task-code.md), [Task/12e3afcc-3979-476c-bc59-8e8e4e40afb9](Task-12e3afcc-3979-476c-bc59-8e8e4e40afb9.md), [Task/18d1bd56-33f6-43e0-a3fa-8871a100df12](Task-18d1bd56-33f6-43e0-a3fa-8871a100df12.md), [Task/47ca5941-e107-4c70-bae9-bce09b69311d](Task-47ca5941-e107-4c70-bae9-bce09b69311d.md), [Task/4e1168c4-0d2d-434f-a44e-bd117d0780d2](Task-4e1168c4-0d2d-434f-a44e-bd117d0780d2.md), [Task/5932fe26-950a-481f-8fc3-fa792e1d318f](Task-5932fe26-950a-481f-8fc3-fa792e1d318f.md), [Task/5dede07b-28ae-4497-bd35-817f5bee9690](Task-5dede07b-28ae-4497-bd35-817f5bee9690.md), [Task/5fe23d95-5f8d-4f9d-9315-7d7979153e2a](Task-5fe23d95-5f8d-4f9d-9315-7d7979153e2a.md), [Task/66507516-150c-415f-9e88-7c1f24eef69c](Task-66507516-150c-415f-9e88-7c1f24eef69c.md), [Task/66bb48ed-2053-4fa4-ae26-4aba6ad37e5d](Task-66bb48ed-2053-4fa4-ae26-4aba6ad37e5d.md), [Task/683af045-b470-4595-b80d-cd40c92da2f7](Task-683af045-b470-4595-b80d-cd40c92da2f7.md), [Task/6d2e9f41-8b3c-4a7d-b5e2-1c9f7a3d8e64](Task-6d2e9f41-8b3c-4a7d-b5e2-1c9f7a3d8e64.md), [Task/71af91f0-f5ec-42cf-9b48-75b74d0036a0](Task-71af91f0-f5ec-42cf-9b48-75b74d0036a0.md), [Task/7b4e4d93-be6d-4511-a2b0-0d141fa362e6](Task-7b4e4d93-be6d-4511-a2b0-0d141fa362e6.md), [Task/7dc145b2-78c9-45db-ab56-267c664be4c3](Task-7dc145b2-78c9-45db-ab56-267c664be4c3.md), [Task/948d41c4-820f-49ed-bbb7-c15e6d7fc699](Task-948d41c4-820f-49ed-bbb7-c15e6d7fc699.md), [Task/a41c7e2b-5f9d-4e3a-8c6b-2d7f1e9a5b38](Task-a41c7e2b-5f9d-4e3a-8c6b-2d7f1e9a5b38.md), [Task/a5c02498-4399-4c8d-aa17-b17023396852](Task-a5c02498-4399-4c8d-aa17-b17023396852.md), [Task/b5e65e9b-434f-445c-924d-ff772c25ae4d](Task-b5e65e9b-434f-445c-924d-ff772c25ae4d.md), [Task/b8d24f6e-1c37-4a59-9f02-6e1a7c4b8d35](Task-b8d24f6e-1c37-4a59-9f02-6e1a7c4b8d35.md), [Task/c8ca1ec3-dd83-4900-9bfa-a05d6e93782c](Task-c8ca1ec3-dd83-4900-9bfa-a05d6e93782c.md), [Task/c8e3d5a7-2b4f-4d9e-a1c6-7f3b8e2d4a91](Task-c8e3d5a7-2b4f-4d9e-a1c6-7f3b8e2d4a91.md), [Task/d4f3456d-86b6-4429-b606-bf52a94ca749](Task-d4f3456d-86b6-4429-b606-bf52a94ca749.md), [Task/e1e3f55f-c56e-4501-b409-ed05bb70cc87](Task-e1e3f55f-c56e-4501-b409-ed05bb70cc87.md), [Task/e2f7a9c1-4d6b-4b8e-9a3f-6c1d5e8b2a47](Task-e2f7a9c1-4d6b-4b8e-9a3f-6c1d5e8b2a47.md), [Task/e74fa5b7-7904-40f5-ba19-d1aed93134ba](Task-e74fa5b7-7904-40f5-ba19-d1aed93134ba.md), [Task/f0299832-a6c0-4517-a8af-0727fab92ee6](Task-f0299832-a6c0-4517-a8af-0727fab92ee6.md), [Task/f8f11d4a-2339-4ef3-9414-b2743d3a5102](Task-f8f11d4a-2339-4ef3-9414-b2743d3a5102.md), [Task/f99620ae-3d81-4e74-915e-c9dc12771355](Task-f99620ae-3d81-4e74-915e-c9dc12771355.md), [Task/fcf2352b-4027-45ea-8cd3-002dbebc3d7a](Task-fcf2352b-4027-45ea-8cd3-002dbebc3d7a.md) and [TwiinCoordinationTask](StructureDefinition-twiin-coordination-task.md)


* This material contains content that is copyright of SNOMED International. Implementers of these specifications must have the appropriate SNOMED CT Affiliate license - for more information contact [https://www.snomed.org/get-snomed](https://www.snomed.org/get-snomed) or [info@snomed.org](mailto:info@snomed.org).

* [SNOMED Clinical Terms&reg; (SNOMED CT&reg;)](http://hl7.org/fhir/R4/codesystem-snomedct.html): [ServiceRequest/0b7c5d0e-6f3a-4c2b-9e1d-8a4f2c6b3d75](ServiceRequest-0b7c5d0e-6f3a-4c2b-9e1d-8a4f2c6b3d75.md), [ServiceRequest/3e358483-ec50-469b-94d0-54b6bc5ea7d8](ServiceRequest-3e358483-ec50-469b-94d0-54b6bc5ea7d8.md)... Show 9 more, [ServiceRequest/462d6275-922e-434a-a379-96fd4a29548b](ServiceRequest-462d6275-922e-434a-a379-96fd4a29548b.md), [ServiceRequest/57129653-f261-4841-9e42-e5b40b57f6fb](ServiceRequest-57129653-f261-4841-9e42-e5b40b57f6fb.md), [ServiceRequest/5f9a3627-3c42-4f64-9ed4-b6526ea57f65](ServiceRequest-5f9a3627-3c42-4f64-9ed4-b6526ea57f65.md), [ServiceRequest/7e83a049-2267-4ca0-9d35-07216dfec2b6](ServiceRequest-7e83a049-2267-4ca0-9d35-07216dfec2b6.md), [ServiceRequest/862e9389-15a3-4681-aa0c-1ebcd5bc17d0](ServiceRequest-862e9389-15a3-4681-aa0c-1ebcd5bc17d0.md), [ServiceRequest/a529d458-5bec-4d91-8ed8-f4fd5bb93720](ServiceRequest-a529d458-5bec-4d91-8ed8-f4fd5bb93720.md), [ServiceRequest/c682d130-33be-4bd5-a2b5-6677aead5ad9](ServiceRequest-c682d130-33be-4bd5-a2b5-6677aead5ad9.md), [ServiceRequest/c6df56d1-5fc1-4abb-bc72-fb260f800832](ServiceRequest-c6df56d1-5fc1-4abb-bc72-fb260f800832.md) and [ServiceRequest/e7e34041-dbd1-4413-be25-e08e2f85a7e4](ServiceRequest-e7e34041-dbd1-4413-be25-e08e2f85a7e4.md)


* This material derives from the HL7 Terminology (THO). THO is copyright ©1989+ Health Level Seven International and is made available under the CC0 designation. For more licensing information see: [https://terminology.hl7.org/license.html](https://terminology.hl7.org/license.html)

* [Provenance participant type](http://terminology.hl7.org/7.5.0/CodeSystem-provenance-participant-type.html): [ServiceRequest/462d6275-922e-434a-a379-96fd4a29548b](ServiceRequest-462d6275-922e-434a-a379-96fd4a29548b.md), [ServiceRequest/57129653-f261-4841-9e42-e5b40b57f6fb](ServiceRequest-57129653-f261-4841-9e42-e5b40b57f6fb.md)... Show 41 more, [ServiceRequest/5f9a3627-3c42-4f64-9ed4-b6526ea57f65](ServiceRequest-5f9a3627-3c42-4f64-9ed4-b6526ea57f65.md), [ServiceRequest/c682d130-33be-4bd5-a2b5-6677aead5ad9](ServiceRequest-c682d130-33be-4bd5-a2b5-6677aead5ad9.md), [ServiceRequest/c6df56d1-5fc1-4abb-bc72-fb260f800832](ServiceRequest-c6df56d1-5fc1-4abb-bc72-fb260f800832.md), [ServiceRequest/e7e34041-dbd1-4413-be25-e08e2f85a7e4](ServiceRequest-e7e34041-dbd1-4413-be25-e08e2f85a7e4.md), [Task/12e3afcc-3979-476c-bc59-8e8e4e40afb9](Task-12e3afcc-3979-476c-bc59-8e8e4e40afb9.md), [Task/18d1bd56-33f6-43e0-a3fa-8871a100df12](Task-18d1bd56-33f6-43e0-a3fa-8871a100df12.md), [Task/444cd124-7855-43ab-85b6-87bede5a8c49](Task-444cd124-7855-43ab-85b6-87bede5a8c49.md), [Task/46ebdfdd-408a-4340-915d-980a14c75f36](Task-46ebdfdd-408a-4340-915d-980a14c75f36.md), [Task/47ca5941-e107-4c70-bae9-bce09b69311d](Task-47ca5941-e107-4c70-bae9-bce09b69311d.md), [Task/4ae98e56-816c-4068-bdce-890a8a24b52f](Task-4ae98e56-816c-4068-bdce-890a8a24b52f.md), [Task/4e1168c4-0d2d-434f-a44e-bd117d0780d2](Task-4e1168c4-0d2d-434f-a44e-bd117d0780d2.md), [Task/5932fe26-950a-481f-8fc3-fa792e1d318f](Task-5932fe26-950a-481f-8fc3-fa792e1d318f.md), [Task/5b9d3e7f-1a2c-4f6e-8d4b-9e2a7c1f3b56](Task-5b9d3e7f-1a2c-4f6e-8d4b-9e2a7c1f3b56.md), [Task/5dede07b-28ae-4497-bd35-817f5bee9690](Task-5dede07b-28ae-4497-bd35-817f5bee9690.md), [Task/5fe23d95-5f8d-4f9d-9315-7d7979153e2a](Task-5fe23d95-5f8d-4f9d-9315-7d7979153e2a.md), [Task/66507516-150c-415f-9e88-7c1f24eef69c](Task-66507516-150c-415f-9e88-7c1f24eef69c.md), [Task/66689cbb-33d1-4159-8ce2-d5fa970577a9](Task-66689cbb-33d1-4159-8ce2-d5fa970577a9.md), [Task/66bb48ed-2053-4fa4-ae26-4aba6ad37e5d](Task-66bb48ed-2053-4fa4-ae26-4aba6ad37e5d.md), [Task/683af045-b470-4595-b80d-cd40c92da2f7](Task-683af045-b470-4595-b80d-cd40c92da2f7.md), [Task/6d2e9f41-8b3c-4a7d-b5e2-1c9f7a3d8e64](Task-6d2e9f41-8b3c-4a7d-b5e2-1c9f7a3d8e64.md), [Task/71af91f0-f5ec-42cf-9b48-75b74d0036a0](Task-71af91f0-f5ec-42cf-9b48-75b74d0036a0.md), [Task/7b4e4d93-be6d-4511-a2b0-0d141fa362e6](Task-7b4e4d93-be6d-4511-a2b0-0d141fa362e6.md), [Task/7dc145b2-78c9-45db-ab56-267c664be4c3](Task-7dc145b2-78c9-45db-ab56-267c664be4c3.md), [Task/948d41c4-820f-49ed-bbb7-c15e6d7fc699](Task-948d41c4-820f-49ed-bbb7-c15e6d7fc699.md), [Task/a41c7e2b-5f9d-4e3a-8c6b-2d7f1e9a5b38](Task-a41c7e2b-5f9d-4e3a-8c6b-2d7f1e9a5b38.md), [Task/a5c02498-4399-4c8d-aa17-b17023396852](Task-a5c02498-4399-4c8d-aa17-b17023396852.md), [Task/b5e65e9b-434f-445c-924d-ff772c25ae4d](Task-b5e65e9b-434f-445c-924d-ff772c25ae4d.md), [Task/b8d24f6e-1c37-4a59-9f02-6e1a7c4b8d35](Task-b8d24f6e-1c37-4a59-9f02-6e1a7c4b8d35.md), [Task/c2b03781-d9f7-40e2-ba3d-d68d47f055b5](Task-c2b03781-d9f7-40e2-ba3d-d68d47f055b5.md), [Task/c8ca1ec3-dd83-4900-9bfa-a05d6e93782c](Task-c8ca1ec3-dd83-4900-9bfa-a05d6e93782c.md), [Task/c8e3d5a7-2b4f-4d9e-a1c6-7f3b8e2d4a91](Task-c8e3d5a7-2b4f-4d9e-a1c6-7f3b8e2d4a91.md), [Task/cd47fb57-917b-4cd4-86d7-38ccb3bbeef9](Task-cd47fb57-917b-4cd4-86d7-38ccb3bbeef9.md), [Task/d4f3456d-86b6-4429-b606-bf52a94ca749](Task-d4f3456d-86b6-4429-b606-bf52a94ca749.md), [Task/e1e3f55f-c56e-4501-b409-ed05bb70cc87](Task-e1e3f55f-c56e-4501-b409-ed05bb70cc87.md), [Task/e2f7a9c1-4d6b-4b8e-9a3f-6c1d5e8b2a47](Task-e2f7a9c1-4d6b-4b8e-9a3f-6c1d5e8b2a47.md), [Task/e74fa5b7-7904-40f5-ba19-d1aed93134ba](Task-e74fa5b7-7904-40f5-ba19-d1aed93134ba.md), [Task/f0299832-a6c0-4517-a8af-0727fab92ee6](Task-f0299832-a6c0-4517-a8af-0727fab92ee6.md), [Task/f3bdd83f-0914-4232-94e9-28a01b1d36af](Task-f3bdd83f-0914-4232-94e9-28a01b1d36af.md), [Task/f8f11d4a-2339-4ef3-9414-b2743d3a5102](Task-f8f11d4a-2339-4ef3-9414-b2743d3a5102.md), [Task/f99620ae-3d81-4e74-915e-c9dc12771355](Task-f99620ae-3d81-4e74-915e-c9dc12771355.md) and [Task/fcf2352b-4027-45ea-8cd3-002dbebc3d7a](Task-fcf2352b-4027-45ea-8cd3-002dbebc3d7a.md)


### Global profiles

*There are no Global profiles defined*

### Source

* Location of the cache: [FHIR Package Loader](https://github.com/FHIR/fhir-package-loader#packageloader-implementations) (used by SUSHI): "the standard FHIR cache is used for local storage of unzipped packages (`$USER_HOME/.fhir/packages`)"; for the IG Publisher and validator, `FilesystemPackageCacheManager` in [hapifhir/org.hl7.fhir.core](https://github.com/hapifhir/org.hl7.fhir.core) (`user.home`, `.fhir`, `packages`; folder `<id>#<version>`). The specification only says that tools may use a common local cache ([FHIR packages, FHIR Package Caching](https://build.fhir.org/packages.html)).
* The `package` subfolder follows from the layout of the tarballs and was checked against the cache of a working local build.

