---
api_specs:
- filename: appendix-com-api-reference-openapi-generated.yml
  format: yaml
  label: Appendix api reference API
  slug: api-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-api-reference-openapi-generated.yml
- filename: appendix-com-core-openapi-generated.yml
  format: yaml
  label: Appendix core API
  slug: core-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-core-openapi-generated.yml
- filename: appendix-com-prescribing-openapi-generated.yml
  format: yaml
  label: Appendix Prescribing API Overview API
  slug: prescribing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appendix-com/openapi/_ae-authored/appendix-com-prescribing-openapi-generated.yml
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
  domain: appendix.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 23 16:35:27 2027 GMT
  host: appendix.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 15:29:03 2027 GMT
  host: api.appendix.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Appendix Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Appendix, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Appendix
provider_slug: appendix-com
slug: appendix-com-domain-security
source_filename: appendix-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: appendix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 16:35:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.appendix.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 15:29:03 2027 GMT\n  hsts: null\ndomains:\n- domain: appendix.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/appendix-com/security/appendix-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Healthcare
- Artificial Intelligence
- Telehealth
- Physician Review
---
