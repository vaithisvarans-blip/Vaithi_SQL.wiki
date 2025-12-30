While reviewing the Production schema, I noticed the existing column contains numeric values. However, as per the JIRA story, my understanding is that all newly added _NEW columns should be created as VARCHAR(16777216).

Could you please confirm whether we should follow the JIRA specification strictly (use VARCHAR(16777216)) or align the _NEW column data types with the current Production schema?
