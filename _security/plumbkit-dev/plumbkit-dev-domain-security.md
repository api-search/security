---
api_specs:
- filename: plumbkit-dev-tools-api-openapi.yml
  format: yaml
  label: Plumbkit Tools API
  slug: plumbkit-dev-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbkit-dev/openapi/plumbkit-dev-tools-api-openapi.yml
- filename: plumbkit-dev-usage-api-openapi.yml
  format: yaml
  label: Plumbkit Usage API
  slug: plumbkit-dev-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/plumbkit-dev/openapi/plumbkit-dev-usage-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: plumbkit.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 10 13:44:39 2027 GMT
  host: plumbkit.dev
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Plumbkit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Plumbkit, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Plumbkit
provider_slug: plumbkit-dev
slug: plumbkit-dev-domain-security
source_filename: plumbkit-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: plumbkit.dev\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 13:44:39 2027 GMT\n  hsts: false\ndomains:\n- domain: plumbkit.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/plumbkit-dev/security/plumbkit-dev-domain-security.yml
summary_line: TLSv1.3
tags:
- Company
- Artificial Intelligence
- Utilities
- Date/Time
- Math
- Conversion
---
