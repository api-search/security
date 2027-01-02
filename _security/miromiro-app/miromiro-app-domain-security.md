---
api_specs:
- filename: miromiro-app-account-api-openapi.yml
  format: yaml
  label: MiroMiro Account API
  slug: miromiro-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-account-api-openapi.yml
- filename: miromiro-app-audio-api-openapi.yml
  format: yaml
  label: MiroMiro Audio API
  slug: miromiro-app-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-audio-api-openapi.yml
- filename: miromiro-app-brand-api-openapi.yml
  format: yaml
  label: MiroMiro Brand API
  slug: miromiro-app-brand-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-brand-api-openapi.yml
- filename: miromiro-app-code-api-openapi.yml
  format: yaml
  label: MiroMiro Code API
  slug: miromiro-app-code-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-code-api-openapi.yml
- filename: miromiro-app-extract-api-openapi.yml
  format: yaml
  label: MiroMiro Extract API
  slug: miromiro-app-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-extract-api-openapi.yml
- filename: miromiro-app-fonts-api-openapi.yml
  format: yaml
  label: MiroMiro Fonts API
  slug: miromiro-app-fonts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-fonts-api-openapi.yml
- filename: miromiro-app-images-api-openapi.yml
  format: yaml
  label: MiroMiro Images API
  slug: miromiro-app-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-images-api-openapi.yml
- filename: miromiro-app-lottie-api-openapi.yml
  format: yaml
  label: MiroMiro Lottie API
  slug: miromiro-app-lottie-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-lottie-api-openapi.yml
- filename: miromiro-app-site-api-openapi.yml
  format: yaml
  label: MiroMiro Site API
  slug: miromiro-app-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-site-api-openapi.yml
- filename: miromiro-app-svg-api-openapi.yml
  format: yaml
  label: MiroMiro Svg API
  slug: miromiro-app-svg-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-svg-api-openapi.yml
- filename: miromiro-app-videos-api-openapi.yml
  format: yaml
  label: MiroMiro Videos API
  slug: miromiro-app-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/miromiro-app/openapi/miromiro-app-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  domain: miromiro.app
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 14 21:12:51 2027 GMT
  host: miromiro.app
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
name: MiroMiro Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MiroMiro, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC absent.'
provider_name: MiroMiro
provider_slug: miromiro-app
slug: miromiro-app-domain-security
source_filename: miromiro-app-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: miromiro.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 21:12:51 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: miromiro.app\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/miromiro-app/security/miromiro-app-domain-security.yml
summary_line: TLSv1.3 · HSTS
tags:
- Artificial Intelligence
- Design
- Code Generation
- No-Code
- Platform
---
