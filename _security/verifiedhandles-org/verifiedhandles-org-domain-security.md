---
api_specs:
- filename: verifiedhandles-org-about-the-api-api-openapi.yml
  format: yaml
  label: Verified Handles About the API
  slug: verifiedhandles-org-about-the-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-about-the-api-api-openapi.yml
- filename: verifiedhandles-org-applying-for-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Applying for an entry API
  slug: verifiedhandles-org-applying-for-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-applying-for-an-entry-api-openapi.yml
- filename: verifiedhandles-org-claiming-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Claiming an entry API
  slug: verifiedhandles-org-claiming-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-claiming-an-entry-api-openapi.yml
- filename: verifiedhandles-org-connecting-an-app-api-openapi.yml
  format: yaml
  label: Verified Handles Connecting an app API
  slug: verifiedhandles-org-connecting-an-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-connecting-an-app-api-openapi.yml
- filename: verifiedhandles-org-contributing-api-openapi.yml
  format: yaml
  label: Verified Handles Contributing API
  slug: verifiedhandles-org-contributing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-contributing-api-openapi.yml
- filename: verifiedhandles-org-creating-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Creating entries API
  slug: verifiedhandles-org-creating-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-creating-entries-api-openapi.yml
- filename: verifiedhandles-org-drafts-api-openapi.yml
  format: yaml
  label: Verified Handles Drafts API
  slug: verifiedhandles-org-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-drafts-api-openapi.yml
- filename: verifiedhandles-org-entries-api-openapi.yml
  format: yaml
  label: Verified Handles Entries API
  slug: verifiedhandles-org-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entries-api-openapi.yml
- filename: verifiedhandles-org-entry-manager-api-openapi.yml
  format: yaml
  label: Verified Handles Entry manager API
  slug: verifiedhandles-org-entry-manager-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-entry-manager-api-openapi.yml
- filename: verifiedhandles-org-history-api-openapi.yml
  format: yaml
  label: Verified Handles History API
  slug: verifiedhandles-org-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-history-api-openapi.yml
- filename: verifiedhandles-org-proposing-changes-api-openapi.yml
  format: yaml
  label: Verified Handles Proposing changes API
  slug: verifiedhandles-org-proposing-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-proposing-changes-api-openapi.yml
- filename: verifiedhandles-org-reporting-an-entry-api-openapi.yml
  format: yaml
  label: Verified Handles Reporting an entry API
  slug: verifiedhandles-org-reporting-an-entry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-reporting-an-entry-api-openapi.yml
- filename: verifiedhandles-org-search-api-openapi.yml
  format: yaml
  label: Verified Handles Search API
  slug: verifiedhandles-org-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-search-api-openapi.yml
- filename: verifiedhandles-org-the-app-api-openapi.yml
  format: yaml
  label: Verified Handles The app API
  slug: verifiedhandles-org-the-app-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-the-app-api-openapi.yml
- filename: verifiedhandles-org-your-account-api-openapi.yml
  format: yaml
  label: Verified Handles Your account API
  slug: verifiedhandles-org-your-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedhandles-org/openapi/verifiedhandles-org-your-account-api-openapi.yml
description: ''
domains:
- bimi: false
  caa:
  - 0 issue "pki.goog"
  - 0 issue "amazon.com"
  - 0 issue "letsencrypt.org"
  dmarc: true
  dmarc_policy: quarantine
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: verifiedhandles.org
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - google
hosts:
- cert_expires: Mar  6 11:50:10 2027 GMT
  host: verifiedhandles.org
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
name: Verified Handles Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Verified Handles, probed live across 1 host(s) and 1 registrable domain(s). 1 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=quarantine).'
provider_name: Verified Handles
provider_slug: verifiedhandles-org
slug: verifiedhandles-org-domain-security
source_filename: verifiedhandles-org-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: verifiedhandles.org\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Mar  6 11:50:10 2027 GMT\n  hsts: true\n  hsts_max_age: 63072000\ndomains:\n- domain: verifiedhandles.org\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"pki.goog\"\n  - 0 issue \"amazon.com\"\n  - 0 issue \"letsencrypt.org\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - google\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: quarantine\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/verifiedhandles-org/security/verifiedhandles-org-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Directory
- Social Media
- Verification
- Open Data
- Non-Profit
---
