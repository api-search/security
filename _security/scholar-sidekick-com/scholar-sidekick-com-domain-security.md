---
api_specs:
- filename: scholar-sidekick-com-checks-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Checks API
  slug: scholar-sidekick-com-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-checks-api-openapi.yml
- filename: scholar-sidekick-com-export-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Export API
  slug: scholar-sidekick-com-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-export-api-openapi.yml
- filename: scholar-sidekick-com-format-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Format API
  slug: scholar-sidekick-com-format-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-format-api-openapi.yml
- filename: scholar-sidekick-com-health-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Health API
  slug: scholar-sidekick-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-health-api-openapi.yml
- filename: scholar-sidekick-com-resolve-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Resolve API
  slug: scholar-sidekick-com-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-resolve-api-openapi.yml
- filename: scholar-sidekick-com-styles-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Styles API
  slug: scholar-sidekick-com-styles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-styles-api-openapi.yml
- filename: scholar-sidekick-com-verify-api-openapi.yml
  format: yaml
  label: Scholar Sidekick Verify API
  slug: scholar-sidekick-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scholar-sidekick-com/openapi/scholar-sidekick-com-verify-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-11-23'
    published: false
  dnssec: false
  domain: scholar-sidekick.com
  spf: true
hosts:
- cert_expires: Feb 14 18:20:53 2027 GMT
  host: scholar-sidekick.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Scholar Sidekick Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Scholar Sidekick, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Scholar Sidekick
provider_slug: scholar-sidekick-com
slug: scholar-sidekick-com-domain-security
source_filename: scholar-sidekick-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: scholar-sidekick.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 18:20:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: scholar-sidekick.com\n  dnssec: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-11-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/scholar-sidekick-com/security/scholar-sidekick-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Citations
- Academic
- Tools
- Free
- Open Source
---
