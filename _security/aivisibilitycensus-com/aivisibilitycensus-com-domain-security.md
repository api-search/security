---
api_specs:
- filename: aivisibilitycensus-com-engine-link-stats-api-openapi.yml
  format: yaml
  label: AI Visibility Census Engine Link Stats API
  slug: aivisibilitycensus-com-engine-link-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-engine-link-stats-api-openapi.yml
- filename: aivisibilitycensus-com-lists-api-openapi.yml
  format: yaml
  label: AI Visibility Census Lists API
  slug: aivisibilitycensus-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-lists-api-openapi.yml
- filename: aivisibilitycensus-com-meta-api-openapi.yml
  format: yaml
  label: AI Visibility Census Meta API
  slug: aivisibilitycensus-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-meta-api-openapi.yml
- filename: aivisibilitycensus-com-brands-api-openapi.yml
  format: yaml
  label: AI Visibility Census Brands API
  slug: aivisibilitycensus-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-brands-api-openapi.yml
- filename: aivisibilitycensus-com-crawl-statistics-api-openapi.yml
  format: yaml
  label: AI Visibility Census Crawl Statistics API
  slug: aivisibilitycensus-com-crawl-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aivisibilitycensus-com/openapi/aivisibilitycensus-com-crawl-statistics-api-openapi.yml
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
  domain: aivisibilitycensus.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: workers.dev
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 15 12:10:45 2027 GMT
  host: aivisibilitycensus.com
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
- cert_expires: Feb 26 17:45:48 2027 GMT
  host: avc-census-api.aivisibilitycensus.workers.dev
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
name: AI Visibility Census Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AI Visibility Census, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AI Visibility Census
provider_slug: aivisibilitycensus-com
slug: aivisibilitycensus-com-domain-security
source_filename: aivisibilitycensus-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: aivisibilitycensus.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 12:10:45 2027 GMT\n  hsts: false\n- host: avc-census-api.aivisibilitycensus.workers.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 26 17:45:48 2027 GMT\n  hsts: false\ndomains:\n- domain: aivisibilitycensus.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain:\
  \ workers.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aivisibilitycensus-com/security/aivisibilitycensus-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Data
- Visibility
- Census
- Open Data
- Ireland
---
