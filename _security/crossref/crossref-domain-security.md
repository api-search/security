---
api_specs:
- filename: crossref-agency-api-openapi.yml
  format: yaml
  label: Crossref Agency API
  slug: crossref-agency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-agency-api-openapi.yml
- filename: crossref-funders-api-openapi.yml
  format: yaml
  label: Crossref Funders API
  slug: crossref-funders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-funders-api-openapi.yml
- filename: crossref-journals-api-openapi.yml
  format: yaml
  label: Crossref Journals API
  slug: crossref-journals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-journals-api-openapi.yml
- filename: crossref-licenses-api-openapi.yml
  format: yaml
  label: Crossref Licenses API
  slug: crossref-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-licenses-api-openapi.yml
- filename: crossref-members-api-openapi.yml
  format: yaml
  label: Crossref Members API
  slug: crossref-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-members-api-openapi.yml
- filename: crossref-prefixes-api-openapi.yml
  format: yaml
  label: Crossref Prefixes API
  slug: crossref-prefixes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-prefixes-api-openapi.yml
- filename: crossref-types-api-openapi.yml
  format: yaml
  label: Crossref Types API
  slug: crossref-types-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-types-api-openapi.yml
- filename: crossref-works-api-openapi.yml
  format: yaml
  label: Crossref Works API
  slug: crossref-works-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crossref/openapi/crossref-works-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "letsencrypt.org"
  - 0 issuewild "amazontrust.com"
  - 0 issuewild "letsencrypt.org"
  - 0 issue "amazontrust.com"
  dmarc: true
  dmarc_policy: none
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: crossref.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - anthropic
  - microsoft
hosts:
- cert_expires: May 18 13:17:12 2027 GMT
  host: www.crossref.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: May 18 13:17:12 2027 GMT
  host: api.crossref.org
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
name: Crossref Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Crossref, probed live across 2 host(s) and 1 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Crossref
provider_slug: crossref
slug: crossref-domain-security
source_filename: crossref-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.crossref.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 13:17:12 2027 GMT\n  hsts: false\n- host: api.crossref.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: May 18 13:17:12 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\ndomains:\n- domain: crossref.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"amazontrust.com\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issue \"amazontrust.com\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - anthropic\n  - microsoft\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/crossref/security/crossref-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Citations
- DOI
- Funders
- Identifiers
- Journals
- Licenses
- Members
- Metadata
- Open Access
- ORCID
- Prefixes
- Publishers
- Reference Linking
- ROR
- Scholarly
- Research Data
- OAI-PMH
- Scholarly Publishing
---
