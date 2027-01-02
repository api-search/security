---
api_specs:
- filename: kuongeo-com-answer-api-openapi.yml
  format: yaml
  label: KUON GEO Answer API
  slug: kuongeo-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-answer-api-openapi.yml
- filename: kuongeo-com-here-api-openapi.yml
  format: yaml
  label: KUON GEO Here API
  slug: kuongeo-com-here-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-here-api-openapi.yml
- filename: kuongeo-com-next-api-openapi.yml
  format: yaml
  label: KUON GEO Next API
  slug: kuongeo-com-next-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-next-api-openapi.yml
- filename: kuongeo-com-quakes-api-openapi.yml
  format: yaml
  label: KUON GEO Quakes API
  slug: kuongeo-com-quakes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kuongeo-com/openapi/kuongeo-com-quakes-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kuongeo.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 23 12:09:25 2027 GMT
  host: kuongeo.com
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
name: KUON GEO Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KUON GEO, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: KUON GEO
provider_slug: kuongeo-com
slug: kuongeo-com-domain-security
source_filename: kuongeo-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kuongeo.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 12:09:25 2027 GMT\n  hsts: false\ndomains:\n- domain: kuongeo.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kuongeo-com/security/kuongeo-com-domain-security.yml
summary_line: TLSv1.3
tags:
- GNSS
- RTK
- Positioning
- Mapping
- Open Data
- Company
---
