---
api_specs:
- filename: companyregistryapi-com-openapi.yml
  format: yaml
  label: Company Registry API
  slug: company-registry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/companyregistryapi-com/openapi/companyregistryapi-com-openapi.yml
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
  domain: companyregistryapi.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 23:16:04 2027 GMT
  host: companyregistryapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:16:04 2027 GMT
  host: api.companyregistryapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar  4 23:16:04 2027 GMT
  host: mcp.companyregistryapi.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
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
name: CompanyRegistryAPI.com (Coragrid) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CompanyRegistryAPI.com (Coragrid), probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CompanyRegistryAPI.com (Coragrid)
provider_slug: companyregistryapi-com
slug: companyregistryapi-com-domain-security
source_filename: companyregistryapi-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: companyregistryapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:16:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.companyregistryapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:16:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: mcp.companyregistryapi.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 23:16:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: companyregistryapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\
  \ []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/companyregistryapi-com/security/companyregistryapi-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company Data
- Search
- Registry
- Free Tier
- International
- JSON
- Coragrid
---
