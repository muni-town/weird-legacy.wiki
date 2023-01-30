This year marks the 10 year anniversary of my mother's passing. I spent five of those years in relative isolation, and the other five in union with a soul mate, finding great wisdom and comfort in both solitude as well as companionship. To honor my mother's simple yet timeless teachings of loving kindness, I am determined to make this year mean something.

The past decade has left a profound mark on my identity. At 34yo, I am truly starting to make peace with who and what I am, happily shedding any personal attachments that do not resonate with my higher self. My personhood functions through my relationship to my self and the persons around me. I exist in the world to the extent that my being is experienced by others outside of myself. 

When it's my turn to journey to the other side, like my mother before me, I plan to travel light. Who I was will be defined not by the material possessions or accolades I leave behind, but by the genuine connections I made along the way, which will endure long past my lifetime.

I've grown up in an unprecedented time of connective magic. Unlike my ancestors, in my lifetime I will have known not tens, not hundreds, but *thousands* of people with whom I co-created something of value. Such is the power of the digital age. My deepest connections exist locally, offline. Yet many of those connections were initially mediated through the incredible connective tissue of the internet.

My life as a somewhat *odd person* would have been a profoundly lonely one had it not been for the online spaces where I found The Others; fellow weirdos interested in play-crafts like game development, and obsessed with openness as a means to digital emancipation. To most of the thousands of people I've come across in my two decades as a netizen, the digital expression of my persona is my entire persona. I hope live long enough to engage in a physical handshake or even an embrace with many of my online friends, but I am simultaneously resigned to the fact that a large number of these connections will forever remain purely digital.

Therefore it is all the more important 

Right now I use GitHub as my go-to profile page: https://github.com/erlend-sh – It works quite well, since practically all of my ongoing projects, professional and otherwise, are taking place on GitHub. It still leaves a lot to be desired however.

I’ve done so many projects over the years, and for each and every one of them there’s always someone out there with the interest and capability to help me solve some problem, usually because they've already been solving that problem for their own project. But it’s unnecessarily difficult to find these people, and for them to find me.

I wanna make it much simpler for people on the internet to go ‘I’m interested in working on x/y/z’ and be connected with other people who share that interest, especially among open source practitioners.
> 
>> This sounds super cool, I myself have wished for a platform like this. There are numerous community platforms/forums but haven't seen something focused on common interest network. So aside from the links page, there would be say tags we can set on our profiles that gets on the radar of people to discover people looking for that interest or people with similar interest?
> 
> Yep, exactly. And there would be a simple directory & search based on people’s public profiles. For my @fishfolks project for instance, I wanna know about people who are into ‘open source’, ‘gamedev’ and ‘rust’. I’ve searched manually in this way on GitHub many times, and connected with dozens of collaborators that way.
> 
> I’ll for example see that someone already worked on a 2D pixel platformer game in Rust already, so I just get in touch and say ‘hey, seems like we might have a shared interest! Wanna talk?’. There’s a rather incredible amount of people out there working on the same kind of stuff without ever getting in touch with *the others*.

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

Building on the terminology of [Digital Streams, Campfires and Gardens](https://tomcritchlow.com/2018/10/10/of-gardens-and-wikis/) and its forebearer and knowledge-management classic [The Garden and the Stream: A Technopastoral](https://hapgood.us/2015/10/17/the-garden-and-the-stream-a-technopastoral/), we will add in the concept of the Digital Experiencing-Self, which *inhabits* the places and behaviors the Campfire, Garden and Stream represent, by letting an identity experience itself through those outlets.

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
1. a personalized calling card (Linktree spec)
2. an identity aggregator (and validator of external identities.) (new spec)
3. an identity provider (standard web2/3 specs)

### Web identity aggregator

Weird-app is meant to give netizens back ownership of the data they’ve created and stored on other platforms. As such, Weird will be an increasingly capable aggregator of disparate web identities and their respective content silos -- siloed no more!

We’re gonna start off dev-centric and gradually work our way through all user types from there. Any identity-serving platform with an open API is ultimately up for grabs. Initial prototyping has commenced in [uda-api](https://github.com/rafaelcastrocouto/uda-api) and [node-uda](https://github.com/rafaelcastrocouto/node-uda).

#### 1: Single-source
Enter GitHub profile, get personal web page.
Create help-wanted issue for how to do the same with gitlab, codeberg et.al.

#### 2: Curated content
Handpick what source-content to use from source platform.

#### 3: Feeds
Add blog feeds (multiple) & twitter/mastodon.
A new tab will be added. See linksapp-fresh.

#### 4: Multi-source
Add itch.io, stackoverflow, deviantart. Refine source-curation to facilitate easy combination of multiple sources.

#### 5: Advanced feeds
Add getpocket/raindrop and pocketcasts/listennotes for ‘what I’m reading / listening to’ feeds.

#### 6: ALL THE SOURCES
By this point we will have some sense of the best practice for adding additional sources, probably arriving at some sort of standardized plug-in system & docs to facilitate self-serve. First and foremost for devs, but also with an eye towards regular users.

- - -

### Further reading:
- https://indieweb.org/POSSE

## Weird-app stack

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