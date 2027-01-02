---
api_specs:
- filename: wpengine-account-api-openapi.yml
  format: yaml
  label: WP Engine Account API
  slug: wpengine-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-account-api-openapi.yml
- filename: wpengine-account-user-api-openapi.yml
  format: yaml
  label: WP Engine Account User API
  slug: wpengine-account-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-account-user-api-openapi.yml
- filename: wpengine-archive-api-openapi.yml
  format: yaml
  label: WP Engine Archive API
  slug: wpengine-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-archive-api-openapi.yml
- filename: wpengine-backup-api-openapi.yml
  format: yaml
  label: WP Engine Backup API
  slug: wpengine-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-backup-api-openapi.yml
- filename: wpengine-cache-api-openapi.yml
  format: yaml
  label: WP Engine Cache API
  slug: wpengine-cache-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-cache-api-openapi.yml
- filename: wpengine-certificates-api-openapi.yml
  format: yaml
  label: WP Engine Certificates API
  slug: wpengine-certificates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-certificates-api-openapi.yml
- filename: wpengine-domain-api-openapi.yml
  format: yaml
  label: WP Engine Domain API
  slug: wpengine-domain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-domain-api-openapi.yml
- filename: wpengine-install-api-openapi.yml
  format: yaml
  label: WP Engine Install API
  slug: wpengine-install-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-install-api-openapi.yml
- filename: wpengine-offload-settings-api-openapi.yml
  format: yaml
  label: WP Engine Offload Settings API
  slug: wpengine-offload-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-offload-settings-api-openapi.yml
- filename: wpengine-site-api-openapi.yml
  format: yaml
  label: WP Engine Site API
  slug: wpengine-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-site-api-openapi.yml
- filename: wpengine-site-reports-api-openapi.yml
  format: yaml
  label: WP Engine Site Reports API
  slug: wpengine-site-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-site-reports-api-openapi.yml
- filename: wpengine-site-transfer-api-openapi.yml
  format: yaml
  label: WP Engine Site Transfer API
  slug: wpengine-site-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-site-transfer-api-openapi.yml
- filename: wpengine-ssh-key-api-openapi.yml
  format: yaml
  label: WP Engine SSH Key API
  slug: wpengine-ssh-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-ssh-key-api-openapi.yml
- filename: wpengine-status-api-openapi.yml
  format: yaml
  label: WP Engine Status API
  slug: wpengine-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-status-api-openapi.yml
- filename: wpengine-swagger-api-openapi.yml
  format: yaml
  label: WP Engine Swagger API
  slug: wpengine-swagger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-swagger-api-openapi.yml
- filename: wpengine-usage-api-openapi.yml
  format: yaml
  label: WP Engine Usage API
  slug: wpengine-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-usage-api-openapi.yml
- filename: wpengine-user-api-openapi.yml
  format: yaml
  label: WP Engine User API
  slug: wpengine-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wpengine/openapi/wpengine-user-api-openapi.yml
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
  domain: wpengine.com
  mta_sts: false
  mx: 4
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - adobe
  - anthropic
  - apple
  - docusign
  - facebook
  - google
  - microsoft
  - miro
  - stripe
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: wpengineapi.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  2 04:12:27 2027 GMT
  host: wpengine.com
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
- cert_expires: Jan 25 17:31:52 2027 GMT
  host: developers.wpengine.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Apr 14 23:59:59 2027 GMT
  host: api.wpengineapi.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: WP Engine Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for WP Engine, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: WP Engine
provider_slug: wpengine
slug: wpengine-domain-security
source_filename: wpengine-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: wpengine.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  2 04:12:27 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: developers.wpengine.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 17:31:52 2027 GMT\n  hsts: false\n- host: api.wpengineapi.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Apr 14 23:59:59 2027 GMT\n  hsts: null\ndomains:\n- domain: wpengine.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - adobe\n  - anthropic\n  - apple\n  - docusign\n  - facebook\n  - google\n  - microsoft\n  - miro\n  - stripe\n  mx: 4\n  null_mx: false\n  mta_sts: false\n \
  \ tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: wpengineapi.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/wpengine/security/wpengine-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- WordPress
- Managed Hosting
- WordPress Hosting
- Site Management
- Digital Experience Platform
---
