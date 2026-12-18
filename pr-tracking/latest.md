# PR Report - 2026-12-18

## Summary

| Repository | Open PRs | Open Issues | Needs Attention |
|------------|----------|-------------|-----------------|
| [kubernetes](https://github.com/rundeck-plugins/kubernetes/pulls) | 11 | [4](https://github.com/rundeck-plugins/kubernetes/issues) | **11** |
| [vault-storage](https://github.com/rundeck-plugins/vault-storage/pulls) | 11 | [4](https://github.com/rundeck-plugins/vault-storage/issues) | **11** |
| [git-plugin](https://github.com/rundeck-plugins/git-plugin/pulls) | 1 | [1](https://github.com/rundeck-plugins/git-plugin/issues) | **1** |
| [py-winrm-plugin](https://github.com/rundeck-plugins/py-winrm-plugin/pulls) | 3 | [1](https://github.com/rundeck-plugins/py-winrm-plugin/issues) | **3** |
| [rundeck-s3-log-plugin](https://github.com/rundeck-plugins/rundeck-s3-log-plugin/pulls) | 1 | [1](https://github.com/rundeck-plugins/rundeck-s3-log-plugin/issues) | **1** |
| [.github](https://github.com/rundeck-plugins/.github/pulls) | 1 | [0](https://github.com/rundeck-plugins/.github/issues) | 0 |
| [attribute-match-node-enhancer](https://github.com/rundeck-plugins/attribute-match-node-enhancer/pulls) | 2 | [0](https://github.com/rundeck-plugins/attribute-match-node-enhancer/issues) | **2** |
| [aws-s3-model-source](https://github.com/rundeck-plugins/aws-s3-model-source/pulls) | 3 | [0](https://github.com/rundeck-plugins/aws-s3-model-source/issues) | **3** |
| [awsworkshop](https://github.com/rundeck-plugins/awsworkshop/pulls) | 1 | [0](https://github.com/rundeck-plugins/awsworkshop/issues) | 0 |
| [build-zip](https://github.com/rundeck-plugins/build-zip/pulls) | 1 | [0](https://github.com/rundeck-plugins/build-zip/issues) | 0 |
| [h2-v2-migration](https://github.com/rundeck-plugins/h2-v2-migration/pulls) | 1 | [0](https://github.com/rundeck-plugins/h2-v2-migration/issues) | 0 |
| [java-keytool-steps](https://github.com/rundeck-plugins/java-keytool-steps/pulls) | 1 | [0](https://github.com/rundeck-plugins/java-keytool-steps/issues) | 0 |
| [rundeck-azure-plugin](https://github.com/rundeck-plugins/rundeck-azure-plugin/pulls) | 1 | [0](https://github.com/rundeck-plugins/rundeck-azure-plugin/issues) | 0 |
| [rundeck-ec2-nodes-plugin](https://github.com/rundeck-plugins/rundeck-ec2-nodes-plugin/pulls) | 2 | [0](https://github.com/rundeck-plugins/rundeck-ec2-nodes-plugin/issues) | **2** |
| [rundeck-plugin-examples](https://github.com/rundeck-plugins/rundeck-plugin-examples/pulls) | 5 | [0](https://github.com/rundeck-plugins/rundeck-plugin-examples/issues) | **4** |
| [salt-step](https://github.com/rundeck-plugins/salt-step/pulls) | 1 | [0](https://github.com/rundeck-plugins/salt-step/issues) | **1** |
| [sshj-plugin](https://github.com/rundeck-plugins/sshj-plugin/pulls) | 2 | [0](https://github.com/rundeck-plugins/sshj-plugin/issues) | **2** |
| [ui-job-metrics](https://github.com/rundeck-plugins/ui-job-metrics/pulls) | 1 | [0](https://github.com/rundeck-plugins/ui-job-metrics/issues) | 0 |
| [ui-plugin-examples](https://github.com/rundeck-plugins/ui-plugin-examples/pulls) | 1 | [0](https://github.com/rundeck-plugins/ui-plugin-examples/issues) | 0 |

**Total Open PRs:** 50 across 19 repositories
**Total Open Issues:** 11 across 5 repositories
**PRs Needing Attention:** 41

---

## PRs Needing Attention

PRs where community has most recent activity (comment or commit):

- **vault-storage #145**: [RUN-0000] Update gradle minor/patch dependencies
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/145

- **vault-storage #142**: Stop calling lookup-self before every Vault read
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/142

- **vault-storage #141**: Do not re-login on every operation when the token never expires
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/141

- **vault-storage #140**: Support KV v2 mounts whose path has more than one segment
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/140

- **vault-storage #138**: Skip unreadable entries instead of failing the whole directory listing
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/138

- **vault-storage #136**: Do not report a key as existing just because its parent path is a secret
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/136

- **vault-storage #135**: Only treat a secret as Rundeck format when it has the Rundeck headers
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/135

- **vault-storage #133**: Fail create/update/delete when Vault rejects the write with a 4xx status
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/133

- **vault-storage #131**: Report the login error instead of a NullPointerException when Vault login fails
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/131

- **vault-storage #130**: Default the AppRole mount to "approle" and ignore a blank namespace
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/130

- **vault-storage #129**: Fix listDirectorySubdirs(String) returning keys instead of subdirectories
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/vault-storage/pull/129

- **attribute-match-node-enhancer #72**: [RUN-0000] Update dependency pl.allegro.tech.build.axion-release to v1.21.5
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/attribute-match-node-enhancer/pull/72

- **attribute-match-node-enhancer #71**: [RUN-0000] Update Gradle to v9.9.4
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/attribute-match-node-enhancer/pull/71

- **aws-s3-model-source #69**: [RUN-0000] Update gradle minor/patch dependencies
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/aws-s3-model-source/pull/69

- **aws-s3-model-source #68**: [RUN-0000] Update Gradle to v9.9.4
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/aws-s3-model-source/pull/68

- **aws-s3-model-source #63**: [RUN-5123] Migrate to AWS SDK for Java v2
  - Last activity: reviewed by @ncofreortiz-hub
  - Link: https://github.com/rundeck-plugins/aws-s3-model-source/pull/63

- **rundeck-s3-log-plugin #98**: [RUN-5146] Restore S3-compatible log uploads
  - Last activity: reviewed by @elquimeras
  - Link: https://github.com/rundeck-plugins/rundeck-s3-log-plugin/pull/98

- **rundeck-ec2-nodes-plugin #257**: [RUN-0000] Update gradle minor/patch dependencies
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-ec2-nodes-plugin/pull/257

- **rundeck-ec2-nodes-plugin #256**: [RUN-0000] Update Gradle to v9.9.4
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-ec2-nodes-plugin/pull/256

- **sshj-plugin #204**: [RUN-0000] Update gradle minor/patch dependencies
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/sshj-plugin/pull/204

- **sshj-plugin #191**: Cleanup ssh client connections on copy fails
  - Last activity: opened by @sideshowcecil
  - Link: https://github.com/rundeck-plugins/sshj-plugin/pull/191

- **py-winrm-plugin #153**: Decode winrm-check output and normalize Windows line endings
  - Last activity: commented by @jgarces-pd
  - Link: https://github.com/rundeck-plugins/py-winrm-plugin/pull/153

- **py-winrm-plugin #145**: Fail instead of appending when the copy destination already exists
  - Last activity: commented by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/py-winrm-plugin/pull/145

- **py-winrm-plugin #135**: Add support for client certificate based authentication
  - Last activity: commented by @sideshowcecil
  - Link: https://github.com/rundeck-plugins/py-winrm-plugin/pull/135

- **kubernetes #256**: Wait for Pod: wait until every container is ready
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/256

- **kubernetes #255**: Service ports: read nodePort, named target ports, and no ports
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/255

- **kubernetes #254**: Create Job: default the restart policy to Never
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/254

- **kubernetes #253**: Node executor: stop adding line breaks to the command output
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/253

- **kubernetes #252**: Wait for Job: show the log of a pod that has several containers
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/252

- **kubernetes #251**: Run Job: keep the labels and annotations of the pod template
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/251

- **kubernetes #250**: Update Deployment: apply Resources Limits, accept '=' in env values
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/250

- **kubernetes #249**: File copy: fail when tar could not write the file
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/249

- **kubernetes #247**: Node source: keep running pods when emoticons are enabled
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/247

- **kubernetes #245**: Wait for Deployment: wait for the rollout of the current spec
  - Last activity: reviewed by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/245

- **kubernetes #244**: Wait for Job: fail when the Job failed or did not finish
  - Last activity: opened by @skywalkw3r
  - Link: https://github.com/rundeck-plugins/kubernetes/pull/244

- **salt-step #66**: [RUN-0000] Update Gradle to v9.9.4
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/salt-step/pull/66

- **git-plugin #98**: [RUN-0000] Update Gradle to v9.9.4
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/git-plugin/pull/98

- **rundeck-plugin-examples #43**: [RUN-0000] Update dependency org.rundeck:rundeck-core to v6.4.0-20261209
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-plugin-examples/pull/43

- **rundeck-plugin-examples #41**: [RUN-0000] Update Gradle to v8.14.7
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-plugin-examples/pull/41

- **rundeck-plugin-examples #40**: [RUN-0000] Update dependency org.apache.commons:commons-lang3 to v3.22.0
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-plugin-examples/pull/40

- **rundeck-plugin-examples #39**: [RUN-0000] Update dependency com.fasterxml.jackson:jackson-bom to v2.23.0
  - Last activity: opened by @app/renovate
  - Link: https://github.com/rundeck-plugins/rundeck-plugin-examples/pull/39


---

## Release Drift

Plugins tagged `versioned-plugins` with commits on their default branch beyond the latest GitHub Release - candidates for a release before the next Rundeck/Rundeckpro GA.

| Repository | Latest Release | Commits Ahead | Status |
|------------|-----------------|----------------|--------|
| [rundeck-azure-storage-plugin](https://github.com/rundeck-plugins/rundeck-azure-storage-plugin/compare/3.0.0...main) | 3.0.0 | 3 | **NEEDS RELEASE** |
| [yaml-text-source](https://github.com/rundeck-plugins/yaml-text-source/compare/4.0.0...main) | 4.0.0 | 2 | **NEEDS RELEASE** |
| [vault-storage](https://github.com/rundeck-plugins/vault-storage/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [rundeck-ec2-nodes-plugin](https://github.com/rundeck-plugins/rundeck-ec2-nodes-plugin/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [sshj-plugin](https://github.com/rundeck-plugins/sshj-plugin/compare/2.0.0...main) | 2.0.0 | 2 | **NEEDS RELEASE** |
| [slack-incoming-webhook-plugin](https://github.com/rundeck-plugins/slack-incoming-webhook-plugin/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [rundeck-s3-log-plugin](https://github.com/rundeck-plugins/rundeck-s3-log-plugin/compare/4.0.0...main) | 4.0.0 | 2 | **NEEDS RELEASE** |
| [rundeck-azure-plugin](https://github.com/rundeck-plugins/rundeck-azure-plugin/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [py-winrm-plugin](https://github.com/rundeck-plugins/py-winrm-plugin/compare/4.0.0...main) | 4.0.0 | 2 | **NEEDS RELEASE** |
| [pagerduty-notification](https://github.com/rundeck-plugins/pagerduty-notification/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [nixy-step-plugins](https://github.com/rundeck-plugins/nixy-step-plugins/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [multiline-regex-datacapture-filter](https://github.com/rundeck-plugins/multiline-regex-datacapture-filter/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [kubernetes](https://github.com/rundeck-plugins/kubernetes/compare/4.0.0...main) | 4.0.0 | 2 | **NEEDS RELEASE** |
| [jq-json-logfilter](https://github.com/rundeck-plugins/jq-json-logfilter/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [http-step](https://github.com/rundeck-plugins/http-step/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [http-notification](https://github.com/rundeck-plugins/http-notification/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [docker](https://github.com/rundeck-plugins/docker/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [aws-s3-model-source](https://github.com/rundeck-plugins/aws-s3-model-source/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [aws-s3-steps](https://github.com/rundeck-plugins/aws-s3-steps/compare/3.0.0...main) | 3.0.0 | 2 | **NEEDS RELEASE** |
| [attribute-match-node-enhancer](https://github.com/rundeck-plugins/attribute-match-node-enhancer/compare/2.0.0...main) | 2.0.0 | 2 | **NEEDS RELEASE** |
| [ansible-plugin](https://github.com/rundeck-plugins/ansible-plugin/compare/6.0.0...main) | 6.0.0 | 2 | **NEEDS RELEASE** |
| salt-step | 2.0.0 | 0 | OK |
| git-plugin | 3.0.0 | 0 | OK |
| puppet-apply-step | 4.0.0 | 0 | OK |
| openssh-node-execution | 4.0.0 | 0 | OK |

**Plugins needing a release:** 21 ; **Unknown:** 0
