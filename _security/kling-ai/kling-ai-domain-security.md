---
api_specs:
- filename: kling-ai-account-api-openapi.yml
  format: yaml
  label: Kling AI Account API
  slug: kling-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-account-api-openapi.yml
- filename: kling-ai-image-generation-api-openapi.yml
  format: yaml
  label: Kling AI Image Generation API
  slug: kling-ai-image-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-image-generation-api-openapi.yml
- filename: kling-ai-image-to-video-api-openapi.yml
  format: yaml
  label: Kling AI Image-to-Video API
  slug: kling-ai-image-to-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-image-to-video-api-openapi.yml
- filename: kling-ai-lip-sync-api-openapi.yml
  format: yaml
  label: Kling AI Lip-Sync API
  slug: kling-ai-lip-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-lip-sync-api-openapi.yml
- filename: kling-ai-text-to-video-api-openapi.yml
  format: yaml
  label: Kling AI Text-to-Video API
  slug: kling-ai-text-to-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-text-to-video-api-openapi.yml
- filename: kling-ai-video-effects-api-openapi.yml
  format: yaml
  label: Kling AI Video Effects API
  slug: kling-ai-video-effects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-video-effects-api-openapi.yml
- filename: kling-ai-video-extension-api-openapi.yml
  format: yaml
  label: Kling AI Video Extension API
  slug: kling-ai-video-extension-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-video-extension-api-openapi.yml
- filename: kling-ai-virtual-try-on-api-openapi.yml
  format: yaml
  label: Kling AI Virtual Try-On API
  slug: kling-ai-virtual-try-on-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kling-ai/openapi/kling-ai-virtual-try-on-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: kling.ai
  spf: true
- caa:
  - wildcard.klingai.com.edgesuite.net.
  - a1657.t.akamai.net.
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-06'
    published: false
  dnssec: false
  domain: klingai.com
  spf: true
hosts:
- cert_expires: Apr  2 11:20:24 2027 GMT
  host: kling.ai
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:01:57 2027 GMT
  host: app.klingai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 27 03:01:57 2027 GMT
  host: api.klingai.com
  hsts: false
  https: true
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Kling AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Kling AI, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Kling AI
provider_slug: kling-ai
slug: kling-ai-domain-security
source_filename: kling-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kling.ai\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr  2 11:20:24 2027 GMT\n  hsts: false\n- host: app.klingai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:01:57 2027 GMT\n  hsts: false\n- host: api.klingai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:01:57 2027 GMT\n  hsts: false\ndomains:\n- domain: kling.ai\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n- domain: klingai.com\n  dnssec: false\n  caa:\n  - wildcard.klingai.com.edgesuite.net.\n  - a1657.t.akamai.net.\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-06'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/kling-ai/security/kling-ai-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Video Generation
- AI Video
- Generative AI
- Image-to-Video
- Artificial Intelligence
- Generative Video
- Lip Sync
- Virtual Try-On
- Image Generation
---
