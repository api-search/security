---
api_specs:
- filename: vivalink-devices-api-openapi.yml
  format: yaml
  label: VivaLNK Devices API
  slug: vivalink-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivalink/openapi/vivalink-devices-api-openapi.yml
- filename: vivalink-fhir-api-openapi.yml
  format: yaml
  label: VivaLNK FHIR API
  slug: vivalink-fhir-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivalink/openapi/vivalink-fhir-api-openapi.yml
- filename: vivalink-subjects-api-openapi.yml
  format: yaml
  label: VivaLNK Subjects API
  slug: vivalink-subjects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivalink/openapi/vivalink-subjects-api-openapi.yml
- filename: vivalink-vital-signs-api-openapi.yml
  format: yaml
  label: VivaLNK Vital Signs API
  slug: vivalink-vital-signs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivalink/openapi/vivalink-vital-signs-api-openapi.yml
- filename: vivalink-webhooks-api-openapi.yml
  format: yaml
  label: VivaLNK Webhooks API
  slug: vivalink-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vivalink/openapi/vivalink-webhooks-api-openapi.yml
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
  domain: vivalink.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - google
hosts:
- cert_expires: Feb 14 08:24:51 2027 GMT
  host: www.vivalink.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Mar 10 04:10:25 2027 GMT
  host: api.vivalink.com
  hsts: null
  https: true
  https_record:
    alpn:
    - h3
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
name: VivaLNK Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VivaLNK, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VivaLNK
provider_slug: vivalink
slug: vivalink-domain-security
source_filename: vivalink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.vivalink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 08:24:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.vivalink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 10 04:10:25 2027 GMT\n  hsts: null\ndomains:\n- domain: vivalink.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vivalink/security/vivalink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Connected Health
- Remote Patient Monitoring
- RPM
- Wearables
- Biosensors
- Biometrics
- ECG
- Vital Signs
- Digital Health
- IoT
- Clinical Trials
---
