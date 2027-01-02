---
api_specs:
- filename: arthur-j-gallagher-access-groups-api-openapi.yml
  format: yaml
  label: Arthur J. Gallagher Access Groups API
  slug: arthur-j-gallagher-access-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arthur-j-gallagher/openapi/arthur-j-gallagher-access-groups-api-openapi.yml
- filename: arthur-j-gallagher-alarms-api-openapi.yml
  format: yaml
  label: Arthur J. Gallagher Alarms API
  slug: arthur-j-gallagher-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arthur-j-gallagher/openapi/arthur-j-gallagher-alarms-api-openapi.yml
- filename: arthur-j-gallagher-cardholders-api-openapi.yml
  format: yaml
  label: Arthur J. Gallagher Cardholders API
  slug: arthur-j-gallagher-cardholders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arthur-j-gallagher/openapi/arthur-j-gallagher-cardholders-api-openapi.yml
- filename: arthur-j-gallagher-events-api-openapi.yml
  format: yaml
  label: Arthur J. Gallagher Events API
  slug: arthur-j-gallagher-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arthur-j-gallagher/openapi/arthur-j-gallagher-events-api-openapi.yml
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
  domain: ajg.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - cisco
  - globalsign
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gallagherbassett.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - globalsign
  - microsoft
hosts:
- cert_expires: Jan 28 23:59:59 2027 GMT
  host: www.ajg.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 10 23:59:59 2027 GMT
  host: developer.gallagherbassett.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May  2 23:59:59 2027 GMT
  host: api.gallagherbassett.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arthur J. Gallagher Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arthur J. Gallagher, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Arthur J. Gallagher
provider_slug: arthur-j-gallagher
slug: arthur-j-gallagher-domain-security
source_filename: arthur-j-gallagher-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.ajg.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developer.gallagherbassett.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 10 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.gallagherbassett.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: ajg.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - cisco\n  - globalsign\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n\
  \  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gallagherbassett.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - globalsign\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arthur-j-gallagher/security/arthur-j-gallagher-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Insurance
- Brokerage
- Risk Management
- Claims Management
- Security
- Benefits
- Fortune 1000
- Employee Benefits
---
