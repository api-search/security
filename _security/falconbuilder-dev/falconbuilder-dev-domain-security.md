---
api_specs:
- filename: falconbuilder-dev-openapi-generated.yml
  format: yaml
  label: Falcon Builder API
  slug: falconbuilder-dev-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/falconbuilder-dev/openapi/_ae-authored/falconbuilder-dev-openapi-generated.yml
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
  domain: falconbuilder.dev
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Mar 12 18:34:43 2027 GMT
  host: falconbuilder.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 18:34:42 2027 GMT
  host: www.falconbuilder.dev
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Falcon Builder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Falcon Builder, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Falcon Builder
provider_slug: falconbuilder-dev
slug: falconbuilder-dev-domain-security
source_filename: falconbuilder-dev-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: falconbuilder.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:34:43 2027 GMT\n  hsts: false\n- host: www.falconbuilder.dev\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 18:34:42 2027 GMT\n  hsts: false\ndomains:\n- domain: falconbuilder.dev\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/falconbuilder-dev/security/falconbuilder-dev-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Artificial Intelligence
- No-Code
- Platform
- Automation
- Workflows
---
