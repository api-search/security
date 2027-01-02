---
api_specs:
- filename: basaltarch-io-generate-api-openapi.yml
  format: yaml
  label: Basalt Generate API
  slug: basaltarch-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-api-openapi.yml
- filename: basaltarch-io-generate-from-repo-api-openapi.yml
  format: yaml
  label: Basalt Generate From Repo API
  slug: basaltarch-io-generate-from-repo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-generate-from-repo-api-openapi.yml
- filename: basaltarch-io-github-api-openapi.yml
  format: yaml
  label: Basalt GitHub API
  slug: basaltarch-io-github-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-github-api-openapi.yml
- filename: basaltarch-io-health-api-openapi.yml
  format: yaml
  label: Basalt Health API
  slug: basaltarch-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-health-api-openapi.yml
- filename: basaltarch-io-public-api-openapi.yml
  format: yaml
  label: Basalt Public API
  slug: basaltarch-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-public-api-openapi.yml
- filename: basaltarch-io-redeem-api-openapi.yml
  format: yaml
  label: Basalt Redeem API
  slug: basaltarch-io-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-redeem-api-openapi.yml
- filename: basaltarch-io-refine-api-openapi.yml
  format: yaml
  label: Basalt Refine API
  slug: basaltarch-io-refine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-refine-api-openapi.yml
- filename: basaltarch-io-validate-api-openapi.yml
  format: yaml
  label: Basalt Validate API
  slug: basaltarch-io-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/basaltarch-io/openapi/basaltarch-io-validate-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: basaltarch.io
  mta_sts: false
  mx: 0
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 18 01:17:57 2027 GMT
  host: basaltarch.io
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
name: Basalt Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Basalt, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF absent, DMARC present (p=quarantine).'
provider_name: Basalt
provider_slug: basaltarch-io
slug: basaltarch-io-domain-security
source_filename: basaltarch-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: basaltarch.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 01:17:57 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: basaltarch.io\n  dnssec: true\n  dnssec_validated: true\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/basaltarch-io/security/basaltarch-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Artificial Intelligence
- System Architecture
- Compliance
- Diagramming
- Industrial Control
---
