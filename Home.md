As a data engineer I want to dig into the following CTEs (pulled from [VW_STAGE_DIM_ASSET](https://app.snowflake.com/mjbmfds/libertymutual_lmi_ent/#/data/databases/PROD_PORTFOLIO_INTEL/schemas/PUBLIC/view/VW_STAGE_DIM_ASSET)/[VW_STAGE_DIM_ASSET_MONTHLY](https://app.snowflake.com/mjbmfds/libertymutual_lmi_ent/#/data/databases/PROD_PORTFOLIO_INTEL/schemas/PUBLIC/view/VW_STAGE_DIM_ASSET_MONTHLY)) and determine the impact (record count changes, duplicates, any other changes to data, etc.) of removing the following filters:



AND (WSOE.LEAD_MANAGER <>'' OR WSOE.DEAL_SPONSOR <>'')    AND (WSOE.LEAD_MANAGER IS NOT NULL OR WSOE.DEAL_SPONSOR IS NOT NULL)
