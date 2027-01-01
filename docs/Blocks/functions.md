---
sidebar_position: 11
title: Functions
---

# Functions

A function is a named group of blocks you can run from anywhere. Build a piece of logic once, then call it from every command that needs it.

![The Functions category](media/categories/functions.png)

## The blocks

### to do something

![A function with no return value](media/blocks/procedures_defnoreturn.png)

Defines a function that does something but does not hand a value back. Rename it by clicking the name, and put the blocks it should run inside.

Once you have defined it, a matching **call** block appears in the Functions category. Drag that wherever you want the function to run.

### to do something ... return

![A function that returns a value](media/blocks/procedures_defreturn.png)

The same, but it produces a value. The call block for this one is a value block, so it plugs into a hole rather than stacking.

### if ... return

![Early return](media/blocks/procedures_ifreturn.png)

Leaves the function early when a condition is true. Useful for guard checks at the top of a function: if the member is missing, return, and never run the rest.

## Inputs

Click the gear on a function definition to add **inputs**. Each input becomes a hole on the call block and a [local variable](variables.md#local-variables) inside the function. Read it with the `local` block. It only exists in that function, so other functions can use the same input names.

A `logModerationAction` function might take `action`, `target` and `reason` as inputs, so every command that moderates can call it with its own values and get an identically formatted log entry.

## Asynchronous functions

![An asynchronous function](media/blocks/procedures_async.png)

Some blocks have to wait for Discord, such as sending a message or fetching a member. Those blocks only work inside an **asynchronous** function.

Click the gear on a function definition and check **asynchronous**. The block then reads **to do something asynchronously**.

![The asynchronous option in the gear menu](media/blocks/procedures_async_gear.png)

Every call to an asynchronous function waits for the function to finish before the next block runs. A call that returns a value gives you the finished value, not a promise.

Call an asynchronous function from an event, a command, or another asynchronous function. If you call it from an ordinary function, check **asynchronous** on that function too.

## When to make a function

Make a function when you find yourself building the same stack of blocks a second time. Common candidates:

- Sending a formatted error reply
- Writing a mod log entry
- Reading a member's profile out of the database and returning it as an object
- Checking whether a member is staff

## Notes

- Functions belong to the workspace they are defined in. To use the same function in another workspace, define it there too, or keep everything that needs it in one workspace.
- A function cannot be defined inside another block. Definitions sit on their own on the canvas.
- Right-click a call block and choose **Highlight Function Definition** to jump to where it is defined.
