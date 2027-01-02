---
api_specs:
- filename: prograker-tech-account-api-openapi.yml
  format: yaml
  label: Hooman Account API
  slug: prograker-tech-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-account-api-openapi.yml
- filename: prograker-tech-catalog-api-openapi.yml
  format: yaml
  label: Hooman Catalog API
  slug: prograker-tech-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-catalog-api-openapi.yml
- filename: prograker-tech-clay-company-enrichment-api-openapi.yml
  format: yaml
  label: Hooman Clay Company Enrichment API
  slug: prograker-tech-clay-company-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-clay-company-enrichment-api-openapi.yml
- filename: prograker-tech-exec-api-openapi.yml
  format: yaml
  label: Hooman Exec API
  slug: prograker-tech-exec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-exec-api-openapi.yml
- filename: prograker-tech-orders-api-openapi.yml
  format: yaml
  label: Hooman Orders API
  slug: prograker-tech-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-orders-api-openapi.yml
- filename: prograker-tech-signal-sourcing-api-openapi.yml
  format: yaml
  label: Hooman Signal Sourcing API
  slug: prograker-tech-signal-sourcing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-signal-sourcing-api-openapi.yml
- filename: prograker-tech-snapshots-api-openapi.yml
  format: yaml
  label: Hooman Snapshots API
  slug: prograker-tech-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-snapshots-api-openapi.yml
- filename: prograker-tech-ssh-keys-api-openapi.yml
  format: yaml
  label: Hooman ssh keys API
  slug: prograker-tech-ssh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-ssh-keys-api-openapi.yml
- filename: prograker-tech-system-api-openapi.yml
  format: yaml
  label: Hooman System API
  slug: prograker-tech-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-system-api-openapi.yml
- filename: prograker-tech-vps-api-openapi.yml
  format: yaml
  label: Hooman Vps API
  slug: prograker-tech-vps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-vps-api-openapi.yml
- filename: prograker-tech-webhooks-api-openapi.yml
  format: yaml
  label: Hooman Webhooks API
  slug: prograker-tech-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prograker-tech/openapi/prograker-tech-webhooks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-31'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: prograker.tech
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 08:16:41 2027 GMT
  host: prograker.tech
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Hooman Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Hooman, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Hooman
provider_slug: prograker-tech
slug: prograker-tech-domain-security
source_filename: prograker-tech-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-31'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: prograker.tech\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 08:16:41 2027 GMT\n  hsts: false\ndomains:\n- domain: prograker.tech\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-31'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/prograker-tech/security/prograker-tech-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Company
- VPS
- CloudHosting
- SouthAfrica
- AIIntegration
---
