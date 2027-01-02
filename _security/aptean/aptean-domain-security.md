---
api_specs:
- filename: aptean-consumers-api-openapi.yml
  format: yaml
  label: Aptean Consumers API
  slug: aptean-consumers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptean/openapi/aptean-consumers-api-openapi.yml
- filename: aptean-events-api-openapi.yml
  format: yaml
  label: Aptean Events API
  slug: aptean-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptean/openapi/aptean-events-api-openapi.yml
- filename: aptean-producers-api-openapi.yml
  format: yaml
  label: Aptean Producers API
  slug: aptean-producers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptean/openapi/aptean-producers-api-openapi.yml
- filename: aptean-event-definitions-api-openapi.yml
  format: yaml
  label: Aptean Event Definitions API
  slug: aptean-event-definitions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptean/openapi/aptean-event-definitions-api-openapi.yml
- filename: aptean-public-keys-api-openapi.yml
  format: yaml
  label: Aptean Public Keys API
  slug: aptean-public-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/aptean/openapi/aptean-public-keys-api-openapi.yml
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
  domain: aptean.com
  mta_sts: true
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - apple
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: apteansharedservices.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb  3 07:31:38 2027 GMT
  host: www.aptean.com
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
- cert_expires: Apr  5 23:59:59 2027 GMT
  host: stg.integration-graph.apteansharedservices.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Aptean Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Aptean, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Aptean
provider_slug: aptean
slug: aptean-domain-security
source_filename: aptean-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.aptean.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 07:31:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: stg.integration-graph.apteansharedservices.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  5 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: aptean.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - docusign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: apteansharedservices.com\n  dnssec: false\n\
  \  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/aptean/security/aptean-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Manufacturing
- ERP
- Supply Chain
- Integration
- Event-Driven
- Webhook
- Enterprise Software
---
