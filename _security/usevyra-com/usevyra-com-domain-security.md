---
api_specs:
- filename: usevyra-com-account-api-openapi.yml
  format: yaml
  label: Vyra Account API
  slug: usevyra-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-account-api-openapi.yml
- filename: usevyra-com-uploads-api-openapi.yml
  format: yaml
  label: Vyra Uploads API
  slug: usevyra-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-uploads-api-openapi.yml
- filename: usevyra-com-videos-api-openapi.yml
  format: yaml
  label: Vyra Videos API
  slug: usevyra-com-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/usevyra-com/openapi/usevyra-com-videos-api-openapi.yml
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
  domain: usevyra.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
- bimi: false
  caa:
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: run.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 19 08:28:08 2027 GMT
  host: usevyra.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:33:51 2027 GMT
  host: vyra-public-api-dd677jigfq-uc.a.run.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Vyra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vyra, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Vyra
provider_slug: usevyra-com
slug: usevyra-com-domain-security
source_filename: usevyra-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: usevyra.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 08:28:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: vyra-public-api-dd677jigfq-uc.a.run.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:33:51 2027 GMT\n  hsts: null\ndomains:\n- domain: usevyra.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: run.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 0\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/usevyra-com/security/usevyra-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Editing
- Software-as-a-Service
- Creator Tools
- Startups
---
