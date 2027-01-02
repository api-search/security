---
api_specs:
- filename: trelica-application-users-api-openapi.yml
  format: yaml
  label: Trelica Application Users API
  slug: trelica-application-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-application-users-api-openapi.yml
- filename: trelica-applications-api-openapi.yml
  format: yaml
  label: Trelica Applications API
  slug: trelica-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-applications-api-openapi.yml
- filename: trelica-assets-api-openapi.yml
  format: yaml
  label: Trelica Assets API
  slug: trelica-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-assets-api-openapi.yml
- filename: trelica-audit-log-api-openapi.yml
  format: yaml
  label: Trelica Audit Log API
  slug: trelica-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-audit-log-api-openapi.yml
- filename: trelica-contracts-api-openapi.yml
  format: yaml
  label: Trelica Contracts API
  slug: trelica-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-contracts-api-openapi.yml
- filename: trelica-people-api-openapi.yml
  format: yaml
  label: Trelica People API
  slug: trelica-people-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-people-api-openapi.yml
- filename: trelica-users-scim-api-openapi.yml
  format: yaml
  label: Trelica Users (SCIM) API
  slug: trelica-users-scim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-users-scim-api-openapi.yml
- filename: trelica-workflows-api-openapi.yml
  format: yaml
  label: Trelica Workflows API
  slug: trelica-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trelica/openapi/trelica-workflows-api-openapi.yml
description: ''
domains:
- bimi: true
  caa:
  - 0 issuewild "amazon.com"
  - 0 issuewild "letsencrypt.org"
  - 0 iodef "mailto:mark.weaver@trelica.com"
  - 0 issue "amazon.com"
  - 0 issue "digicert.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: trelica.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - hubspot
  - postman
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: gitbook.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - openai
hosts:
- cert_expires: Feb 25 23:59:59 2027 GMT
  host: www.trelica.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 10 23:38:38 2027 GMT
  host: trelica.gitbook.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: May 18 23:59:59 2027 GMT
  host: app.trelica.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h2
    - h3
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Trelica Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Trelica, probed live across 3 host(s) and 2 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Trelica
provider_slug: trelica
slug: trelica-domain-security
source_filename: trelica-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.trelica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 25 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: trelica.gitbook.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 23:38:38 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.trelica.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    - h3\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: trelica.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0\
  \ issuewild \"amazon.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 iodef \"mailto:mark.weaver@trelica.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - hubspot\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: gitbook.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/trelica/security/trelica-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Contract Management
- IT Management
- License Management
- SaaS Management
- Software Asset Management
---
