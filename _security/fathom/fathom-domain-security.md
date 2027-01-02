---
api_specs:
- filename: fathom-account-api-openapi.yml
  format: yaml
  label: Fathom Analytics Account API
  slug: fathom-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fathom/openapi/fathom-account-api-openapi.yml
- filename: fathom-events-api-openapi.yml
  format: yaml
  label: Fathom Analytics Events API
  slug: fathom-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fathom/openapi/fathom-events-api-openapi.yml
- filename: fathom-milestones-api-openapi.yml
  format: yaml
  label: Fathom Analytics Milestones API
  slug: fathom-milestones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fathom/openapi/fathom-milestones-api-openapi.yml
- filename: fathom-reports-api-openapi.yml
  format: yaml
  label: Fathom Analytics Reports API
  slug: fathom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fathom/openapi/fathom-reports-api-openapi.yml
- filename: fathom-sites-api-openapi.yml
  format: yaml
  label: Fathom Analytics Sites API
  slug: fathom-sites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fathom/openapi/fathom-sites-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: usefathom.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - stripe
hosts:
- cert_expires: Jan 21 23:17:08 2027 GMT
  host: usefathom.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun  3 00:51:32 2027 GMT
  host: api.usefathom.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Fathom Analytics Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Fathom Analytics, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Fathom Analytics
provider_slug: fathom
slug: fathom-domain-security
source_filename: fathom-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usefathom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 23:17:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.usefathom.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun  3 00:51:32 2027 GMT\n  hsts: false\ndomains:\n- domain: usefathom.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - stripe\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fathom/security/fathom-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Analytics
- Privacy
- GDPR
- Website Analytics
- Cookieless
- Page Views
- Event
- Reporting
---
