---
api_specs:
- filename: 10web-account-api-openapi.yml
  format: yaml
  label: 10Web Account API
  slug: 10web-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-account-api-openapi.yml
- filename: 10web-backup-api-openapi.yml
  format: yaml
  label: 10Web Backup API
  slug: 10web-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-backup-api-openapi.yml
- filename: 10web-builder-api-openapi.yml
  format: yaml
  label: 10Web Builder API
  slug: 10web-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-builder-api-openapi.yml
- filename: 10web-cache-api-openapi.yml
  format: yaml
  label: 10Web Cache API
  slug: 10web-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-cache-api-openapi.yml
- filename: 10web-certificate-api-openapi.yml
  format: yaml
  label: 10Web Certificate API
  slug: 10web-certificate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-certificate-api-openapi.yml
- filename: 10web-domain-api-openapi.yml
  format: yaml
  label: 10Web Domain API
  slug: 10web-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-domain-api-openapi.yml
- filename: 10web-php-management-api-openapi.yml
  format: yaml
  label: 10Web PHP Management API
  slug: 10web-php-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-php-management-api-openapi.yml
- filename: 10web-section-based-ai-api-openapi.yml
  format: yaml
  label: 10Web Section Based AI API
  slug: 10web-section-based-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-section-based-ai-api-openapi.yml
- filename: 10web-vibe-coding-api-openapi.yml
  format: yaml
  label: 10Web Vibe Coding API
  slug: 10web-vibe-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-vibe-coding-api-openapi.yml
- filename: 10web-website-api-openapi.yml
  format: yaml
  label: 10Web Website API
  slug: 10web-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-website-api-openapi.yml
- filename: 10web-wp-autologin-api-openapi.yml
  format: yaml
  label: 10Web WP Autologin API
  slug: 10web-wp-autologin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-wp-autologin-api-openapi.yml
- filename: 10web-zone-api-openapi.yml
  format: yaml
  label: 10Web Zone API
  slug: 10web-zone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-zone-api-openapi.yml
- filename: 10web-sub-domain-api-openapi.yml
  format: yaml
  label: 10Web Sub Domain API
  slug: 10web-sub-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/10web/openapi/10web-sub-domain-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: 10web.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - facebook
  - google
  - microsoft
  - postman
hosts:
- cert_expires: Jun 18 07:54:00 2027 GMT
  host: 10web.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 18 07:54:00 2027 GMT
  host: apidocs.10web.io
  hsts: false
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 10:45:54 2027 GMT
  host: api.10web.io
  hsts: null
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: 10Web Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for 10Web, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: 10Web
provider_slug: 10web
slug: 10web-domain-security
source_filename: 10web-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: 10web.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 07:54:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: apidocs.10web.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 07:54:00 2027 GMT\n  hsts: false\n- host: api.10web.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 10:45:54 2027 GMT\n  hsts: null\ndomains:\n- domain: 10web.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - atlassian\n  - facebook\n  - google\n  - microsoft\n\
  \  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/10web/security/10web-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Website Builder
- WordPress
- Hosting
- Website Generation
- No-Code
---
