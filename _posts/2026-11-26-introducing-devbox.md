---
title: "DevBox: One Review Queue for Every Repo You Maintain"
description: Maintaining pull requests across many repositories means constant context switching, and GitHub notifications make it worse. DevBox pulls every repo and every account into one local, ranked queue that tells you what is waiting on you, why, and what to do next.
date: 2026-11-26
---

Maintaining one repository is a job. Maintaining five is a context-switching
problem. Each repo has its own open PRs, its own CI quirks, its own
contributors, and its own idea of what "ready to merge" means. Some live under
a personal account, some under a work org behind SSO. And every time you move
from one to the next, you pay the same tax: reload the state of that repo into
your head before you can decide whether anything there needs you.

GitHub's answer to this is the notifications inbox, and it makes the switching
worse, not better. Notifications answer the question *did something happen?*
A comment landed in one repo, a check finished in another, a bot rebased a PR
in a third. Each event gets the same unread dot, in the order it happened,
interleaved across every repo you watch. So you click through, and for each
one you rebuild context: open the PR, scroll the timeline, find your last
review, check whether the author pushed since, check whether the push changed
anything or was just a rebase, check whether CI is green. Then you jump to a
different repo and start over.

Most of those clicks end in "nothing for me here." The PRs that actually need
you are the quiet ones that never generate an event --- the first-time
contributor whose fork workflows have been waiting for approval for nine days,
the approved PR that cannot merge because one commit is unsigned, the change
request the author never came back to.

[DevBox](https://github.com/thingzio/devbox) replaces that loop with a single
question answered once, across everything you maintain: **what is waiting on
me, and why?** It watches all your repositories, under all your accounts,
works out the state of every open PR, and serves one live, ranked queue in
your browser.

**DevBox runs on your machine, only reads from GitHub, and never comments,
approves, or merges. It tells you what to do. You decide whether to do it.**

## One queue instead of N inboxes

![The DevBox queue: action tiles across the top, pull requests from several repositories and two accounts grouped by what each one needs from you](/img/blog/devbox-queue.png)

That is five repositories across two GitHub accounts --- a personal one and a
work one --- in one view. The tiles across the top count each kind of work
you owe and filter to it. The sidebar lists what is ready to merge, what is
not waiting on you at all, and every repository you watch with its count of
open action items. Each PR row carries the repo, the author, how long it has
been waiting, and the account that sees it.

The switch you stop making is the one between repos. You do not go to
`kestrel`, then `ingest-api`, then `tidy-yaml` and rebuild each one's state.
You work down one list in priority order, and the repo is just a label on the
row. When you do want to focus, the account and repository filters narrow the
queue in one click.

Accounts are first-class. Add as many as you have: personal, work, an org
behind SAML SSO. The fastest way is **Sign in with GitHub**, which uses the
device flow with the DevBox GitHub App. That app's permissions are read-only,
so GitHub itself --- not a promise in a README --- prevents DevBox from writing
anything. A classic token with `repo` and `read:org` works too; DevBox uses
`read:org` to see review requests sent to your teams, not just to you. The
queue updates itself in the background, so it is already current when you
open it.

## Sorted by whose turn it is

Every open PR lands in exactly one bucket. The action buckets --- the ones
that mean you owe something --- come first, in this order:

| Bucket | What it means |
|--------|---------------|
| Waiting test approval | A fork PR whose workflows are waiting for a maintainer to approve them |
| Waiting on me | Your review was requested (directly or via your team), or the author replied in your threads |
| Needs re-review | The diff changed since your last review |
| Approved, blocked | Approved, but GitHub would refuse the merge --- and DevBox says why |
| Needs initial review | Nobody has heard from you on this one yet |
| Stale changes requested | You asked for changes and the author went quiet |
| Bot PRs | Dependabot, Renovate, and friends, kept in their own lane |

Below those sit the buckets where the ball is somewhere else: ready to merge,
waiting on author, your own PRs, and drafts. They are visible, but they do not
compete for your attention with the work that is actually yours.

The buckets are about *state*, not *activity*. A comment from a drive-by user
does not move a PR. An author pushing a fix after your change request does.
That is the difference between a notification stream and a queue: the
notification stream tells you something changed somewhere, the queue tells you
it is your turn here.

## Every PR explains itself

A queue that just says "do this" is a queue you will stop trusting the first
time it is wrong. So every PR in DevBox carries its reasoning, and the
reasoning is what saves you from rebuilding context. Select a title and you get
the evidence behind the bucket and every transition that put it there:

![The DevBox explain view for one pull request: the bucket and reason at the top, the collected evidence on the left, and the history of bucket transitions on the right](/img/blog/devbox-explain.png)

The reasons are written to be read at a glance, right on the queue row:

- `diff changed since your review (changes requested at 3f9a1c2)`
- `` fork PR; no `ci` check on 8be04d1; changes CI files ``
- `` approved; required check `test` is failure ``
- `changes requested; no author activity in 12 days since your feedback`

Each comes with a suggested action --- `re-review`, `ask the author to rebase`,
`nudge the author, or close` --- so the row tells you both why the PR is there
and what you would do about it. When you jump into a repo you have not looked
at in a week, you do not need to remember where things stood. The queue
already did.

Secondary context rides along as notes: `approved by @alice`, `changes
requested by @bob`, `non-required checks failing`. If DevBox could not read
some piece of evidence from GitHub, it says so on the PR rather than guessing.

## Use case: the rebase that did not change anything

You review a PR and request changes. The author fixes two lines and pushes.
Then the base branch moves, and they rebase. Then it moves again, and they
rebase again. From GitHub's point of view the head commit changed three times.
From your point of view, the only thing worth looking at is the two-line fix.

DevBox compares the *effective diff* --- what the PR changes relative to the
base --- at the commit you reviewed against the current head. If the author
only rebased, the PR does not land in **Needs re-review**; it gets a quiet
`branch updated, diff unchanged` note and stays where it was. If the content
actually changed, it moves up. Rebases stop costing you review attention.

## Use case: the fork PR nobody approved

GitHub does not run `pull_request` workflows from first-time fork contributors
until a maintainer approves them. That is a good security default and a
terrible user experience: the contributor sees a PR with no checks, assumes the
project is dead, and the maintainer never gets a notification that anything is
waiting.

DevBox puts these at the very top of the queue under **Waiting test approval**,
because nothing else can happen on that PR until you act. It counts workflow
runs that are awaiting approval directly. For projects that gate CI behind a
comment command instead --- `/ok-to-test` and its cousins --- per-repository
rules tell DevBox which check marks a tested commit and which command to post,
and it can use a stricter command when the PR touches CI files. The suggested
action always ends the same way: *after reading the diff*. A fork PR that
modifies your workflows is exactly the PR you want to read before you let it
run.

## Use case: approved, but not mergeable

An approved PR that cannot merge is invisible in most workflows. Everyone
thinks it is done. DevBox treats it as work and names the blocker:

- conflicts with base → ask the author to rebase
- behind base → update the branch
- a required check failed → the exact `gh run rerun <id> --failed` command,
  for after you have confirmed it was a flake
- unsigned commits on a repo that requires signatures → the short SHAs of the
  commits that need signing

When DevBox cannot identify the cause --- branch policy says no, but the
evidence does not say why --- it says that too, instead of inventing a reason.

## Use case: the change request that went quiet

You asked for changes two weeks ago. The author never came back. Nothing about
that PR will ever generate a notification again, so it sits in the open list
forever, slowly turning into the reason your project looks unmaintained.

After a configurable number of days (seven by default) with no author activity
since your feedback, DevBox moves it to **Stale changes requested** with a
suggested action of `nudge the author, or close`. Either is fine. Leaving it
open and forgotten is the one outcome DevBox is designed to prevent.

## Ranked the way a maintainer would rank

Within a bucket, DevBox orders PRs by the soonest milestone due date, then
first-time contributors, then whoever has waited longest. The first-time
contributor rule is deliberate. A regular contributor will forgive a slow
review. A first-time contributor who hears nothing for a week often does not
come back, and that is how projects stop growing new maintainers.

Each PR also carries a size badge --- S, M, L, XL by changed lines --- so you can
pick the small ones when you have ten minutes and the big ones when you have an
afternoon.

## Built for the keyboard, and for your agent

The queue is meant to be worked through, not browsed. <kbd>j</kbd> and
<kbd>k</kbd> move through PRs, <kbd>o</kbd> opens one on GitHub,
<kbd>Enter</kbd> explains it, <kbd>s</kbd> snoozes it, <kbd>Esc</kbd> clears
the selection.

Snooze is for the PR you genuinely cannot act on yet: for a day, three days, a
week, or until it changes. A snoozed PR comes back early if it moves to a
different bucket or gets new commits, so snoozing never hides real work.

For buckets that are review work --- needs initial review, needs re-review, bot
PRs --- DevBox shows a one-click hand-off line with the PR URLs already filled
in, ready to paste into your coding agent's review command. DevBox decides
what deserves attention; the agent can do the first pass; you make the call.

On macOS, optional desktop notifications tell you when a PR becomes new work
for you. They are off by default, arrive as one notification per burst rather
than one per PR, and skip bot PRs entirely.

## What it does not do

A few things DevBox deliberately leaves alone, in case the absence is
surprising.

**It does not write to GitHub.** No comments, no approvals, no merges, no
labels. The suggested actions are suggestions. When you sign in through the
GitHub App, read-only is enforced by GitHub's permission model, not by DevBox.

**It does not phone home.** There is no DevBox server and no account to
create. Everything runs on your machine, talking only to GitHub. Tokens live in
your OS keychain, never in the database, and are never logged --- not even with
`--debug`.

**It does not listen on the network by default.** The UI binds to loopback and
rejects cross-site requests and unexpected host names. If you want to reach it
from another machine, `--allow-remote` prints a one-time access token at
startup, and you should put TLS in front of it.

**It does not keep your history forever.** Closed and merged PRs, along with
their transition history, are pruned 90 days after they close.

It does expose Prometheus metrics at `/metrics` and a health check at
`/healthz`, because a tool that polls an API on your behalf should be able to
tell you how that is going.

## Try it

DevBox is a single binary for macOS, Linux, and Windows.

```bash
brew install thingzio/tap/devbox
devbox serve
```

Or, with Go:

```bash
go install github.com/thingzio/devbox/cmd/devbox@latest
```

`devbox serve` starts on `http://127.0.0.1:8484` and opens it in your browser.
Add your accounts, add every repository you maintain (`owner/name` or any
GitHub URL inside the repo), and open the queue. The first sync takes a moment; after
that it polls every two minutes, or on demand if you set
`--poll-interval manual`.

Prebuilt archives are on the
[releases page](https://github.com/thingzio/devbox/releases/latest). Every
release is signed and ships with SLSA build provenance and an SBOM, and the
release notes show how to verify them. The source is at
[github.com/thingzio/devbox](https://github.com/thingzio/devbox) under Apache
2.0.

DevBox answers *what is waiting on me*. The other Thingz tools answer the
questions that come right after. When the PR at the top of your queue is from
someone you have never seen before, [DevTrace](https://github.com/thingzio/devtrace)
tells you who they are. When the queue keeps growing faster than you can work
it, [DevPulse](https://devpulse.thingz.io) tells you how the project around you
is holding up. Start with the queue. It is the one tab that replaces all the
others.
