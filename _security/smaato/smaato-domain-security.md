---
api_specs:
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Smaato (Verve Brand+) Publisher Reporting API
  slug: publisher-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Smaato (Verve Brand+) Demand Reporting API
  slug: demand-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
- filename: smaato-openapi-generated.yml
  format: yaml
  label: Verve Marketplace Deal API
  slug: marketplace-deal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smaato/openapi/_ae-authored/smaato-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: smaato.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verve.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - google
  - microsoft
  - notion
  - openai
hosts:
- cert_expires: Mar  5 19:55:20 2027 GMT
  host: www.smaato.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  2 03:44:04 2027 GMT
  host: developers-brand.verve.com
  hsts: null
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
- cert_expires: Feb  3 17:30:57 2027 GMT
  host: api-reporting.verve.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Smaato Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Smaato, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Smaato
provider_slug: smaato
slug: smaato-domain-security
source_filename: smaato-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.smaato.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  5 19:55:20 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers-brand.verve.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 03:44:04 2027 GMT\n  hsts: null\n- host: api-reporting.verve.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 17:30:57 2027 GMT\n  hsts: null\ndomains:\n- domain: smaato.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n- domain: verve.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/smaato/security/smaato-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- AdTech
- Mobile Advertising
- Programmatic
- OpenRTB
- Reporting
- SDK
---
