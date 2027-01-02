---
api_specs:
- filename: circana-brands-api-openapi.yml
  format: yaml
  label: Circana Brands API
  slug: circana-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-brands-api-openapi.yml
- filename: circana-categories-api-openapi.yml
  format: yaml
  label: Circana Categories API
  slug: circana-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-categories-api-openapi.yml
- filename: circana-consumer-panel-api-openapi.yml
  format: yaml
  label: Circana Consumer Panel API
  slug: circana-consumer-panel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-consumer-panel-api-openapi.yml
- filename: circana-exports-api-openapi.yml
  format: yaml
  label: Circana Exports API
  slug: circana-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-exports-api-openapi.yml
- filename: circana-market-data-api-openapi.yml
  format: yaml
  label: Circana Market Data API
  slug: circana-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-market-data-api-openapi.yml
- filename: circana-reports-api-openapi.yml
  format: yaml
  label: Circana Reports API
  slug: circana-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-reports-api-openapi.yml
- filename: circana-retailers-api-openapi.yml
  format: yaml
  label: Circana Retailers API
  slug: circana-retailers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/circana/openapi/circana-retailers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "digicert.com"
  - 0 iodef "mailto:infosecalerts@circana.com"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: circana.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Apr 24 23:59:59 2027 GMT
  host: www.circana.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.circana.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Circana Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Circana, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Circana
provider_slug: circana
slug: circana-domain-security
source_filename: circana-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.circana.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.circana.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: circana.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"digicert.com\"\n  - 0 iodef \"mailto:infosecalerts@circana.com\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/circana/security/circana-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Consumer Data
- Market Research
- Retail
- Consumer Packaged Goods
- Point-of-Sale
- Consumer Insights
- Business Intelligence
---
