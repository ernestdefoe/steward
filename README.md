# Steward

Hosted AI for Flarum — **answers drawn from your own forum**, and **moderation
that reads a post before it flags it**. No AI account, no API key, no per-token
bill.

Distinct from **AI Helper**, which stays bring-your-own-key for people who want
to run their own model. Steward is sold as capacity through the client area and
adds moderation.

![The Ask this forum page: a question box answered from discussions already on the site](screenshots/ask.png)

---

## What it does

### Answers, with sources

A member asks a question and gets an answer assembled from discussions already
on your site — with **every source cited** under "Answered from", so it can be
checked rather than trusted. Sources are listed on hosted retrieval and on your
own OpenSearch alike, and only ones the member asking could open on the forum.

When nothing on the forum answers the question it says so. It does not reach out
to the wider internet, and it does not invent something plausible to fill the
gap. An answer you cannot trace back to a real post is worse than no answer.

Retrieval runs on a hosted semantic index of your forum's public posts (on plans
that include it), or on [your own OpenSearch](#running-your-own-opensearch),
which can hold documentation alongside your posts. Both search by meaning
rather than keyword overlap.

Members ask at `/ask`.

The answer is worked out on Flarum's queue, not inside the member's request:
retrieval and the answer are outbound calls that can take a while, and on the
queue that time belongs to a worker, not to a PHP process serving pages. The
Ask page checks back until the answer is ready. With a background queue
(Redis or database, via `php flarum queue:work` or Horizon) a busy Ask page
never slows the rest of the forum; with Flarum's default sync queue the answer
simply arrives in the first response, as before. Each member can ask six
times a minute.

### Moderation, that never deletes

Every new post is read before it lands. Most are cleared instantly and for
nothing; only genuinely ambiguous ones are looked at more closely.

- **Nothing is ever removed automatically.** The strongest outcome is "a person
  should look at this". Software that reads a post decides what a moderator
  *looks at*, never what disappears.
- **Every non-clear verdict carries reasons in plain words.** A queue you cannot
  read is a queue you cannot trust or tune.
- **Trusted members are never screened.** Spending money to second-guess someone
  who has posted politely for three years is worse than useless.
- **CSAM escalates** rather than being handled inline.
- **A moderation outage is not a posting outage.** If the service is
  unreachable, posts publish and are marked unscreened rather than blocked.

Flagged posts land in a review queue on your forum at `/moderation/queue`, for
whoever holds the `steward.review` permission.

![The moderation queue with its three tabs: Needs a look, Went unchecked, and Done](screenshots/queue.png)

- **Needs a look:** posts Steward could not settle on its own, with its reasons.
- **Went unchecked:** posts published without screening because the allowance
  ran out or the service was unreachable. Not suspicious, just the window nobody
  checked.
- **Done:** what has already been dealt with.

Each tab shows its true count and loads 20 at a time, with **Show more** for
the rest, so a long backlog is never silently cut off.

### Usage where you will actually look

Your consumption, and what is left of it, appear in **Steward's own settings
page** — not on a billing portal you have to remember to visit. It shows the
daily trend, not just a total, because "60% used" does not tell you whether you
are about to run out.

---

## Settings

Admin → Steward:

![Steward's settings: the usage panel, site key, the screening and answers switches, the trust threshold and the answer confidence threshold](screenshots/admin.png)

- **Site key:** from your client area, bound to this domain.
- **Screen new posts:** moderation on or off.
- **Answer questions from your forum:** the Ask page on or off.
- **Trust members after this many posts:** members past this count are never screened. 25 by default.
- **Answer confidence threshold:** below this, Steward says it does not know rather than answering from a weak match. It applies to every answer, whether retrieval runs on the hosted index or your own OpenSearch. 0.62 by default, which suits most forums.
- **Treat accounts as new for this many days:** new accounts get a closer look. 7 by default.
- **Service URL:** where Steward's service runs; leave it unless support asks.
- **Your own OpenSearch:** optional; see [Running your own OpenSearch](#running-your-own-opensearch).

Each value is checked when you save: the threshold must be between 0 and 1, the
counts whole numbers, and addresses full `https://` URLs.

Your usage panel sits at the top of the same page once the key is in.

---

## Install

```bash
composer require ernestdefoe/steward
php flarum extension:enable ernestdefoe-steward
php flarum cache:clear
```

Enabling runs Steward's migrations; you can enable it in the admin panel
instead of with the command. Then paste your site key into its settings. The key is bound to one
domain and re-checked on every request, so it cannot be used anywhere else.

New, edited and restored posts are indexed as they happen. To make the posts
already on your forum answerable too, send them once:

```bash
php flarum steward:index
```

It reads posts in batches with a progress bar and queues every public one. If
it is interrupted, run it again and it carries on after the last post it
reached; `--restart` starts from the beginning. A forum on its own OpenSearch
index has nothing to send, and the command says so.

Requires **Flarum 2.0** and PHP 8.3+. A subscription is required:
<https://ernestdefoe.online/account>

## Updating

```bash
composer update ernestdefoe/steward
php flarum migrate
php flarum cache:clear
```

Updating from 1.0.2 or earlier: run this once. Those versions indexed posts in
staff-only or restricted tags and posts awaiting approval; this removes them from
the hosted index (public posts are left alone).

```bash
php flarum steward:withdraw-restricted
```

---

## Your data

Only **public** content is ever sent: what a signed-out visitor can read. Posts
in private, hidden or restricted-tag discussions, hidden posts and posts awaiting
approval are never indexed, and a post that stops being public (moved to a
restricted tag, made private, hidden) is withdrawn from the index rather than
left behind.

With your own OpenSearch index, every passage that is a forum post is checked
against the member asking before it is answered from or cited, so nobody is
answered from a thread they cannot open. For that check, index documents should
carry a `postId` field or a `/d/<id>-<slug>/<number>` link in `url`.

### Running your own OpenSearch

Retrieval runs on your own cluster when **Cluster address** is filled in in
Steward's settings, with the index name, the ID of a
deployed embedding model and, if the cluster needs them, a username and
password. A forum on its own cluster sends no posts to the hosted index: only a
question and the passages found for it ever leave.

Certificates are always verified. If your cluster uses a self-signed
certificate, enter the path of its CA bundle in **CA bundle path**; Steward
never turns verification off, because anyone on the network path could then
feed the assistant passages of their own.

On hosted retrieval your index is yours alone, and is **deleted when you
cancel** — on the same call that ends the service, not in a cleanup job somebody
remembers to run.

---

## API

The moderation queue is a JSON:API resource, `steward-reviews`
(`GET /api/steward-reviews?filter[status]=open|unscreened|resolved`, paged with
`page[offset]`; `PATCH` with a `resolution` of `kept`, `removed` or `ignored`),
readable only with the `steward.review` permission.

Questions are the `steward-questions` resource: `POST` one with a `question`,
then `GET /api/steward-questions/{id}` until its `status` is `done`; only the
member who asked can read it back.

One endpoint is a plain route on purpose, because it is not a record:
`GET /api/steward/usage` proxies the relay for the admin page, so the site key,
a bearer credential, never reaches the browser.

---

## Why the pre-filter exists

Moderation runs on every post, unlike an assistant which runs when someone asks.
A forum posting 500 times a day is 15,000 screenings a month; sending all of
them to a model costs more than the subscription — on precisely the busy forums
that need moderation most.

`Moderation\PreFilter` clears the obviously-fine majority for nothing and
escalates only what is genuinely ambiguous. Measured against 486 real posts:

| | share |
|---|---|
| Cleared free | 99.4% |
| Escalated to the model | 0.6% |

Among **untrusted** posters only — the population it actually inspects — the
escalation rate is 9.7%. Even on a forum where every poster is a newcomer that
is roughly $0.51 per 15,000 posts against $5.25 with no pre-filter.

---

## Support

- **Support forum:** [Steward on ernestdefoe.online](https://ernestdefoe.online/d/82)
- **Flarum community:** [Steward on discuss.flarum.org](https://discuss.flarum.org/d/39795-steward-hosted-ai-and-moderation-built-with-ai)
- **Bug reports:** [GitHub issues](https://github.com/ernestdefoe/steward/issues)

## Discuss

Questions, ideas and release notes: [Steward on discuss.flarum.org](https://discuss.flarum.org/d/39795-steward-hosted-ai-and-moderation-built-with-ai).

## License

Proprietary — commercial license. © 2026 ernestdefoe.
