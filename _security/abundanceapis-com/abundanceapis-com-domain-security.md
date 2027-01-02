---
api_specs:
- filename: abundanceapis-com-cors-proxy-api-openapi.yml
  format: yaml
  label: abundanceapis-com CORS Proxy API
  slug: abundanceapis-com-cors-proxy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abundanceapis-com/openapi/abundanceapis-com-cors-proxy-api-openapi.yml
- filename: abundanceapis-com-system-api-openapi.yml
  format: yaml
  label: abundanceapis-com System API
  slug: abundanceapis-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abundanceapis-com/openapi/abundanceapis-com-system-api-openapi.yml
- filename: abundanceapis-com-tools-api-openapi.yml
  format: yaml
  label: abundanceapis-com Tools API
  slug: abundanceapis-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/abundanceapis-com/openapi/abundanceapis-com-tools-api-openapi.yml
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
  domain: abundanceapis.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 26 08:36:10 2027 GMT
  host: abundanceapis.com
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
name: abundanceapis-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for abundanceapis-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=none).'
provider_name: abundanceapis-com
provider_slug: abundanceapis-com
slug: abundanceapis-com-domain-security
source_filename: abundanceapis-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: abundanceapis.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 08:36:10 2027 GMT\n  hsts: false\ndomains:\n- domain: abundanceapis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/abundanceapis-com/security/abundanceapis-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Developer Tools
- Data Validation
- Geolocation
- Finance
- Utilities
---
