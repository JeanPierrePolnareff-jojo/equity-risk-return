# TCS and Infosys: Risk and Return

An academic study comparing daily stock returns for Tata Consultancy Services and Infosys with Nifty BeES as a market proxy. The Excel workbook calculates daily returns, volatility, correlations, beta, regression and risk-adjusted measures.

## Approach

The analysis uses 97 price observations from 4 May to 18 September 2026, producing 96 daily returns. Dates were aligned across the three series. The workbook contains the price inputs, formulas, regression outputs, charts and a comparative summary.

Using the submitted prices, TCS declined 13.57%, Infosys declined 10.12% and the Nifty BeES proxy declined 2.43% across the sample. The estimated market betas are 0.89 and 0.97 respectively, but the regressions explain only about 7–8% of the variation in daily returns. These figures describe this sample; they are not forecasts or investment advice.

## Limitations

The sample covers about four and a half months. Annualised figures extrapolate short-period daily returns. The ETF is an imperfect market proxy, and the workbook notes thin trading and several flat Infosys quotes in the source feed. Share prices and interpretations should be cross-checked against official exchange records. Past returns do not establish future performance.

## Workbook and sources

Open `TCS_Infosys_Risk_Return.xlsx` in Excel to inspect the Inputs, Prices, Returns, Statistics, Regression, Charts and Summary sheets. The workbook identifies Alpha Vantage `TIME_SERIES_DAILY` as the source of the BSE price inputs and an RBI 91-day Treasury bill auction yield, as reported in a fixed-income tracker, for the risk-free input. The source is credited; values and redistribution permissions are the uploader's responsibility. [Alpha Vantage](https://www.alphavantage.co/) | [RBI](https://www.rbi.org.in/)
