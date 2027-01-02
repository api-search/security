---
api_specs:
- filename: aikido-security-clouds-api-openapi.yml
  format: yaml
  label: Aikido Security Clouds API
  slug: aikido-security-clouds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-clouds-api-openapi.yml
- filename: aikido-security-code-repositories-api-openapi.yml
  format: yaml
  label: Aikido Security Code Repositories API
  slug: aikido-security-code-repositories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-code-repositories-api-openapi.yml
- filename: aikido-security-compliance-api-openapi.yml
  format: yaml
  label: Aikido Security Compliance API
  slug: aikido-security-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-compliance-api-openapi.yml
- filename: aikido-security-containers-api-openapi.yml
  format: yaml
  label: Aikido Security Containers API
  slug: aikido-security-containers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-containers-api-openapi.yml
- filename: aikido-security-custom-rules-api-openapi.yml
  format: yaml
  label: Aikido Security Custom Rules API
  slug: aikido-security-custom-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-custom-rules-api-openapi.yml
- filename: aikido-security-domains-api-openapi.yml
  format: yaml
  label: Aikido Security Domains API
  slug: aikido-security-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-domains-api-openapi.yml
- filename: aikido-security-issues-api-openapi.yml
  format: yaml
  label: Aikido Security Issues API
  slug: aikido-security-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-issues-api-openapi.yml
- filename: aikido-security-teams-api-openapi.yml
  format: yaml
  label: Aikido Security Teams API
  slug: aikido-security-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-teams-api-openapi.yml
- filename: aikido-security-users-api-openapi.yml
  format: yaml
  label: Aikido Security Users API
  slug: aikido-security-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-users-api-openapi.yml
- filename: aikido-security-webhooks-api-openapi.yml
  format: yaml
  label: Aikido Security Webhooks API
  slug: aikido-security-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-webhooks-api-openapi.yml
- filename: aikido-security-workspace-api-openapi.yml
  format: yaml
  label: Aikido Security Workspace API
  slug: aikido-security-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-workspace-api-openapi.yml
- filename: aikido-security-zen-api-openapi.yml
  format: yaml
  label: Aikido Security Zen API
  slug: aikido-security-zen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aikido-security/openapi/aikido-security-zen-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:support@aikido.dev"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: aikido.dev
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 27 15:59:39 2027 GMT
  host: www.aikido.dev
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
- cert_expires: Mar  1 12:57:47 2027 GMT
  host: apidocs.aikido.dev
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
- cert_expires: Jun 20 13:19:50 2027 GMT
  host: app.aikido.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Aikido Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aikido Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Aikido Security
provider_slug: aikido-security
slug: aikido-security-domain-security
source_filename: aikido-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aikido.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 27 15:59:39 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.aikido.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 12:57:47 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.aikido.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 20 13:19:50 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: aikido.dev\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n\
  \  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:support@aikido.dev\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aikido-security/security/aikido-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- AI Pentesting
- API Security
- Application Security
- Cloud Security
- Compliance
- DAST
- IaC Scanning
- SAST
- Software Composition Analysis
- Secret Detection
---
