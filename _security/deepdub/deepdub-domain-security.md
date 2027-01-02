---
api_specs:
- filename: deepdub-dubbing-api-openapi.yml
  format: yaml
  label: Deepdub Dubbing API
  slug: deepdub-dubbing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-dubbing-api-openapi.yml
- filename: deepdub-gender-detection-api-openapi.yml
  format: yaml
  label: Deepdub Gender Detection API
  slug: deepdub-gender-detection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-gender-detection-api-openapi.yml
- filename: deepdub-infrastructure-api-openapi.yml
  format: yaml
  label: Deepdub Infrastructure API
  slug: deepdub-infrastructure-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-infrastructure-api-openapi.yml
- filename: deepdub-issues-api-openapi.yml
  format: yaml
  label: Deepdub Issues API
  slug: deepdub-issues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-issues-api-openapi.yml
- filename: deepdub-tts-api-openapi.yml
  format: yaml
  label: Deepdub TTS API
  slug: deepdub-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-tts-api-openapi.yml
- filename: deepdub-usage-api-openapi.yml
  format: yaml
  label: Deepdub Usage API
  slug: deepdub-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-usage-api-openapi.yml
- filename: deepdub-voice-api-openapi.yml
  format: yaml
  label: Deepdub Voice API
  slug: deepdub-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-voice-api-openapi.yml
- filename: deepdub-provenance-api-openapi.yml
  format: yaml
  label: Deepdub Provenance API
  slug: deepdub-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/deepdub/openapi/deepdub-provenance-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: deepdub.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - microsoft
- bimi: false
  caa:
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: deepdub.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  2 05:12:27 2027 GMT
  host: deepdub.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  7 23:51:36 2027 GMT
  host: docs.deepdub.ai
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 28 23:59:59 2027 GMT
  host: dubbing.deepdub.app
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Deepdub Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Deepdub, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Deepdub
provider_slug: deepdub
slug: deepdub-domain-security
source_filename: deepdub-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: deepdub.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 05:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.deepdub.ai\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  7 23:51:36 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: dubbing.deepdub.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 28 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: deepdub.ai\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n\
  \  - 0 issuewild \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: deepdub.app\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"amazon.com\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/deepdub/security/deepdub-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Voice
- Text-to-Speech
- Dubbing
- Localization
- Speech Synthesis
- Voice Cloning
- Media
- Artificial Intelligence
- Audio
---
