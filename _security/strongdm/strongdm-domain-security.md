---
api_specs:
- filename: strongdm-admin-api-openapi.yml
  format: yaml
  label: StrongDM Admin API
  slug: strongdm-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strongdm/openapi/strongdm-admin-api-openapi.yml
- filename: strongdm-admin-api-openapi.yml
  format: yaml
  label: StrongDM Admin API
  slug: strongdm-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/strongdm/openapi/strongdm-admin-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: strongdm.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - docusign
  - dropbox
  - google
  - microsoft
  - openai
  - slack
hosts:
- cert_expires: Jun  5 16:58:10 2027 GMT
  host: www.strongdm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
- cert_expires: Mar  7 03:36:20 2027 GMT
  host: docs.strongdm.com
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
- cert_expires: Feb  1 23:59:59 2027 GMT
  host: app.strongdm.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: StrongDM Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for StrongDM, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.2); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: StrongDM
provider_slug: strongdm
slug: strongdm-domain-security
source_filename: strongdm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.strongdm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun  5 16:58:10 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.strongdm.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 03:36:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.strongdm.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: strongdm.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - docusign\n  - dropbox\n  - google\n  - microsoft\n  - openai\n  - slack\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/strongdm/security/strongdm-domain-security.yml
summary_line: TLSv1.2 · HSTS · DMARC
tags:
- Company
- Security
- Privileged Access Management
- Zero Trust
- Identity and Access Management
- Identity
- Infrastructure
- Audit
- Compliance
- DevOps
---
