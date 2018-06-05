Implementado em duas classes, com o fluxograma:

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
