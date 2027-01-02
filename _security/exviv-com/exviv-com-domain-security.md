---
api_specs:
- filename: exviv-com-discovery-api-openapi.yml
  format: yaml
  label: EXVIV Discovery API
  slug: exviv-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exviv-com/openapi/exviv-com-discovery-api-openapi.yml
- filename: exviv-com-paid-intel-api-openapi.yml
  format: yaml
  label: EXVIV Paid intel API
  slug: exviv-com-paid-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exviv-com/openapi/exviv-com-paid-intel-api-openapi.yml
- filename: exviv-com-paid-market-data-api-openapi.yml
  format: yaml
  label: EXVIV Paid market data API
  slug: exviv-com-paid-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exviv-com/openapi/exviv-com-paid-market-data-api-openapi.yml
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
  domain: exviv.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 19:38:26 2027 GMT
  host: exviv.com
  hsts: true
  hsts_max_age: 31536000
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
name: EXVIV Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for EXVIV, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: EXVIV
provider_slug: exviv-com
slug: exviv-com-domain-security
source_filename: exviv-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exviv.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 19:38:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: exviv.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exviv-com/security/exviv-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Competitor Intelligence
- Market Research
- Software-as-a-Service
- Data Analytics
- Business Intelligence
---
