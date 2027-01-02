---
api_specs:
- filename: myoddly-com-action-cards-api-openapi.yml
  format: yaml
  label: oddly Action Cards API
  slug: myoddly-com-action-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-action-cards-api-openapi.yml
- filename: myoddly-com-actions-api-openapi.yml
  format: yaml
  label: oddly Actions API
  slug: myoddly-com-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-actions-api-openapi.yml
- filename: myoddly-com-benchmarks-api-openapi.yml
  format: yaml
  label: oddly Benchmarks API
  slug: myoddly-com-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-benchmarks-api-openapi.yml
- filename: myoddly-com-channels-api-openapi.yml
  format: yaml
  label: oddly Channels API
  slug: myoddly-com-channels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-channels-api-openapi.yml
- filename: myoddly-com-data-api-openapi.yml
  format: yaml
  label: oddly Data API
  slug: myoddly-com-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-data-api-openapi.yml
- filename: myoddly-com-margins-api-openapi.yml
  format: yaml
  label: oddly Margins API
  slug: myoddly-com-margins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-margins-api-openapi.yml
- filename: myoddly-com-playbooks-api-openapi.yml
  format: yaml
  label: oddly Playbooks API
  slug: myoddly-com-playbooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-playbooks-api-openapi.yml
- filename: myoddly-com-prescriptions-api-openapi.yml
  format: yaml
  label: oddly Prescriptions API
  slug: myoddly-com-prescriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myoddly-com/openapi/myoddly-com-prescriptions-api-openapi.yml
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
  domain: myoddly.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 25 14:40:13 2027 GMT
  host: myoddly.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: oddly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for oddly, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: oddly
provider_slug: myoddly-com
slug: myoddly-com-domain-security
source_filename: myoddly-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: myoddly.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 14:40:13 2027 GMT\n  hsts: false\ndomains:\n- domain: myoddly.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/myoddly-com/security/myoddly-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Verification
- Data Integrity
- Compliance
- Platform
---
