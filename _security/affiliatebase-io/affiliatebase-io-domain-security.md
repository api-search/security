---
api_specs:
- filename: affiliatebase-io-affiliate-coupons-api-openapi.yml
  format: yaml
  label: AffiliateBase Affiliate Coupons API
  slug: affiliatebase-io-affiliate-coupons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-affiliate-coupons-api-openapi.yml
- filename: affiliatebase-io-affiliates-api-openapi.yml
  format: yaml
  label: AffiliateBase Affiliates API
  slug: affiliatebase-io-affiliates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-affiliates-api-openapi.yml
- filename: affiliatebase-io-api-keys-api-openapi.yml
  format: yaml
  label: AffiliateBase API Keys API
  slug: affiliatebase-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-api-keys-api-openapi.yml
- filename: affiliatebase-io-campaigns-api-openapi.yml
  format: yaml
  label: AffiliateBase Campaigns API
  slug: affiliatebase-io-campaigns-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-campaigns-api-openapi.yml
- filename: affiliatebase-io-commissions-api-openapi.yml
  format: yaml
  label: AffiliateBase Commissions API
  slug: affiliatebase-io-commissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-commissions-api-openapi.yml
- filename: affiliatebase-io-invitations-api-openapi.yml
  format: yaml
  label: AffiliateBase Invitations API
  slug: affiliatebase-io-invitations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-invitations-api-openapi.yml
- filename: affiliatebase-io-links-api-openapi.yml
  format: yaml
  label: AffiliateBase Links API
  slug: affiliatebase-io-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-links-api-openapi.yml
- filename: affiliatebase-io-payout-exports-api-openapi.yml
  format: yaml
  label: AffiliateBase Payout Exports API
  slug: affiliatebase-io-payout-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-payout-exports-api-openapi.yml
- filename: affiliatebase-io-payout-runs-api-openapi.yml
  format: yaml
  label: AffiliateBase Payout Runs API
  slug: affiliatebase-io-payout-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-payout-runs-api-openapi.yml
- filename: affiliatebase-io-payouts-api-openapi.yml
  format: yaml
  label: AffiliateBase Payouts API
  slug: affiliatebase-io-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-payouts-api-openapi.yml
- filename: affiliatebase-io-referrals-api-openapi.yml
  format: yaml
  label: AffiliateBase Referrals API
  slug: affiliatebase-io-referrals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affiliatebase-io/openapi/affiliatebase-io-referrals-api-openapi.yml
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
  domain: affiliatebase.io
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 10 21:26:29 2027 GMT
  host: www.affiliatebase.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 12 22:20:01 2027 GMT
  host: app.affiliatebase.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: AffiliateBase Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AffiliateBase, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=none).'
provider_name: AffiliateBase
provider_slug: affiliatebase-io
slug: affiliatebase-io-domain-security
source_filename: affiliatebase-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.affiliatebase.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 10 21:26:29 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: app.affiliatebase.io\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 22:20:01 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: affiliatebase.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/affiliatebase-io/security/affiliatebase-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Software-as-a-Service
- Affiliate Marketing
- Stripe
- Payments
- Marketing Automation
---
