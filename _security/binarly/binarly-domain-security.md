---
api_specs:
- filename: binarly-assistant-api-openapi.yml
  format: yaml
  label: Binarly Assistant API
  slug: binarly-assistant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-assistant-api-openapi.yml
- filename: binarly-chart-api-openapi.yml
  format: yaml
  label: Binarly Chart API
  slug: binarly-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-chart-api-openapi.yml
- filename: binarly-escalation-api-openapi.yml
  format: yaml
  label: Binarly Escalation API
  slug: binarly-escalation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-escalation-api-openapi.yml
- filename: binarly-file-api-openapi.yml
  format: yaml
  label: Binarly File API
  slug: binarly-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-file-api-openapi.yml
- filename: binarly-finding-api-openapi.yml
  format: yaml
  label: Binarly Finding API
  slug: binarly-finding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-finding-api-openapi.yml
- filename: binarly-grid-api-openapi.yml
  format: yaml
  label: Binarly Grid API
  slug: binarly-grid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-grid-api-openapi.yml
- filename: binarly-group-api-openapi.yml
  format: yaml
  label: Binarly Group API
  slug: binarly-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-group-api-openapi.yml
- filename: binarly-image-api-openapi.yml
  format: yaml
  label: Binarly Image API
  slug: binarly-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-image-api-openapi.yml
- filename: binarly-integration-api-openapi.yml
  format: yaml
  label: Binarly Integration API
  slug: binarly-integration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-integration-api-openapi.yml
- filename: binarly-notification-api-openapi.yml
  format: yaml
  label: Binarly Notification API
  slug: binarly-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-notification-api-openapi.yml
- filename: binarly-product-api-openapi.yml
  format: yaml
  label: Binarly Product API
  slug: binarly-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-product-api-openapi.yml
- filename: binarly-rolebinding-api-openapi.yml
  format: yaml
  label: Binarly RoleBinding API
  slug: binarly-rolebinding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-rolebinding-api-openapi.yml
- filename: binarly-scan-api-openapi.yml
  format: yaml
  label: Binarly Scan API
  slug: binarly-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-scan-api-openapi.yml
- filename: binarly-search-api-openapi.yml
  format: yaml
  label: Binarly Search API
  slug: binarly-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-search-api-openapi.yml
- filename: binarly-subscription-api-openapi.yml
  format: yaml
  label: Binarly Subscription API
  slug: binarly-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-subscription-api-openapi.yml
- filename: binarly-tempfile-api-openapi.yml
  format: yaml
  label: Binarly TempFile API
  slug: binarly-tempfile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-tempfile-api-openapi.yml
- filename: binarly-user-api-openapi.yml
  format: yaml
  label: Binarly User API
  slug: binarly-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-user-api-openapi.yml
- filename: binarly-userstorage-api-openapi.yml
  format: yaml
  label: Binarly UserStorage API
  slug: binarly-userstorage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-userstorage-api-openapi.yml
- filename: binarly-vulnerability-api-openapi.yml
  format: yaml
  label: Binarly Vulnerability API
  slug: binarly-vulnerability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-vulnerability-api-openapi.yml
- filename: binarly-custom-rules-api-openapi.yml
  format: yaml
  label: Binarly Custom Rules API
  slug: binarly-custom-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/binarly/openapi/binarly-custom-rules-api-openapi.yml
description: ''
domains:
- bimi: true
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: binarly.io
  mta_sts: true
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: true
  txt_verifications:
  - anthropic
  - google
  - openai
  - slack
hosts:
- cert_expires: Feb 20 02:45:49 2027 GMT
  host: www.binarly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 19:28:39 2027 GMT
  host: docs.binarly.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Binarly Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Binarly, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Binarly
provider_slug: binarly
slug: binarly-domain-security
source_filename: binarly-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.binarly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 02:45:49 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.binarly.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 19:28:39 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: binarly.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - google\n  - openai\n  - slack\n  mx: 5\n  null_mx: false\n  mta_sts: true\n  tls_rpt: true\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/binarly/security/binarly-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Security
- Firmware Security
- Supply Chain Security
- Vulnerability Management
- SBOM
- Binary Analysis
- Post-Quantum Cryptography
- UEFI
- DevSecOps
---
