---
api_specs:
- filename: feedam-org-analytics-api-openapi.yml
  format: yaml
  label: Feed America Analytics API
  slug: feedam-org-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-analytics-api-openapi.yml
- filename: feedam-org-autocomplete-api-openapi.yml
  format: yaml
  label: Feed America Autocomplete API
  slug: feedam-org-autocomplete-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-autocomplete-api-openapi.yml
- filename: feedam-org-feedback-api-openapi.yml
  format: yaml
  label: Feed America Feedback API
  slug: feedam-org-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-feedback-api-openapi.yml
- filename: feedam-org-health-api-openapi.yml
  format: yaml
  label: Feed America Health API
  slug: feedam-org-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-health-api-openapi.yml
- filename: feedam-org-hsds-api-openapi.yml
  format: yaml
  label: Feed America Hsds API
  slug: feedam-org-hsds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-hsds-api-openapi.yml
- filename: feedam-org-llm-search-api-openapi.yml
  format: yaml
  label: Feed America Llm Search API
  slug: feedam-org-llm-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-llm-search-api-openapi.yml
- filename: feedam-org-llms-full-txt-api-openapi.yml
  format: yaml
  label: Feed America Llms Full.txt API
  slug: feedam-org-llms-full-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-llms-full-txt-api-openapi.yml
- filename: feedam-org-llms-txt-api-openapi.yml
  format: yaml
  label: Feed America Llms.txt API
  slug: feedam-org-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-llms-txt-api-openapi.yml
- filename: feedam-org-pantry-api-openapi.yml
  format: yaml
  label: Feed America Pantry API
  slug: feedam-org-pantry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-pantry-api-openapi.yml
- filename: feedam-org-partner-api-openapi.yml
  format: yaml
  label: Feed America Partner API
  slug: feedam-org-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-partner-api-openapi.yml
- filename: feedam-org-resources-api-openapi.yml
  format: yaml
  label: Feed America Resources API
  slug: feedam-org-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-resources-api-openapi.yml
- filename: feedam-org-sitemap-xml-api-openapi.yml
  format: yaml
  label: Feed America Sitemap.xml API
  slug: feedam-org-sitemap-xml-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-sitemap-xml-api-openapi.yml
- filename: feedam-org-sms-api-openapi.yml
  format: yaml
  label: Feed America Sms API
  slug: feedam-org-sms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-sms-api-openapi.yml
- filename: feedam-org-snap-api-openapi.yml
  format: yaml
  label: Feed America Snap API
  slug: feedam-org-snap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-snap-api-openapi.yml
- filename: feedam-org-stats-api-openapi.yml
  format: yaml
  label: Feed America Stats API
  slug: feedam-org-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-stats-api-openapi.yml
- filename: feedam-org-widget-api-openapi.yml
  format: yaml
  label: Feed America Widget API
  slug: feedam-org-widget-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/feedam-org/openapi/feedam-org-widget-api-openapi.yml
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
  domain: feedam.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 07:32:00 2027 GMT
  host: feedam.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: false
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Feed America Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Feed America, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Feed America
provider_slug: feedam-org
slug: feedam-org-domain-security
source_filename: feedam-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: feedam.org\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 07:32:00 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: feedam.org\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/feedam-org/security/feedam-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Non-Profit
- Food Assistance
- Directory
- United States
- Community
---
