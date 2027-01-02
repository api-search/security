---
api_specs:
- filename: reolink-ai-api-openapi.yml
  format: yaml
  label: Reolink AI API
  slug: reolink-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-ai-api-openapi.yml
- filename: reolink-alarm-api-openapi.yml
  format: yaml
  label: Reolink Alarm API
  slug: reolink-alarm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-alarm-api-openapi.yml
- filename: reolink-authentication-api-openapi.yml
  format: yaml
  label: Reolink Authentication API
  slug: reolink-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-authentication-api-openapi.yml
- filename: reolink-encoding-api-openapi.yml
  format: yaml
  label: Reolink Encoding API
  slug: reolink-encoding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-encoding-api-openapi.yml
- filename: reolink-led-api-openapi.yml
  format: yaml
  label: Reolink LED API
  slug: reolink-led-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-led-api-openapi.yml
- filename: reolink-network-api-openapi.yml
  format: yaml
  label: Reolink Network API
  slug: reolink-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-network-api-openapi.yml
- filename: reolink-ptz-api-openapi.yml
  format: yaml
  label: Reolink PTZ API
  slug: reolink-ptz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-ptz-api-openapi.yml
- filename: reolink-recording-api-openapi.yml
  format: yaml
  label: Reolink Recording API
  slug: reolink-recording-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-recording-api-openapi.yml
- filename: reolink-security-api-openapi.yml
  format: yaml
  label: Reolink Security API
  slug: reolink-security-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-security-api-openapi.yml
- filename: reolink-system-api-openapi.yml
  format: yaml
  label: Reolink System API
  slug: reolink-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-system-api-openapi.yml
- filename: reolink-video-api-openapi.yml
  format: yaml
  label: Reolink Video API
  slug: reolink-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/reolink/openapi/reolink-video-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "ssl.com"
  - 0 iodef "mailto:devops@reolink.com.cn"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: reolink.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  1 23:59:59 2027 GMT
  host: reolink.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 10 08:35:23 2027 GMT
  host: community.reolink.com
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
name: Reolink Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Reolink, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Reolink
provider_slug: reolink
slug: reolink-domain-security
source_filename: reolink-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: reolink.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 23:59:59 2027 GMT\n  hsts: null\n- host: community.reolink.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 08:35:23 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: reolink.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"ssl.com\"\n  - 0 iodef \"mailto:devops@reolink.com.cn\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy:\
  \ reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/reolink/security/reolink-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- IoT
- Security Cameras
- Surveillance
- Smart Home
- AI Detection
---
