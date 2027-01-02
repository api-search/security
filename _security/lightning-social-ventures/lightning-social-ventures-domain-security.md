---
api_specs:
- filename: lightning-social-ventures-applications-api-openapi.yml
  format: yaml
  label: Lightning Social Ventures Applications API
  slug: lightning-social-ventures-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightning-social-ventures/openapi/lightning-social-ventures-applications-api-openapi.yml
- filename: lightning-social-ventures-support-schemes-api-openapi.yml
  format: yaml
  label: Lightning Social Ventures Support Schemes API
  slug: lightning-social-ventures-support-schemes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightning-social-ventures/openapi/lightning-social-ventures-support-schemes-api-openapi.yml
- filename: lightning-social-ventures-webhooks-api-openapi.yml
  format: yaml
  label: Lightning Social Ventures Webhooks API
  slug: lightning-social-ventures-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightning-social-ventures/openapi/lightning-social-ventures-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: lightningreach.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - google
  - microsoft
hosts:
- cert_expires: Jan 28 08:07:54 2027 GMT
  host: lightningreach.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 15 07:33:40 2027 GMT
  host: api.lightningreach.org
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Lightning Social Ventures Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Lightning Social Ventures, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: Lightning Social Ventures
provider_slug: lightning-social-ventures
slug: lightning-social-ventures-domain-security
source_filename: lightning-social-ventures-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: lightningreach.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 08:07:54 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: api.lightningreach.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 15 07:33:40 2027 GMT\n  hsts: null\ndomains:\n- domain: lightningreach.org\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - google\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/lightning-social-ventures/security/lightning-social-ventures-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Financial Inclusion
- Grants
- Social Impact
- Non-Profit
- Housing
- Government
- Welfare Benefits
- United Kingdom
---
