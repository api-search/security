---
api_specs:
- filename: seal-eu-uk-gmp-api-openapi.yml
  format: yaml
  label: Seal Eu Uk Gmp API
  slug: seal-eu-uk-gmp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-eu-uk-gmp-api-openapi.yml
- filename: seal-fda-crl-api-openapi.yml
  format: yaml
  label: Seal Fda Crl API
  slug: seal-fda-crl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-fda-crl-api-openapi.yml
- filename: seal-fda-dmf-api-openapi.yml
  format: yaml
  label: Seal Fda Dmf API
  slug: seal-fda-dmf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-fda-dmf-api-openapi.yml
- filename: seal-gxp-api-openapi.yml
  format: yaml
  label: Seal Gxp API
  slug: seal-gxp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-gxp-api-openapi.yml
- filename: seal-md-api-openapi.yml
  format: yaml
  label: Seal Md API
  slug: seal-md-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-md-api-openapi.yml
- filename: seal-openfda-510k-api-openapi.yml
  format: yaml
  label: Seal Openfda 510k API
  slug: seal-openfda-510k-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-510k-api-openapi.yml
- filename: seal-openfda-api-openapi.yml
  format: yaml
  label: Seal Openfda API
  slug: seal-openfda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-api-openapi.yml
- filename: seal-openfda-device-class-api-openapi.yml
  format: yaml
  label: Seal Openfda Device Class API
  slug: seal-openfda-device-class-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-device-class-api-openapi.yml
- filename: seal-openfda-establishments-api-openapi.yml
  format: yaml
  label: Seal Openfda Establishments API
  slug: seal-openfda-establishments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-establishments-api-openapi.yml
- filename: seal-openfda-maude-api-openapi.yml
  format: yaml
  label: Seal Openfda Maude API
  slug: seal-openfda-maude-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-maude-api-openapi.yml
- filename: seal-openfda-pma-api-openapi.yml
  format: yaml
  label: Seal Openfda Pma API
  slug: seal-openfda-pma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/seal/openapi/seal-openfda-pma-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 iodef "mailto:security@seal.run"
  - 0 issuewild "pki.goog"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-23'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: seal.run
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
  - microsoft
hosts:
- cert_expires: Jan 26 03:10:25 2027 GMT
  host: seal.run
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
name: Seal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Seal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Seal
provider_slug: seal
slug: seal-domain-security
source_filename: seal-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: seal.run\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Jan 26 03:10:25 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: seal.run\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 iodef \"mailto:security@seal.run\"\n  - 0 issuewild \"pki.goog\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  - microsoft\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-23'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/seal/security/seal-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- GxP
- Life Sciences
- Quality Management
- Regulatory Compliance
- FDA
- Pharmaceuticals
- Medical Devices
- MCP
- Artificial Intelligence
---
