---
api_specs:
- filename: jaxon-ai-check-api-openapi.yml
  format: yaml
  label: Jaxon Check API
  slug: jaxon-ai-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-check-api-openapi.yml
- filename: jaxon-ai-extraction-api-openapi.yml
  format: yaml
  label: Jaxon Extraction API
  slug: jaxon-ai-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-extraction-api-openapi.yml
- filename: jaxon-ai-operations-api-openapi.yml
  format: yaml
  label: Jaxon Operations API
  slug: jaxon-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-operations-api-openapi.yml
- filename: jaxon-ai-ruleset-api-openapi.yml
  format: yaml
  label: Jaxon Ruleset API
  slug: jaxon-ai-ruleset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-ruleset-api-openapi.yml
- filename: jaxon-ai-teams-api-openapi.yml
  format: yaml
  label: Jaxon Teams API
  slug: jaxon-ai-teams-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-teams-api-openapi.yml
- filename: jaxon-ai-units-api-openapi.yml
  format: yaml
  label: Jaxon Units API
  slug: jaxon-ai-units-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jaxon-ai/openapi/jaxon-ai-units-api-openapi.yml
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
  domain: jaxon.ai
  mta_sts: false
  mx: 6
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - atlassian
  - google
  - microsoft
hosts:
- cert_expires: Mar 14 07:35:31 2027 GMT
  host: jaxon.ai
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Jan 30 20:11:45 2027 GMT
  host: agents.jaxon.ai
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Jaxon Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Jaxon, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Jaxon
provider_slug: jaxon-ai
slug: jaxon-ai-domain-security
source_filename: jaxon-ai-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: jaxon.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 14 07:35:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: agents.jaxon.ai\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 30 20:11:45 2027 GMT\n  hsts: null\ndomains:\n- domain: jaxon.ai\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - atlassian\n  - google\n  - microsoft\n  mx: 6\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/jaxon-ai/security/jaxon-ai-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Compliance
- Defense
- Finance
- Insurance
---
