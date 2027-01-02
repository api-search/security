---
api_specs:
- filename: referralcode-com-categories-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Categories.json API
  slug: referralcode-com-categories-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-categories-json-api-openapi.yml
- filename: referralcode-com-deals-api-openapi.yml
  format: yaml
  label: ReferralCode.com Deals API
  slug: referralcode-com-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-deals-api-openapi.yml
- filename: referralcode-com-deals-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Deals.json API
  slug: referralcode-com-deals-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-deals-json-api-openapi.yml
- filename: referralcode-com-report-json-api-openapi.yml
  format: yaml
  label: ReferralCode.com Report.json API
  slug: referralcode-com-report-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/referralcode-com/openapi/referralcode-com-report-json-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-16'
    published: false
  dnssec: false
  domain: referralcode.com
  spf: true
hosts:
- cert_expires: Jan 30 14:42:52 2027 GMT
  host: referralcode.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: ReferralCode.com Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for ReferralCode.com, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: ReferralCode.com
provider_slug: referralcode-com
slug: referralcode-com-domain-security
source_filename: referralcode-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: referralcode.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 14:42:52 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: referralcode.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-16'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/referralcode-com/security/referralcode-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Referrals
- Free
- No Auth
- Marketing
---
