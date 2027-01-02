---
api_specs:
- filename: spryker-integrations-openapi-generated.yml
  format: yaml
  label: Spryker integrations API
  slug: integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spryker/openapi/_ae-authored/spryker-integrations-openapi-generated.yml
- filename: spryker-pbc-openapi-generated.yml
  format: yaml
  label: Spryker pbc API
  slug: pbc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/spryker/openapi/_ae-authored/spryker-pbc-openapi-generated.yml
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
  domain: spryker.com
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - amazon-ses
  - apple
  - atlassian
  - docusign
  - facebook
  - globalsign
  - google
  - microsoft
  - miro
hosts:
- cert_expires: Feb  7 08:32:20 2027 GMT
  host: spryker.com
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Spryker Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Spryker, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Spryker
provider_slug: spryker
slug: spryker-domain-security
source_filename: spryker-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: spryker.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb  7 08:32:20 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: spryker.com\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - amazon-ses\n  - apple\n  - atlassian\n  - docusign\n  - facebook\n  - globalsign\n  - google\n  - microsoft\n  - miro\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/spryker/security/spryker-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- B2B
- E-Commerce
- Composable
- Platform
- Enterprise
---
