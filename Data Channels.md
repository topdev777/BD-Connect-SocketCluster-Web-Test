BDC3 introduces a generic format to keep entire collections of entities up to date on the client side. This concept has been named "Data Channel", to contrast with the previous format of non-related messages. There is one channel for each entity type.

## channels
All channels names are of the format `/<entity-type>/<Company ID>`. The entity type name is written in kebab-case (lower case, dashes to separate words) to keep with the URL-like format.
There are some globally available entities (i.e. without an owner Company), the channel name format for these is `/<entity-type>-global` without a Company ID.

## available channels
*   endpoints
*   endpoint-groups
*   encoders
*   recorders
*   configurations
*   configurations-global
*   connections
*   connections-v-dolby
*   connection-templates
*   file-transfers
*   encoder-sessions
*   recordings
*   webrtc-groups
*   webrtc-streams
*   notifications-global
*   system-stats
*   company
    *   This one is a bit special, as the list only has one item (your own company). But that doesn't change the implementation, you still specify the company ID and handle the messages as usual
## message format
the channel receives messages of the format

```json
{
  "msg": <message name>,
  "data": <...>
}
```

The `data` key is there for all messages, but the content of it varies

## messages
### `init`
`data` is the entire current list of entities. Discard any you already have and use these.

### `add`
`data` is a newly created entity, add it to your list. If you already have an object with the same ID, replace it.

### `update`
`data` is an object with two fields, `id` and `data`. The ID identifies the entity being updated, ignore the message if you don't have it. `data` (the inner one) contains the changed fields. Shallow merge these onto the entity you already have.
Changes are detected only at the root level, so e.g. the whole `ndiSources` or `audioDevices` (endpoints) array or `parameters` object (connections) is sent when it changes.

### `delete`
`data` is the ID of an entity that has been deleted, remove it from your list.

## reference implementation
The reference implementation is in JavaScript for use with React. Showing everything here would go too far, knowledge of how to subscribe to channels and handle messages is assumed.
The following is the implementation of the message handlers. They each take one parameter, the (outer) data. `s` is a JavaScript object that holds the data array for all channels.
With React there isn't any more to do to get the GUI updated, with other frameworks you'll likely have to take further actions.

```javascript
function init(data)
{
  s[channelName] = data;
}

function add(item)
{
  const arr = s[channelName];
  if (!arr) return;
  const index = arr.findIndex(el => el.id === item.id);
  if (index === -1) arr.push(item);
  else arr[index] = item;
}

function update({id, data})
{
  const arr = s[channelName];
  if (!arr) return;
  const index = arr.findIndex(el => el.id === id);
  if (index === -1) return;
  Object.assign(arr[index], data);
}

function delete(id)
{
  const arr = s[channelName];
  if (!arr) return;
  const index = arr.findIndex(el => el.id === id);
  if (index !== -1) arr.splice(index, 1);
}
```