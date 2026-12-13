---
api_specs:
- filename: open-loyalty-authorization-api-openapi.yml
  format: yaml
  label: Open Loyalty Authorization API
  slug: open-loyalty-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-authorization-api-openapi.yml
- filename: open-loyalty-earning-rules-api-openapi.yml
  format: yaml
  label: Open Loyalty Earning Rules API
  slug: open-loyalty-earning-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-earning-rules-api-openapi.yml
- filename: open-loyalty-members-api-openapi.yml
  format: yaml
  label: Open Loyalty Members API
  slug: open-loyalty-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-members-api-openapi.yml
- filename: open-loyalty-points-api-openapi.yml
  format: yaml
  label: Open Loyalty Points API
  slug: open-loyalty-points-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-points-api-openapi.yml
- filename: open-loyalty-rewards-api-openapi.yml
  format: yaml
  label: Open Loyalty Rewards API
  slug: open-loyalty-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-rewards-api-openapi.yml
- filename: open-loyalty-tiers-api-openapi.yml
  format: yaml
  label: Open Loyalty Tiers API
  slug: open-loyalty-tiers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-tiers-api-openapi.yml
- filename: open-loyalty-transactions-api-openapi.yml
  format: yaml
  label: Open Loyalty Transactions API
  slug: open-loyalty-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/open-loyalty/openapi/open-loyalty-transactions-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issue "ssl.com"
  - 0 issuewild "amazon.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazon.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-11'
    published: false
  dnssec: false
  domain: openloyalty.io
  spf: true
hosts:
- cert_expires: Feb 22 11:09:06 2027 GMT
  host: www.openloyalty.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Jan 28 23:08:48 2027 GMT
  host: docs.openloyalty.io
  hsts: false
  https: true
  tls_version: TLSv1.3
- host: your-instance.openloyalty.io
  https: false
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: Open Loyalty Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Open Loyalty, probed live across 3 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Open Loyalty
provider_slug: open-loyalty
slug: open-loyalty-domain-security
source_filename: open-loyalty-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.openloyalty.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 11:09:06 2027 GMT\n  hsts: false\n- host: docs.openloyalty.io\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 28 23:08:48 2027 GMT\n  hsts: false\n- host: your-instance.openloyalty.io\n  https: false\ndomains:\n- domain: openloyalty.io\n  dnssec: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0 issuewild \"amazon.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-11'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/open-loyalty/security/open-loyalty-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Loyalty
- Gamification
- Rewards
- Points
- Loyalty Program
- Customer Engagement
- Headless
- API-First
- Loyalty & Incentives
---
