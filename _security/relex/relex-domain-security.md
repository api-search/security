---
api_specs:
- filename: relex-environments-api-openapi.yml
  format: yaml
  label: RELEX Solutions Environments API
  slug: relex-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-environments-api-openapi.yml
- filename: relex-events-api-openapi.yml
  format: yaml
  label: RELEX Solutions Events API
  slug: relex-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-events-api-openapi.yml
- filename: relex-health-api-openapi.yml
  format: yaml
  label: RELEX Solutions Health API
  slug: relex-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-health-api-openapi.yml
- filename: relex-master-data-api-openapi.yml
  format: yaml
  label: RELEX Solutions Master data API
  slug: relex-master-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-master-data-api-openapi.yml
- filename: relex-metadata-api-openapi.yml
  format: yaml
  label: RELEX Solutions Metadata API
  slug: relex-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-metadata-api-openapi.yml
- filename: relex-metrics-api-openapi.yml
  format: yaml
  label: RELEX Solutions Metrics API
  slug: relex-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-metrics-api-openapi.yml
- filename: relex-transactions-api-openapi.yml
  format: yaml
  label: RELEX Solutions Transactions API
  slug: relex-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/relex/openapi/relex-transactions-api-openapi.yml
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
  domain: relexsolutions.com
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
  - miro
  - openai
hosts:
- cert_expires: Mar 12 08:16:04 2027 GMT
  host: www.relexsolutions.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  8 14:35:40 2027 GMT
  host: eu.rest.relexsolutions.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 18:59:19 2027 GMT
  host: eu.monitor.relexsolutions.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RELEX Solutions Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RELEX Solutions, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: RELEX Solutions
provider_slug: relex
slug: relex-domain-security
source_filename: relex-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.relexsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 08:16:04 2027 GMT\n  hsts: false\n- host: eu.rest.relexsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 14:35:40 2027 GMT\n  hsts: null\n- host: eu.monitor.relexsolutions.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 18:59:19 2027 GMT\n  hsts: null\ndomains:\n- domain: relexsolutions.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - miro\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked:\
  \ '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/relex/security/relex-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Supply Chain
- Retail
- Demand Planning
- Inventory
- Forecasting
- Pricing
- Enterprise Software
- Data Integration
- Company
---
