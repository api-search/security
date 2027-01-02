---
api_specs:
- filename: akool-authentication-api-openapi.yml
  format: yaml
  label: Akool Authentication API
  slug: akool-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-authentication-api-openapi.yml
- filename: akool-face-swap-api-openapi.yml
  format: yaml
  label: Akool Face Swap API
  slug: akool-face-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-face-swap-api-openapi.yml
- filename: akool-image-generation-api-openapi.yml
  format: yaml
  label: Akool Image Generation API
  slug: akool-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-image-generation-api-openapi.yml
- filename: akool-live-avatar-api-openapi.yml
  format: yaml
  label: Akool Live Avatar API
  slug: akool-live-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-live-avatar-api-openapi.yml
- filename: akool-talking-avatar-api-openapi.yml
  format: yaml
  label: Akool Talking Avatar API
  slug: akool-talking-avatar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-talking-avatar-api-openapi.yml
- filename: akool-talking-photo-api-openapi.yml
  format: yaml
  label: Akool Talking Photo API
  slug: akool-talking-photo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-talking-photo-api-openapi.yml
- filename: akool-video-translation-api-openapi.yml
  format: yaml
  label: Akool Video Translation API
  slug: akool-video-translation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-video-translation-api-openapi.yml
- filename: akool-marketplace-run-api-openapi.yml
  format: yaml
  label: Akool Marketplace Run API
  slug: akool-marketplace-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-marketplace-run-api-openapi.yml
- filename: akool-model-hub-client-api-openapi.yml
  format: yaml
  label: Akool Model Hub Client API
  slug: akool-model-hub-client-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-model-hub-client-api-openapi.yml
- filename: akool-pricing-api-openapi.yml
  format: yaml
  label: Akool Pricing API
  slug: akool-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/akool/openapi/akool-pricing-api-openapi.yml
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
  domain: akool.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 21 01:38:33 2027 GMT
  host: akool.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 16:13:31 2027 GMT
  host: docs.akool.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 21 01:38:33 2027 GMT
  host: openapi.akool.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Akool Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Akool, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Akool
provider_slug: akool
slug: akool-domain-security
source_filename: akool-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: akool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 01:38:33 2027 GMT\n  hsts: false\n- host: docs.akool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 16:13:31 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: openapi.akool.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 21 01:38:33 2027 GMT\n  hsts: false\ndomains:\n- domain: akool.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/akool/security/akool-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- AI Avatars
- Video Generation
- AI Video
- Face Swap
- Generative AI
- Talking Avatar
- Video Translation
- Live Avatar
---
