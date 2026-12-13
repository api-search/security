---
api_specs:
- filename: kaleyra-messages-api-openapi.yml
  format: yaml
  label: Kaleyra Messages API
  slug: kaleyra-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-messages-api-openapi.yml
- filename: kaleyra-verify-api-openapi.yml
  format: yaml
  label: Kaleyra Verify API
  slug: kaleyra-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-verify-api-openapi.yml
- filename: kaleyra-video-api-openapi.yml
  format: yaml
  label: Kaleyra Video API
  slug: kaleyra-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-video-api-openapi.yml
- filename: kaleyra-voice-api-openapi.yml
  format: yaml
  label: Kaleyra Voice API
  slug: kaleyra-voice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaleyra/openapi/kaleyra-voice-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: tatacommunications.com
  spf: true
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-10'
    published: false
  dnssec: false
  domain: kaleyra.com
  spf: true
hosts:
- cert_expires: Jan 26 08:37:01 2027 GMT
  host: www.tatacommunications.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb  8 07:23:37 2027 GMT
  host: www.kaleyra.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 29 01:15:01 2027 GMT
  host: developers.kaleyra.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kaleyra Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kaleyra, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Kaleyra
provider_slug: kaleyra
slug: kaleyra-domain-security
source_filename: kaleyra-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.tatacommunications.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 08:37:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: www.kaleyra.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  8 07:23:37 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.kaleyra.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 01:15:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: tatacommunications.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n- domain: kaleyra.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-10'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kaleyra/security/kaleyra-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- CPaaS
- Messaging
- SMS
- WhatsApp
- Voice
- OTP
- India
---
