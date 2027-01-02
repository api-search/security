---
api_specs:
- filename: navis-gate-api-openapi.yml
  format: yaml
  label: Navis (Kaleris) Gate API
  slug: navis-gate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navis/openapi/navis-gate-api-openapi.yml
- filename: navis-holds-api-openapi.yml
  format: yaml
  label: Navis (Kaleris) Holds API
  slug: navis-holds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navis/openapi/navis-holds-api-openapi.yml
- filename: navis-operations-api-openapi.yml
  format: yaml
  label: Navis (Kaleris) Operations API
  slug: navis-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navis/openapi/navis-operations-api-openapi.yml
- filename: navis-units-api-openapi.yml
  format: yaml
  label: Navis (Kaleris) Units API
  slug: navis-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navis/openapi/navis-units-api-openapi.yml
- filename: navis-vessel-visits-api-openapi.yml
  format: yaml
  label: Navis (Kaleris) Vessel Visits API
  slug: navis-vessel-visits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/navis/openapi/navis-vessel-visits-api-openapi.yml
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
  domain: kaleris.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - atlassian
  - google
  - openai
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: navis.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Jan 23 06:35:57 2027 GMT
  host: kaleris.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 23 06:35:57 2027 GMT
  host: www.navis.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Navis (Kaleris) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Navis (Kaleris), probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Navis (Kaleris)
provider_slug: navis
slug: navis-domain-security
source_filename: navis-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: kaleris.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: www.navis.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 23 06:35:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: kaleris.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - atlassian\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: navis.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - atlassian\n\
  \  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/navis/security/navis-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Maritime
- Ports
- Terminal
- Containers
- Logistics
---
