---
api_specs:
- filename: codeberg-miscellaneous-api-openapi.yml
  format: yaml
  label: Codeberg Miscellaneous API
  slug: codeberg-miscellaneous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-miscellaneous-api-openapi.yml
- filename: codeberg-activitypub-api-openapi.yml
  format: yaml
  label: Codeberg Activitypub API
  slug: codeberg-activitypub-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-activitypub-api-openapi.yml
- filename: codeberg-admin-api-openapi.yml
  format: yaml
  label: Codeberg Admin API
  slug: codeberg-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-admin-api-openapi.yml
- filename: codeberg-issue-api-openapi.yml
  format: yaml
  label: Codeberg Issue API
  slug: codeberg-issue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-issue-api-openapi.yml
- filename: codeberg-notification-api-openapi.yml
  format: yaml
  label: Codeberg Notification API
  slug: codeberg-notification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-notification-api-openapi.yml
- filename: codeberg-organization-api-openapi.yml
  format: yaml
  label: Codeberg Organization API
  slug: codeberg-organization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-organization-api-openapi.yml
- filename: codeberg-package-api-openapi.yml
  format: yaml
  label: Codeberg Package API
  slug: codeberg-package-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-package-api-openapi.yml
- filename: codeberg-repository-api-openapi.yml
  format: yaml
  label: Codeberg Repository API
  slug: codeberg-repository-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-repository-api-openapi.yml
- filename: codeberg-settings-api-openapi.yml
  format: yaml
  label: Codeberg Settings API
  slug: codeberg-settings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-settings-api-openapi.yml
- filename: codeberg-user-api-openapi.yml
  format: yaml
  label: Codeberg User API
  slug: codeberg-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codeberg/openapi/codeberg-user-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 128 issuemail ";"
  - 128 iodef "mailto:codeberg@codeberg.org"
  - 128 issue "letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3240266871;validationmethods=dns-01"
  - 128 issuevmc ";"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: true
  dnssec_validated: true
  domain: codeberg.org
  mta_sts: false
  mx: 1
  null_mx: false
  spf: true
  spf_all: -all
  tls_rpt: false
  txt_verifications: []
hosts:
- cert_expires: Feb 18 22:26:53 2027 GMT
  host: codeberg.org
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
name: Codeberg Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Codeberg, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC present, SPF present, DMARC present (p=reject).'
provider_name: Codeberg
provider_slug: codeberg
slug: codeberg-domain-security
source_filename: codeberg-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: codeberg.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 18 22:26:53 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: codeberg.org\n  dnssec: true\n  dnssec_validated: true\n  caa:\n  - 128 issuemail \";\"\n  - 128 iodef \"mailto:codeberg@codeberg.org\"\n  - 128 issue \"letsencrypt.org;accounturi=https://acme-v02.api.letsencrypt.org/acme/acct/3240266871;validationmethods=dns-01\"\n  - 128 issuevmc \";\"\n  spf: true\n  spf_all: -all\n  txt_verifications: []\n  mx: 1\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/codeberg/security/codeberg-domain-security.yml
summary_line: TLSv1.3 · HSTS · DNSSEC · DMARC
tags:
- Code Hosting
- Version Control
- Git Hosting
- Repositories
- Pull Requests
- Issue Tracking
- Open Source
- Forgejo
- Non-Profit
---
