---
api_specs:
- filename: exit1-dev-checks-api-openapi.yml
  format: yaml
  label: Exit1.dev Checks API
  slug: exit1-dev-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exit1-dev/openapi/exit1-dev-checks-api-openapi.yml
- filename: exit1-dev-history-api-openapi.yml
  format: yaml
  label: Exit1.dev History API
  slug: exit1-dev-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exit1-dev/openapi/exit1-dev-history-api-openapi.yml
- filename: exit1-dev-statistics-api-openapi.yml
  format: yaml
  label: Exit1.dev Statistics API
  slug: exit1-dev-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/exit1-dev/openapi/exit1-dev-statistics-api-openapi.yml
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
  domain: exit1.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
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
  domain: cloudfunctions.net
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 04:49:18 2027 GMT
  host: exit1.dev
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  6 02:42:16 2027 GMT
  host: docs.exit1.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 22 08:34:45 2027 GMT
  host: us-central1-exit1-dev.cloudfunctions.net
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Exit1.dev Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Exit1.dev, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Exit1.dev
provider_slug: exit1-dev
slug: exit1-dev-domain-security
source_filename: exit1-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: exit1.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:49:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.exit1.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 02:42:16 2027 GMT\n  hsts: false\n- host: us-central1-exit1-dev.cloudfunctions.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 08:34:45 2027 GMT\n  hsts: null\ndomains:\n- domain: exit1.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: cloudfunctions.net\n\
  \  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/exit1-dev/security/exit1-dev-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Monitoring
- Uptime
- Free
---
