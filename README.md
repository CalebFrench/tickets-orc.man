# orc.man mailbox

The ticket queue of [orc.man](https://github.com/CalebFrench/orc.man), kept out of the code
repository so the code can be cloned without it and this history can be carried without the build.

    blocked/    drafts and parked work — what a person wrote, and what a judge left for a person
    active/     claimed by an agent and running
    complete/   finished, with the review and commit notes appended

Everything here is markdown: a ticket is one file, and its lifecycle is one file moving between
three directories. The `.<run-id>.wip` and `.frozen` suffixes are orc.ai's own state markers.

Nothing runs here. [orc.ai](https://github.com/CalebFrench/orc.ai) watches these directories and
runs the agents; this repository exists so the record outlives the machine it was written on.

Migrated from `orc.man/tickets` on 2026-12-26. That directory was never tracked by git, so this
starts as a snapshot rather than a carried history — every file is as its last run left it.
