---
api_specs:
- filename: certifier-io-credential-interactions-api-openapi.yml
  format: yaml
  label: Certifier Credential Interactions API
  slug: certifier-io-credential-interactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifier-io/openapi/certifier-io-credential-interactions-api-openapi.yml
- filename: certifier-io-credential-templates-api-openapi.yml
  format: yaml
  label: Certifier Credential Templates API
  slug: certifier-io-credential-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifier-io/openapi/certifier-io-credential-templates-api-openapi.yml
- filename: certifier-io-credentials-api-openapi.yml
  format: yaml
  label: Certifier Credentials API
  slug: certifier-io-credentials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifier-io/openapi/certifier-io-credentials-api-openapi.yml
- filename: certifier-io-design-templates-api-openapi.yml
  format: yaml
  label: Certifier Design Templates API
  slug: certifier-io-design-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/certifier-io/openapi/certifier-io-design-templates-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: certifier.io
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
  - hubspot
  - microsoft
  - zoom
hosts:
- cert_expires: Mar  1 19:48:08 2027 GMT
  host: certifier.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  2 17:35:03 2027 GMT
  host: developers.certifier.io
  hsts: false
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
- cert_expires: Jun 21 06:44:02 2027 GMT
  host: api.certifier.io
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
name: Certifier Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Certifier, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Certifier
provider_slug: certifier-io
slug: certifier-io-domain-security
source_filename: certifier-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: certifier.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  1 19:48:08 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: developers.certifier.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  2 17:35:03 2027 GMT\n  hsts: false\n- host: api.certifier.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 21 06:44:02 2027 GMT\n  hsts: null\ndomains:\n- domain: certifier.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  - hubspot\n  - microsoft\n  - zoom\n  mx: 5\n  null_mx: false\n  mta_sts:\
  \ false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/certifier-io/security/certifier-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Certificate
- Artificial Intelligence
- Automation
- Credentials
---
