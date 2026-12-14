# Where the request goes

![Where the request goes](01-core.svg)

**Video 1 - What is an AI agent?**
**Lesson 3 of 29** · Core card - read this one
**Angle:** core

Read the diagram first, then the note under it.

## Front
Where does the chat request actually go?

## Back
To a named serving endpoint in your Databricks workspace, via an OpenAI-compatible client the SDK authenticates for you.

## Say it
The notebook talks to a Databricks serving endpoint in your workspace. No extra API key.

## In the notebook
Run the connect cell. Print the model name. Send one hello.
