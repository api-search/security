---
api_specs:
- filename: subspace-acceleratorservice-api-openapi.yml
  format: yaml
  label: Subspace AcceleratorService API
  slug: subspace-acceleratorservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subspace/openapi/subspace-acceleratorservice-api-openapi.yml
- filename: subspace-sipteleportservice-api-openapi.yml
  format: yaml
  label: Subspace SipTeleportService API
  slug: subspace-sipteleportservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subspace/openapi/subspace-sipteleportservice-api-openapi.yml
- filename: subspace-webrtccdnservice-api-openapi.yml
  format: yaml
  label: Subspace WebRtcCdnService API
  slug: subspace-webrtccdnservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subspace/openapi/subspace-webrtccdnservice-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: subspace.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 25 16:15:37 2027 GMT
  host: www.subspace.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.subspace.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Subspace Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Subspace, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC absent.'
provider_name: Subspace
provider_slug: subspace
slug: subspace-domain-security
source_filename: subspace-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.subspace.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 16:15:37 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.subspace.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: subspace.com\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/subspace/security/subspace-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC
tags:
- Company
- Networking
- Real-Time
- WebRTC
- VoIP
- SIP
- CDN
- Gaming
- Latency
- Infrastructure
- Defunct
---
