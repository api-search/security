---
api_specs:
- filename: swarmia-additional-ai-integrations-api-openapi.yml
  format: yaml
  label: Swarmia Additional AI integrations API
  slug: swarmia-additional-ai-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-additional-ai-integrations-api-openapi.yml
- filename: swarmia-built-in-reports-api-openapi.yml
  format: yaml
  label: Swarmia Built-in reports API
  slug: swarmia-built-in-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-built-in-reports-api-openapi.yml
- filename: swarmia-custom-reports-api-openapi.yml
  format: yaml
  label: Swarmia Custom reports API
  slug: swarmia-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-custom-reports-api-openapi.yml
- filename: swarmia-deployments-api-openapi.yml
  format: yaml
  label: Swarmia Deployments API
  slug: swarmia-deployments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-deployments-api-openapi.yml
- filename: swarmia-team-management-api-openapi.yml
  format: yaml
  label: Swarmia Team management API
  slug: swarmia-team-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-team-management-api-openapi.yml
- filename: swarmia-time-off-api-openapi.yml
  format: yaml
  label: Swarmia Time off API
  slug: swarmia-time-off-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swarmia/openapi/swarmia-time-off-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "digicert.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: swarmia.com
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Mar  8 20:22:33 2027 GMT
  host: www.swarmia.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 17 21:29:25 2027 GMT
  host: help.swarmia.com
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
- cert_expires: Feb 24 00:40:43 2027 GMT
  host: app.swarmia.com
  hsts: true
  hsts_max_age: 15552000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Swarmia Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Swarmia, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Swarmia
provider_slug: swarmia
slug: swarmia-domain-security
source_filename: swarmia-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.swarmia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  8 20:22:33 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: help.swarmia.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 17 21:29:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: app.swarmia.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 00:40:43 2027 GMT\n  hsts: true\n  hsts_max_age: 15552000\ndomains:\n- domain: swarmia.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"digicert.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - facebook\n\
  \  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/swarmia/security/swarmia-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Engineering Effectiveness
- Developer Productivity
- DORA
- Software Delivery
- Analytics
---
