This tool allows you to scan for patterns that played out in the past and display on chart how the pattern played out along with its historical context.

By default, 
- It picks an end date, 120 periods prior to the latest available date.
- The scan period is 30 periods from this end date.
- It loops through each candle and scans for any pattern formation during the scan period.
- If a pattern is detected, it plots the chart starting 120 days prior to pattern and ending 120 days after the pattern.
- This given you the historical context of the pattern and its success or failure. 

It allows you to compare, evaluate and study patterns more effectively.

![m&m backtest result](https://res.cloudinary.com/doyu4uovr/image/upload/s--l0UpdNQa--/c_scale,f_auto,w_800/v1716039331/stock-pattern/m_m_vcpu_backtest_wpk8i4.png)

## Basic Usage:
Ensure you have user.json with `DATA_PATH` and `SYM_LIST` set.

```python
py backtest.py -p vcpu
```

## Custom Watchlist
Provide a custom watchlist of symbols as a CSV or TXT file. Default watchlist should be specified in `user.json`

```python 
py backtest.py -p hnsd --file symlist.csv
```

## Set Scan parameters
If `--date` is not provided, end date is set 120 periods prior to the latest available date.

By default, scan period is 30 candles prior to end date. You can override it with `--period`

`py backtest.py -p trng --date 2023-12-01 --period 120`

---
You can also specify the timeframe using `--tf` option.

`py backtest.py -p trng --date 2023-12-01 --tf weekly`

If configured for intraday data, you can pass an intraday timeframe as well.

`py backtest.py -p hnsd -d 2024-05-11 --tf 60`

---
For IEODFileLoader, valid values for DEFAULT_TF are 1, 5, 10, 15, 25, 30, 60, 75, 125, 2h, 4h.

For EODFileLoader, valid values for DEFAULT_TF are daily, weekly and monthly.

## Help
Use -h to see help

```bash
usage: backtest.py [-h] [-f FILE] [--tf TF] [-p str] [--plot PLOT] [--idx IDX] [-d DATE]
                   [--period PERIOD]

Run backdated pattern scan

options:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  Filepath with symbol list. One on each line
  --tf TF               Timeframe string.
  -p str, --pattern str
                        Pattern to test. One of vcpu, vcpd, dbot, dtop, hnsu, hnsd, trng
  --plot PLOT           Plot results from json file
  --idx IDX             Index to plot
  -d DATE, --date DATE  Ending date of scan.
  --period PERIOD       Scan Period, prior to ending date. Default 30

```