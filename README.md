# Signal Box

Two matching button consoles (hers and his) for sending quick requests and moods to each other, with phone banners through the free [ntfy](https://ntfy.sh) app.

## Setup

1. Open the site and tap **Create our box**. You get two secret links, one per person.
2. Each person opens their own link (bookmark it or add it to the home screen).
3. Each person installs the ntfy app and subscribes to the topic shown under **Phone alerts**.

The pairing secret lives only in the link (after the `#`), never in this repository, so the repo can be public. Signals pass through ntfy.sh's public server and are kept there for about 12 hours; anyone who learns a topic name could read it, so keep the links private.
