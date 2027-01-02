---
api_specs:
- filename: remi-bid-request-api-openapi.yml
  format: yaml
  label: Remi Bid Request API
  slug: remi-bid-request-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-bid-request-api-openapi.yml
- filename: remi-claim-api-openapi.yml
  format: yaml
  label: Remi Claim API
  slug: remi-claim-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-claim-api-openapi.yml
- filename: remi-health-api-openapi.yml
  format: yaml
  label: Remi Health API
  slug: remi-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-health-api-openapi.yml
- filename: remi-hic-api-openapi.yml
  format: yaml
  label: Remi HIC API
  slug: remi-hic-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-hic-api-openapi.yml
- filename: remi-ntp-api-openapi.yml
  format: yaml
  label: Remi NTP API
  slug: remi-ntp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-ntp-api-openapi.yml
- filename: remi-project-api-openapi.yml
  format: yaml
  label: Remi Project API
  slug: remi-project-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-project-api-openapi.yml
- filename: remi-quote-api-openapi.yml
  format: yaml
  label: Remi Quote API
  slug: remi-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/remi/openapi/remi-quote-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "sectigo.com"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: remihq.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - apple
  - google
  - notion
  - openai
hosts:
- cert_expires: Mar 21 11:30:38 2027 GMT
  host: www.remihq.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Remi Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Remi, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Remi
provider_slug: remi
slug: remi-domain-security
source_filename: remi-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.remihq.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 21 11:30:38 2027 GMT\n  hsts: null\ndomains:\n- domain: remihq.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"sectigo.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - apple\n  - google\n  - notion\n  - openai\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/remi/security/remi-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- Roofing
- Home Improvement
- Construction
- Solar
- Insurance Claims
- Partner API
---
