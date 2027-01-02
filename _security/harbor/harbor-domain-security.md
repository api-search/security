---
api_specs:
- filename: harbor-challenges-api-openapi.yml
  format: yaml
  label: Harbor Challenges API
  slug: harbor-challenges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-challenges-api-openapi.yml
- filename: harbor-communities-api-openapi.yml
  format: yaml
  label: Harbor Communities API
  slug: harbor-communities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-communities-api-openapi.yml
- filename: harbor-leaderboards-api-openapi.yml
  format: yaml
  label: Harbor Leaderboards API
  slug: harbor-leaderboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-leaderboards-api-openapi.yml
- filename: harbor-members-api-openapi.yml
  format: yaml
  label: Harbor Members API
  slug: harbor-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-members-api-openapi.yml
- filename: harbor-redemptions-api-openapi.yml
  format: yaml
  label: Harbor Redemptions API
  slug: harbor-redemptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-redemptions-api-openapi.yml
- filename: harbor-rewards-api-openapi.yml
  format: yaml
  label: Harbor Rewards API
  slug: harbor-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/harbor/openapi/harbor-rewards-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "letsencrypt.org"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  dmarc: false
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: harbor.gg
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 23:59:59 2027 GMT
  host: www.harbor.gg
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jun 21 15:24:35 2027 GMT
  host: api.harbor.gg
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.2
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Harbor Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Harbor, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC absent.'
provider_name: Harbor
provider_slug: harbor
slug: harbor-domain-security
source_filename: harbor-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.harbor.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 23:59:59 2027 GMT\n  hsts: false\n- host: api.harbor.gg\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.2\n  cert_expires: Jun 21 15:24:35 2027 GMT\n  hsts: null\ndomains:\n- domain: harbor.gg\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: false\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/harbor/security/harbor-domain-security.yml
summary_line: TLSv1.3
tags:
- Community
- Engagement
- Loyalty
- Superfans
---
