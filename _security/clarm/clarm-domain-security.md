---
api_specs:
- filename: clarm-agent-api-openapi.yml
  format: yaml
  label: Clarm Agent API
  slug: clarm-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-agent-api-openapi.yml
- filename: clarm-analytics-api-openapi.yml
  format: yaml
  label: Clarm Analytics API
  slug: clarm-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-analytics-api-openapi.yml
- filename: clarm-discovery-api-openapi.yml
  format: yaml
  label: Clarm Discovery API
  slug: clarm-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-discovery-api-openapi.yml
- filename: clarm-signup-api-openapi.yml
  format: yaml
  label: Clarm Signup API
  slug: clarm-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/clarm/openapi/clarm-signup-api-openapi.yml
description: ''
domains:
- caa:
  - 0 issuewild "ssl.com"
  - 0 issue "amazon.com"
  - 0 issue "amazonaws.com"
  - 0 issue "amazontrust.com"
  - 0 issue "awstrust.com"
  - 0 issue "comodoca.com"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-14'
    published: false
  dnssec: true
  domain: clarm.com
  spf: true
hosts:
- cert_expires: Feb 23 13:35:34 2027 GMT
  host: www.clarm.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Clarm Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Clarm, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Clarm
provider_slug: clarm
slug: clarm-domain-security
source_filename: clarm-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-14'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.clarm.com\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 23 13:35:34 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: clarm.com\n  dnssec: true\n  caa:\n  - 0 issuewild \"ssl.com\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"amazontrust.com\"\n  - 0 issue \"awstrust.com\"\n  - 0 issue \"comodoca.com\"\n  spf: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-14'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/clarm/security/clarm-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Company
- Artificial Intelligence
- Automation
- Enterprise
- Compliance
---
