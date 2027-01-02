---
api_specs:
- filename: rainbrand-account-api-openapi.yml
  format: yaml
  label: Rainbrand Account API
  slug: rainbrand-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-account-api-openapi.yml
- filename: rainbrand-brands-api-openapi.yml
  format: yaml
  label: Rainbrand Brands API
  slug: rainbrand-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-brands-api-openapi.yml
- filename: rainbrand-images-api-openapi.yml
  format: yaml
  label: Rainbrand Images API
  slug: rainbrand-images-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-images-api-openapi.yml
- filename: rainbrand-audio-api-openapi.yml
  format: yaml
  label: Rainbrand Audio API
  slug: rainbrand-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-audio-api-openapi.yml
- filename: rainbrand-briefs-api-openapi.yml
  format: yaml
  label: Rainbrand Briefs API
  slug: rainbrand-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-briefs-api-openapi.yml
- filename: rainbrand-feedback-api-openapi.yml
  format: yaml
  label: Rainbrand Feedback API
  slug: rainbrand-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-feedback-api-openapi.yml
- filename: rainbrand-generations-api-openapi.yml
  format: yaml
  label: Rainbrand Generations API
  slug: rainbrand-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-generations-api-openapi.yml
- filename: rainbrand-library-api-openapi.yml
  format: yaml
  label: Rainbrand Library API
  slug: rainbrand-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-library-api-openapi.yml
- filename: rainbrand-models-api-openapi.yml
  format: yaml
  label: Rainbrand Models API
  slug: rainbrand-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-models-api-openapi.yml
- filename: rainbrand-reviews-api-openapi.yml
  format: yaml
  label: Rainbrand Reviews API
  slug: rainbrand-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-reviews-api-openapi.yml
- filename: rainbrand-uploads-api-openapi.yml
  format: yaml
  label: Rainbrand Uploads API
  slug: rainbrand-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-uploads-api-openapi.yml
- filename: rainbrand-videos-api-openapi.yml
  format: yaml
  label: Rainbrand Videos API
  slug: rainbrand-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rainbrand/openapi/rainbrand-videos-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rainbrand.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Jan 22 12:27:32 2027 GMT
  host: www.rainbrand.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 22 12:27:32 2027 GMT
  host: docs.rainbrand.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rainbrand Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rainbrand, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rainbrand
provider_slug: rainbrand
slug: rainbrand-domain-security
source_filename: rainbrand-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rainbrand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:27:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.rainbrand.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 12:27:32 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: rainbrand.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rainbrand/security/rainbrand-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Brand Management
- Image Generation
- Artificial Intelligence
- Agents
- MCP
- Marketing
- Creative
---
