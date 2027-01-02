---
api_specs:
- filename: morsebyte-co-za-digest-api-openapi.yml
  format: yaml
  label: MorseByte Digest API
  slug: morsebyte-co-za-digest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-digest-api-openapi.yml
- filename: morsebyte-co-za-ephemeral-store-api-openapi.yml
  format: yaml
  label: MorseByte Ephemeral Store API
  slug: morsebyte-co-za-ephemeral-store-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-ephemeral-store-api-openapi.yml
- filename: morsebyte-co-za-extract-json-api-openapi.yml
  format: yaml
  label: MorseByte Extract Json API
  slug: morsebyte-co-za-extract-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-extract-json-api-openapi.yml
- filename: morsebyte-co-za-quant-regime-api-openapi.yml
  format: yaml
  label: MorseByte Quant Regime API
  slug: morsebyte-co-za-quant-regime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-quant-regime-api-openapi.yml
- filename: morsebyte-co-za-refine-api-openapi.yml
  format: yaml
  label: MorseByte Refine API
  slug: morsebyte-co-za-refine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-refine-api-openapi.yml
- filename: morsebyte-co-za-router-api-openapi.yml
  format: yaml
  label: MorseByte Router API
  slug: morsebyte-co-za-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-router-api-openapi.yml
- filename: morsebyte-co-za-snapshot-api-openapi.yml
  format: yaml
  label: MorseByte Snapshot API
  slug: morsebyte-co-za-snapshot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-snapshot-api-openapi.yml
- filename: morsebyte-co-za-verify-links-api-openapi.yml
  format: yaml
  label: MorseByte Verify Links API
  slug: morsebyte-co-za-verify-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/morsebyte-co-za/openapi/morsebyte-co-za-verify-links-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  domain: morsebyte.co.za
  mta_sts: false
  mx: 3
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Jan 24 15:46:10 2027 GMT
  host: morsebyte.co.za
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 11 16:01:30 2027 GMT
  host: api.morsebyte.co.za
  hsts: false
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: MorseByte Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for MorseByte, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=quarantine).'
provider_name: MorseByte
provider_slug: morsebyte-co-za
slug: morsebyte-co-za-domain-security
source_filename: morsebyte-co-za-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: morsebyte.co.za\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 24 15:46:10 2027 GMT\n  hsts: false\n- host: api.morsebyte.co.za\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 11 16:01:30 2027 GMT\n  hsts: false\ndomains:\n- domain: morsebyte.co.za\n  dnssec: true\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications: []\n  mx: 3\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/morsebyte-co-za/security/morsebyte-co-za-domain-security.yml
summary_line: TLSv1.3 · DNSSEC · DMARC
tags:
- Technology Services
- AI Automation
- Cloud Architecture
- DevOps
- Cybersecurity
---
