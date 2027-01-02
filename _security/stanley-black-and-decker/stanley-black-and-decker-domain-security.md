---
api_specs:
- filename: stanley-black-and-decker-assets-api-openapi.yml
  format: yaml
  label: Stanley Black & Decker Assets API
  slug: stanley-black-and-decker-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanley-black-and-decker/openapi/stanley-black-and-decker-assets-api-openapi.yml
- filename: stanley-black-and-decker-batteries-api-openapi.yml
  format: yaml
  label: Stanley Black & Decker Batteries API
  slug: stanley-black-and-decker-batteries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanley-black-and-decker/openapi/stanley-black-and-decker-batteries-api-openapi.yml
- filename: stanley-black-and-decker-jobsites-api-openapi.yml
  format: yaml
  label: Stanley Black & Decker Jobsites API
  slug: stanley-black-and-decker-jobsites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanley-black-and-decker/openapi/stanley-black-and-decker-jobsites-api-openapi.yml
- filename: stanley-black-and-decker-tools-api-openapi.yml
  format: yaml
  label: Stanley Black & Decker Tools API
  slug: stanley-black-and-decker-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanley-black-and-decker/openapi/stanley-black-and-decker-tools-api-openapi.yml
- filename: stanley-black-and-decker-users-api-openapi.yml
  format: yaml
  label: Stanley Black & Decker Users API
  slug: stanley-black-and-decker-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stanley-black-and-decker/openapi/stanley-black-and-decker-users-api-openapi.yml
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
  domain: stanleyblackanddecker.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dewalt.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - miro
hosts:
- cert_expires: Jan  5 08:51:32 2027 GMT
  host: www.stanleyblackanddecker.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 08:14:02 2027 GMT
  host: www.dewalt.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: developer.stanley.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Stanley Black & Decker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Stanley Black & Decker, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Stanley Black & Decker
provider_slug: stanley-black-and-decker
slug: stanley-black-and-decker-domain-security
source_filename: stanley-black-and-decker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.stanleyblackanddecker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan  5 08:51:32 2027 GMT\n  hsts: null\n- host: www.dewalt.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 08:14:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developer.stanley.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: stanleyblackanddecker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: dewalt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n\
  \  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/stanley-black-and-decker/security/stanley-black-and-decker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Tools
- Hardware
- Manufacturing
- IoT
- Connected Tools
- Fortune 500
---
