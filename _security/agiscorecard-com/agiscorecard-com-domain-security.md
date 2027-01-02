---
api_specs:
- filename: agiscorecard-com-badge-api-openapi.yml
  format: yaml
  label: agiscorecard-com Badge API
  slug: agiscorecard-com-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agiscorecard-com/openapi/agiscorecard-com-badge-api-openapi.yml
- filename: agiscorecard-com-scan-api-openapi.yml
  format: yaml
  label: agiscorecard-com Scan API
  slug: agiscorecard-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agiscorecard-com/openapi/agiscorecard-com-scan-api-openapi.yml
- filename: agiscorecard-com-verify-api-openapi.yml
  format: yaml
  label: agiscorecard-com Verify API
  slug: agiscorecard-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agiscorecard-com/openapi/agiscorecard-com-verify-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agiscorecard.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 03:36:47 2027 GMT
  host: agiscorecard.com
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
- cert_expires: Feb 12 10:31:20 2027 GMT
  host: agentready.agiscorecard.com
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
name: agiscorecard-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for agiscorecard-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: agiscorecard-com
provider_slug: agiscorecard-com
slug: agiscorecard-com-domain-security
source_filename: agiscorecard-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agiscorecard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 03:36:47 2027 GMT\n  hsts: false\n- host: agentready.agiscorecard.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 10:31:20 2027 GMT\n  hsts: false\ndomains:\n- domain: agiscorecard.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agiscorecard-com/security/agiscorecard-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Artificial Intelligence
- AGI
- Video
- Research
- Analytics
---
