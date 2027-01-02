---
api_specs:
- filename: moosend-campaigns-api-openapi.yml
  format: yaml
  label: Moosend Campaigns API
  slug: moosend-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moosend/openapi/moosend-campaigns-api-openapi.yml
- filename: moosend-mailing-lists-api-openapi.yml
  format: yaml
  label: Moosend Mailing Lists API
  slug: moosend-mailing-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moosend/openapi/moosend-mailing-lists-api-openapi.yml
- filename: moosend-segments-api-openapi.yml
  format: yaml
  label: Moosend Segments API
  slug: moosend-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moosend/openapi/moosend-segments-api-openapi.yml
- filename: moosend-subscribers-api-openapi.yml
  format: yaml
  label: Moosend Subscribers API
  slug: moosend-subscribers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/moosend/openapi/moosend-subscribers-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "awstrust.com"
  - 0 issuewild "globalsign.com"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: moosend.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - google
  - microsoft
hosts:
- cert_expires: Apr  6 16:03:03 2027 GMT
  host: moosend.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:38:24 2027 GMT
  host: api.moosend.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Moosend Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Moosend, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Moosend
provider_slug: moosend
slug: moosend-domain-security
source_filename: moosend-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: moosend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  6 16:03:03 2027 GMT\n  hsts: false\n- host: api.moosend.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:38:24 2027 GMT\n  hsts: null\ndomains:\n- domain: moosend.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"awstrust.com\"\n  - 0 issuewild \"globalsign.com\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - google\n  - microsoft\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published:\
  \ false\n"
source_yaml_url: https://artifacts.apis.io/moosend/security/moosend-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Email Marketing
- Marketing Automation
- Campaigns
- Mailing Lists
- Subscribers
- Transactional Email
- SMTP
- Segmentation
- Analytics
- Email
- Newsletters
- Landing Pages
- Website Tracking
- Marketing
---
