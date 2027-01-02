---
api_specs:
- filename: gitea-admin-api-openapi.yml
  format: yaml
  label: Gitea Admin API
  slug: gitea-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-admin-api-openapi.yml
- filename: gitea-issue-api-openapi.yml
  format: yaml
  label: Gitea Issue API
  slug: gitea-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-issue-api-openapi.yml
- filename: gitea-miscellaneous-api-openapi.yml
  format: yaml
  label: Gitea Miscellaneous API
  slug: gitea-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-miscellaneous-api-openapi.yml
- filename: gitea-notification-api-openapi.yml
  format: yaml
  label: Gitea Notification API
  slug: gitea-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-notification-api-openapi.yml
- filename: gitea-organization-api-openapi.yml
  format: yaml
  label: Gitea Organization API
  slug: gitea-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-organization-api-openapi.yml
- filename: gitea-package-api-openapi.yml
  format: yaml
  label: Gitea Package API
  slug: gitea-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-package-api-openapi.yml
- filename: gitea-repository-api-openapi.yml
  format: yaml
  label: Gitea Repository API
  slug: gitea-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-repository-api-openapi.yml
- filename: gitea-settings-api-openapi.yml
  format: yaml
  label: Gitea Settings API
  slug: gitea-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-settings-api-openapi.yml
- filename: gitea-user-api-openapi.yml
  format: yaml
  label: Gitea User API
  slug: gitea-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gitea/openapi/gitea-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitea.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 22 12:26:25 2027 GMT
  host: about.gitea.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 21 00:47:23 2027 GMT
  host: docs.gitea.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 20 23:59:59 2027 GMT
  host: gitea.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Gitea Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Gitea, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Gitea
provider_slug: gitea
slug: gitea-domain-security
source_filename: gitea-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: about.gitea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:26:25 2027 GMT\n  hsts: false\n- host: docs.gitea.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:47:23 2027 GMT\n  hsts: false\n- host: gitea.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 20 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: gitea.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/gitea/security/gitea-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Gitea
- Version Control
- DevOps
- CI/CD
- Code Hosting
- Open Source
- Self-Hosted
- Package Registry
- Issue Tracking
- Pull Requests
---
