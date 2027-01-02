---
api_specs:
- filename: theholisticcare-openapi.yml
  format: yaml
  label: THC Open Mindfulness Resources API
  slug: thc-open-mindfulness-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-openapi.yml
- filename: theholisticcare-health-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Health API
  slug: theholisticcare-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-health-api-openapi.yml
- filename: theholisticcare-resources-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Resources API
  slug: theholisticcare-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-resources-api-openapi.yml
- filename: theholisticcare-search-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Search API
  slug: theholisticcare-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-search-api-openapi.yml
- filename: theholisticcare-blog-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Blog API
  slug: theholisticcare-blog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-blog-api-openapi.yml
- filename: theholisticcare-categories-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Categories API
  slug: theholisticcare-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-categories-api-openapi.yml
- filename: theholisticcare-glossary-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Glossary API
  slug: theholisticcare-glossary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-glossary-api-openapi.yml
- filename: theholisticcare-mindfulness-games-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Mindfulness Games API
  slug: theholisticcare-mindfulness-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-mindfulness-games-api-openapi.yml
- filename: theholisticcare-panchavikas-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Panchavikas API
  slug: theholisticcare-panchavikas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-panchavikas-api-openapi.yml
- filename: theholisticcare-practices-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Practices API
  slug: theholisticcare-practices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-practices-api-openapi.yml
- filename: theholisticcare-whitepapers-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Whitepapers API
  slug: theholisticcare-whitepapers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-whitepapers-api-openapi.yml
- filename: theholisticcare-podcast-api-openapi.yml
  format: yaml
  label: The Holistic Care — THC Open Mindfulness API Podcast API
  slug: theholisticcare-podcast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/theholisticcare/openapi/theholisticcare-podcast-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: theholisticcare.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - postman
hosts:
- cert_expires: Feb 23 11:34:02 2027 GMT
  host: api.theholisticcare.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 27 07:55:55 2027 GMT
  host: mcp.theholisticcare.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: The Holistic Care — THC Open Mindfulness API Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Holistic Care — THC Open Mindfulness API, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: The Holistic Care — THC Open Mindfulness API
provider_slug: theholisticcare
slug: theholisticcare-domain-security
source_filename: theholisticcare-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: api.theholisticcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 11:34:02 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: mcp.theholisticcare.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 07:55:55 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: theholisticcare.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - postman\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/theholisticcare/security/theholisticcare-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Mindfulness
- Education
- Health
- OpenAPI
- Public APIs
- Free
---
