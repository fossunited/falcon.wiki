Welcome to the livecode wiki!

## Vision

The goal of livecode project is make it easier to run any program directly from the browser. 

## Possible use cases

**Wrtiting tutorials**
Use livecode to execute the code snippets in the tutorial.

**Create exercises**
Use livecode to execute user's code and run test cases against it.

**create interactive applications in the browser**
Use livecode to start an application and use a bidirectional channel to communite to the browser to propagate user events like mouse movements and key presses.

## Two Modes

As one can see from the use cases, there are two different modes of use. Interactive and non-interactive. 

In the non-interactive mode, the code is executed and the exit status and the output is returned back as a response. All this happens in one single request.

In the interactive mode, code execution starts a session on the server and a channel is provided to read the stream outputs from that session.

The most common use case is the non-interactive one.

## Engines

The livecide will be implemented to work on multiple backends. The planned engines are:

* docker
* heroku
* AWS Lambda
* Cloudflare Workers

## Protocol

TODO