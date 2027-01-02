---
api_specs:
- filename: craftingeventfinder-com-account-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Account API
  slug: craftingeventfinder-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-account-api-openapi.yml
- filename: craftingeventfinder-com-admin-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Admin API
  slug: craftingeventfinder-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-admin-api-openapi.yml
- filename: craftingeventfinder-com-auth-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Auth API
  slug: craftingeventfinder-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-auth-api-openapi.yml
- filename: craftingeventfinder-com-events-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Events API
  slug: craftingeventfinder-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-events-api-openapi.yml
- filename: craftingeventfinder-com-mcp-api-openapi.yml
  format: yaml
  label: Crafting Event Finder MCP API
  slug: craftingeventfinder-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-mcp-api-openapi.yml
- filename: craftingeventfinder-com-network-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Network API
  slug: craftingeventfinder-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-network-api-openapi.yml
- filename: craftingeventfinder-com-organizers-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Organizers API
  slug: craftingeventfinder-com-organizers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-organizers-api-openapi.yml
- filename: craftingeventfinder-com-platform-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Platform API
  slug: craftingeventfinder-com-platform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-platform-api-openapi.yml
- filename: craftingeventfinder-com-preferences-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Preferences API
  slug: craftingeventfinder-com-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-preferences-api-openapi.yml
- filename: craftingeventfinder-com-submissions-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Submissions API
  slug: craftingeventfinder-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-submissions-api-openapi.yml
- filename: craftingeventfinder-com-taxonomy-api-openapi.yml
  format: yaml
  label: Crafting Event Finder Taxonomy API
  slug: craftingeventfinder-com-taxonomy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/craftingeventfinder-com/openapi/craftingeventfinder-com-taxonomy-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issue "pki.goog"
  - 0 issue "sectigo.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: craftingeventfinder.com
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 03:00:52 2027 GMT
  host: craftingeventfinder.com
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Crafting Event Finder Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crafting Event Finder, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crafting Event Finder
provider_slug: craftingeventfinder-com
slug: craftingeventfinder-com-domain-security
source_filename: craftingeventfinder-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: craftingeventfinder.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 03:00:52 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: craftingeventfinder.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issue \"pki.goog\"\n  - 0 issue \"sectigo.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/craftingeventfinder-com/security/craftingeventfinder-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Crafting
- Event
- Event Discovery
- Directory
- Quilting
- Knitting
- MCP
---
