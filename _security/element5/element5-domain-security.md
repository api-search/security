---
api_specs:
- filename: element5-authorization-api-openapi.yml
  format: yaml
  label: Element5 Authorization API
  slug: element5-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element5/openapi/element5-authorization-api-openapi.yml
- filename: element5-eligibility-api-openapi.yml
  format: yaml
  label: Element5 Eligibility API
  slug: element5-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element5/openapi/element5-eligibility-api-openapi.yml
- filename: element5-object-store-api-openapi.yml
  format: yaml
  label: Element5 Object Store API
  slug: element5-object-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element5/openapi/element5-object-store-api-openapi.yml
- filename: element5-automation-api-openapi.yml
  format: yaml
  label: Element5 Automation API
  slug: element5-automation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/element5/openapi/element5-automation-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: e5.ai
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
  - microsoft
hosts:
- cert_expires: Feb  1 23:22:45 2027 GMT
  host: www.e5.ai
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
- cert_expires: Jun 26 08:09:08 2027 GMT
  host: api-doc.e5.ai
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
- cert_expires: Jun 27 00:07:36 2027 GMT
  host: api.e5.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Element5 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Element5, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Element5
provider_slug: element5
slug: element5-domain-security
source_filename: element5-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.e5.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 23:22:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api-doc.e5.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 26 08:09:08 2027 GMT\n  hsts: false\n- host: api.e5.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 27 00:07:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: e5.ai\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/element5/security/element5-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Post-Acute Care
- Workflow Automation
- Eligibility Verification
- Prior Authorization
- Claims Processing
- Webhook
- Artificial Intelligence
---
