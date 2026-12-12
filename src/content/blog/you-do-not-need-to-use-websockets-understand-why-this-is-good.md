---
title: "You Do Not Need to Use WebSockets. Understand Why This Is Good"
date: "2026/12/12"
description: "When the server talks and the client only listens, Server-Sent Events do the job. A real back-office case, a Rails sketch, and when WebSockets still win."
tags: ["websockets", "sse", "rails", "ruby", "javascript"]
---

## The deploy that broke every status badge

Handling real-time data is always a challenge in software engineering, because there are many ways to solve the problem. Some time ago, on a client project, I had to deal with exactly that.

Some context: the client manages purchase and restock transactions for the vending machines (coolers) you see in bus stations, hospitals, and gyms, stocked with soft drinks, water, energy drinks, snacks, and so on. Every purchase, restock, or other action is tracked and shown in a simple table in the operators’ back-office app.

The new version of that backoffice app, at first, used polling: a request to the server every 15 seconds to check for and show new data. The old version, by contrast, used WebSockets.

The goal was to keep the old version's "real-time" behavior without polling, which lacks both precision and efficiency. Since new data may remain invisible during the 15-second interval, operators face delays if requests fail or time out. Furthermore, polling creates constant server load and checks for updates every 15 seconds, with most returning no new information.

The app stack does matter; in the AI era, we now need to take care of more concepts, and it had exactly one real-time feature: showing new transactions in real time. WebSockets served that one feature. This post is about why, when I was working on that update on the app, I stopped doing that.

## The socket only needed to talk one way

In the old app, the live transaction list ran on a WebSocket library backed by Redis.

Each client opened one authenticated socket, and the server tracked it in Redis. When the Transactions screen opened, the client sent one `listen` message and the server subscribed the socket to every cooler the user could view. Whenever a transaction changed, from a cooler server update or an HTTP route like a payment, the server reloaded it. It emitted a `notification` to those sockets, and the client merged it into the table.

After that single `listen` message, the client only listened. A full-duplex protocol, a handshake, and a Redis registry of subscribers were all there to push rows into a table.

## What the socket cost us

That mattered because a WebSocket is not "HTTP with extras". It starts as an HTTP Upgrade request and, if the server answers 101 Switching Protocols, the connection stops being HTTP and speaks WebSocket framing ([RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455)). Everything built around plain HTTP (proxies, load balancers, logging, auth middleware) now has to be told about a second protocol.

Therefore, the old app carried work that only existed because it was a WebSocket:

- A handshake and custom authentication. Before receiving anything, a client ran a three-step handshake, and the server validated the token in an auth event outside the usual auth middleware. The socket then trusts whatever organization the client sends.
- Reconnection state. The client library retried with its defaults, but we wrote what happens after: re-authenticating and re-subscribing to every cooler.
- A subscription protocol on one shared socket. The client sent `listen` to subscribe, sent it again with a stop listening method to leave, and removed its handlers by hand on unmount.
- Connection bookkeeping in Redis. Redis stored which socket belonged to which user and which coolers each socket listened to, because a socket carries no request context.

## "Real-time" is not a requirement. Traffic shape is.

But the more useful question was why the old app used WebSockets at all. I was not part of that decision. The old app was already built when I got it so I can judge the result but not the reasons. What I can say is that "real-time" tells you nothing about who talks, how often, or in which direction.

That is the idea behind this article: choose the transport by traffic shape. If the server talks and the client listens, a protocol built for conversation is the wrong tool, and the one built for listening is already in every browser.

In the browser, that one is `EventSource`: a built-in class that opens a plain GET request, keeps the response open, and fires an event in your JavaScript for each message the server writes. It reconnects by itself when the connection drops. It takes only a URL and an optional `withCredentials` flag, and it is one-way ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)).

![When the server does all the talking, one lane is enough. Server-Sent Events: one plain GET carries events from server to browser, and the browser reconnects if it drops. WebSockets: an HTTP Upgrade opens both lanes, but the browser sends one listen message and then only receives notifications.](/blog/sse-vs-websocket-lanes.png)

SSE gives the server one lane to the browser. WebSockets add a lane back, and the old live list left it almost empty.

|  | Server-Sent Events | WebSocket |
| --- | --- | --- |
| Direction | Server to client only | Both ways |
| On the wire | Plain HTTP response, `Content-Type: text/event-stream` | HTTP Upgrade, then WebSocket frames |
| Payload | UTF-8 text | Text and binary frames |
| Reconnection | Built into the browser; `retry` sets the delay | You write it |
| Resume after a drop | Browser sends `Last-Event-ID` | You design it |
| Browser limit | 6 connections per domain on HTTP/1.1; negotiated on HTTP/2 (default 100) | Not covered by this limit in the sources I used |

Sources for the table: [WHATWG HTML spec](https://html.spec.whatwg.org/multipage/server-sent-events.html), [MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events), [RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455).

## The same shape in Rails

The rest of this post leaves the client's app aside and shows that shape in a Rails app: a `Transaction` list that updates in every open tab when someone creates a record. Rails has shipped streaming since 4.0 as `ActionController::Live`, with an SSE helper class, and `ActiveSupport::Notifications` is enough to carry the event from the request that creates the record to the stream. This is a sketch, not production code.

```ruby
class TransactionsController < ApplicationController
  include ActionController::Live

  def stream
    response.headers["Content-Type"]      = "text/event-stream"
    response.headers["Cache-Control"]     = "no-cache"
    response.headers["X-Accel-Buffering"] = "no"

    sse = ActionController::Live::SSE.new(response.stream, retry: 300, event: "transaction_created")

    subscriber = ActiveSupport::Notifications.subscribe("transaction.created") do |*, payload|
      sse.write(payload)
    rescue ActionController::Live::ClientDisconnected, IOError
      # The reader went away between two events.
    end

    loop do
      sse.write({ at: Time.current.iso8601 }, event: "ping")
      sleep 15
    end
  rescue ActionController::Live::ClientDisconnected, IOError
    # Normal: the reader closed the tab.
  ensure
    ActiveSupport::Notifications.unsubscribe(subscriber) if subscriber
    sse&.close
  end

  def create
    # ...build the record as before
    if @transaction.save
      ActiveSupport::Notifications.instrument(
        "transaction.created",
        id: @transaction.id,
        name: @transaction.name,
        html: render_to_string(partial: "transactions/transaction", locals: { transaction: @transaction })
      )
      head :ok
    else
      # the error path stays as it was
    end
  end
end
```

A subscriber runs in the thread that calls `instrument`, which is the request creating the transaction, not the stream's own thread. That is why it rescues `ClientDisconnected` too: a closed tab must not break someone else's `create`.

The browser side is shorter than the socket version. A Stimulus controller opens the stream when the page connects and closes it when the page goes away. The view only needs `data-controller="transaction"` on the container and `data-transaction-target="list"` on the table body:

```javascript
import { Controller } from "@hotwired/stimulus"

export default class extends Controller {
  static targets = ["list"]

  connect() {
    this.source = new EventSource("/events/stream")
    this.source.addEventListener("transaction_created", (event) => {
      const data = JSON.parse(event.data)
      this.listTarget.insertAdjacentHTML("afterbegin", data.html)
    })
  }

  disconnect() {
    this.source.close()
  }
}
```

The controller has no reconnect code. When the connection drops, the browser opens it again after the `retry` delay (300 ms in the sketch) and sends the ID of the last event it saw in a `Last-Event-ID` header. Replaying what was missed is the server's job, and the sketch skips it: it writes no event IDs, so a tab that was offline never sees what was created in the gap. The simplest fix is a table: write each change as a row with an increasing id, use that id as the event id, and on reconnect send every row after `Last-Event-ID` that the user is allowed to see before streaming new ones. Prune old rows. If a client comes back with an ID older than anything you kept, send it a `reset` event and let the page reload the list.

Here it is running. The form is on the left, the list is in another page on the right, and each new transaction shows up there without a reload.

![Two pages side by side: a transaction is created in the form on the left and appears at the top of the list on the right without a reload.](/blog/sse-live-transactions.gif)

## But SSE is not free

SSE moves cost around instead of removing it. Four things to check before you ship it:

- Each open stream holds a Puma thread. `ActionController::Live` keeps a server thread busy for the whole life of the response, and the pool is fixed. With a pool of 3 threads, three open tabs leave nothing for other requests, including the one that creates the record. The symptom looks like a slow database ([Rails forum](https://discuss.rubyonrails.org/t/four-things-that-cost-me-hours-streaming-llm-tokens-from-actioncontroller-live/91547)). Run the streaming endpoint in its own Puma process, size its threads for the connections you expect, and route the stream path to it at the proxy.
- Events only reach streams in the same process. If you publish through something in memory, as the sketch above does with `ActiveSupport::Notifications`, a tab connected to process A never hears about a change made in process B. A single Puma process hides this, so it works in development. With two or more workers or servers, use a shared channel such as Postgres LISTEN/NOTIFY or Redis pub/sub. A separate streaming process needs the same channel, because it only helps if it can hear events created elsewhere.
- Browsers and proxies get in the way. HTTP/1.1 allows 6 SSE connections per browser and domain, shared across all tabs. On HTTP/2 the limit is negotiated and defaults to 100 ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)). A reverse proxy can also hold the response and deliver it in one lump, which is why the controller sets `X-Accel-Buffering: no`. The spec suggests sending a comment line (one starting with a colon) about every 15 seconds so older proxies do not drop an idle stream ([WHATWG](https://html.spec.whatwg.org/multipage/server-sent-events.html)).
- The browser retries dropped connections but gives up on error responses. If the server answers with an HTTP error, or with a Content-Type other than `text/event-stream`, the `EventSource` closes for good ([WHATWG](https://html.spec.whatwg.org/multipage/server-sent-events.html)). An expired session that returns 401 stops the stream silently, so listen for `error`, check `source.readyState === EventSource.CLOSED`, and decide what happens next: send the user to sign in, or open a new `EventSource` later.

## When WebSockets still win

SSE covers most "push" features, not all of them. Reach for WebSockets when the client sends as often as it receives: chat, collaborative editing, multiplayer games, or anything that needs binary frames. The rule of thumb in the sources I read is the same: if the client must send at the rate it receives, use WebSocket; otherwise SSE over HTTP usually fits ([Vercel](https://vercel.com/i/websocket-vs-server-sent-events)). And if you already run Turbo Streams over Action Cable and it works, that is a legitimate answer too.

## Try it yourself: a prompt for your coding agent

If you want to see this working before you decide anything, here is the feature as a prompt. It assumes a Rails app with a `Transaction` model (name, price in cents, paid), a `TransactionsController` with `index`, `new` and `create`, and a `transactions/_transaction.html.erb` partial. Paste it into your coding agent and keep the constraints, because they keep the result to plain SSE.

**This prompt was derived from code that no AI wrote.** I, a human, wrote it by hand, like the Aztecs did, digging through the docs until it worked nicely.

<details>
<summary>Show the prompt</summary>

```markdown
# Task: live-updating transaction list with SSE

Rails app with a `Transaction` model (name, price in cents, paid), a `TransactionsController` (index, new, create) and the `transactions/_transaction.html.erb` partial. A transaction created in one tab must appear at the top of the `/transactions` list in other tabs, without a reload.

Use plain SSE with `ActionController::Live` and `ActiveSupport::Notifications`. Do not use Action Cable, Turbo Streams, Redis or new gems.

## 1. Route (`config/routes.rb`)
`get "events/stream", to: "transactions#stream"`

## 2. Controller (`app/controllers/transactions_controller.rb`)
- `include ActionController::Live`
- `index`: `Transaction.order(created_at: :desc, id: :desc)`
- New `stream` action:
  - Headers: `Content-Type: text/event-stream`, `Cache-Control: no-cache`, `X-Accel-Buffering: no`
  - `SSE.new(response.stream, retry: 300, event: "transaction_created")`
  - Subscribe to `"transaction.created"` and write the event payload to the SSE
  - Loop sending a `ping` event with the timestamp every 15s
  - Rescue `ActionController::Live::ClientDisconnected` and `IOError`, both in the loop and inside the subscriber
  - In `ensure`: unsubscribe and close the SSE
- `create`, on success: `ActiveSupport::Notifications.instrument("transaction.created", ...)` with `id`, `name` and `html` (`render_to_string` of the `transactions/transaction` partial), then `head :ok`. Leave the error path as it is.

## 3. Stimulus (`app/javascript/controllers/transaction_controller.js`)
- `list` target
- `connect`: open `new EventSource("/events/stream")`, listen for `transaction_created`, `JSON.parse(event.data)` and insert `data.html` with `insertAdjacentHTML("afterbegin", ...)` into the target
- `disconnect`: close the `EventSource`

## 4. View (`app/views/transactions/index.html.erb`)
- `data-controller="transaction"` on `div.container`
- `data-transaction-target="list"` on `tbody#transactions`

## Verification
Run `bin/dev`, open `/transactions` in one tab and `/transactions/new` in another, create a transaction and confirm it appears at the top of the first tab without a reload.
```

</details>

Then read what the agent wrote against the checklist above. Does `ensure` unsubscribe and close the stream? Does the subscriber survive a closed tab? Open `/transactions` in as many tabs as Puma has threads (`RAILS_MAX_THREADS`) and try to create a transaction: each stream holds a thread, so the app should stop answering. Run Puma with two workers and watch the tabs on the other worker stop updating.

## Back to the transactions table

Go back to the table from the start of this post. After one message, the client only listened, and the server did the talking, and the browser already ships what that needs: a response that stays open, an event ID, and a reconnect loop. The old app built a handshake, a subscription protocol, and a Redis registry to do the same job. The prompt above asks for the same list with one route, one controller action and a small Stimulus controller, and it needs no Redis until you run more than one process.

Before adding a socket, ask who talks and how often. If the answer is "the server, now and then", start with `EventSource`.

Thanks for reading!

## Sources

- [WHATWG HTML Living Standard, Server-sent events](https://html.spec.whatwg.org/multipage/server-sent-events.html)
- [MDN, Using server-sent events](https://developer.mozilla.org/en-US/docs/Web/API/Server-sent_events/Using_server-sent_events)
- [RFC 6455, The WebSocket Protocol](https://datatracker.ietf.org/doc/html/rfc6455)
- [Rails forum, Four things that cost me hours streaming LLM tokens from ActionController::Live](https://discuss.rubyonrails.org/t/four-things-that-cost-me-hours-streaming-llm-tokens-from-actioncontroller-live/91547)
- [Vercel, WebSocket vs Server-Sent Events](https://vercel.com/i/websocket-vs-server-sent-events)
