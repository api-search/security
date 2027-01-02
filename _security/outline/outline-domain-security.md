---
api_specs:
- filename: outline-attachments-api-openapi.yml
  format: yaml
  label: Outline Attachments API
  slug: outline-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-attachments-api-openapi.yml
- filename: outline-auth-api-openapi.yml
  format: yaml
  label: Outline Auth API
  slug: outline-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-auth-api-openapi.yml
- filename: outline-collections-api-openapi.yml
  format: yaml
  label: Outline Collections API
  slug: outline-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-collections-api-openapi.yml
- filename: outline-comments-api-openapi.yml
  format: yaml
  label: Outline Comments API
  slug: outline-comments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-comments-api-openapi.yml
- filename: outline-dataattributes-api-openapi.yml
  format: yaml
  label: Outline DataAttributes API
  slug: outline-dataattributes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-dataattributes-api-openapi.yml
- filename: outline-documents-api-openapi.yml
  format: yaml
  label: Outline Documents API
  slug: outline-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-documents-api-openapi.yml
- filename: outline-events-api-openapi.yml
  format: yaml
  label: Outline Events API
  slug: outline-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-events-api-openapi.yml
- filename: outline-groups-api-openapi.yml
  format: yaml
  label: Outline Groups API
  slug: outline-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-groups-api-openapi.yml
- filename: outline-oauthauthentications-api-openapi.yml
  format: yaml
  label: Outline OAuthAuthentications API
  slug: outline-oauthauthentications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-oauthauthentications-api-openapi.yml
- filename: outline-revisions-api-openapi.yml
  format: yaml
  label: Outline Revisions API
  slug: outline-revisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-revisions-api-openapi.yml
- filename: outline-shares-api-openapi.yml
  format: yaml
  label: Outline Shares API
  slug: outline-shares-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-shares-api-openapi.yml
- filename: outline-stars-api-openapi.yml
  format: yaml
  label: Outline Stars API
  slug: outline-stars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-stars-api-openapi.yml
- filename: outline-templates-api-openapi.yml
  format: yaml
  label: Outline Templates API
  slug: outline-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-templates-api-openapi.yml
- filename: outline-users-api-openapi.yml
  format: yaml
  label: Outline Users API
  slug: outline-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-users-api-openapi.yml
- filename: outline-views-api-openapi.yml
  format: yaml
  label: Outline Views API
  slug: outline-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-views-api-openapi.yml
- filename: outline-access-requests-api-openapi.yml
  format: yaml
  label: Outline Access Requests API
  slug: outline-access-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-access-requests-api-openapi.yml
- filename: outline-file-operations-api-openapi.yml
  format: yaml
  label: Outline File Operations API
  slug: outline-file-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-file-operations-api-openapi.yml
- filename: outline-oauth-clients-api-openapi.yml
  format: yaml
  label: Outline OAuth Clients API
  slug: outline-oauth-clients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/outline/openapi/outline-oauth-clients-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 iodef "mailto:security@getoutline.com"
  - 0 issue "amazon.com"
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: getoutline.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
hosts:
- cert_expires: Jan 19 22:30:51 2027 GMT
  host: www.getoutline.com
  hsts: true
  hsts_max_age: 15552000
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
- cert_expires: Mar 14 19:02:20 2027 GMT
  host: app.getoutline.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Outline Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Outline, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Outline
provider_slug: outline
slug: outline-domain-security
source_filename: outline-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.getoutline.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 22:30:51 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\n- host: app.getoutline.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 19:02:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: getoutline.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 iodef \"mailto:security@getoutline.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n \
  \ mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/outline/security/outline-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Knowledge Base
- Wiki
- Documents
- Collaboration
- Open Source
- Team
- Knowledge Management
---
