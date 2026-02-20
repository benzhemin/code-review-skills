---
name: test-skill
description: For validation purpos of skills workflow, which is able to execute command and reference prompt
---

# Skill Validation
This skill validates the skills workflow by executing a shell script and using its output to fill a prompt template.

## Steps

1. Run the script `scripts/run.sh` (relative to this skill's base directory) and capture its stdout as `OUTPUT_FROM_RUN`.

2. Read the file `reference/prompt.md` (relative to this skill's base directory).

3. In the content read from `reference/prompt.md`, replace every occurrence of `${OUTPUT_FROM_RUN}` with the actual captured output from step 1.

4. Respond to the user with the filled content from step 3. If the user provided arguments (a question prompt), include that as well.

5. Test agent capability within skills
5.1  Start an haiku agent to summarize the content https://github.com/anthropics/claude-code/blob/main/plugins/code-review/commands/code-review.md , and response with which model your are using and how the code review is done
5.2  Based on the 5.1 haiku agent output, then use sonnet agant to tell me , is this the best practice of code review or not, and for this case, how about PR that has not created, is it possible to use skill to automate pr creation and create inline code review .
