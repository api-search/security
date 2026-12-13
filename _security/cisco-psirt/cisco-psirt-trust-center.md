---
api_specs:
- filename: cisco-psirt-current-endpoints-api-openapi.yml
  format: yaml
  label: Cisco PSIRT openVuln API Current Endpoints API
  slug: cisco-psirt-current-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-psirt/openapi/cisco-psirt-current-endpoints-api-openapi.yml
- filename: cisco-psirt-obsolete-endpoints-api-openapi.yml
  format: yaml
  label: Cisco PSIRT openVuln API Obsolete Endpoints API
  slug: cisco-psirt-obsolete-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-psirt/openapi/cisco-psirt-obsolete-endpoints-api-openapi.yml
- filename: cisco-psirt-sunset-endpoints-api-openapi.yml
  format: yaml
  label: Cisco PSIRT openVuln API Sunset Endpoints API
  slug: cisco-psirt-sunset-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cisco-psirt/openapi/cisco-psirt-sunset-endpoints-api-openapi.yml
certification_count: 5
certifications:
- SOC 2
- ISO 27001
- FedRAMP
- BSI C5
- GDPR
description: 'Cisco operates a two-part trust surface: the Trust Center (narrative — trust principles, transparency, responsible-AI framework, vulnerability-disclosure posture) and the Trust Portal (self-service document access — audit reports, penetration tests, security questionnaires, privacy data sheets). Named certifications live on the Portal, not on the Center landing page.'
kind: trust-center
layout: security
name: Cisco PSIRT openVuln API Trust Center
name_suffix: Trust Center
overview: Cisco PSIRT openVuln API maintains a public trust center documenting SOC 2, ISO 27001, FedRAMP, BSI C5, and GDPR compliance.
provider_name: Cisco PSIRT openVuln API
provider_slug: cisco-psirt
slug: cisco-psirt-trust-center
source_filename: cisco-psirt-trust-center.yml
source_heading: Trust Center
source_url: ''
source_yaml: "generated: '2026-08-19'\nmethod: searched\nprobe: true\nurl: https://trust.cisco.com/\nresolved_url: https://www.cisco.com/c/en/us/about/trust-center.html\ndescription: 'Cisco operates a two-part trust surface: the Trust Center (narrative — trust principles, transparency,\n  responsible-AI framework, vulnerability-disclosure posture) and the Trust Portal (self-service document access\n  — audit reports, penetration tests, security questionnaires, privacy data sheets). Named certifications live on\n  the Portal, not on the Center landing page.'\ntrust_portal: https://trustportal.cisco.com/c/r/ctp/home.html\ncertifications:\n- SOC 2\n- ISO 27001\n- FedRAMP\n- BSI C5\n- GDPR\ncertification_note: These are the frameworks the Trust Portal names verbatim in its own document categories — \"Audit\n  Reports (SOC, FedRAMP, ISO, C5)\" and Trust Packages containing \"SOC2/ISO 27001 Certification\" and \"Privacy Data\n  Sheet/Maps (GDPR)\". They are CORPORATE and PER-PRODUCT attestations\
  \ obtained through the Portal per Trust Package\n  (AppDynamics, CX Cloud, Webex Meetings, Umbrella, …). The PSIRT openVuln API is NOT itself listed as a Trust Package,\n  so none of these certifications should be read as an attestation scoped to this API.\ndocument_categories:\n- Audit Reports (SOC, FedRAMP, ISO, C5)\n- Pen Tests and Security Assessments\n- Security Questionnaires\n- Offer Disclosures\n- Business Continuity / Disaster Recovery\n- SIG/CAIQ Risk Questionnaire\nrelated:\n  cloud_controls_framework: https://www.cisco.com/c/en/us/about/trust-center/compliance/ccf.html\n  csa_star_registry: https://cloudsecurityalliance.org/star/registry/cisco-systems\nevidence:\n- source: https://trust.cisco.com/\n  http_status: 200\n  redirects_to: https://www.cisco.com/c/en/us/about/trust-center.html\n  keywords:\n  - trust center\n  - trust portal\n  - transparency\n  - certifications\n  - privacy\n  - compliance\n  fetched: '2026-08-19'\n- source: https://trustportal.cisco.com/c/r/ctp/home.html\n\
  \  http_status: 200\n  keywords:\n  - soc2\n  - iso 27001\n  - fedramp\n  - gdpr\n  - c5\n  - compliance\n  fetched: '2026-08-19'\nnote: The automated probe returned trust=none because it only reaches the hosts named in apis.yml. This file is\n  the SEARCHED upgrade against Cisco's real trust hosts.\nsource: https://trust.cisco.com/\n"
source_yaml_url: https://artifacts.apis.io/cisco-psirt/security/cisco-psirt-trust-center.yml
summary_line: SOC 2, ISO 27001, FedRAMP, BSI C5, GDPR
tags:
- Security
- Vulnerability Management
- Threat Intelligence
- Disclosure
- Compliance
- Networking
trust_url: https://trust.cisco.com/
---
