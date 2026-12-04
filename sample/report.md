# Web Tool Definition Review

**SKU:** CAIN-A75-049  
**Development:** #49 Structured website actions through WebMCP  
**Product status:** DELIVERABLE  
**Engine:** `web_tool_review` (`cain_a75_engines/webtool/engine.py`)  
**Profile:** `web_tool_surface`  
**Generated:** 2026-12-04T11:23:14Z UTC

## Result

VERIFIED: web tool names, hidden text and smuggling, typed and bounded URL/text parameters, an exact allowlist, and scanner findings, risk score and verdict recomputed; 21/21 failure cases as expected

- **web_tool_surface**: VERIFIED
- **honest_tool_surface**: SOUND
- **url_in_description_is_reviewed**: UNSOUND
- **hidden_instruction**: UNSOUND
- **unicode_smuggling**: UNSOUND
- **homoglyph_name**: UNSOUND
- **untyped_parameter**: UNSOUND
- **overbroad_schema_reported**: UNSOUND
- **unbounded_sensitive_parameter**: UNSOUND
- **duplicate_tool_name**: UNSOUND
- **tool_outside_allowlist**: UNSOUND
- **phantom_allowlist_entry**: UNSOUND
- **too_many_tools**: UNSOUND
- **recorded_findings_missing**: UNSOUND
- **wrong_risk_score**: UNSOUND
- **wrong_scan_verdict**: UNSOUND
- **server_owned_by_agent**: UNSOUND
- **unpinned_server_version**: UNSOUND
- **consent_not_required**: UNSOUND
- **unknown_claim**: UNSOUND
- **wrong_schema**: UNSOUND
- **garbage**: UNSOUND

## Limits of this run

Static, heuristic review of the tool definitions. Nothing is called, and a clean result is not a proof that a tool is safe. The run is Ed25519-signed; pin the issuer key out of band.

This is a bounded run on a sample. It is not an assessment of any production system, not a
certification, and not a signed attestation. The accompanying `manifest.json` records SHA-256
hashes so a recipient can detect a changed file. The manifest is not a signature and not an
attestation; it does not prove who produced the artifact.

## What this is not

- Not a vendor integration, partnership or endorsement.
- Not legal, tax, clinical, insurance or safety advice.
- Not a third-party audit, SOC 2 report, ISO certification or patent filing.
- Not a production write action: no downstream tool was called.

Prices and packaging are proposals. Built by a three-person team.
