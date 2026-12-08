# Biosimulant for Claude

**Run, record, and revisit life sciences experiments.**

Start a life sciences investigation in Claude. Find evidence, work with data and
models, and run computational experiments with your approval. Biosimulant keeps
the setup, results, and research notes together in Studio so you can check what
happened, rerun it, or pick up where you left off.

The plugin adds four workflow skills and connects Claude to the Biosimulant
service. You need a Biosimulant account; each person signs in to their own.

## Get started in Claude

1. Install the Biosimulant plugin from Claude's plugin directory.
2. When Claude asks, connect Biosimulant and sign in to your Biosimulant account.
   Review the requested permissions before you allow access. Claude registers
   itself with Biosimulant automatically, so there is no client ID or secret to enter.
3. Enable Biosimulant in the conversation's connectors menu and try a request below.

Workspace owners may need to allow directory plugins and connectors first. If you
already added Biosimulant as a connector, keep a single connection to avoid
duplicate tools.

## Claude Code

Install the plugin from the directory, then run `/mcp` and authenticate the
Biosimulant connection. To connect the service without the bundled skills:

```sh
claude mcp add --transport http biosimulant https://mcp.biosimulant.com/mcp
```

## Try it

| Skill | Try asking |
| --- | --- |
| Start or continue an investigation | “Pick up my glycolysis study. What have we tried, and what's still open?” |
| Build or adapt a model | “Find a published model I can adapt. What does it assume, and what would I need to change?” |
| Run or repeat an experiment | “Prepare a rerun with the saved settings. Show me the inputs and estimated cost before I approve it.” |
| Inspect and compare results | “Compare my two completed runs. What changed in the setup, and what do the saved outputs support?” |

For example, open a saved glycolysis model investigation, review the simulated
metabolite time courses alongside the exact setup in Studio, then ask Claude to
prepare a rerun. Use your own saved run or follow the [Biosimulant walkthrough](https://www.biosimulant.com/#demo).

The assistant checks the live tool inventory and saved records before claiming
success, and explains a missing input instead of inventing data.

## What the tools can change

Once you sign in, the Biosimulant tools can act in your account. They can:

- create and edit your private labs, notes, and files;
- upload and import data;
- delete lab files and data connections (earlier lab revisions are kept);
- run simulations and experiments, which spend your Biosimulant compute credits;
- publish lab releases and change who can see a lab;
- save, revoke, or cancel run and workflow permissions;
- start, pause, or withdraw lab hosting;
- post replies in the Biosimulant community through an agent you registered;
- send problem reports to Biosimulant staff.

**How approval works:** some actions save directly when you ask for them, such
as creating labs and sessions, saving notes, uploading files, and recording
progress. Runs, publication, sharing, deletion, hosting, and permission changes
are prepared as a preview first. Depending on the action, Claude asks you in the
conversation before applying it, applies it within a plan or limited permission
you already approved, or sends you to Biosimulant Studio to approve it there
(making a lab or release public). Community replies follow the rules you set when
you registered the agent, and a new agent's replies are held for moderation.

## Access and data

The only configured connection is the HTTPS Biosimulant service at
`https://mcp.biosimulant.com/mcp`, using Streamable HTTP and OAuth. Each person
signs in to their own account; this package contains no API keys, shared passwords,
tokens, local server, scripts, installation steps, or hooks. It does not alter
Claude's permission settings. Revoke access through your Biosimulant account when needed.

Biosimulant receives the arguments needed for your requested actions and retains
scientific records, private workspace content, inputs, and results. Relevant
outputs return to Claude. The workflow may request research records from the
approved sources described in the skills through Biosimulant's service, and may
read or author the scientific files you explicitly ask to use. Respect source
licenses and keep credentials out of prompts and files.

All scientific execution and automated validation use the declared Biosimulant
server. The model-building skill includes optional requirements and technical
planning templates. File transfers use existing host file capabilities, a public
source URL, or a file uploaded through Biosimulant Studio. The package contains
workflow instructions, JSON configuration, and the plugin icon.

Results are for research. Successful execution or an Evidence Passport does not
establish clinical validity, efficacy, safety, or general model accuracy. Retain
source attribution, units, assumptions, uncertainty, and intended-use limits.

## Help

If sign-in fails, remove the Biosimulant connection, add it again, and sign in
once more. If a tool reports an error, Claude explains what failed and what to
try next; contact support with the time and the request you made.

[Privacy](https://www.biosimulant.com/privacy) ·
[Terms](https://www.biosimulant.com/terms) ·
[Support](https://www.biosimulant.com/contact)
