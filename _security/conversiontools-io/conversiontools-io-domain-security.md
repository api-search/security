---
api_specs:
- filename: conversiontools-io-configuration-api-openapi.yml
  format: yaml
  label: Conversion Tools Configuration API
  slug: conversiontools-io-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-configuration-api-openapi.yml
- filename: conversiontools-io-files-api-openapi.yml
  format: yaml
  label: Conversion Tools Files API
  slug: conversiontools-io-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-files-api-openapi.yml
- filename: conversiontools-io-tasks-api-openapi.yml
  format: yaml
  label: Conversion Tools Tasks API
  slug: conversiontools-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversiontools-io/openapi/conversiontools-io-tasks-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: conversiontools.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - facebook
  - google
  - microsoft
hosts:
- cert_expires: Feb 14 06:27:01 2027 GMT
  host: conversiontools.io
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
name: Conversion Tools Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Conversion Tools, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Conversion Tools
provider_slug: conversiontools-io
slug: conversiontools-io-domain-security
source_filename: conversiontools-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: conversiontools.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 14 06:27:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: conversiontools.io\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 128 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - facebook\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/conversiontools-io/security/conversiontools-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- File Conversion
- Document Processing
- Data Extraction
- OCR
- PDF
- MCP
- Developer Tools
---
