---
api_specs:
- filename: kpmg-locations-api-openapi.yml
  format: yaml
  label: KPMG Locations API
  slug: kpmg-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-locations-api-openapi.yml
- filename: kpmg-organizations-api-openapi.yml
  format: yaml
  label: KPMG Organizations API
  slug: kpmg-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-organizations-api-openapi.yml
- filename: kpmg-producttemplates-api-openapi.yml
  format: yaml
  label: KPMG Product Templates API
  slug: kpmg-producttemplates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-producttemplates-api-openapi.yml
- filename: kpmg-token-api-openapi.yml
  format: yaml
  label: KPMG Token API
  slug: kpmg-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kpmg/openapi/kpmg-token-api-openapi.yml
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
  domain: kpmg.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - notion
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: kpmgorigins.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: May  6 23:59:59 2027 GMT
  host: kpmg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 28 09:34:03 2027 GMT
  host: help.kpmgorigins.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 31 23:59:59 2027 GMT
  host: app.kpmgorigins.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KPMG Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KPMG, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: KPMG
provider_slug: kpmg
slug: kpmg-domain-security
source_filename: kpmg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kpmg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  6 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.kpmgorigins.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 09:34:03 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.kpmgorigins.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 31 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: kpmg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - notion\n  mx: 4\n  null_mx: false\n\
  \  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: kpmgorigins.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 4\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kpmg/security/kpmg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Consulting
- Audit
- Tax
- Legal
- Professional Services
- Big Four
- Advisory
- Artificial Intelligence
- Trusted AI
- ESG
- Sustainability
- Risk Management
- Regulations
- Cybersecurity
- Strategy
- Technology
- Workforce
- Research
- Insights
- Industry Analysis
- Transformation
- Pillar Two
- Waste Tracking
---
