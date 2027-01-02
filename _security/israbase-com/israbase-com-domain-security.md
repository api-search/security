---
api_specs:
- filename: israbase-com-companies-api-openapi.yml
  format: yaml
  label: IsraBase Companies API
  slug: israbase-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-companies-api-openapi.yml
- filename: israbase-com-company-api-openapi.yml
  format: yaml
  label: IsraBase Company API
  slug: israbase-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-company-api-openapi.yml
- filename: israbase-com-marketplace-api-openapi.yml
  format: yaml
  label: IsraBase Marketplace API
  slug: israbase-com-marketplace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-marketplace-api-openapi.yml
- filename: israbase-com-nonprofit-api-openapi.yml
  format: yaml
  label: IsraBase Nonprofit API
  slug: israbase-com-nonprofit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-nonprofit-api-openapi.yml
- filename: israbase-com-partnership-api-openapi.yml
  format: yaml
  label: IsraBase Partnership API
  slug: israbase-com-partnership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-partnership-api-openapi.yml
- filename: israbase-com-search-api-openapi.yml
  format: yaml
  label: IsraBase Search API
  slug: israbase-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-search-api-openapi.yml
- filename: israbase-com-stats-api-openapi.yml
  format: yaml
  label: IsraBase Stats API
  slug: israbase-com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/israbase-com/openapi/israbase-com-stats-api-openapi.yml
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
  domain: israbase.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 18 08:12:20 2027 GMT
  host: israbase.com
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
name: IsraBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for IsraBase, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: IsraBase
provider_slug: israbase-com
slug: israbase-com-domain-security
source_filename: israbase-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: israbase.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 18 08:12:20 2027 GMT\n  hsts: false\ndomains:\n- domain: israbase.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/israbase-com/security/israbase-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Data
- Israel
- Companies
- Registry
- Open Data
---
