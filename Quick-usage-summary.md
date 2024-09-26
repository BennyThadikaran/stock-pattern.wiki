## Quick Usage

Assuming you followed the install instructions and setup `user.json`

`py init.py` - Will scan for patterns on daily timeframe by default.

`py init.py --tf weekly` - Scan on weekly timeframe

`py init.py --tf monthly` - Scan on monthly timeframe

`py init.py --tf quarterly` - Scan on quarterly timeframe
### For intraday 

`py init.py --tf 60` - Scan hourly

`py init.py --tf 4h` - Scan 4 hour charts 

### Custom config

`py init.py -c custom.json -p all` - Scan all patterns and use custom.json as config file.