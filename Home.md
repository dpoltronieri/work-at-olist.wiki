# Welcome

This is the **Work at Olist Challenge** wiki implemented by **Daniel Pereira Poltronieri**. It is the documentation and execution manual for the **Python** server and the database that accompanies it.

## About

This software uses the *Flask* API with the *RESTful* extension for the server, and the *Datetime* and [*Dateutil*](https://dateutil.readthedocs.io/en/stable/parser.html) for the chargeManager class.

## Database

A minnimal *SQL* database was created using the **SQLite** tool. It contains only one table with the necessary values and will not be detailed here.


## Development

The development ambient was a *Linux* virtual machine with the *Atom* text editor. The comunication uses the *POST* method to send and receive **JSON** data to the server. Detailed information about the classes is avalable in [server.py](server.py) and [chargeManager.py](chargeManager.py)

## Tests

Unittest was used on the chargeManager class and is detailed on [test_chargeManager](test_chargeManager). The server was tested manually.

## Deployment

The application is deployed freely on [**PythonAnywhere**](https://www.pythonanywhere.com) in the address [*dpoltronieri.pythonanywhere.com*](https://dpoltronieri.pythonanywhere.com).

## Usage

The server has the paths */record* and */bill*, both accept the POST method. To add a call, two requests must be sent, one to start, and one to end the call, both of the **Content-Type: application/json**.

### Call start fields:

```json
{"type":"start",
 "call_id":"70",
 "timestamp":"2016-02-29T12:00:00Z",
 "source":"99988526423",
 "destination":"9993468278"}
```
Timestamp can be an ISO string or an epoch timestamp, all other are strings.

### Call end fields:

```json
{"type":"end",
  "call_id":"70",
  "timestamp":"2016-02-29T14:00:00Z"}
```

Timestamp can be an ISO string or an epoch timestamp, all other are strings.

### Last period bill fields:

```json
{"type":"last",
  "subscriber":"99988526423"}
```
### Selected period bill fields:

```json
{"type":"period",
  "subscriber":"99988526423",
  "periodStartMonth":1,
  "periodStartYear":2016,
  "periodEndMonth":3,
  "periodEndYear":2018}
```

All period limiters must be integers.

### Preparing the server

* The challenge calls were recorded with the requests:

```bash
curl -d '{"type":"start","call_id":"70", "timestamp":"2016-02-29T12:00:00Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"70", "timestamp":"2016-02-29T14:00:00Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"71", "timestamp":"2017-12-12T15:07:13Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"71", "timestamp":"2017-12-12T15:14:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"72", "timestamp":"2017-12-12T22:47:56Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"72", "timestamp":"2017-12-12T22:50:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"73", "timestamp":"2017-12-12T21:57:13Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"73", "timestamp":"2017-12-12T22:10:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"74", "timestamp":"2017-12-12T04:57:13Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"74", "timestamp":"2017-12-12T06:10:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"75", "timestamp":"2017-12-12T21:57:13Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"75", "timestamp":"2017-12-13T22:10:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"76", "timestamp":"2017-12-12T15:07:58Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"76", "timestamp":"2017-12-12T15:12:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"start","call_id":"77", "timestamp":"2018-02-28T21:57:13Z","source":"99988526423","destination":"9993468278"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
curl -d '{"type":"end","call_id":"77", "timestamp":"2018-03-01T22:10:56Z"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/record
```

* And can be read with the requests:

```bash
curl -d '{"type":"period","subscriber":"99988526423","periodStartMonth":1,"periodStartYear":2016,"periodEndMonth":3,"periodEndYear":2018}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/bill
curl -d '{"type":"last","subscriber":"99988526423"}' -H "Content-Type: application/json" -X POST http://dpoltronieri.pythonanywhere.com/bill
```
