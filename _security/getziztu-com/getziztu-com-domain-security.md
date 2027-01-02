---
api_specs:
- filename: getziztu-com-characters-api-openapi.yml
  format: yaml
  label: getziztu-com Characters API
  slug: getziztu-com-characters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-characters-api-openapi.yml
- filename: getziztu-com-credits-api-openapi.yml
  format: yaml
  label: getziztu-com Credits API
  slug: getziztu-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-credits-api-openapi.yml
- filename: getziztu-com-director-api-openapi.yml
  format: yaml
  label: getziztu-com Director API
  slug: getziztu-com-director-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-director-api-openapi.yml
- filename: getziztu-com-export-api-openapi.yml
  format: yaml
  label: getziztu-com Export API
  slug: getziztu-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-export-api-openapi.yml
- filename: getziztu-com-generate-api-openapi.yml
  format: yaml
  label: getziztu-com Generate API
  slug: getziztu-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-generate-api-openapi.yml
- filename: getziztu-com-jobs-api-openapi.yml
  format: yaml
  label: getziztu-com Jobs API
  slug: getziztu-com-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-jobs-api-openapi.yml
- filename: getziztu-com-media-api-openapi.yml
  format: yaml
  label: getziztu-com Media API
  slug: getziztu-com-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-media-api-openapi.yml
- filename: getziztu-com-meta-api-openapi.yml
  format: yaml
  label: getziztu-com Meta API
  slug: getziztu-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-meta-api-openapi.yml
- filename: getziztu-com-music-api-openapi.yml
  format: yaml
  label: getziztu-com Music API
  slug: getziztu-com-music-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-music-api-openapi.yml
- filename: getziztu-com-places-api-openapi.yml
  format: yaml
  label: getziztu-com Places API
  slug: getziztu-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-places-api-openapi.yml
- filename: getziztu-com-projects-api-openapi.yml
  format: yaml
  label: getziztu-com Projects API
  slug: getziztu-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-projects-api-openapi.yml
- filename: getziztu-com-script-api-openapi.yml
  format: yaml
  label: getziztu-com Script API
  slug: getziztu-com-script-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-script-api-openapi.yml
- filename: getziztu-com-shots-api-openapi.yml
  format: yaml
  label: getziztu-com Shots API
  slug: getziztu-com-shots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-shots-api-openapi.yml
- filename: getziztu-com-tools-api-openapi.yml
  format: yaml
  label: getziztu-com Tools API
  slug: getziztu-com-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/getziztu-com/openapi/getziztu-com-tools-api-openapi.yml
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
  domain: getziztu.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 14:12:55 2027 GMT
  host: getziztu.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: getziztu-com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for getziztu-com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: getziztu-com
provider_slug: getziztu-com
slug: getziztu-com-domain-security
source_filename: getziztu-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: getziztu.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 14:12:55 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getziztu.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/getziztu-com/security/getziztu-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Video
- Social Media
- Content Creation
---
