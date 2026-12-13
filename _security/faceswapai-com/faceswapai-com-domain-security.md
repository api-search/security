---
api_specs:
- filename: faceswapai-com-face-swap-api-openapi.yml
  format: yaml
  label: FaceSwapAI Face swap API
  slug: faceswapai-com-face-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faceswapai-com/openapi/faceswapai-com-face-swap-api-openapi.yml
- filename: faceswapai-com-tasks-api-openapi.yml
  format: yaml
  label: FaceSwapAI Tasks API
  slug: faceswapai-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/faceswapai-com/openapi/faceswapai-com-tasks-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-02'
    published: false
  dnssec: true
  domain: faceswapai.com
  spf: true
hosts:
- cert_expires: Jan 31 10:23:45 2027 GMT
  host: faceswapai.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: FaceSwapAI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FaceSwapAI, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: FaceSwapAI
provider_slug: faceswapai-com
slug: faceswapai-com-domain-security
source_filename: faceswapai-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: faceswapai.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 31 10:23:45 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: faceswapai.com\n  dnssec: true\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-02'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/faceswapai-com/security/faceswapai-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Face Swap
- Image Processing
- Video Processing
---
