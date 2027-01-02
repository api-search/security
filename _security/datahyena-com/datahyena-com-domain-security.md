---
api_specs:
- filename: datahyena-com-acquisitions-api-openapi.yml
  format: yaml
  label: datahyena-com Acquisitions API
  slug: datahyena-com-acquisitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-acquisitions-api-openapi.yml
- filename: datahyena-com-companies-api-openapi.yml
  format: yaml
  label: datahyena-com Companies API
  slug: datahyena-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-companies-api-openapi.yml
- filename: datahyena-com-exec-moves-api-openapi.yml
  format: yaml
  label: datahyena-com Exec Moves API
  slug: datahyena-com-exec-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-exec-moves-api-openapi.yml
- filename: datahyena-com-funding-events-api-openapi.yml
  format: yaml
  label: datahyena-com Funding Events API
  slug: datahyena-com-funding-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-funding-events-api-openapi.yml
- filename: datahyena-com-hiring-signals-api-openapi.yml
  format: yaml
  label: datahyena-com Hiring Signals API
  slug: datahyena-com-hiring-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-hiring-signals-api-openapi.yml
- filename: datahyena-com-investors-api-openapi.yml
  format: yaml
  label: datahyena-com Investors API
  slug: datahyena-com-investors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datahyena-com/openapi/datahyena-com-investors-api-openapi.yml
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
  domain: datahyena.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 00:50:43 2027 GMT
  host: datahyena.com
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
- cert_expires: Feb 28 22:18:05 2027 GMT
  host: api.datahyena.com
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: datahyena-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for datahyena-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: datahyena-com
provider_slug: datahyena-com
slug: datahyena-com-domain-security
source_filename: datahyena-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: datahyena.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:50:43 2027 GMT\n  hsts: false\n- host: api.datahyena.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 22:18:05 2027 GMT\n  hsts: null\ndomains:\n- domain: datahyena.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/datahyena-com/security/datahyena-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Funding
- M&A
- Hiring
---
