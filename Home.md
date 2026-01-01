COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COUNT_AS_NEW_DEAL
IS 'Flag indicating whether a transaction should be treated as a new origination for pipeline, KPI, and reporting purposes, as opposed to an amendment, add-on, refinancing, or restructuring.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.SOURCE_COMPANY
IS 'The firm or counterparty from which the investment opportunity originated (e.g., PE sponsor, direct borrower, broker).';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_ATTACHMENT_LEVERAGE
IS 'The leverage multiple (Debt ÷ EBITDA) calculated at the point in the capital structure where the investor''s tranche attaches and begins to absorb losses.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.MIN_WAL
IS 'The minimum acceptable weighted average life of the investment, representing the shortest allowable average time to principal repayment based on expected cash flows.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.MIN_IRR
IS 'The minimum required internal rate of return used as a hurdle or screening threshold for investment approval.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_EBITDA
IS 'The company''s EBITDA used for underwriting and analysis, typically adjusted or normalized for non-recurring items.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.ETL
IS 'Expected Tail Loss (ETL) is a downside risk metric that measures the average loss severity in extreme adverse scenarios, beyond a defined confidence threshold.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COLLATERAL_TYPE
IS 'The category of assets securing the investment, such as enterprise value, real estate, equipment, receivables, or other collateral.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_TOTAL_LEVERAGE
IS 'The total leverage of the company calculated as total debt divided by EBITDA across the full capital structure.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_TOTAL_LTV
IS 'The loan-to-value ratio calculated as total debt divided by enterprise value or collateral value at the company or asset level.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.CAP_CHARGE
IS 'The amount of economic or regulatory capital allocated to support the investment based on internal risk or capital models.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.MIN_MOIC
IS 'The minimum multiple of invested capital required to meet return objectives over the life of the investment.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_EV_MULTIPLE
IS 'The valuation multiple calculated as enterprise value divided by EBITDA, used for underwriting, risk assessment, and downside analysis.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.WEIGHTED_AVERAGE_LIFE
IS 'The average time to receive principal repayments, weighted by the amount of principal repaid over the life of the investment.';

COMMENT ON COLUMN DEV_STAGING.PUBLIC.DEALCLOUD_DAILY_DEALS.COMPANY_ATTACHMENT_LTV
IS 'The loan-to-value ratio at the attachment point of the investor''s tranche, reflecting the percentage of enterprise or collateral value that is senior to the investment before losses impact it.';