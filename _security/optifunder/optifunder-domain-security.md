---
api_specs:
- filename: optifunder-authenticate-api-openapi.yml
  format: yaml
  label: OptiFunder Authenticate API
  slug: optifunder-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-authenticate-api-openapi.yml
- filename: optifunder-authentication-api-openapi.yml
  format: yaml
  label: OptiFunder Authentication API
  slug: optifunder-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-authentication-api-openapi.yml
- filename: optifunder-fedref-api-openapi.yml
  format: yaml
  label: OptiFunder Fedref API
  slug: optifunder-fedref-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-fedref-api-openapi.yml
- filename: optifunder-health-check-api-openapi.yml
  format: yaml
  label: OptiFunder Health Check API
  slug: optifunder-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/optifunder/openapi/optifunder-health-check-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: optifunder.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Feb 18 09:56:01 2027 GMT
  host: www.optifunder.com
  hsts: true
  hsts_max_age: 31536000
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: OptiFunder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for OptiFunder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: OptiFunder
provider_slug: optifunder
slug: optifunder-domain-security
source_filename: optifunder-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.optifunder.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 09:56:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: optifunder.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/optifunder/security/optifunder-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Warehouse Management
- Mortgage Originators
- Warehouse Lenders
- Funding Lifecycle
- Mortgage
- Fintech
- Lending
---
