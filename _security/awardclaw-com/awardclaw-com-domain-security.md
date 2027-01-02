---
api_specs:
- filename: awardclaw-com-availability-api-openapi.yml
  format: yaml
  label: AwardClaw Availability API
  slug: awardclaw-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-availability-api-openapi.yml
- filename: awardclaw-com-briefing-api-openapi.yml
  format: yaml
  label: AwardClaw Briefing API
  slug: awardclaw-com-briefing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-briefing-api-openapi.yml
- filename: awardclaw-com-cards-api-openapi.yml
  format: yaml
  label: AwardClaw Cards API
  slug: awardclaw-com-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-cards-api-openapi.yml
- filename: awardclaw-com-drops-api-openapi.yml
  format: yaml
  label: AwardClaw Drops API
  slug: awardclaw-com-drops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-drops-api-openapi.yml
- filename: awardclaw-com-me-api-openapi.yml
  format: yaml
  label: AwardClaw Me API
  slug: awardclaw-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-me-api-openapi.yml
- filename: awardclaw-com-news-api-openapi.yml
  format: yaml
  label: AwardClaw News API
  slug: awardclaw-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-news-api-openapi.yml
- filename: awardclaw-com-watches-api-openapi.yml
  format: yaml
  label: AwardClaw Watches API
  slug: awardclaw-com-watches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/awardclaw-com/openapi/awardclaw-com-watches-api-openapi.yml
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
  domain: awardclaw.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb  1 02:06:27 2027 GMT
  host: www.awardclaw.com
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
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: AwardClaw Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for AwardClaw, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: AwardClaw
provider_slug: awardclaw-com
slug: awardclaw-com-domain-security
source_filename: awardclaw-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.awardclaw.com\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  1 02:06:27 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: awardclaw.com\n  dnssec: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/awardclaw-com/security/awardclaw-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Travel
- Awards
- Airlines
- Flight Deals
- Automation
- Newsletters
---
