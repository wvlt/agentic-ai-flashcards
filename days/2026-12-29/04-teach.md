# Keep going until the model is done

![Keep going until the model is done](04-teach.svg)

**Video 8 - The agent loop**
**Lesson 18 of 29** · Optional drill 4 of 18 on the same lesson
**Angle:** teach a teammate

Read the diagram first, then the note under it.

## Front
You have 45 seconds with a teammate who missed Video 8. What do you say?

## Back
An agent is the tool round inside a loop: call the model, run tools, call again, until there are no tool calls.

Then one concrete hook: The course loop is about 40 lines: messages, for step in range(max_steps), create, maybe tools, repeat.
