---
api_specs:
- filename: vaasx-com-ac-api-openapi.yml
  format: yaml
  label: VAAS-X Ac API
  slug: vaasx-com-ac-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ac-api-openapi.yml
- filename: vaasx-com-admin-api-openapi.yml
  format: yaml
  label: VAAS-X Admin API
  slug: vaasx-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-admin-api-openapi.yml
- filename: vaasx-com-agent-api-openapi.yml
  format: yaml
  label: VAAS-X Agent API
  slug: vaasx-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-agent-api-openapi.yml
- filename: vaasx-com-billing-api-openapi.yml
  format: yaml
  label: VAAS-X Billing API
  slug: vaasx-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-billing-api-openapi.yml
- filename: vaasx-com-devices-api-openapi.yml
  format: yaml
  label: VAAS-X Devices API
  slug: vaasx-com-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-devices-api-openapi.yml
- filename: vaasx-com-episode-api-openapi.yml
  format: yaml
  label: VAAS-X Episode API
  slug: vaasx-com-episode-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episode-api-openapi.yml
- filename: vaasx-com-episodes-api-openapi.yml
  format: yaml
  label: VAAS-X Episodes API
  slug: vaasx-com-episodes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-episodes-api-openapi.yml
- filename: vaasx-com-free-signup-api-openapi.yml
  format: yaml
  label: VAAS-X Free Signup API
  slug: vaasx-com-free-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-free-signup-api-openapi.yml
- filename: vaasx-com-health-api-openapi.yml
  format: yaml
  label: VAAS-X Health API
  slug: vaasx-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-health-api-openapi.yml
- filename: vaasx-com-ingest-api-openapi.yml
  format: yaml
  label: VAAS-X Ingest API
  slug: vaasx-com-ingest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-ingest-api-openapi.yml
- filename: vaasx-com-internal-api-openapi.yml
  format: yaml
  label: VAAS-X Internal API
  slug: vaasx-com-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-internal-api-openapi.yml
- filename: vaasx-com-linked-api-openapi.yml
  format: yaml
  label: VAAS-X Linked API
  slug: vaasx-com-linked-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-linked-api-openapi.yml
- filename: vaasx-com-me-api-openapi.yml
  format: yaml
  label: VAAS-X Me API
  slug: vaasx-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-me-api-openapi.yml
- filename: vaasx-com-neighbours-api-openapi.yml
  format: yaml
  label: VAAS-X Neighbours API
  slug: vaasx-com-neighbours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-neighbours-api-openapi.yml
- filename: vaasx-com-outcome-api-openapi.yml
  format: yaml
  label: VAAS-X Outcome API
  slug: vaasx-com-outcome-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-outcome-api-openapi.yml
- filename: vaasx-com-query-api-openapi.yml
  format: yaml
  label: VAAS-X Query API
  slug: vaasx-com-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-query-api-openapi.yml
- filename: vaasx-com-webhook-api-openapi.yml
  format: yaml
  label: VAAS-X Webhook API
  slug: vaasx-com-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaasx-com/openapi/vaasx-com-webhook-api-openapi.yml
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
  domain: vaasx.com
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Jun 24 23:59:59 2027 GMT
  host: vaasx.com
  hsts: true
  hsts_max_age: 15768000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 18 13:31:09 2027 GMT
  host: api.vaasx.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: VAAS-X Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for VAAS-X, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: VAAS-X
provider_slug: vaasx-com
slug: vaasx-com-domain-security
source_filename: vaasx-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: vaasx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jun 24 23:59:59 2027 GMT\n  hsts: true\n  hsts_max_age: 15768000\n- host: api.vaasx.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 13:31:09 2027 GMT\n  hsts: null\ndomains:\n- domain: vaasx.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/vaasx-com/security/vaasx-com-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Memory
- Devices
- Platform
- Persistent
---
