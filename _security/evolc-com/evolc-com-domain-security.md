---
api_specs:
- filename: evolc-com-accounts-api-openapi.yml
  format: yaml
  label: Evolc Accounts API
  slug: evolc-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-accounts-api-openapi.yml
- filename: evolc-com-companies-api-openapi.yml
  format: yaml
  label: Evolc Companies API
  slug: evolc-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-companies-api-openapi.yml
- filename: evolc-com-moves-api-openapi.yml
  format: yaml
  label: Evolc Moves API
  slug: evolc-com-moves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-moves-api-openapi.yml
- filename: evolc-com-searches-api-openapi.yml
  format: yaml
  label: Evolc Searches API
  slug: evolc-com-searches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-searches-api-openapi.yml
- filename: evolc-com-signals-api-openapi.yml
  format: yaml
  label: Evolc Signals API
  slug: evolc-com-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/evolc-com/openapi/evolc-com-signals-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-28'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: evolc.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar 18 10:00:15 2027 GMT
  host: evolc.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Evolc Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Evolc, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Evolc
provider_slug: evolc-com
slug: evolc-com-domain-security
source_filename: evolc-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: evolc.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 10:00:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: evolc.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-28'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/evolc-com/security/evolc-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company Search
- B2B Sales
- Business Signals
- Hiring Data
- Funding Data
- Public Tenders
- API
- Plugins
---
