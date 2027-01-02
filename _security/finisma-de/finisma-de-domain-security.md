---
api_specs:
- filename: finisma-de-konto-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Konto API
  slug: finisma-de-konto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-konto-api-openapi.yml
- filename: finisma-de-kontoausz-ge-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Kontoauszüge API
  slug: finisma-de-kontoausz-ge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-kontoausz-ge-api-openapi.yml
- filename: finisma-de-partner-checks-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Partner Checks API
  slug: finisma-de-partner-checks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-partner-checks-api-openapi.yml
- filename: finisma-de-rechnungen-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Rechnungen API
  slug: finisma-de-rechnungen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-rechnungen-api-openapi.yml
- filename: finisma-de-selbstauskunft-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Selbstauskunft API
  slug: finisma-de-selbstauskunft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-selbstauskunft-api-openapi.yml
- filename: finisma-de-zahlungsverkehr-api-openapi.yml
  format: yaml
  label: Paulibytes UG (haftungsbeschränkt) Zahlungsverkehr API
  slug: finisma-de-zahlungsverkehr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/finisma-de/openapi/finisma-de-zahlungsverkehr-api-openapi.yml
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
  domain: finisma.de
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 20 15:04:18 2027 GMT
  host: finisma.de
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
name: Paulibytes UG (haftungsbeschränkt) Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Paulibytes UG (haftungsbeschränkt), probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Paulibytes UG (haftungsbeschränkt)
provider_slug: finisma-de
slug: finisma-de-domain-security
source_filename: finisma-de-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: finisma.de\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 20 15:04:18 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: finisma.de\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/finisma-de/security/finisma-de-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Fintech
- Invoices
- PDF
- ZUGFeRD
---
