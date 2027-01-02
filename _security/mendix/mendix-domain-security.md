---
api_specs:
- filename: mendix-apps-api-openapi.yml
  format: yaml
  label: Mendix Apps API
  slug: mendix-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendix/openapi/mendix-apps-api-openapi.yml
- filename: mendix-environments-api-openapi.yml
  format: yaml
  label: Mendix Environments API
  slug: mendix-environments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendix/openapi/mendix-environments-api-openapi.yml
- filename: mendix-logs-api-openapi.yml
  format: yaml
  label: Mendix Logs API
  slug: mendix-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendix/openapi/mendix-logs-api-openapi.yml
- filename: mendix-packages-api-openapi.yml
  format: yaml
  label: Mendix Packages API
  slug: mendix-packages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendix/openapi/mendix-packages-api-openapi.yml
- filename: mendix-tags-api-openapi.yml
  format: yaml
  label: Mendix Tags API
  slug: mendix-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mendix/openapi/mendix-tags-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazon.com"
  - 0 issue "certainly.com"
  - 0 issue "digicert.com"
  - 0 issue "godaddy.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog ; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: mendix.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - docusign
  - google
hosts:
- cert_expires: Jan 25 23:16:22 2027 GMT
  host: www.mendix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 29 03:43:33 2027 GMT
  host: docs.mendix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Jun 29 00:01:04 2027 GMT
  host: deploy.mendix.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Mendix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Mendix, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 3 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Mendix
provider_slug: mendix
slug: mendix-domain-security
source_filename: mendix-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.mendix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 25 23:16:22 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: docs.mendix.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 03:43:33 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: deploy.mendix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 29 00:01:04 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: mendix.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazon.com\"\n  - 0 issue \"certainly.com\"\n  - 0 issue \"digicert.com\"\n  - 0 issue \"godaddy.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog ;\
  \ cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - atlassian\n  - docusign\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/mendix/security/mendix-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Low-Code
- Application Development
- Enterprise Platform
- Application Lifecycle
- Deployment
- Governance
---
