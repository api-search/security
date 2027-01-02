---
api_specs:
- filename: farpy-com-api-keys-api-openapi.yml
  format: yaml
  label: Farpy Api Keys API
  slug: farpy-com-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-api-keys-api-openapi.yml
- filename: farpy-com-capabilities-api-openapi.yml
  format: yaml
  label: Farpy Capabilities API
  slug: farpy-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-capabilities-api-openapi.yml
- filename: farpy-com-health-api-openapi.yml
  format: yaml
  label: Farpy Health API
  slug: farpy-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-health-api-openapi.yml
- filename: farpy-com-limits-api-openapi.yml
  format: yaml
  label: Farpy Limits API
  slug: farpy-com-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-limits-api-openapi.yml
- filename: farpy-com-pricing-api-openapi.yml
  format: yaml
  label: Farpy Pricing API
  slug: farpy-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-pricing-api-openapi.yml
- filename: farpy-com-renders-api-openapi.yml
  format: yaml
  label: Farpy Renders API
  slug: farpy-com-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-renders-api-openapi.yml
- filename: farpy-com-workspace-api-openapi.yml
  format: yaml
  label: Farpy Workspace API
  slug: farpy-com-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/farpy-com/openapi/farpy-com-workspace-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog; cansignhttpexchanges=yes"
  - 0 issue "ssl.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: false
  domain: farpy.com
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 07:33:53 2027 GMT
  host: farpy.com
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
- cert_expires: Feb 10 07:33:53 2027 GMT
  host: api.farpy.com
  hsts: null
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
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Farpy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Farpy, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Farpy
provider_slug: farpy-com
slug: farpy-com-domain-security
source_filename: farpy-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: farpy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:33:53 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.farpy.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 07:33:53 2027 GMT\n  hsts: null\ndomains:\n- domain: farpy.com\n  dnssec: true\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog; cansignhttpexchanges=yes\"\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n\
  \  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/farpy-com/security/farpy-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- GPU
- Rendering
- Blender
- Cloud
---
