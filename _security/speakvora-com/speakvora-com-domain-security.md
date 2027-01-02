---
api_specs:
- filename: speakvora-com-feedback-api-openapi.yml
  format: yaml
  label: Speakvora Feedback API
  slug: speakvora-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-feedback-api-openapi.yml
- filename: speakvora-com-listen-api-openapi.yml
  format: yaml
  label: Speakvora Listen API
  slug: speakvora-com-listen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-listen-api-openapi.yml
- filename: speakvora-com-packs-api-openapi.yml
  format: yaml
  label: Speakvora Packs API
  slug: speakvora-com-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-packs-api-openapi.yml
- filename: speakvora-com-session-api-openapi.yml
  format: yaml
  label: Speakvora Session API
  slug: speakvora-com-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-session-api-openapi.yml
- filename: speakvora-com-speak-api-openapi.yml
  format: yaml
  label: Speakvora Speak API
  slug: speakvora-com-speak-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-speak-api-openapi.yml
- filename: speakvora-com-voices-api-openapi.yml
  format: yaml
  label: Speakvora Voices API
  slug: speakvora-com-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/speakvora-com/openapi/speakvora-com-voices-api-openapi.yml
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
  domain: speakvora.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Apr 23 23:59:59 2027 GMT
  host: speakvora.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Speakvora Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Speakvora, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Speakvora
provider_slug: speakvora-com
slug: speakvora-com-domain-security
source_filename: speakvora-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: speakvora.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 23 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: speakvora.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/speakvora-com/security/speakvora-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Voice
- Automation
- Scheduling
---
