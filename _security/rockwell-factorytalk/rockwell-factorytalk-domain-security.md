---
api_specs:
- filename: rockwell-factorytalk-realtime-asyncapi.yml
  format: yaml
  label: Rockwell FactoryTalk Hub API
  slug: factorytalk-hub-api
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/rockwell-factorytalk/asyncapi/rockwell-factorytalk-realtime-asyncapi.yml
- filename: rockwell-factorytalk-alarms-api-openapi.yml
  format: yaml
  label: rockwell-factorytalk Alarms API
  slug: rockwell-factorytalk-alarms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-factorytalk/openapi/rockwell-factorytalk-alarms-api-openapi.yml
- filename: rockwell-factorytalk-recipes-api-openapi.yml
  format: yaml
  label: rockwell-factorytalk Recipes API
  slug: rockwell-factorytalk-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-factorytalk/openapi/rockwell-factorytalk-recipes-api-openapi.yml
- filename: rockwell-factorytalk-tags-api-openapi.yml
  format: yaml
  label: rockwell-factorytalk Tags API
  slug: rockwell-factorytalk-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-factorytalk/openapi/rockwell-factorytalk-tags-api-openapi.yml
- filename: rockwell-factorytalk-trenddata-api-openapi.yml
  format: yaml
  label: rockwell-factorytalk TrendData API
  slug: rockwell-factorytalk-trenddata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rockwell-factorytalk/openapi/rockwell-factorytalk-trenddata-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "digicert.com"
  - 1 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rockwellautomation.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - anthropic
  - apple
  - atlassian
  - cisco
  - docusign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Jan 22 23:59:59 2027 GMT
  host: www.rockwellautomation.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- host: docs.rockwellautomation.com
  https: false
  https_record:
    present: false
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Rockwell FactoryTalk Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Rockwell FactoryTalk, probed live across 2 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Rockwell FactoryTalk
provider_slug: rockwell-factorytalk
slug: rockwell-factorytalk-domain-security
source_filename: rockwell-factorytalk-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rockwellautomation.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 22 23:59:59 2027 GMT\n  hsts: null\n- host: docs.rockwellautomation.com\n  https_record:\n    present: false\n  https: false\ndomains:\n- domain: rockwellautomation.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"digicert.com\"\n  - 1 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - anthropic\n  - apple\n  - atlassian\n  - cisco\n  - docusign\n  - google\n  - microsoft\n  - miro\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rockwell-factorytalk/security/rockwell-factorytalk-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Automation
- Manufacturing
- Cloud
- Recipes
---
