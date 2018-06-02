# Wellcome

This is the **Work at Olist Challenge** implemented by **Daniel Pereira Poltronieri** wiki. It is the documentation and execution manual for the **Python** server and the database that accompanies it.

## About

This software uses the *Flask* API with the *RESTful* extension for the server, and the *Datetime* and [*Dateutil*](https://dateutil.readthedocs.io/en/stable/parser.html) for the chargeManager class.

## Database

A minnimal *SQL* database was created using the **SQLite** tool. It contains only one table with the necessary values and will not be detailed here.


## Development

The development ambient was a *Linux* virtual machine with the *Atom* text editor. The comunication uses the *POST* method to send and receive **JSON** data to the server. Detailed information about the classes is avalable in [server.py] and [chargeManager.py]

## Tests

## Deployment

## Funcionamento

O servidor foi testado localmente em uma máquina Linux, e utiliza para o método POST para a maior parte da comunicação, com compilação deles em [Curl](Curl/) e internamente, ele recebe, processa e devolve a requisição em um json, com detalhes da execução do caminho **/transactions** em [Transações](Transações/).