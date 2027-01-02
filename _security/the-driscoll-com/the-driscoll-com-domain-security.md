---
api_specs:
- filename: the-driscoll-com-availability-api-openapi.yml
  format: yaml
  label: The Driscoll Availability API
  slug: the-driscoll-com-availability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-availability-api-openapi.yml
- filename: the-driscoll-com-discovery-api-openapi.yml
  format: yaml
  label: The Driscoll Discovery API
  slug: the-driscoll-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-discovery-api-openapi.yml
- filename: the-driscoll-com-knowledge-api-openapi.yml
  format: yaml
  label: The Driscoll Knowledge API
  slug: the-driscoll-com-knowledge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-knowledge-api-openapi.yml
- filename: the-driscoll-com-mcp-api-openapi.yml
  format: yaml
  label: The Driscoll MCP API
  slug: the-driscoll-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/the-driscoll-com/openapi/the-driscoll-com-mcp-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: the-driscoll.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - apple
  - facebook
  - google
  - openai
hosts:
- cert_expires: Mar 12 03:56:36 2027 GMT
  host: the-driscoll.com
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: The Driscoll Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for The Driscoll, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: The Driscoll
provider_slug: the-driscoll-com
slug: the-driscoll-com-domain-security
source_filename: the-driscoll-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: the-driscoll.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 12 03:56:36 2027 GMT\n  hsts: false\ndomains:\n- domain: the-driscoll.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - apple\n  - facebook\n  - google\n  - openai\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/the-driscoll-com/security/the-driscoll-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Hospitality
- Accommodation
- Smart Home
- Family Heritage
- East Tamworth
---
