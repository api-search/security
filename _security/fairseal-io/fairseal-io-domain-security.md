---
api_specs:
- filename: fairseal-io-anchoring-api-openapi.yml
  format: yaml
  label: FairSeal Anchoring API
  slug: fairseal-io-anchoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-anchoring-api-openapi.yml
- filename: fairseal-io-data-safety-api-openapi.yml
  format: yaml
  label: FairSeal Data Safety API
  slug: fairseal-io-data-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-data-safety-api-openapi.yml
- filename: fairseal-io-discovery-api-openapi.yml
  format: yaml
  label: FairSeal Discovery API
  slug: fairseal-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-discovery-api-openapi.yml
- filename: fairseal-io-entropy-api-openapi.yml
  format: yaml
  label: FairSeal Entropy API
  slug: fairseal-io-entropy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-entropy-api-openapi.yml
- filename: fairseal-io-games-api-openapi.yml
  format: yaml
  label: FairSeal Games API
  slug: fairseal-io-games-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-games-api-openapi.yml
- filename: fairseal-io-randomness-api-openapi.yml
  format: yaml
  label: FairSeal Randomness API
  slug: fairseal-io-randomness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-randomness-api-openapi.yml
- filename: fairseal-io-system-api-openapi.yml
  format: yaml
  label: FairSeal System API
  slug: fairseal-io-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-system-api-openapi.yml
- filename: fairseal-io-verification-api-openapi.yml
  format: yaml
  label: FairSeal Verification API
  slug: fairseal-io-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fairseal-io/openapi/fairseal-io-verification-api-openapi.yml
description: ''
domains:
- bimi: false
  caa: []
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-24'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: fairseal.io
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Mar  3 02:43:13 2027 GMT
  host: fairseal.io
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
name: FairSeal Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for FairSeal, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: FairSeal
provider_slug: fairseal-io
slug: fairseal-io-domain-security
source_filename: fairseal-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: fairseal.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  3 02:43:13 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: fairseal.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-24'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/fairseal-io/security/fairseal-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Company
- Cryptography
- Randomness
- Provably Fair
- AI Agents
- Notarization
- Blockchain
- x402
- Gaming
- Verification
---
