# Compliance check in CI Pipelines using FOSSology

## Need for compliance check
- License and copyright compliance checks are essential to ensure that your codebase adheres to legal requirements.
- Early detection of potential issues helps avoid costly legal implications and ensures smoother project releases.
- Using FOSSology CI Scanners, license and copyright scanning can be put into continuous job allowing developers to find out underlying license and copyrights in the code and fix it as early as possible.
- This will greatly reduce the work at final clearance from OSS team and also will reduce rework need to be done in case of OSS license violation.

## How does FOSSology CI Scanners work?
- For smooth integration into CI Pipelines, we have created a docker image which can be pulled from [dockerhub](https://hub.docker.com/layers/fossology/fossology/scanner/images/sha256-f29d6d1f01a732239f0f4a22ed5ace82ff260e3150bdfef0b2d8d2279330ea78?context=explore) using `fossology/fossology:scanner`.
- Currently, the image is capable of understanding various build environments like Github Actions, Gitlab CI, and Travis CI.
- It ships with four scanners, namely, `nomos`, `ojo`, `copyright` and `keyword` which are capable of performing license and copyright scanning.
- The image can be used in various modes, namely `diff`, `repo` and `differential`.
- It also provides various customizable options like whitelisting particular files and scanning particular set of keywords.
- You can generate SPDX reports in different formats like `SPDX_JSON`, `SPDX_RDF`, `SPDX_TAG_VALUE` and `SPDX_YAML`. 

### Integrating with Github Actions
For smooth integration with Github Action, a [Github Action](https://github.com/fossology/fossology-action) is available in the marketplace.
The user can integrate scanners in just a few lines:
```yaml

```
