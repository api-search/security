---
api_specs:
- filename: a9n9-net-research-api-openapi.yml
  format: yaml
  label: a9n9 Research API
  slug: a9n9-net-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a9n9-net/openapi/a9n9-net-research-api-openapi.yml
- filename: a9n9-net-search-api-openapi.yml
  format: yaml
  label: a9n9 Search API
  slug: a9n9-net-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/a9n9-net/openapi/a9n9-net-search-api-openapi.yml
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
  domain: a9n9.net
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  9 21:36:03 2027 GMT
  host: a9n9.net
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
- cert_expires: Feb  9 21:36:03 2027 GMT
  host: agent.a9n9.net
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
name: a9n9 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for a9n9, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: a9n9
provider_slug: a9n9-net
slug: a9n9-net-domain-security
source_filename: a9n9-net-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: a9n9.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:36:03 2027 GMT\n  hsts: false\n- host: agent.a9n9.net\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  9 21:36:03 2027 GMT\n  hsts: false\ndomains:\n- domain: a9n9.net\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/a9n9-net/security/a9n9-net-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Research
- Agents
- MPP
- Deep Research
- PaidAPI
---
