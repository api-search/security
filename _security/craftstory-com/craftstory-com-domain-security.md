---
api_specs:
- filename: craftstory-com-audio-api-openapi.yml
  format: yaml
  label: CraftStory Audio API
  slug: craftstory-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-audio-api-openapi.yml
- filename: craftstory-com-craftstory-2-api-openapi.yml
  format: yaml
  label: CraftStory Craftstory 2 API
  slug: craftstory-com-craftstory-2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-craftstory-2-api-openapi.yml
- filename: craftstory-com-flux-3-max-api-openapi.yml
  format: yaml
  label: CraftStory Flux 3 Max API
  slug: craftstory-com-flux-3-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-flux-3-max-api-openapi.yml
- filename: craftstory-com-flux-3-video-api-openapi.yml
  format: yaml
  label: CraftStory Flux 3 Video API
  slug: craftstory-com-flux-3-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-flux-3-video-api-openapi.yml
- filename: craftstory-com-gemini-omni-flash-api-openapi.yml
  format: yaml
  label: CraftStory Gemini Omni Flash API
  slug: craftstory-com-gemini-omni-flash-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-gemini-omni-flash-api-openapi.yml
- filename: craftstory-com-heygen-video-api-openapi.yml
  format: yaml
  label: CraftStory Heygen Video API
  slug: craftstory-com-heygen-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-heygen-video-api-openapi.yml
- filename: craftstory-com-images-api-openapi.yml
  format: yaml
  label: CraftStory Images API
  slug: craftstory-com-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-images-api-openapi.yml
- filename: craftstory-com-minimax-h3-api-openapi.yml
  format: yaml
  label: CraftStory Minimax H3 API
  slug: craftstory-com-minimax-h3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-minimax-h3-api-openapi.yml
- filename: craftstory-com-minimax-h3-max-api-openapi.yml
  format: yaml
  label: CraftStory Minimax H3 Max API
  slug: craftstory-com-minimax-h3-max-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-minimax-h3-max-api-openapi.yml
- filename: craftstory-com-models-api-openapi.yml
  format: yaml
  label: CraftStory Models API
  slug: craftstory-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-models-api-openapi.yml
- filename: craftstory-com-music-api-openapi.yml
  format: yaml
  label: CraftStory Music API
  slug: craftstory-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-music-api-openapi.yml
- filename: craftstory-com-seedance-api-openapi.yml
  format: yaml
  label: CraftStory Seedance API
  slug: craftstory-com-seedance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-seedance-api-openapi.yml
- filename: craftstory-com-sound-effects-api-openapi.yml
  format: yaml
  label: CraftStory Sound Effects API
  slug: craftstory-com-sound-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-sound-effects-api-openapi.yml
- filename: craftstory-com-uploads-api-openapi.yml
  format: yaml
  label: CraftStory Uploads API
  slug: craftstory-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftstory-com/openapi/craftstory-com-uploads-api-openapi.yml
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
  domain: craftstory.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jan 28 14:46:16 2027 GMT
  host: craftstory.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 28 14:46:16 2027 GMT
  host: api.craftstory.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: CraftStory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for CraftStory, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: CraftStory
provider_slug: craftstory-com
slug: craftstory-com-domain-security
source_filename: craftstory-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craftstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:46:16 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.craftstory.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 14:46:16 2027 GMT\n  hsts: null\ndomains:\n- domain: craftstory.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craftstory-com/security/craftstory-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- AI Video
- Video Generation
- Avatars
- Generative AI
- Lip Sync
- MCP
---
