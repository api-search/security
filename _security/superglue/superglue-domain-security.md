---
api_specs:
- filename: superglue-connections-api-openapi.yml
  format: yaml
  label: Index Commerce Connections API
  slug: superglue-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superglue/openapi/superglue-connections-api-openapi.yml
- filename: superglue-runs-api-openapi.yml
  format: yaml
  label: Index Commerce Runs API
  slug: superglue-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superglue/openapi/superglue-runs-api-openapi.yml
- filename: superglue-tools-api-openapi.yml
  format: yaml
  label: Index Commerce Tools API
  slug: superglue-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superglue/openapi/superglue-tools-api-openapi.yml
- filename: superglue-webhooks-api-openapi.yml
  format: yaml
  label: Index Commerce Webhooks API
  slug: superglue-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/superglue/openapi/superglue-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superglue.ai
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - stripe
  - zoom
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: superglue.cloud
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
  - zoom
hosts:
- cert_expires: Jun 22 12:09:51 2027 GMT
  host: superglue.ai
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 18 04:30:47 2027 GMT
  host: api.superglue.cloud
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Index Commerce Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Index Commerce, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Index Commerce
provider_slug: superglue
slug: superglue-domain-security
source_filename: superglue-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: superglue.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 22 12:09:51 2027 GMT\n  hsts: false\n- host: api.superglue.cloud\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 18 04:30:47 2027 GMT\n  hsts: null\ndomains:\n- domain: superglue.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - stripe\n  - zoom\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: superglue.cloud\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  - zoom\n  mx: 1\n  null_mx:\
  \ false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/superglue/security/superglue-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- E-Commerce
- Platform
- Storefront
- Analytics
---
