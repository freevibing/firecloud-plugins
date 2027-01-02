# Play together, save progress and compare results

## Let people play or work together

Read `cloudflare-platform-realtime` first. It owns rooms and connections. For fast
movement in 3D, add these rules:

- One Durable Object holds each room and decides what is true. Apps send what a person
  **does**, never where they are or what they scored.
- Share the rules between browser and server: the same `step` function with the same
  fixed time, in a module without three.js. Twenty steps a second suit most games.
- Move one's own figure at once, without waiting. Keep the inputs the server has not
  confirmed. When its answer arrives, start from there and apply them again. Hide a
  small difference by letting the drawn position catch up over about 0.1 seconds.
- Draw other people about 0.1 seconds in the past, between two known positions. Keep
  two or three, so that a late message does not stop them.
- Write incoming positions into a plain object that the scene reads each frame. React
  state is too slow for that.
- Run the server's clock only while somebody is connected.
- Send small messages: numbers rounded to what the eye can see, and only what changed.

Turn-based games, shared viewers and boards need none of the prediction. Send the
action, and show the state that comes back.

Plan for the ordinary troubles: somebody leaves, returns, joins late, or opens the App
on two devices. Let a room work for one person, if the game allows it.

## Save progress

- Settings and an unfinished round can stay in the browser with `localStorage`.
- Progress that matters belongs to an account, in D1. Read
  `cloudflare-platform-data-storage`.
- Save at calm moments and after important steps, not every frame.
- Give saved data a version number, and accept older ones.

## Compare results

Add a ranking only when the game gains by it. Then:

- A result sent by a browser can be forged. Check on the server that it is possible:
  the time it took, its limits, one result per round. For a contest with a prize, send
  the inputs and let the server play the round again.
- Use a fresh id for each round, and refuse a second result with the same id.
- Let people choose the name that is shown, and limit its length.
- Comparing with friends or with one's own best often means more than a world list.
