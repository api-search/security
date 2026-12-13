---
api_specs:
- filename: arpeggi-labs-stem-splitter-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Stem Splitter API
  slug: arpeggi-labs-stem-splitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-stem-splitter-api-openapi.yml
- filename: arpeggi-labs-vocal-separation-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Vocal Separation API
  slug: arpeggi-labs-vocal-separation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-vocal-separation-api-openapi.yml
- filename: arpeggi-labs-voice-blender-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Blender API
  slug: arpeggi-labs-voice-blender-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-blender-api-openapi.yml
- filename: arpeggi-labs-voice-conversion-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Conversion API
  slug: arpeggi-labs-voice-conversion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-conversion-api-openapi.yml
- filename: arpeggi-labs-voice-models-api-openapi.yml
  format: yaml
  label: Arpeggi Labs Voice Models API
  slug: arpeggi-labs-voice-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/arpeggi-labs/openapi/arpeggi-labs-voice-models-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: kits.ai
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-07'
    published: false
  dnssec: false
  domain: arpeggi.io
  spf: true
hosts:
- cert_expires: Jan 11 19:53:07 2027 GMT
  host: kits.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 31 01:24:17 2027 GMT
  host: docs.kits.ai
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
- cert_expires: Mar 18 23:59:59 2027 GMT
  host: arpeggi.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Arpeggi Labs Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Arpeggi Labs, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Arpeggi Labs
provider_slug: arpeggi-labs
slug: arpeggi-labs-domain-security
source_filename: arpeggi-labs-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kits.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 11 19:53:07 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kits.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 01:24:17 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: arpeggi.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kits.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n- domain: arpeggi.io\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-07'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/arpeggi-labs/security/arpeggi-labs-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Music
- Audio
- Artificial Intelligence
- Voice
- Machine Learning
- Generative AI
- Media
---
