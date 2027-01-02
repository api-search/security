---
api_specs:
- filename: rubygems-gems-api-openapi.yml
  format: yaml
  label: RubyGems Gems API
  slug: gems-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/rubygems/refs/heads/main/openapi/rubygems-gems-api-openapi.yml
- filename: rubygems-downloads-api-openapi.yml
  format: yaml
  label: RubyGems Downloads API
  slug: downloads-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/rubygems/refs/heads/main/openapi/rubygems-downloads-api-openapi.yml
- filename: rubygems-search-api-openapi.yml
  format: yaml
  label: RubyGems Search API
  slug: search-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/rubygems/refs/heads/main/openapi/rubygems-search-api-openapi.yml
- filename: rubygems-activity-api-openapi.yml
  format: yaml
  label: RubyGems Activity API
  slug: activity-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/rubygems/refs/heads/main/openapi/rubygems-activity-api-openapi.yml
- filename: rubygems-webhooks-api-openapi.yml
  format: yaml
  label: RubyGems Webhooks API
  slug: webhooks-api
  spec_type: OpenAPI
  url: https://raw.githubusercontent.com/api-evangelist/rubygems/refs/heads/main/openapi/rubygems-webhooks-api-openapi.yml
- filename: rubygems-dependencies-api-openapi.yml
  format: yaml
  label: RubyGems Dependencies API
  slug: rubygems-dependencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubygems/openapi/rubygems-dependencies-api-openapi.yml
- filename: rubygems-owners-api-openapi.yml
  format: yaml
  label: RubyGems Owners API
  slug: rubygems-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubygems/openapi/rubygems-owners-api-openapi.yml
- filename: rubygems-profiles-api-openapi.yml
  format: yaml
  label: RubyGems Profiles API
  slug: rubygems-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubygems/openapi/rubygems-profiles-api-openapi.yml
- filename: rubygems-versions-api-openapi.yml
  format: yaml
  label: RubyGems Versions API
  slug: rubygems-versions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rubygems/openapi/rubygems-versions-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issuewild "globalsign.com"
  - 0 issue "amazonaws.com"
  - 0 issue "comodoca.com"
  - 0 issue "globalsign.com"
  - 0 issue "letsencrypt.org"
  - 0 issuewild "comodoca.com"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: rubygems.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  9 18:00:25 2027 GMT
  host: www.rubygems.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar  9 18:00:25 2027 GMT
  host: rubygems.org
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
- cert_expires: Mar 17 10:23:16 2027 GMT
  host: guides.rubygems.org
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 3
kind: domain-security
layout: security
method: probed
name: RubyGems Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for RubyGems, probed live across 3 host(s) and 1 registrable domain(s). 3 host(s) serve HTTPS (up to TLSv1.3); 2 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: RubyGems
provider_slug: rubygems
slug: rubygems-domain-security
source_filename: rubygems-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.rubygems.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:00:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: rubygems.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  9 18:00:25 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: guides.rubygems.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar 17 10:23:16 2027 GMT\n  hsts: false\ndomains:\n- domain: rubygems.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issuewild \"globalsign.com\"\n  - 0 issue \"amazonaws.com\"\n  - 0 issue \"comodoca.com\"\n  - 0 issue \"globalsign.com\"\n  - 0 issue \"letsencrypt.org\"\n  - 0 issuewild \"comodoca.com\"\n  spf: true\n  spf_all: -all\n  txt_verifications:\n  - google\n  mx:\
  \ 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/rubygems/security/rubygems-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Ruby
- Package Manager
- Open Source
- Developer Tools
---
