---
api_specs:
- filename: formasty-com-capabilities-api-openapi.yml
  format: yaml
  label: Formasty Capabilities API
  slug: formasty-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formasty-com/openapi/formasty-com-capabilities-api-openapi.yml
- filename: formasty-com-forms-api-openapi.yml
  format: yaml
  label: Formasty Forms API
  slug: formasty-com-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formasty-com/openapi/formasty-com-forms-api-openapi.yml
- filename: formasty-com-me-api-openapi.yml
  format: yaml
  label: Formasty Me API
  slug: formasty-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formasty-com/openapi/formasty-com-me-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: formasty.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 13:17:15 2027 GMT
  host: formasty.com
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
- cert_expires: Feb 21 18:16:19 2027 GMT
  host: app.formasty.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Formasty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Formasty, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Formasty
provider_slug: formasty-com
slug: formasty-com-domain-security
source_filename: formasty-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: formasty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 13:17:15 2027 GMT\n  hsts: false\n- host: app.formasty.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:16:19 2027 GMT\n  hsts: false\ndomains:\n- domain: formasty.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/formasty-com/security/formasty-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Lead Qualification
- Forms
- Artificial Intelligence
- Automation
- Software-as-a-Service
---
