---
api_specs:
- filename: kugelaudio-dictionaries-api-openapi.yml
  format: yaml
  label: KugelAudio Dictionaries API
  slug: kugelaudio-dictionaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-dictionaries-api-openapi.yml
- filename: kugelaudio-models-api-openapi.yml
  format: yaml
  label: KugelAudio Models API
  slug: kugelaudio-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-models-api-openapi.yml
- filename: kugelaudio-voices-api-openapi.yml
  format: yaml
  label: KugelAudio Voices API
  slug: kugelaudio-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-voices-api-openapi.yml
- filename: kugelaudio-elevenlabs-compatible-api-openapi.yml
  format: yaml
  label: KugelAudio ElevenLabs compatible API
  slug: kugelaudio-elevenlabs-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-elevenlabs-compatible-api-openapi.yml
- filename: kugelaudio-projects-api-openapi.yml
  format: yaml
  label: KugelAudio Projects API
  slug: kugelaudio-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-projects-api-openapi.yml
- filename: kugelaudio-text-to-speech-api-openapi.yml
  format: yaml
  label: KugelAudio Text to Speech API
  slug: kugelaudio-text-to-speech-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kugelaudio/openapi/kugelaudio-text-to-speech-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: kugelaudio.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  1 00:32:36 2027 GMT
  host: www.kugelaudio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 00:32:36 2027 GMT
  host: docs.kugelaudio.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  1 00:32:36 2027 GMT
  host: api.kugelaudio.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: KugelAudio Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for KugelAudio, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: KugelAudio
provider_slug: kugelaudio
slug: kugelaudio-domain-security
source_filename: kugelaudio-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.kugelaudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:32:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.kugelaudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:32:36 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.kugelaudio.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 00:32:36 2027 GMT\n  hsts: null\ndomains:\n- domain: kugelaudio.com\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kugelaudio/security/kugelaudio-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Voice
- Text-to-Speech
- Speech Synthesis
- Voice AI
- Voice Cloning
- Audio
- Artificial Intelligence
- Machine Learning
- Streaming
- Real-Time
- Conversational AI
- Europe
- Data Sovereignty
- GDPR
- Company
---
