---
api_specs:
- filename: pineprompt-com-analytics-api-openapi.yml
  format: yaml
  label: Pineprompt Analytics API
  slug: pineprompt-com-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-analytics-api-openapi.yml
- filename: pineprompt-com-brand-mentions-api-openapi.yml
  format: yaml
  label: Pineprompt Brand Mentions API
  slug: pineprompt-com-brand-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-brand-mentions-api-openapi.yml
- filename: pineprompt-com-brands-api-openapi.yml
  format: yaml
  label: Pineprompt Brands API
  slug: pineprompt-com-brands-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-brands-api-openapi.yml
- filename: pineprompt-com-citations-api-openapi.yml
  format: yaml
  label: Pineprompt Citations API
  slug: pineprompt-com-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-citations-api-openapi.yml
- filename: pineprompt-com-me-api-openapi.yml
  format: yaml
  label: Pineprompt Me API
  slug: pineprompt-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-me-api-openapi.yml
- filename: pineprompt-com-monitors-api-openapi.yml
  format: yaml
  label: Pineprompt Monitors API
  slug: pineprompt-com-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-monitors-api-openapi.yml
- filename: pineprompt-com-organizations-api-openapi.yml
  format: yaml
  label: Pineprompt Organizations API
  slug: pineprompt-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-organizations-api-openapi.yml
- filename: pineprompt-com-projects-api-openapi.yml
  format: yaml
  label: Pineprompt Projects API
  slug: pineprompt-com-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-projects-api-openapi.yml
- filename: pineprompt-com-prompts-api-openapi.yml
  format: yaml
  label: Pineprompt Prompts API
  slug: pineprompt-com-prompts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-prompts-api-openapi.yml
- filename: pineprompt-com-responses-api-openapi.yml
  format: yaml
  label: Pineprompt Responses API
  slug: pineprompt-com-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-responses-api-openapi.yml
- filename: pineprompt-com-segments-api-openapi.yml
  format: yaml
  label: Pineprompt Segments API
  slug: pineprompt-com-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-segments-api-openapi.yml
- filename: pineprompt-com-sources-api-openapi.yml
  format: yaml
  label: Pineprompt Sources API
  slug: pineprompt-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-sources-api-openapi.yml
- filename: pineprompt-com-tags-api-openapi.yml
  format: yaml
  label: Pineprompt Tags API
  slug: pineprompt-com-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pineprompt-com/openapi/pineprompt-com-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: pineprompt.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  8 18:39:15 2027 GMT
  host: pineprompt.com
  hsts: false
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
name: Pineprompt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Pineprompt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Pineprompt
provider_slug: pineprompt-com
slug: pineprompt-com-domain-security
source_filename: pineprompt-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: pineprompt.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 18:39:15 2027 GMT\n  hsts: false\ndomains:\n- domain: pineprompt.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/pineprompt-com/security/pineprompt-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- Marketing
- Brands
- Visibility
- Analytics
- Platform
---
