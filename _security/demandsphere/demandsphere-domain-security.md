---
api_specs:
- filename: demandsphere-keywords-api-openapi.yml
  format: yaml
  label: DemandSphere Keywords API
  slug: demandsphere-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-keywords-api-openapi.yml
- filename: demandsphere-pages-api-openapi.yml
  format: yaml
  label: DemandSphere Pages API
  slug: demandsphere-pages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-pages-api-openapi.yml
- filename: demandsphere-searchengines-api-openapi.yml
  format: yaml
  label: DemandSphere SearchEngines API
  slug: demandsphere-searchengines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-searchengines-api-openapi.yml
- filename: demandsphere-sites-api-openapi.yml
  format: yaml
  label: DemandSphere Sites API
  slug: demandsphere-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/demandsphere/openapi/demandsphere-sites-api-openapi.yml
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
  domain: demandsphere.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  4 02:46:30 2027 GMT
  host: demandsphere.com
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
- cert_expires: Feb 25 22:55:19 2027 GMT
  host: www.demandsphere.com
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
- cert_expires: Mar 14 08:51:05 2027 GMT
  host: api.demandsphere.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: DemandSphere Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DemandSphere, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: DemandSphere
provider_slug: demandsphere
slug: demandsphere-domain-security
source_filename: demandsphere-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: demandsphere.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  4 02:46:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.demandsphere.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 22:55:19 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.demandsphere.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 08:51:05 2027 GMT\n  hsts: false\ndomains:\n- domain: demandsphere.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt:\
  \ false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/demandsphere/security/demandsphere-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- SEO
- Search Intelligence
- SERP Analytics
- AI Search
- LLM Visibility
- Rank Tracking
- Analytics
- MCP
---
