# SonarQube

[back](../README.md)

- [ci-integration](https://docs.sonarsource.com/sonarqube/latest/analyzing-source-code/ci-integration/overview/)

Scanning manually

```bash
sonar-scanner \
  -Dsonar.projectKey=sre \
  -Dsonar.sources=. \
  -Dsonar.host.url=http://sonarqube-192.168.0.100.nip.io \
  -Dsonar.login=sqp_41a5692608b01038d15359c04b93e539f001356a \
  -Dsonar.exclusions=**/tmp/**/*,tmp/**/*,*.gif,*.png,*.jpg,*.jpeg,*.java,kubernetes/sample-apps/**/*
```
