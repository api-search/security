---
api_specs:
- filename: regulatoryai-eu-annex-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex API
  slug: regulatoryai-eu-annex-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-api-openapi.yml
- filename: regulatoryai-eu-annex-iv-api-openapi.yml
  format: yaml
  label: Regulatory AI Annex Iv API
  slug: regulatoryai-eu-annex-iv-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-annex-iv-api-openapi.yml
- filename: regulatoryai-eu-article-api-openapi.yml
  format: yaml
  label: Regulatory AI Article API
  slug: regulatoryai-eu-article-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-api-openapi.yml
- filename: regulatoryai-eu-article-search-api-openapi.yml
  format: yaml
  label: Regulatory AI Article Search API
  slug: regulatoryai-eu-article-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-article-search-api-openapi.yml
- filename: regulatoryai-eu-classify-api-openapi.yml
  format: yaml
  label: Regulatory AI Classify API
  slug: regulatoryai-eu-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-classify-api-openapi.yml
- filename: regulatoryai-eu-compliance-api-openapi.yml
  format: yaml
  label: Regulatory AI Compliance API
  slug: regulatoryai-eu-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-compliance-api-openapi.yml
- filename: regulatoryai-eu-estate-api-openapi.yml
  format: yaml
  label: Regulatory AI Estate API
  slug: regulatoryai-eu-estate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-estate-api-openapi.yml
- filename: regulatoryai-eu-health-api-openapi.yml
  format: yaml
  label: Regulatory AI Health API
  slug: regulatoryai-eu-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-health-api-openapi.yml
- filename: regulatoryai-eu-lead-api-openapi.yml
  format: yaml
  label: Regulatory AI Lead API
  slug: regulatoryai-eu-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-lead-api-openapi.yml
- filename: regulatoryai-eu-me-api-openapi.yml
  format: yaml
  label: Regulatory AI Me API
  slug: regulatoryai-eu-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-me-api-openapi.yml
- filename: regulatoryai-eu-recital-api-openapi.yml
  format: yaml
  label: Regulatory AI Recital API
  slug: regulatoryai-eu-recital-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-recital-api-openapi.yml
- filename: regulatoryai-eu-review-api-openapi.yml
  format: yaml
  label: Regulatory AI Review API
  slug: regulatoryai-eu-review-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-review-api-openapi.yml
- filename: regulatoryai-eu-verdict-card-api-openapi.yml
  format: yaml
  label: Regulatory AI Verdict Card API
  slug: regulatoryai-eu-verdict-card-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/regulatoryai-eu/openapi/regulatoryai-eu-verdict-card-api-openapi.yml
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
  domain: regulatoryai.eu
  mta_sts: false
  mx: 2
  null_mx: false
  spf: true
  spf_all: ?all
  tls_rpt: false
  txt_verifications: []
- bimi: true
  caa:
  - 0 issue "ssl.com"
  - 0 issuewild "certainly.com"
  - 0 issuewild "comodoca.com"
  - 0 issuewild "digicert.com; cansignhttpexchanges=yes"
  - 0 issuewild "letsencrypt.org"
  - 0 issuewild "pki.goog; cansignhttpexchanges=yes"
  dmarc: true
  dmarc_policy: reject
  dns_aid:
    checked: '2026-12-17'
    published: false
  dnssec: false
  dnssec_validated: false
  domain: railway.app
  mta_sts: false
  mx: 5
  null_mx: false
  spf: true
  spf_all: ~all
  tls_rpt: false
  txt_verifications:
  - apple
  - docusign
  - google
  - postman
hosts:
- cert_expires: Feb 19 18:52:31 2027 GMT
  host: www.regulatoryai.eu
  hsts: true
  hsts_max_age: 31536000
  https: true
  https_record:
    alpn:
    - h3
    - h2
    ech: true
    present: true
    priority: 1
    target: .
  tls_version: TLSv1.3
- cert_expires: Feb 24 03:01:42 2027 GMT
  host: euaiact-backend-production.up.railway.app
  hsts: false
  https: true
  https_record:
    present: false
  tls_version: TLSv1.3
hosts_probed: 2
kind: domain-security
layout: security
method: probed
name: Regulatory AI Domain Security
name_suffix: Domain Security
overview: 'Domain security posture for Regulatory AI, probed live across 2 host(s) and 2 registrable domain(s). 2 host(s) serve HTTPS (up to TLSv1.3); 1 advertise HSTS. Email/DNS controls: DNSSEC absent, SPF present, DMARC present (p=none).'
provider_name: Regulatory AI
provider_slug: regulatoryai-eu
slug: regulatoryai-eu-domain-security
source_filename: regulatoryai-eu-domain-security.yml
source_heading: Domain Security
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: probed\nsource: live DNS/TLS/HTTP probes of apis.yml + OpenAPI hosts\nhosts:\n- host: www.regulatoryai.eu\n  https_record:\n    present: true\n    priority: 1\n    target: .\n    alpn:\n    - h3\n    - h2\n    ech: true\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 19 18:52:31 2027 GMT\n  hsts: true\n  hsts_max_age: 31536000\n- host: euaiact-backend-production.up.railway.app\n  https_record:\n    present: false\n  https: true\n  tls_version: TLSv1.3\n  cert_expires: Feb 24 03:01:42 2027 GMT\n  hsts: false\ndomains:\n- domain: regulatoryai.eu\n  dnssec: false\n  dnssec_validated: false\n  caa: []\n  spf: true\n  spf_all: ?all\n  txt_verifications: []\n  mx: 2\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: false\n  dmarc: true\n  dmarc_policy: none\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n- domain: railway.app\n  dnssec: false\n  dnssec_validated: false\n  caa:\n  - 0 issue \"ssl.com\"\n  - 0\
  \ issuewild \"certainly.com\"\n  - 0 issuewild \"comodoca.com\"\n  - 0 issuewild \"digicert.com; cansignhttpexchanges=yes\"\n  - 0 issuewild \"letsencrypt.org\"\n  - 0 issuewild \"pki.goog; cansignhttpexchanges=yes\"\n  spf: true\n  spf_all: ~all\n  txt_verifications:\n  - apple\n  - docusign\n  - google\n  - postman\n  mx: 5\n  null_mx: false\n  mta_sts: false\n  tls_rpt: false\n  bimi: true\n  dmarc: true\n  dmarc_policy: reject\n  dns_aid:\n    checked: '2026-12-17'\n    published: false\n"
source_yaml_url: https://artifacts.apis.io/regulatoryai-eu/security/regulatoryai-eu-domain-security.yml
summary_line: TLSv1.3 · HSTS · DMARC
tags:
- Artificial Intelligence
- Regulations
- Europe
- Open Source
- Compliance
---
