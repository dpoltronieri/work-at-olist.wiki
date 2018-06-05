Implementado em dois paths, com o fluxograma:

![](server.py.png)

## CallCentral
The class instantiates a chargeManager object with the details on the server, currently there are no paths to change these during runtime.

```Python
class CallCentral(Resource):
    standingCharge = 0.36
    minuteCharge = 0.09
    reducedTariffStart = 22
    reducedTariffEnd = 6
    chargeManagerObject = ChargeManager(standingCharge, minuteCharge, reducedTariffStart, reducedTariffEnd)
```

The data is stored in the database in the epoch timestamp method for faster database access. And the formatTime method is called for greater compatibility.

```Python
    _timestamp = ChargeManager.formatTime(_timestamp).timestamp()
```

## BillCentral

This class get the calls from the database and instantiates a bill from \_periodStart to \_periodEnd, it first gets the data from a database querry, and then repacks this way:

```python
# Jsonify the result from the query
calls_json = {}  # Temporary dictionary (each call)
bill_json = {}  # final dictionary (the entire bill)
for call in _query.fetchall():
    calls_json["Destination"] = call[1]
    # TODO check this again
    calls_json["Start"] = datetime.datetime.fromtimestamp(call[2]).isoformat()
    calls_json["End"] = datetime.datetime.fromtimestamp(call[3]).isoformat()
    calls_json["Value"] = call[4]
    bill_json[str(call[0])] = calls_json
    calls_json = {}  # clears the temp dict

return bill_json
```
