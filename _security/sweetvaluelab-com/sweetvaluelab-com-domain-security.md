---
api_specs:
- filename: sweetvaluelab-com-account-api-openapi.yml
  format: yaml
  label: SweetValueLab Account API
  slug: sweetvaluelab-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-account-api-openapi.yml
- filename: sweetvaluelab-com-ai-bubble-api-openapi.yml
  format: yaml
  label: SweetValueLab AI bubble API
  slug: sweetvaluelab-com-ai-bubble-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-ai-bubble-api-openapi.yml
- filename: sweetvaluelab-com-authoring-api-openapi.yml
  format: yaml
  label: SweetValueLab Authoring API
  slug: sweetvaluelab-com-authoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-authoring-api-openapi.yml
- filename: sweetvaluelab-com-calendar-api-openapi.yml
  format: yaml
  label: SweetValueLab Calendar API
  slug: sweetvaluelab-com-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-calendar-api-openapi.yml
- filename: sweetvaluelab-com-long-tail-api-openapi.yml
  format: yaml
  label: SweetValueLab Long tail API
  slug: sweetvaluelab-com-long-tail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-long-tail-api-openapi.yml
- filename: sweetvaluelab-com-partners-api-openapi.yml
  format: yaml
  label: SweetValueLab Partners API
  slug: sweetvaluelab-com-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-partners-api-openapi.yml
- filename: sweetvaluelab-com-rates-api-openapi.yml
  format: yaml
  label: SweetValueLab Rates API
  slug: sweetvaluelab-com-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-rates-api-openapi.yml
- filename: sweetvaluelab-com-restaurants-api-openapi.yml
  format: yaml
  label: SweetValueLab Restaurants API
  slug: sweetvaluelab-com-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-restaurants-api-openapi.yml
- filename: sweetvaluelab-com-sector-boards-api-openapi.yml
  format: yaml
  label: SweetValueLab Sector boards API
  slug: sweetvaluelab-com-sector-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sector-boards-api-openapi.yml
- filename: sweetvaluelab-com-sentiment-api-openapi.yml
  format: yaml
  label: SweetValueLab Sentiment API
  slug: sweetvaluelab-com-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-sentiment-api-openapi.yml
- filename: sweetvaluelab-com-stocks-api-openapi.yml
  format: yaml
  label: SweetValueLab Stocks API
  slug: sweetvaluelab-com-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-stocks-api-openapi.yml
- filename: sweetvaluelab-com-superinvestors-api-openapi.yml
  format: yaml
  label: SweetValueLab Superinvestors API
  slug: sweetvaluelab-com-superinvestors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/sweetvaluelab-com/openapi/sweetvaluelab-com-superinvestors-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: sweetvaluelab.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 14:06:55 2027 GMT
  host: sweetvaluelab.com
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
- cert_expires: Feb 14 14:06:55 2027 GMT
  host: api.sweetvaluelab.com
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
name: SweetValueLab Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SweetValueLab, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: SweetValueLab
provider_slug: sweetvaluelab-com
slug: sweetvaluelab-com-domain-security
source_filename: sweetvaluelab-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: sweetvaluelab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:06:55 2027 GMT\n  hsts: false\n- host: api.sweetvaluelab.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 14:06:55 2027 GMT\n  hsts: null\ndomains:\n- domain: sweetvaluelab.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/sweetvaluelab-com/security/sweetvaluelab-com-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Company
- Finance
- Stocks
- Data
- Tools
- Investor
---
