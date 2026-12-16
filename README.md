# CableCar (redux-cablecar)

> **Status:** stable, but no longer actively maintained. Existing apps can keep using it, but new apps probably don't need it: see [Alternatives](#alternatives).

Redux CableCar is [Redux middleware](https://redux.js.org/api/applymiddleware) connecting [Redux](https://redux.js.org/) actions to [Rails Action Cable](https://guides.rubyonrails.org/action_cable_overview.html). It uses Action Cable's websocket connection to automatically pass specific redux actions from the client to the server, and converts messages coming from the server into client-side redux actions.

[![npm version](https://img.shields.io/npm/v/redux-cablecar.svg?style=flat-square)](https://www.npmjs.com/package/redux-cablecar)
[![npm downloads](https://img.shields.io/npm/dm/redux-cablecar.svg?style=flat-square)](https://www.npmjs.com/package/redux-cablecar)

# Alternatives

For a new app, use Rails' own client, [`@rails/actioncable`](https://www.npmjs.com/package/@rails/actioncable), directly. Create one consumer and share it across the app:

```js
// consumer.js
import { createConsumer } from '@rails/actioncable'
export default createConsumer()
```

**If one component needs the channel,** subscribe in an effect and unsubscribe when it unmounts:

```js
useEffect(() => {
  const chat = consumer.subscriptions.create(
    { channel: 'ChatChannel', room },
    { received: (action) => dispatch(action) }
  )
  return () => chat.unsubscribe()
}, [room, dispatch])
```

**If many components share the channel,** or you want to send Redux actions to Rails, a small middleware does the core of what this package does:

```js
const cable = (store) => {
  const chat = consumer.subscriptions.create(
    { channel: 'ChatChannel', room: 'game' },
    { received: (action) => store.dispatch(action) }
  )
  return (next) => (action) => {
    if (!action.type.startsWith('rails/')) return next(action)
    chat.send(action)
    return action
  }
}

const store = configureStore({
  reducer,
  middleware: (getDefault) => getDefault().concat(cable),
})
```

Actions starting with `rails/` go to the server, and everything else goes to Redux. Rails should broadcast actions *without* that prefix, or they will be sent straight back. Actions sent while disconnected are dropped.

# Installation
```js
npm add redux-cablecar
```

# Usage
### Step 1
Create cablecar route and middleware
```js
import { createStore, applyMiddleware } from '@reduxjs/toolkit'
import { createCableCarRoute } from 'redux-cablecar'

const cableCarRoute = createCableCarRoute()
const cableCarMiddleware = cableCarRoute.createMiddleware()
```
  
### Step 2
Add middleware to list of redux middleware
```js
const middlewares = [cableCarMiddleware]
const store = createStore(reducer, applyMiddleware(...middlewares))
```
  
### Step 3
Initialize the cablecar to the redux store with the Rails ActionCable channel
```js
const options = {
    params: { room: 'game' },
    permittedActions: ['SERVER', 'RAILS', /.+ALSO_TO_SERVER$/]
}

const cableCar = cableCarRoute.connect(store, 'MainChannel', options)
```

### Server Side Example
```ruby
class MainChannel < ApplicationCable::Channel
  def subscribed
    stream_from "#{params[:room]}"
  end
end
```
  
### Rails 6 and later
The built-in Action Cable client is from Rails 5. It throws an error when a newer Rails server closes the connection, and keeps retrying if the server refuses it. To avoid this, install `@rails/actioncable` and pass it in, always with a URL:
```js
import * as ActionCable from '@rails/actioncable'

const cableCarRoute = createCableCarRoute({
    provider: ActionCable,
    webSocketURL: '/cable'
})
```

# CableCarRoute
## createCableCarRoute(options)
- `provider` - custom provider (optional)
- `webSocketURL` - custom WS url (optional)
  
```js
createCableCarRoute({
    provider: myCustomProvider,
    webSocketURL: 'ws://custom:8080'
})
```

## #connect(store, channel, options)
### store (Store, *required*)  
Redux store object.  

### channel (string, *required*)  
Name of the ActionCable channel (ie. 'ChatChannel').  

### options (object)
- `params` - *object* sent to ActionCable channel (ie. `params[:room]`)  
- `permittedActions` - *string, RegExp, (string|RegExp)[], function* - filters actions that get sent to the server
- `matchChannel` - *boolean* optional shortcut for using multiple channels
- `silent` - *boolean* creates one-way communication to Rails (filtered client actions get sent to the server, but no server messages will dispatch redux actions)
##### ActionCable Callback Functions
- `initialized`
- `connected`
- `disconnected`
- `rejected`
  
# Redux Actions
## Permitted Actions
Actions must be **permitted** to be sent to Rails.  
By default this is any action of with a type prefix `RAILS`.  
  
**Example: `{ type: 'RAILS_ACTION' }`**
  
It can be customized with the `permittedActions` option.  
  
### String (prefix)
```js
cableCarRoute.connect(store, 'channelName', { permittedActions: 'my_prefix/' })
```
This will match `my_prefix/anyaction`.
### RegExp
```js
cableCarRoute.connect(store, 'channelName', { permittedActions: /suffix$/ })
```
### List of strings OR regular expressions
```js
cableCarRoute.connect(store, 'channelName', { permittedActions: ['prefix', /orsuffix$/] })
```
### Custom Function
```js
cableCarRoute.connect(store, 'channelName', {
    permittedActions: action => action.server === true
})
```
### Match Channel
A shortcut for a use case with multiple channels
```js
cableCarRoute.connect(store, 'channelOne', {
    matchChannel: true
})
cableCarRoute.connect(store, 'channelTwo', {
    matchChannel: true
})
```
Each channel then skips actions marked for a different channel with `meta.channel`:
```js
{ type: 'RAILS_ACTION', meta: { channel: 'channelOne' }} // sent to channelOne only
{ type: 'RAILS_ACTION' } // no channel, so sent to both
```
Actions must still match `permittedActions` (by default, the `RAILS` prefix).

# CableCar Object
The CableCar object has the following other functions:

## #destroy
Disconnects and destroys cablecar. This is useful if changing channels/params.
```js
const cableCarRoute = createCableCarRoute()
```
```js
const cableCar = cableCarRoute.connect(store, 'GameChannel', { params: { room: 1 }})
```
```js
cableCar.destroy()
cableCarRoute.connect(store, 'GameChannel', { params: { room: 2 }})
```

## #pause
Pauses the cablecar.

## #resume
Resumes the cablecar.

## #perform(method, payload)
Calls a Rails method directly. (See [Rails documentation](https://guides.rubyonrails.org/action_cable_overview.html) for more)

**Example:**
```js
cableCar.perform('activate_something', { data: ... })
```
```ruby
class ChatChannel < ApplicationCable::Channel
  def subscribed
    stream_from "chat"
  end

  def activate_something(payload)
    ...
  end
end
```
([See ActionCable documentation for more](https://guides.rubyonrails.org/action_cable_overview.html))

## #send(action)
Sends a direct message to Rails (outside of the Redux middleware chain)

# Optimistic Actions
Redux actions matching the `permittedActions` criteria get sent to the Rails server.

However if `isOptimistic: true` is in the action meta property, then the action will be sent to both the Rails Server, as well as being propagated thru the rest of the Redux middlewares. These actions are considered 'optimistic' updates, since when news comes back from the server it may conflict with changes that have already been made on the client.
  
Example:
```js
{ type: 'RAILS_ACTION_ALSO_REDUX_SAME_TIME', meta: { isOptimistic: true }}
```

# Dropped Actions
Dropped actions are permitted actions that cannot be sent with the ActionCable subscription, because the connection has not yet been initialized or connected, or has been disconnected.

## Optimistic on Fail
Dropped actions are usually a sign of a timing issue that needs to be resolved, but if necessary a meta property `isOptimisticOnFail` can be added to an action. These actions will be passed to redux only if dropped.
```js
{ type: 'RAILS_SERVER_OR_REDUX_IF_DROPPED', meta: { isOptimisticOnFail: true }}
```

# Multiple Stores, Channels, and WebSocket URLs
While unlikely scenarios, `redux-cablecar` does support multiple channels, Redux stores, and even websocket connections.  
Every Redux store should have a unique cable car route, with a unique middleware object created.  
Only one consumer is maintained per unique webSocketURL, so separate routes may use the same webSocketURL.  

# Development
Clone and run `npm install`.  

Link the package locally with `npm link` and use `npm run watch` to update package changes.  

# Tests
`npm test`

## License

MIT
