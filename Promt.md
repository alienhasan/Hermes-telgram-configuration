## Prompt For Adding the real-time tool execution progress and and delete it after Completing the task

I want the agent to display real-time tool execution progress in Telegram while a task is running, similar to the following:

🐍 Running code from hermes_tools import web_search...
🐍 Running code import subprocess, re, json...
💻 Terminal commands being executed.
🌐 Browser automation activities.
🐍 Python scripts and other tool executions.

However, once the task is completed, I want Hermes to automatically delete all these tool progress messages from Telegram.

The goal is:

- During task execution: Display all tool activities and progress messages in real time.
- After task completion: Automatically delete all tool progress messages from Telegram.
- Final response: Keep the final answer intact and visible. Do not delete the final response or any important assistant messages.

Make sure this works automatically for every task without requiring manual cleanup.


## Prompt For Adding only the real-time tool execution progress in Telegram

Hermes, your Telegram channel is not working properly.

When I assign you a task through Discord, I can see your activities and tool executions in real time. For example, I can see updates like these:

🐍 Running code from hermes_tools import web_search...
🐍 Running code import subprocess, re, json...
💻 Terminal commands being executed.
🌐 Browser automation activities.
🐍 Python scripts and other tool executions.

This allows me to monitor what you are doing while you work. I can see which tools you are using, what commands you are executing, and how your task is progressing.

However, when I assign you a task through Telegram, these activity updates are not displayed in the Telegram channel.

My requirement:

I want the Telegram channel to provide the same real-time activity visibility as Discord.

Whenever I assign you a task through Telegram, I should be able to see:

- Python code execution.
- Terminal commands and their execution.
- Browser automation activities.
- Tool calls and their execution.
- Other relevant task progress updates.

Your task: Investigate why these real-time activity updates are visible in Discord but not in Telegram. Identify the underlying issue in the Telegram integration or message-streaming configuration and implement a proper fix.

The goal is to make Telegram provide the same level of real-time execution visibility as Discord, rather than showing only the final response.
