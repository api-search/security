---
api_specs:
- filename: argocd-accountservice-api-openapi.yml
  format: yaml
  label: Argo CD AccountService API
  slug: argocd-accountservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-accountservice-api-openapi.yml
- filename: argocd-applicationservice-api-openapi.yml
  format: yaml
  label: Argo CD ApplicationService API
  slug: argocd-applicationservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-applicationservice-api-openapi.yml
- filename: argocd-applicationsetservice-api-openapi.yml
  format: yaml
  label: Argo CD ApplicationSetService API
  slug: argocd-applicationsetservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-applicationsetservice-api-openapi.yml
- filename: argocd-certificateservice-api-openapi.yml
  format: yaml
  label: Argo CD CertificateService API
  slug: argocd-certificateservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-certificateservice-api-openapi.yml
- filename: argocd-clusterservice-api-openapi.yml
  format: yaml
  label: Argo CD ClusterService API
  slug: argocd-clusterservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-clusterservice-api-openapi.yml
- filename: argocd-gpgkeyservice-api-openapi.yml
  format: yaml
  label: Argo CD GPGKeyService API
  slug: argocd-gpgkeyservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-gpgkeyservice-api-openapi.yml
- filename: argocd-projectservice-api-openapi.yml
  format: yaml
  label: Argo CD ProjectService API
  slug: argocd-projectservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-projectservice-api-openapi.yml
- filename: argocd-repocredsservice-api-openapi.yml
  format: yaml
  label: Argo CD RepoCredsService API
  slug: argocd-repocredsservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-repocredsservice-api-openapi.yml
- filename: argocd-repositoryservice-api-openapi.yml
  format: yaml
  label: Argo CD RepositoryService API
  slug: argocd-repositoryservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-repositoryservice-api-openapi.yml
- filename: argocd-sessionservice-api-openapi.yml
  format: yaml
  label: Argo CD SessionService API
  slug: argocd-sessionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-sessionservice-api-openapi.yml
- filename: argocd-settingsservice-api-openapi.yml
  format: yaml
  label: Argo CD SettingsService API
  slug: argocd-settingsservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-settingsservice-api-openapi.yml
- filename: argocd-versionservice-api-openapi.yml
  format: yaml
  label: Argo CD VersionService API
  slug: argocd-versionservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-versionservice-api-openapi.yml
- filename: argocd-notification-service-api-openapi.yml
  format: yaml
  label: Argo CD Notification Service API
  slug: argocd-notification-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argocd/openapi/argocd-notification-service-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "ssl.com"
  - 0 issue " amazontrust.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: readthedocs.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 20 14:17:17 2027 GMT
  host: argo-cd.readthedocs.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Argo CD Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Argo CD, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: Argo CD
provider_slug: argocd
slug: argocd-domain-security
source_filename: argocd-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: argo-cd.readthedocs.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 14:17:17 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: readthedocs.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \" amazontrust.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: false\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/argocd/security/argocd-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- ArgoCD
- DevOps
- GitOps
- Kubernetes
- Continuous Delivery
- CNCF
- Open Source
- Operator
- Cloud-Native
- CI/CD
---
