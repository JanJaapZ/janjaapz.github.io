---
title: Azure info
permalink: /azure.html
---


# Azure info

## Pipelines

### Structure of the pipeline agent

```
/home/vsts/work/                      ← $(Agent.WorkFolder), example on hosted Linux
└── 1/                                ← $(Pipeline.Workspace)
    │                                   also $(Agent.BuildDirectory)
    ├── s/                            ← $(Build.SourcesDirectory)
    │   ├── azure-pipelines.yml         your checked-out repository
    │   └── src/
    ├── b/                            ← $(Build.BinariesDirectory)
    ├── a/                            ← $(Build.ArtifactStagingDirectory)
    └── TestResults/                  ← $(Common.TestResultsDirectory)
```
