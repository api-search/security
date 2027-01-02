---
api_specs:
- filename: dwellsy-address-api-openapi.yml
  format: yaml
  label: Dwellsy Address API
  slug: dwellsy-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-address-api-openapi.yml
- filename: dwellsy-history-api-openapi.yml
  format: yaml
  label: Dwellsy History API
  slug: dwellsy-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-history-api-openapi.yml
- filename: dwellsy-pricing-api-openapi.yml
  format: yaml
  label: Dwellsy Pricing API
  slug: dwellsy-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dwellsy/openapi/dwellsy-pricing-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: dwellsy.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - ahrefs
  - facebook
  - google
  - microsoft
  - zendesk
hosts:
- cert_expires: Jun 18 01:22:13 2027 GMT
  host: dwellsy.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Dwellsy Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Dwellsy, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.2); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: Dwellsy
provider_slug: dwellsy
slug: dwellsy-domain-security
source_filename: dwellsy-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: dwellsy.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 18 01:22:13 2027 GMT\n  hsts: null\ndomains:\n- domain: dwellsy.com\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - ahrefs\n  - facebook\n  - google\n  - microsoft\n  - zendesk\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/dwellsy/security/dwellsy-domain-security.yml
summary_line: TLSv1.2 · DNSSEC · DMARC
tags:
- Company
---
