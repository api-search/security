---
api_specs:
- filename: elicit-library-api-openapi.yml
  format: yaml
  label: Elicit Library API
  slug: elicit-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-library-api-openapi.yml
- filename: elicit-projects-api-openapi.yml
  format: yaml
  label: Elicit Projects API
  slug: elicit-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-projects-api-openapi.yml
- filename: elicit-reports-api-openapi.yml
  format: yaml
  label: Elicit Reports API
  slug: elicit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-reports-api-openapi.yml
- filename: elicit-research-agent-api-openapi.yml
  format: yaml
  label: Elicit Research Agent API
  slug: elicit-research-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-research-agent-api-openapi.yml
- filename: elicit-routines-api-openapi.yml
  format: yaml
  label: Elicit Routines API
  slug: elicit-routines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-routines-api-openapi.yml
- filename: elicit-search-api-openapi.yml
  format: yaml
  label: Elicit Search API
  slug: elicit-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-search-api-openapi.yml
- filename: elicit-sessions-api-openapi.yml
  format: yaml
  label: Elicit Sessions API
  slug: elicit-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-sessions-api-openapi.yml
- filename: elicit-systematic-reviews-api-openapi.yml
  format: yaml
  label: Elicit Systematic Reviews API
  slug: elicit-systematic-reviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-systematic-reviews-api-openapi.yml
- filename: elicit-usage-api-openapi.yml
  format: yaml
  label: Elicit Usage API
  slug: elicit-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/elicit/openapi/elicit-usage-api-openapi.yml
description: ''
domains:
- caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-11-29'
    published: false
  dnssec: false
  domain: elicit.com
  spf: true
hosts:
- cert_expires: Jan 10 21:18:44 2027 GMT
  host: docs.elicit.com
  hsts: false
  https: true
  tls_version: TLSv1.3
- cert_expires: Feb 22 22:25:26 2027 GMT
  host: elicit.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Elicit Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Elicit, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Elicit
provider_slug: elicit
slug: elicit-domain-security
source_filename: elicit-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: docs.elicit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 10 21:18:44 2027 GMT\n  hsts: false\n- host: elicit.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 22 22:25:26 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: elicit.com\n  dnssec: false\n  caa: []\n  spf: true\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-11-29'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/elicit/security/elicit-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Artificial Intelligence
- Research
- Automation
- Literature Review
- Data Extraction
---
