---
api_specs:
- filename: ticexplorer-com-admin-api-openapi.yml
  format: yaml
  label: ticexplorer-com Admin API
  slug: ticexplorer-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-admin-api-openapi.yml
- filename: ticexplorer-com-analytics-api-openapi.yml
  format: yaml
  label: ticexplorer-com Analytics API
  slug: ticexplorer-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-analytics-api-openapi.yml
- filename: ticexplorer-com-claims-api-openapi.yml
  format: yaml
  label: ticexplorer-com Claims API
  slug: ticexplorer-com-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-claims-api-openapi.yml
- filename: ticexplorer-com-codes-api-openapi.yml
  format: yaml
  label: ticexplorer-com Codes API
  slug: ticexplorer-com-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-codes-api-openapi.yml
- filename: ticexplorer-com-guide-api-openapi.yml
  format: yaml
  label: ticexplorer-com Guide API
  slug: ticexplorer-com-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-guide-api-openapi.yml
- filename: ticexplorer-com-plans-api-openapi.yml
  format: yaml
  label: ticexplorer-com Plans API
  slug: ticexplorer-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-plans-api-openapi.yml
- filename: ticexplorer-com-providers-api-openapi.yml
  format: yaml
  label: ticexplorer-com Providers API
  slug: ticexplorer-com-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-providers-api-openapi.yml
- filename: ticexplorer-com-rates-api-openapi.yml
  format: yaml
  label: ticexplorer-com Rates API
  slug: ticexplorer-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ticexplorer-com/openapi/ticexplorer-com-rates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: ticexplorer.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 08:40:13 2027 GMT
  host: ticexplorer.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 20 08:40:13 2027 GMT
  host: api.ticexplorer.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: ticexplorer-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ticexplorer-com, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: ticexplorer-com
provider_slug: ticexplorer-com
slug: ticexplorer-com-domain-security
source_filename: ticexplorer-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: ticexplorer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:40:13 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.ticexplorer.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 08:40:13 2027 GMT\n  hsts: null\ndomains:\n- domain: ticexplorer.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/ticexplorer-com/security/ticexplorer-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Health
- Finance
- Transparency
- Healthcare
---
