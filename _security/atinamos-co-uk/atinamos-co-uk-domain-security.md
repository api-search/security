---
api_specs:
- filename: atinamos-co-uk-agent-api-openapi.yml
  format: yaml
  label: atinamos-co-uk Agent API
  slug: atinamos-co-uk-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atinamos-co-uk/openapi/atinamos-co-uk-agent-api-openapi.yml
- filename: atinamos-co-uk-catalog-api-openapi.yml
  format: yaml
  label: atinamos-co-uk Catalog API
  slug: atinamos-co-uk-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atinamos-co-uk/openapi/atinamos-co-uk-catalog-api-openapi.yml
- filename: atinamos-co-uk-health-api-openapi.yml
  format: yaml
  label: atinamos-co-uk Health API
  slug: atinamos-co-uk-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/atinamos-co-uk/openapi/atinamos-co-uk-health-api-openapi.yml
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
  domain: atinamos.co.uk
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
hosts:
- cert_expires: Jan 19 23:59:59 2027 GMT
  host: atinamos.co.uk
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 22:43:05 2027 GMT
  host: agent.atinamos.co.uk
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: atinamos-co-uk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for atinamos-co-uk, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: atinamos-co-uk
provider_slug: atinamos-co-uk
slug: atinamos-co-uk-domain-security
source_filename: atinamos-co-uk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: atinamos.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 19 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: agent.atinamos.co.uk\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 22:43:05 2027 GMT\n  hsts: null\ndomains:\n- domain: atinamos.co.uk\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/atinamos-co-uk/security/atinamos-co-uk-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Web Development
- Software
- Automation
- Artificial Intelligence
- E-Commerce
- United Kingdom
---
