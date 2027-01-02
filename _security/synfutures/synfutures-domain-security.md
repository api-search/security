---
api_specs:
- filename: synfutures-cash-api-openapi.yml
  format: yaml
  label: SynFutures Cash API
  slug: synfutures-cash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-cash-api-openapi.yml
- filename: synfutures-market-data-api-openapi.yml
  format: yaml
  label: SynFutures Market Data API
  slug: synfutures-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-market-data-api-openapi.yml
- filename: synfutures-one-click-api-openapi.yml
  format: yaml
  label: SynFutures One Click API
  slug: synfutures-one-click-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-one-click-api-openapi.yml
- filename: synfutures-orders-api-openapi.yml
  format: yaml
  label: SynFutures Orders API
  slug: synfutures-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-orders-api-openapi.yml
- filename: synfutures-portfolio-api-openapi.yml
  format: yaml
  label: SynFutures Portfolio API
  slug: synfutures-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-portfolio-api-openapi.yml
- filename: synfutures-stock-api-openapi.yml
  format: yaml
  label: SynFutures Stock API
  slug: synfutures-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/synfutures/openapi/synfutures-stock-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: synfutures.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jun 15 15:52:54 2027 GMT
  host: www.synfutures.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  1 10:59:28 2027 GMT
  host: docs.synfutures.com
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
- cert_expires: Jun 16 13:47:12 2027 GMT
  host: base-api.synfutures.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: SynFutures Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SynFutures, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: SynFutures
provider_slug: synfutures
slug: synfutures-domain-security
source_filename: synfutures-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.synfutures.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 15 15:52:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.synfutures.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 10:59:28 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: base-api.synfutures.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 16 13:47:12 2027 GMT\n  hsts: false\ndomains:\n- domain: synfutures.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/synfutures/security/synfutures-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Cryptocurrency
- DeFi
- Trading
- Derivatives
- Real World Assets
- Blockchain
---
