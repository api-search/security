---
api_specs:
- filename: charter-communications-devices-api-openapi.yml
  format: yaml
  label: Charter Communications Devices API
  slug: charter-communications-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charter-communications/openapi/charter-communications-devices-api-openapi.yml
- filename: charter-communications-network-api-openapi.yml
  format: yaml
  label: Charter Communications Network API
  slug: charter-communications-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charter-communications/openapi/charter-communications-network-api-openapi.yml
- filename: charter-communications-serviceability-api-openapi.yml
  format: yaml
  label: Charter Communications Serviceability API
  slug: charter-communications-serviceability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charter-communications/openapi/charter-communications-serviceability-api-openapi.yml
- filename: charter-communications-tickets-api-openapi.yml
  format: yaml
  label: Charter Communications Tickets API
  slug: charter-communications-tickets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/charter-communications/openapi/charter-communications-tickets-api-openapi.yml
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
  domain: charter.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: spectrum.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - openai
  - postman
hosts:
- cert_expires: Jun 10 19:11:18 2027 GMT
  host: corporate.charter.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb  3 23:59:59 2027 GMT
  host: enterprise.spectrum.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.charter.com
  https: false
  https_record:
    present: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Charter Communications Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Charter Communications, probed live across 3 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Charter Communications
provider_slug: charter-communications
slug: charter-communications-domain-security
source_filename: charter-communications-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: corporate.charter.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 10 19:11:18 2027 GMT\n  hsts: false\n- host: enterprise.spectrum.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  3 23:59:59 2027 GMT\n  hsts: null\n- host: api.charter.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: charter.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: spectrum.com\n  dnssec:\
  \ false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - openai\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/charter-communications/security/charter-communications-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Broadband
- Cable
- CAMARA
- Enterprise
- Network as a Service
- NaaS
- Spectrum
- Telecommunications
- Ticketing
- Fortune 500
---
