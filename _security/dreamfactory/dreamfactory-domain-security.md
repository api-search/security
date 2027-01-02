---
api_specs:
- filename: dreamfactory-system-api-openapi.yml
  format: yaml
  label: DreamFactory System API
  slug: system-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/dreamfactory/refs/heads/main/openapi/dreamfactory-system-api-openapi.yml
- filename: dreamfactory-admin-api-openapi.yml
  format: yaml
  label: DreamFactory Admin API
  slug: dreamfactory-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-admin-api-openapi.yml
- filename: dreamfactory-app-api-openapi.yml
  format: yaml
  label: DreamFactory App API
  slug: dreamfactory-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-app-api-openapi.yml
- filename: dreamfactory-cors-api-openapi.yml
  format: yaml
  label: DreamFactory CORS API
  slug: dreamfactory-cors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-cors-api-openapi.yml
- filename: dreamfactory-custom-api-openapi.yml
  format: yaml
  label: DreamFactory Custom API
  slug: dreamfactory-custom-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-custom-api-openapi.yml
- filename: dreamfactory-environment-api-openapi.yml
  format: yaml
  label: DreamFactory Environment API
  slug: dreamfactory-environment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-environment-api-openapi.yml
- filename: dreamfactory-event-api-openapi.yml
  format: yaml
  label: DreamFactory Event API
  slug: dreamfactory-event-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-event-api-openapi.yml
- filename: dreamfactory-limit-api-openapi.yml
  format: yaml
  label: DreamFactory Limit API
  slug: dreamfactory-limit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-limit-api-openapi.yml
- filename: dreamfactory-lookup-api-openapi.yml
  format: yaml
  label: DreamFactory Lookup API
  slug: dreamfactory-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-lookup-api-openapi.yml
- filename: dreamfactory-package-api-openapi.yml
  format: yaml
  label: DreamFactory Package API
  slug: dreamfactory-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-package-api-openapi.yml
- filename: dreamfactory-role-api-openapi.yml
  format: yaml
  label: DreamFactory Role API
  slug: dreamfactory-role-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-role-api-openapi.yml
- filename: dreamfactory-scripttype-api-openapi.yml
  format: yaml
  label: DreamFactory ScriptType API
  slug: dreamfactory-scripttype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-scripttype-api-openapi.yml
- filename: dreamfactory-servicetype-api-openapi.yml
  format: yaml
  label: DreamFactory ServiceType API
  slug: dreamfactory-servicetype-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-servicetype-api-openapi.yml
- filename: dreamfactory-user-api-openapi.yml
  format: yaml
  label: DreamFactory User API
  slug: dreamfactory-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-user-api-openapi.yml
- filename: dreamfactory-app-group-api-openapi.yml
  format: yaml
  label: DreamFactory App Group API
  slug: dreamfactory-app-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-app-group-api-openapi.yml
- filename: dreamfactory-email-template-api-openapi.yml
  format: yaml
  label: DreamFactory Email Template API
  slug: dreamfactory-email-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dreamfactory/openapi/dreamfactory-email-template-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "comodoca.com"
  - 0 issue "digicert.com; cansignhttpexchanges=yes"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: dreamfactory.com
  mta_sts: false
  mx: 7
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - google
  - microsoft
hosts:
- cert_expires: Feb 10 00:18:49 2027 GMT
  host: www.dreamfactory.com
  hsts: false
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
- cert_expires: Feb  7 19:28:35 2027 GMT
  host: guide.dreamfactory.com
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
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DreamFactory Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DreamFactory, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: DreamFactory
provider_slug: dreamfactory
slug: dreamfactory-domain-security
source_filename: dreamfactory-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.dreamfactory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 00:18:49 2027 GMT\n  hsts: false\n- host: guide.dreamfactory.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Feb  7 19:28:35 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: dreamfactory.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - ahrefs\n  - google\n  - microsoft\n  mx: 7\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dreamfactory/security/dreamfactory-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Automation
- Deployment
- Documentation
- Generation
- Security
---
