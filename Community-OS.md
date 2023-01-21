**Note:** This is a WIP document. I had this lying around for weeks as an unfinished note, so I’d better just publish it incomplete so we can continue it together.

# Primary Identity Stack

_to sufficiently **express** my identity as a netizen I require.._

- global group messaging: Discord
- local group messaging: Telegram
- secure & sovereign messaging: Element (Matrix)
- first-contact messaging: Gmail 

and..

- collective thinking: GDdocs/Notion
- knowledge exchange: Raindrop.io

and..

- interactive social-sharing feed: Twitter/Reddit

and..

- public, static identity: Linktree/GitHub
- personal, dynamic identity: Google/GitHub

They’re all somewhat-interchangeable components of an overarching Community platform in the making. Not one single app, but rather the entire stack I want as a community-professional as well as a regular participant. Both use-cases can and should be commercialized, for the betterment of The Commons.

Some of these tools are partially open source already, but by the end of 2023 I'd really like *most* of them to be opened up. That'll require some complete migrations on my part, like I recently did with GetPocket (fully proprietary) to Raindrop.io (open source client).

It'll also require a lot of building, because the open version of the tools I need won't come from the proprietary tools dominating the status quo. Thankfully, a lot of people are already working on the open version of the tools needed for the Community OS stack, so cOS will happily default to these applications.

Building on the terminology of [Digital Streams, Campfires and Gardens](https://tomcritchlow.com/2018/10/10/of-gardens-and-wikis/) and its forebearer and knowledge-management classic [The Garden and the Stream: A Technopastoral](https://hapgood.us/2015/10/17/the-garden-and-the-stream-a-technopastoral/), we will add in the concept of the Digital Experiencing-Self, which *inhabits* the the places and behaviors the Campfire, Garden and Stream represent, by letting an identity experience itself through those outlets.

## Conversation around the Bonfire 🏕️ 

| Status quo | Transition | End-state |
| :---         |     :---:      |          ---: |
| Discord   | Revolt   |  Revolt(+Matrix)   |
| Telegram   | - |  Commune(+Matrix)  |
| Element   |  - | Commune(+Matrix) |
| Gmail   |  [CubeMail](https://github.com/KhalidLam/CubeMail)  | [Dust](https://dust.email/)+[Stalwart Labs](https://github.com/stalwartlabs) (+[Postmoogle](https://gitlab.com/etke.cc/postmoogle)/Matrix?) |

## Thinking in the Garden 🌳

| Status quo | Transition | End-state |
| :---         |     :---:      |          ---: |
| GDdocs  |  Notion  |  Subconscious  |
| GetPocket   | Raindrop.io |  [Teacher-app](https://github.com/commune-org/teacher-pod)(+ActivityPub/Noosphere) |

## Flowing in the Stream 💧 

| Status quo | Transition | End-state |
| :---         |     :---:      |          ---: |
|  Twitter/Tumblr  | Tumblr/Mastodon  |  ActivityPub (ChatterNet) |  
|  Reddit/HN |  Lemmy/ChatterNet |  ChatterNet (ActivityPub) |

## Conversing, Thinking, Flowing self

Adding to this outer layer, we include the inner core: Identity, I.e. the digital-_self_.

![B546B700-07B8-4248-BBB6-41BC8A8CE100](https://user-images.githubusercontent.com/583842/213841574-311d6f17-68bc-47bd-bcd3-d538bb62fbd2.jpeg)

| Status quo | Transition | End-state |
| :---         |     :---:      |          ---: |
|  Linktree  | - |  Weird  |  
|  Google/GitHub| GitHub/Matrix |  Matrix/[Chatternet](https://github.com/chatternet/chatternet-client-http) |

## Key technology

### Web standards

DID (see UCAN or ChatterNet).
webauthn
activitypub
matrix

### Tauri

I predict ALL of the app-archetypes listed above will exist in the form of a Tauri-based app by 2024. And by then, [Tauri Mobile](https://tauri.app/blog/2022/12/09/tauri-mobile-alpha/) will be stable.

### Rust

Rust is undeniably next-gen, leading the charge for [The Great Rewriting](https://deprogrammaticaipsum.com/the-great-rewriting-in-rust/). Maximized performance without foot-guns is a huge force multiplier on its own, but Rust is so much more than that.

## Links-app as MVP

[Weird-app](https://github.com/commune-org/weird/issues/1) is the smallest possible beginning of this larger meta-app (a CommunityOS).

Weird starts us off somewhere in between business- and private-users. It appeals strongly to would-be professionals who wanna get their very first homepage started with ease.

These users will largely be interested in a free offer though. And while we will keep building out a free offer from the start, we will quickly have to start recommending (and helping) anyone who wants a free option to self-host for now, because we don’t (yet) have VC money to offer free at-scale.

Through various milestones of increasing feature complexity, weird-app will evolve as:
1. a personalized calling card.
2. an identity aggregator (and validator of external identities.)
3. an identity provider

### Weird-app stack

Website generator: SvelteKit
Desktop app: Tauri
(Optional backend: Axum)

### Extensions and Integrations 

Centralized Identity: Ory
Distributed identity: chatternet (+keyoxide?)
Messaging: Revolt (+Discord)
Blog: Write.as, Tumblr
Notes: Noosphere/Subconscious, Mintter, (Notion)
Microblog: tumblr, Mastodon, Bluesky, nostr
Articles: Raindrop.io, BookWyrm, (Pocket, YakRead, Matter)
Podcasts: Listennotes+Teacher-pod (PocketCasts)
External messaging: Email, Matrix, Signal, Telegram… 

(Send message through any platform, with a link to *Connect Forever*. I want to know if I’ve sent a message to a user on any of my connected messaging APIs.)