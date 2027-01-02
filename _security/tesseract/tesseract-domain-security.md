---
api_specs:
- filename: tesseract-clients-api-openapi.yml
  format: yaml
  label: Tesseract Clients API
  slug: tesseract-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseract/openapi/tesseract-clients-api-openapi.yml
- filename: tesseract-health-api-openapi.yml
  format: yaml
  label: Tesseract Health API
  slug: tesseract-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseract/openapi/tesseract-health-api-openapi.yml
- filename: tesseract-insights-api-openapi.yml
  format: yaml
  label: Tesseract Insights API
  slug: tesseract-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseract/openapi/tesseract-insights-api-openapi.yml
- filename: tesseract-strategies-api-openapi.yml
  format: yaml
  label: Tesseract Strategies API
  slug: tesseract-strategies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseract/openapi/tesseract-strategies-api-openapi.yml
- filename: tesseract-vaults-api-openapi.yml
  format: yaml
  label: Tesseract Vaults API
  slug: tesseract-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tesseract/openapi/tesseract-vaults-api-openapi.yml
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
  domain: tesseract.fi
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar  7 02:18:02 2027 GMT
  host: tesseract.fi
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 13 19:06:50 2027 GMT
  host: docs.tesseract.fi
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
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: api.vault.tesseract.fi
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Tesseract Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Tesseract, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Tesseract
provider_slug: tesseract
slug: tesseract-domain-security
source_filename: tesseract-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: tesseract.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 02:18:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.tesseract.fi\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 19:06:50 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vault.tesseract.fi\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: tesseract.fi\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc:\
  \ true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/tesseract/security/tesseract-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Cryptocurrency
- DeFi
- Lending
- Yield
- Digital Assets
- Ethereum
- MiCA
- Vault
- Institutional
---
