---
api_specs:
- filename: agioneos-com-openapi-generated.yml
  format: yaml
  label: AGI One Realtime API
  slug: agioneos-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agioneos-com/openapi/_ae-authored/agioneos-com-openapi-generated.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-25'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agioneos.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 05:48:14 2027 GMT
  host: realtime.agioneos.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AGI One Realtime Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AGI One Realtime, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: AGI One Realtime
provider_slug: agioneos-com
slug: agioneos-com-domain-security
source_filename: agioneos-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: realtime.agioneos.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 05:48:14 2027 GMT\n  hsts: null\ndomains:\n- domain: agioneos.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agioneos-com/security/agioneos-com-domain-security.yml
summary_line: TLSv1.3
tags:
- Voice API
- AI Voice
- WebRTC
- SDK
- Public Place Mode
---
