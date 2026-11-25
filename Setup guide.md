Pick the setup that suits what you want to try. You can start with the dashboard and add a tool when you reach an exercise that uses it.

| If you want to | What you need | Where to start |
| --- | --- | --- |
| Read the course and take the no-code routes | A browser and the course files | [Start the course](https://github.com/HoltropAF/Decoding_AI_course/wiki/Home) |
| Run a local model | Ollama, Python and the model named in the exercise | [Try Ollama](#try-ollama) |
| Try skills, MCP or agents | Claude Code and any tools listed in the exercise | [Try the Claude Code examples](#try-the-claude-code-examples) |
| Preview or export the slides | Marp | [View and export slides](https://github.com/HoltropAF/Decoding_AI_course/blob/development/course/README.md#viewing-and-exporting-slides) |

## Try Ollama

Follow the [Module 1 exercise](https://github.com/HoltropAF/Decoding_AI_course/blob/development/module_01_foundations_and_privacy/README.md#exercise-run-a-model-locally). It also has a no-code route if you want to chat with a local model through its app.

To check that Python can reach Ollama, start Ollama and run the following from the repository root.

```bash
python -m pip install requests
ollama pull llama3.1:8b
python module_01_foundations_and_privacy/exercises/test_ollama_local.py
```

If the script can't connect, check that Ollama is running and try again. If it can't find the model, run `ollama list` and check for `llama3.1:8b`.

## Try the Claude Code examples

Use the exercise in the module you're working on. Each one explains where its example files go and how to try them in a scratch project.

- [Module 3 · Skills & Standards](https://github.com/HoltropAF/Decoding_AI_course/blob/development/module_03_skills_and_standards/README.md) builds a reusable skill.
- [Module 4 · MCP & Data](https://github.com/HoltropAF/Decoding_AI_course/blob/development/module_04_mcp_and_data/README.md) uses a sample MCP configuration.
- [Module 5 · Agents & Subagents](https://github.com/HoltropAF/Decoding_AI_course/blob/development/module_05_agents_and_subagents/README.md) builds and reviews a subagent.

If you want to change the course itself, see [how the dashboard is built](https://github.com/HoltropAF/Decoding_AI_course/wiki/Developer-guide).
