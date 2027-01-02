---
api_specs:
- filename: maxeds-org-mailbox-api-openapi.yml
  format: yaml
  label: MaxedS Mailbox API
  slug: maxeds-org-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxeds-org/openapi/maxeds-org-mailbox-api-openapi.yml
- filename: maxeds-org-tools-api-openapi.yml
  format: yaml
  label: MaxedS Tools API
  slug: maxeds-org-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maxeds-org/openapi/maxeds-org-tools-api-openapi.yml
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
  domain: maxeds.org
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
- cert_expires: Mar  3 12:41:34 2027 GMT
  host: maxeds.org
  hsts: true
  hsts_max_age: 63072000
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
- cert_expires: Mar  3 12:41:34 2027 GMT
  host: mcp.maxeds.org
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MaxedS Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MaxedS, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MaxedS
provider_slug: maxeds-org
slug: maxeds-org-domain-security
source_filename: maxeds-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: maxeds.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:41:34 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.maxeds.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 12:41:34 2027 GMT\n  hsts: null\ndomains:\n- domain: maxeds.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/maxeds-org/security/maxeds-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- Artificial Intelligence
- Sales
- Automation
- Platform
---
