---
api_specs:
- filename: looking-glass-autostart-api-openapi.yml
  format: yaml
  label: Looking Glass Autostart API
  slug: looking-glass-autostart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-autostart-api-openapi.yml
- filename: looking-glass-devices-api-openapi.yml
  format: yaml
  label: Looking Glass Devices API
  slug: looking-glass-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-devices-api-openapi.yml
- filename: looking-glass-orchestration-api-openapi.yml
  format: yaml
  label: Looking Glass Orchestration API
  slug: looking-glass-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-orchestration-api-openapi.yml
- filename: looking-glass-playback-api-openapi.yml
  format: yaml
  label: Looking Glass Playback API
  slug: looking-glass-playback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-playback-api-openapi.yml
- filename: looking-glass-playlist-api-openapi.yml
  format: yaml
  label: Looking Glass Playlist API
  slug: looking-glass-playlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-playlist-api-openapi.yml
- filename: looking-glass-version-api-openapi.yml
  format: yaml
  label: Looking Glass Version API
  slug: looking-glass-version-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/looking-glass/openapi/looking-glass-version-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: lookingglassfactory.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
hosts:
- cert_expires: Feb 12 01:53:26 2027 GMT
  host: lookingglassfactory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 14 11:15:55 2027 GMT
  host: docs.lookingglassfactory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Looking Glass Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Looking Glass, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Looking Glass
provider_slug: looking-glass
slug: looking-glass-domain-security
source_filename: looking-glass-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lookingglassfactory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 12 01:53:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.lookingglassfactory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 11:15:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: lookingglassfactory.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/looking-glass/security/looking-glass-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Holographic Displays
- Light Field
- 3D
- Developer Tools
- WebXR
- Hardware
- Holograms
- Media Player
---
