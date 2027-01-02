---
api_specs:
- filename: birdsift-com-auth-api-openapi.yml
  format: yaml
  label: BirdSift Auth API
  slug: birdsift-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-auth-api-openapi.yml
- filename: birdsift-com-credits-api-openapi.yml
  format: yaml
  label: BirdSift Credits API
  slug: birdsift-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-credits-api-openapi.yml
- filename: birdsift-com-docs-api-openapi.yml
  format: yaml
  label: BirdSift Docs API
  slug: birdsift-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-docs-api-openapi.yml
- filename: birdsift-com-leads-api-openapi.yml
  format: yaml
  label: BirdSift Leads API
  slug: birdsift-com-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-leads-api-openapi.yml
- filename: birdsift-com-mcp-api-openapi.yml
  format: yaml
  label: BirdSift MCP API
  slug: birdsift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-mcp-api-openapi.yml
- filename: birdsift-com-searches-api-openapi.yml
  format: yaml
  label: BirdSift Searches API
  slug: birdsift-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/birdsift-com/openapi/birdsift-com-searches-api-openapi.yml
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
  domain: birdsift.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 02:57:33 2027 GMT
  host: birdsift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 11 12:25:38 2027 GMT
  host: www.birdsift.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  5 01:35:21 2027 GMT
  host: api.birdsift.com
  hsts: null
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
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: BirdSift Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for BirdSift, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: BirdSift
provider_slug: birdsift-com
slug: birdsift-com-domain-security
source_filename: birdsift-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: birdsift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 02:57:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.birdsift.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 12:25:38 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.birdsift.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  5 01:35:21 2027 GMT\n  hsts: null\ndomains:\n- domain: birdsift.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n\
  \    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/birdsift-com/security/birdsift-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Lead Generation
- Web Design
- Software-as-a-Service
- Marketing
---
