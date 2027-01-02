---
api_specs:
- filename: influ2-campaigns-api-openapi.yml
  format: yaml
  label: Influ2 Campaigns API
  slug: influ2-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-campaigns-api-openapi.yml
- filename: influ2-leads-api-openapi.yml
  format: yaml
  label: Influ2 Leads API
  slug: influ2-leads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-leads-api-openapi.yml
- filename: influ2-spend-api-openapi.yml
  format: yaml
  label: Influ2 Spend API
  slug: influ2-spend-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-spend-api-openapi.yml
- filename: influ2-targets-api-openapi.yml
  format: yaml
  label: Influ2 Targets API
  slug: influ2-targets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/influ2/openapi/influ2-targets-api-openapi.yml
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
  domain: influ2.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - hubspot
  - microsoft
hosts:
- cert_expires: Feb 18 11:18:30 2027 GMT
  host: www.influ2.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: api.influ2.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate (_ssl.c:1130)'
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Influ2 Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Influ2, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Influ2
provider_slug: influ2
slug: influ2-domain-security
source_filename: influ2-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.influ2.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 11:18:30 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.influ2.com\n  https_record:\n    present: false\n  https: true\n  tls_cert_error: '[SSL: CERTIFICATE_VERIFY_FAILED] certificate verify failed: self-signed certificate\n    (_ssl.c:1130)'\n  hsts: null\ndomains:\n- domain: influ2.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - hubspot\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/influ2/security/influ2-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Account Based Marketing
- B2B Advertising
- Revenue Attribution
---
