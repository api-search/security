---
api_specs:
- filename: skeepers-brand-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Brand Reviews API
  slug: skeepers-brand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-brand-reviews-api-openapi.yml
- filename: skeepers-product-reviews-api-openapi.yml
  format: yaml
  label: Skeepers Product Reviews API
  slug: skeepers-product-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-product-reviews-api-openapi.yml
- filename: skeepers-purchase-events-api-openapi.yml
  format: yaml
  label: Skeepers Purchase Events API
  slug: skeepers-purchase-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skeepers/openapi/skeepers-purchase-events-api-openapi.yml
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
  domain: skeepers.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Feb 28 01:35:47 2027 GMT
  host: skeepers.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 30 23:59:59 2027 GMT
  host: developers.skeepers.io
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 19 23:59:59 2027 GMT
  host: verified-reviews.api.skeepers.io
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Skeepers Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Skeepers, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Skeepers
provider_slug: skeepers
slug: skeepers-domain-security
source_filename: skeepers-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: skeepers.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 01:35:47 2027 GMT\n  hsts: null\n- host: developers.skeepers.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 30 23:59:59 2027 GMT\n  hsts: false\n- host: verified-reviews.api.skeepers.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 19 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: skeepers.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/skeepers/security/skeepers-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- User Generated Content
- Ratings and Reviews
- Influencer Marketing
- Creator Marketing
- Brand Communities
- Marketing
- E-Commerce
---
