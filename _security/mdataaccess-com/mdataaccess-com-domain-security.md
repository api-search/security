---
api_specs:
- filename: mdataaccess-com-discovery-api-openapi.yml
  format: yaml
  label: MDataAccess Discovery API
  slug: mdataaccess-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-discovery-api-openapi.yml
- filename: mdataaccess-com-enrichment-api-openapi.yml
  format: yaml
  label: MDataAccess Enrichment API
  slug: mdataaccess-com-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-enrichment-api-openapi.yml
- filename: mdataaccess-com-intelligence-api-openapi.yml
  format: yaml
  label: MDataAccess Intelligence API
  slug: mdataaccess-com-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-intelligence-api-openapi.yml
- filename: mdataaccess-com-system-api-openapi.yml
  format: yaml
  label: MDataAccess System API
  slug: mdataaccess-com-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-system-api-openapi.yml
- filename: mdataaccess-com-web-api-openapi.yml
  format: yaml
  label: MDataAccess Web API
  slug: mdataaccess-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mdataaccess-com/openapi/mdataaccess-com-web-api-openapi.yml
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
  domain: mdataaccess.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 16 16:48:26 2027 GMT
  host: mdataaccess.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: MDataAccess Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MDataAccess, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: MDataAccess
provider_slug: mdataaccess-com
slug: mdataaccess-com-domain-security
source_filename: mdataaccess-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: mdataaccess.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 16 16:48:26 2027 GMT\n  hsts: null\ndomains:\n- domain: mdataaccess.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mdataaccess-com/security/mdataaccess-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Data
- Business Intelligence
- Machine-native API
- Pay-per-request
---
