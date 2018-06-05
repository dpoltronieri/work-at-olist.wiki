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
