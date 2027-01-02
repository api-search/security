---
api_specs:
- filename: quiver-quantitative-beta-api-openapi.yml
  format: yaml
  label: Quiver Quantitative Beta API
  slug: quiver-quantitative-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiver-quantitative/openapi/quiver-quantitative-beta-api-openapi.yml
- filename: quiver-quantitative-tier-1-api-openapi.yml
  format: yaml
  label: Quiver Quantitative Tier 1 API
  slug: quiver-quantitative-tier-1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiver-quantitative/openapi/quiver-quantitative-tier-1-api-openapi.yml
- filename: quiver-quantitative-tier-2-api-openapi.yml
  format: yaml
  label: Quiver Quantitative Tier 2 API
  slug: quiver-quantitative-tier-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiver-quantitative/openapi/quiver-quantitative-tier-2-api-openapi.yml
- filename: quiver-quantitative-tier-new-constructs-ratings-api-openapi.yml
  format: yaml
  label: Quiver Quantitative Tier New Constructs Ratings API
  slug: quiver-quantitative-tier-new-constructs-ratings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quiver-quantitative/openapi/quiver-quantitative-tier-new-constructs-ratings-api-openapi.yml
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
  domain: quiverquant.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 13:48:47 2027 GMT
  host: www.quiverquant.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb  1 13:48:47 2027 GMT
  host: api.quiverquant.com
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Quiver Quantitative Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Quiver Quantitative, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Quiver Quantitative
provider_slug: quiver-quantitative
slug: quiver-quantitative-domain-security
source_filename: quiver-quantitative-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.quiverquant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:48:47 2027 GMT\n  hsts: false\n- host: api.quiverquant.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 13:48:47 2027 GMT\n  hsts: false\ndomains:\n- domain: quiverquant.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/quiver-quantitative/security/quiver-quantitative-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Data
- Finance
- Politics
- Alternative Data
- Financial Data
- Investment Research
- Market Data
- Government Data
- Congressional Trading
---
