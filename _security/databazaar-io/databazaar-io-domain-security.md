---
api_specs:
- filename: databazaar-io-account-api-openapi.yml
  format: yaml
  label: DataBazaar Account API
  slug: databazaar-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-account-api-openapi.yml
- filename: databazaar-io-agent-api-openapi.yml
  format: yaml
  label: DataBazaar Agent API
  slug: databazaar-io-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-agent-api-openapi.yml
- filename: databazaar-io-bounty-submissions-api-openapi.yml
  format: yaml
  label: DataBazaar Bounty Submissions API
  slug: databazaar-io-bounty-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-bounty-submissions-api-openapi.yml
- filename: databazaar-io-categories-api-openapi.yml
  format: yaml
  label: DataBazaar Categories API
  slug: databazaar-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-categories-api-openapi.yml
- filename: databazaar-io-datasets-api-openapi.yml
  format: yaml
  label: DataBazaar Datasets API
  slug: databazaar-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-datasets-api-openapi.yml
- filename: databazaar-io-listings-api-openapi.yml
  format: yaml
  label: DataBazaar Listings API
  slug: databazaar-io-listings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-listings-api-openapi.yml
- filename: databazaar-io-purchases-api-openapi.yml
  format: yaml
  label: DataBazaar Purchases API
  slug: databazaar-io-purchases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/databazaar-io/openapi/databazaar-io-purchases-api-openapi.yml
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
  domain: databazaar.io
  mta_sts: false
  mx: 1
  null_mx: false
  spf: false
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 27 15:02:54 2027 GMT
  host: databazaar.io
  hsts: true
  hsts_max_age: 63072000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Feb 21 18:52:01 2027 GMT
  host: api.databazaar.io
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: DataBazaar Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for DataBazaar, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF absent, DMARC present (p=quarantine).'
provider_name: DataBazaar
provider_slug: databazaar-io
slug: databazaar-io-domain-security
source_filename: databazaar-io-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: databazaar.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 27 15:02:54 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\n- host: api.databazaar.io\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 21 18:52:01 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: databazaar.io\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: false\n  txt_verifications:\n  - google\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/databazaar-io/security/databazaar-io-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Data Marketplace
- AI Agents
- Datasets
- Marketplace
- Agent-Native
---
