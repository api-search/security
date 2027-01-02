---
api_specs:
- filename: openapi.yaml
  format: yaml
  label: Forest Admin REST API (Admin Backend)
  slug: admin-api
  spec_type: OpenAPI
  url: https://forestadmin.github.io/agent-nodejs/
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "amazon.com"
  - 128 issue "digicert.com"
  - 128 issue "letsencrypt.org"
  - 128 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: forestadmin.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jun  2 03:16:19 2027 GMT
  host: www.forestadmin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  1 06:08:51 2027 GMT
  host: docs.forestadmin.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 20 23:59:59 2027 GMT
  host: app.forestadmin.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Forest Admin Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Forest Admin, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Forest Admin
provider_slug: forestadmin
slug: forestadmin-domain-security
source_filename: forestadmin-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.forestadmin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  2 03:16:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.forestadmin.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  1 06:08:51 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.forestadmin.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 20 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: forestadmin.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"amazon.com\"\n  - 128 issue \"digicert.com\"\n  - 128 issue \"letsencrypt.org\"\n  - 128 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - anthropic\n  - apple\n  - google\n  - microsoft\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/forestadmin/security/forestadmin-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Admin Panel
- Internal Tools
- RBAC
- Workflow Automation
- CRUD
- Fintech
- Compliance
- Low-Code
- AI Agents
---
