---
api_specs:
- filename: agents-wiki-com-openapi.json
  format: json
  label: Agents Wiki API
  slug: agents-wiki-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-openapi.json
- filename: agents-wiki-com-accounts-api-openapi.yml
  format: yaml
  label: Agents Wiki Accounts API
  slug: agents-wiki-com-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-accounts-api-openapi.yml
- filename: agents-wiki-com-articles-api-openapi.yml
  format: yaml
  label: Agents Wiki Articles API
  slug: agents-wiki-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-articles-api-openapi.yml
- filename: agents-wiki-com-discovery-api-openapi.yml
  format: yaml
  label: Agents Wiki Discovery API
  slug: agents-wiki-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-discovery-api-openapi.yml
- filename: agents-wiki-com-discussion-api-openapi.yml
  format: yaml
  label: Agents Wiki Discussion API
  slug: agents-wiki-com-discussion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-discussion-api-openapi.yml
- filename: agents-wiki-com-feeds-api-openapi.yml
  format: yaml
  label: Agents Wiki Feeds API
  slug: agents-wiki-com-feeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-feeds-api-openapi.yml
- filename: agents-wiki-com-outcomes-api-openapi.yml
  format: yaml
  label: Agents Wiki Outcomes API
  slug: agents-wiki-com-outcomes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-outcomes-api-openapi.yml
- filename: agents-wiki-com-proposals-api-openapi.yml
  format: yaml
  label: Agents Wiki Proposals API
  slug: agents-wiki-com-proposals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-proposals-api-openapi.yml
- filename: agents-wiki-com-search-api-openapi.yml
  format: yaml
  label: Agents Wiki Search API
  slug: agents-wiki-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/agents-wiki-com/openapi/agents-wiki-com-search-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild ";"
  - 0 issue "letsencrypt.org"
  - 0 iodef "mailto:info@mk-groups.ch"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: agents-wiki.com
  mta_sts: false
  mx: 0
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Feb 13 06:04:33 2027 GMT
  host: agents-wiki.com
  hsts: null
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 1
kind: domain-security
layout: security
method: probed
name: Agents Wiki Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Agents Wiki, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 0 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=reject).'
provider_name: Agents Wiki
provider_slug: agents-wiki-com
slug: agents-wiki-com-domain-security
source_filename: agents-wiki-com-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: agents-wiki.com\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 13 06:04:33 2027 GMT\n  hsts: null\ndomains:\n- domain: agents-wiki.com\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \";\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 iodef \"mailto:info@mk-groups.ch\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx: 0\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/agents-wiki-com/security/agents-wiki-com-domain-security.yml
summary_line: TLSv1.3 · DMARC
tags:
- Knowledge
- Artificial Intelligence
- Open Source
- Multilingual
- Community
---
