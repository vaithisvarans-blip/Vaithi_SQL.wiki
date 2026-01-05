Rename existing column

Rename MIN_MOIC to MIN_MOIC_BKP to preserve current data during the change.

Create new column with target data type

Add a new MIN_MOIC column with data type NUMBER(38,10) as per the requirement.

Backfill data safely

Populate the new column by converting values from MIN_MOIC_BKP using a safe numeric cast to avoid runtime errors.

Remove backup column

Drop MIN_MOIC_BKP after successful data migration to keep the schema clean.

Apply business definition

Add a descriptive comment to the new MIN_MOIC column for reporting and data governance clarity.