---
api_specs:
- filename: squirrelscan-com-audits-api-openapi.yml
  format: yaml
  label: squirrelscan Audits API
  slug: squirrelscan-com-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-audits-api-openapi.yml
- filename: squirrelscan-com-credits-api-openapi.yml
  format: yaml
  label: squirrelscan Credits API
  slug: squirrelscan-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-credits-api-openapi.yml
- filename: squirrelscan-com-organizations-api-openapi.yml
  format: yaml
  label: squirrelscan Organizations API
  slug: squirrelscan-com-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-organizations-api-openapi.yml
- filename: squirrelscan-com-reports-api-openapi.yml
  format: yaml
  label: squirrelscan Reports API
  slug: squirrelscan-com-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-reports-api-openapi.yml
- filename: squirrelscan-com-rules-api-openapi.yml
  format: yaml
  label: squirrelscan Rules API
  slug: squirrelscan-com-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/squirrelscan-com/openapi/squirrelscan-com-rules-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-11-25'
    published: false
  dnssec: false
  domain: squirrelscan.com
  spf: true
hosts:
- cert_expires: Feb 21 00:52:15 2027 GMT
  host: squirrelscan.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: squirrelscan Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for squirrelscan, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: squirrelscan
provider_slug: squirrelscan-com
slug: squirrelscan-com-domain-security
source_filename: squirrelscan-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: squirrelscan.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 00:52:15 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: squirrelscan.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-11-25'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/squirrelscan-com/security/squirrelscan-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- QA
- SEO
- Performance
- Security
- Accessibility
---
