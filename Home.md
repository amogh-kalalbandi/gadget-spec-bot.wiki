Welcome to the gadget-spec-bot wiki!

### Project Context:

Whenever we think about buying a gadget. Be it anything, Mobile phone, Laptop, Desktop, Tablet or even blenders etc. We just have too many options to choose from. We are overwhelmed with the choices and sometimes end up choosing the best that we feel right. I am trying to improve that process by building a bot which helps you in researching its specifications and arriving at the best choice in the market.

### Problem Statement:
To give specifications of a specific gadget or to find the best gadget for the given specification by the user.

### The main use cases include:
The Gadget spec bot is a RAG application designed to assist users with their decision to buy a mobile phone according to their desire.

  1. Specifications Listing: Providing specifications of a given mobile phone
  2. Finding best phone as per a spec requirement: Providing phones which match the spec requirement of the user.

### Requirements:

The following are the basic requirements needed in order setup this project in your local:

1. [Docker](https://docs.docker.com/get-docker/)

2. `brew install make`. This will install make on macbooks. You can also install make using **choco** for windows, but I have not used it.
    Based on your linux flavour, you can use the corresponding package manager to install make.

3. You can setup this project without using make command. It is not mandatory to use make. It just helps in easier setup of the project

The Documentation is setup as follows:

- [Setup using docker](https://github.com/amogh-kalalbandi/gadget-spec-bot/wiki/Setup-using-docker): This page contains all the steps to setup the project in your local using docker compose

- [RAG Architecture](https://github.com/amogh-kalalbandi/gadget-spec-bot/wiki/RAG-Architecture): This page explains the flow of the project and the RAG Architecture.
