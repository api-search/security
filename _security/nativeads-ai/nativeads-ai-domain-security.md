---
api_specs:
- filename: nativeads-ai-assets-api-openapi.yml
  format: yaml
  label: NativeAds AI Assets API
  slug: nativeads-ai-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-assets-api-openapi.yml
- filename: nativeads-ai-brand-dna-versions-api-openapi.yml
  format: yaml
  label: NativeAds AI Brand DNA Versions API
  slug: nativeads-ai-brand-dna-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-brand-dna-versions-api-openapi.yml
- filename: nativeads-ai-brands-api-openapi.yml
  format: yaml
  label: NativeAds AI Brands API
  slug: nativeads-ai-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-brands-api-openapi.yml
- filename: nativeads-ai-environment-generations-api-openapi.yml
  format: yaml
  label: NativeAds AI Environment Generations API
  slug: nativeads-ai-environment-generations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-environment-generations-api-openapi.yml
- filename: nativeads-ai-image-to-video-prompt-enhancements-api-openapi.yml
  format: yaml
  label: NativeAds AI Image-to-Video Prompt Enhancements API
  slug: nativeads-ai-image-to-video-prompt-enhancements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-image-to-video-prompt-enhancements-api-openapi.yml
- filename: nativeads-ai-organizations-api-openapi.yml
  format: yaml
  label: NativeAds AI Organizations API
  slug: nativeads-ai-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-organizations-api-openapi.yml
- filename: nativeads-ai-scene-forge-prompt-enhancements-api-openapi.yml
  format: yaml
  label: NativeAds AI Scene Forge Prompt Enhancements API
  slug: nativeads-ai-scene-forge-prompt-enhancements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-scene-forge-prompt-enhancements-api-openapi.yml
- filename: nativeads-ai-scene-forges-api-openapi.yml
  format: yaml
  label: NativeAds AI Scene Forges API
  slug: nativeads-ai-scene-forges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-scene-forges-api-openapi.yml
- filename: nativeads-ai-upscale-api-openapi.yml
  format: yaml
  label: NativeAds AI Upscale API
  slug: nativeads-ai-upscale-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-upscale-api-openapi.yml
- filename: nativeads-ai-url-asset-extraction-api-openapi.yml
  format: yaml
  label: NativeAds AI URL Asset Extraction API
  slug: nativeads-ai-url-asset-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-url-asset-extraction-api-openapi.yml
- filename: nativeads-ai-videogeneration-api-openapi.yml
  format: yaml
  label: NativeAds AI Video Generation API
  slug: nativeads-ai-videogeneration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nativeads-ai/openapi/nativeads-ai-videogeneration-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: nativeads.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 22 07:52:42 2027 GMT
  host: nativeads.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: docs.nativeads.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 23:59:59 2027 GMT
  host: creative-v1.nativeads.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: NativeAds AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for NativeAds AI, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: NativeAds AI
provider_slug: nativeads-ai
slug: nativeads-ai-domain-security
source_filename: nativeads-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: nativeads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 07:52:42 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: docs.nativeads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: creative-v1.nativeads.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: nativeads.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/nativeads-ai/security/nativeads-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Advertising
- Artificial Intelligence
- Marketing
- Media
---
