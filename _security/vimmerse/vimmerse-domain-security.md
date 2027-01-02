---
api_specs:
- filename: vimmerse-agent-api-openapi.yml
  format: yaml
  label: Vimmerse Agent API
  slug: vimmerse-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-agent-api-openapi.yml
- filename: vimmerse-asset-api-openapi.yml
  format: yaml
  label: Vimmerse Asset API
  slug: vimmerse-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-asset-api-openapi.yml
- filename: vimmerse-audio-api-openapi.yml
  format: yaml
  label: Vimmerse Audio API
  slug: vimmerse-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-audio-api-openapi.yml
- filename: vimmerse-event-api-openapi.yml
  format: yaml
  label: Vimmerse Event API
  slug: vimmerse-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-event-api-openapi.yml
- filename: vimmerse-image-api-openapi.yml
  format: yaml
  label: Vimmerse Image API
  slug: vimmerse-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-image-api-openapi.yml
- filename: vimmerse-media-api-openapi.yml
  format: yaml
  label: Vimmerse Media API
  slug: vimmerse-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-media-api-openapi.yml
- filename: vimmerse-other-api-openapi.yml
  format: yaml
  label: Vimmerse Other API
  slug: vimmerse-other-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-other-api-openapi.yml
- filename: vimmerse-statistics-api-openapi.yml
  format: yaml
  label: Vimmerse Statistics API
  slug: vimmerse-statistics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-statistics-api-openapi.yml
- filename: vimmerse-story-api-openapi.yml
  format: yaml
  label: Vimmerse Story API
  slug: vimmerse-story-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-story-api-openapi.yml
- filename: vimmerse-text-api-openapi.yml
  format: yaml
  label: Vimmerse Text API
  slug: vimmerse-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-text-api-openapi.yml
- filename: vimmerse-video-api-openapi.yml
  format: yaml
  label: Vimmerse Video API
  slug: vimmerse-video-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-video-api-openapi.yml
- filename: vimmerse-workflow-api-openapi.yml
  format: yaml
  label: Vimmerse Workflow API
  slug: vimmerse-workflow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-workflow-api-openapi.yml
- filename: vimmerse-zeroclick-api-openapi.yml
  format: yaml
  label: Vimmerse Zeroclick API
  slug: vimmerse-zeroclick-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vimmerse/openapi/vimmerse-zeroclick-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: vimmerse.net
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - amazon-ses
  - google
  - postman
  - stripe
hosts:
- cert_expires: Feb 23 10:35:30 2027 GMT
  host: vimmerse.net
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Vimmerse Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Vimmerse, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Vimmerse
provider_slug: vimmerse
slug: vimmerse-domain-security
source_filename: vimmerse-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vimmerse.net\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 10:35:30 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: vimmerse.net\n  dnssec: true\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - amazon-ses\n  - google\n  - postman\n  - stripe\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: true\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vimmerse/security/vimmerse-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Video Generation
- Image Generation
- Generative AI
- Audio
- MCP
- Agentic Commerce
- Media
---
