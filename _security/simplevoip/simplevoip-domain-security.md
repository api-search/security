---
api_specs:
- filename: simplevoip-call-recordings-api-openapi.yml
  format: yaml
  label: SimpleVoIP Call Recordings API
  slug: simplevoip-call-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplevoip/openapi/simplevoip-call-recordings-api-openapi.yml
- filename: simplevoip-cdr-api-openapi.yml
  format: yaml
  label: SimpleVoIP CDR API
  slug: simplevoip-cdr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplevoip/openapi/simplevoip-cdr-api-openapi.yml
- filename: simplevoip-music-on-hold-api-openapi.yml
  format: yaml
  label: SimpleVoIP Music on Hold API
  slug: simplevoip-music-on-hold-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplevoip/openapi/simplevoip-music-on-hold-api-openapi.yml
- filename: simplevoip-sms-api-openapi.yml
  format: yaml
  label: SimpleVoIP SMS API
  slug: simplevoip-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplevoip/openapi/simplevoip-sms-api-openapi.yml
- filename: simplevoip-time-of-day-api-openapi.yml
  format: yaml
  label: SimpleVoIP Time of Day API
  slug: simplevoip-time-of-day-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/simplevoip/openapi/simplevoip-time-of-day-api-openapi.yml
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
  domain: simplevoip.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: simplevoip.us
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar 28 23:59:59 2027 GMT
  host: simplevoip.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: public.simplevoip.us
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: SimpleVoIP Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for SimpleVoIP, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: SimpleVoIP
provider_slug: simplevoip
slug: simplevoip-domain-security
source_filename: simplevoip-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: simplevoip.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 28 23:59:59 2027 GMT\n  hsts: false\n- host: public.simplevoip.us\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: simplevoip.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: simplevoip.us\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n\
  \  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/simplevoip/security/simplevoip-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- VoIP
- Communications
- UCaaS
- Artificial Intelligence
- Small Business
---
