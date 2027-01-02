---
api_specs:
- filename: contrast-security-applications-api-openapi.yml
  format: yaml
  label: Contrast Security Applications API
  slug: contrast-security-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contrast-security/openapi/contrast-security-applications-api-openapi.yml
- filename: contrast-security-organizations-api-openapi.yml
  format: yaml
  label: Contrast Security Organizations API
  slug: contrast-security-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contrast-security/openapi/contrast-security-organizations-api-openapi.yml
- filename: contrast-security-rules-api-openapi.yml
  format: yaml
  label: Contrast Security Rules API
  slug: contrast-security-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contrast-security/openapi/contrast-security-rules-api-openapi.yml
- filename: contrast-security-vulnerabilities-api-openapi.yml
  format: yaml
  label: Contrast Security Vulnerabilities API
  slug: contrast-security-vulnerabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contrast-security/openapi/contrast-security-vulnerabilities-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: contrastsecurity.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - openai
hosts:
- cert_expires: Jan 18 04:19:04 2027 GMT
  host: www.contrastsecurity.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Apr 27 16:08:58 2027 GMT
  host: api.contrastsecurity.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 27 16:08:58 2027 GMT
  host: app.contrastsecurity.com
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
name: Contrast Security Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Contrast Security, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Contrast Security
provider_slug: contrast-security
slug: contrast-security-domain-security
source_filename: contrast-security-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.contrastsecurity.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 04:19:04 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: api.contrastsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 16:08:58 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.contrastsecurity.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 27 16:08:58 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: contrastsecurity.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n\
  \  - microsoft\n  - miro\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/contrast-security/security/contrast-security-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Application Security
- AppSec
- IAST
- RASP
- Software Composition Analysis
- DevSecOps
- Runtime Protection
---
