---
api_specs:
- filename: adsturbo-ai-adclone-api-openapi.yml
  format: yaml
  label: AdsTurbo Ad Clone API
  slug: adsturbo-ai-adclone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-adclone-api-openapi.yml
- filename: adsturbo-ai-adclone-v2beta-api-openapi.yml
  format: yaml
  label: AdsTurbo AdClone (v2beta) API
  slug: adsturbo-ai-adclone-v2beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-adclone-v2beta-api-openapi.yml
- filename: adsturbo-ai-aiactor-api-openapi.yml
  format: yaml
  label: AdsTurbo AI Actor API
  slug: adsturbo-ai-aiactor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-aiactor-api-openapi.yml
- filename: adsturbo-ai-image-api-openapi.yml
  format: yaml
  label: AdsTurbo Image API
  slug: adsturbo-ai-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-image-api-openapi.yml
- filename: adsturbo-ai-image-v2beta-api-openapi.yml
  format: yaml
  label: AdsTurbo Image (v2beta) API
  slug: adsturbo-ai-image-v2beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-image-v2beta-api-openapi.yml
- filename: adsturbo-ai-persona-api-openapi.yml
  format: yaml
  label: AdsTurbo Persona API
  slug: adsturbo-ai-persona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-persona-api-openapi.yml
- filename: adsturbo-ai-video-api-openapi.yml
  format: yaml
  label: AdsTurbo Video API
  slug: adsturbo-ai-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-video-api-openapi.yml
- filename: adsturbo-ai-video-v2beta-api-openapi.yml
  format: yaml
  label: AdsTurbo Video (v2beta) API
  slug: adsturbo-ai-video-v2beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-video-v2beta-api-openapi.yml
- filename: adsturbo-ai-work-api-openapi.yml
  format: yaml
  label: AdsTurbo Work API
  slug: adsturbo-ai-work-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adsturbo-ai/openapi/adsturbo-ai-work-api-openapi.yml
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
  domain: adsturbo.ai
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: adsturbo.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 29 23:59:59 2027 GMT
  host: doc.adsturbo.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AdsTurbo Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AdsTurbo, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: AdsTurbo
provider_slug: adsturbo-ai
slug: adsturbo-ai-domain-security
source_filename: adsturbo-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: adsturbo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: doc.adsturbo.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 29 23:59:59 2027 GMT\n  hsts: false\ndomains:\n- domain: adsturbo.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/adsturbo-ai/security/adsturbo-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Video Ads
- E-Commerce
- Marketing
- Automation
---
