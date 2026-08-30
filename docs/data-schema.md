# Data Schema — Draft v1.0

Suggested entities:

## Public asset
asset_id, asset_name, asset_type, municipality, province, country, river_or_waterway, approximate_location, record_status, first_documented_year, last_documented_year

## Lifecycle record/event
record_id, asset_id, year, record_type, title, project_id, contract_id, description, chainage_start, chainage_end, river_bank, approved_budget, contract_amount, contractor, implementing_office, start_date, completion_date, official_status, evidence_level, verification_status

## Source
source_id, source_organization, document_title, source_type, original_url, archived_url, retrieval_date, source_hash, evidence_level

## Relationship
relationship_id, record_a, record_b, relationship_type, status, reasoning, evidence_ids, confidence_note

## Outcome/later event
event_id, asset_id, event_type, event_date, description, hazard_data, damage_record, repair_request, repair_completion, outcome_status, evidence_ids

## Version history
version_id, entity_id, changed_at, change_summary, previous_value, new_value, source_or_reason
