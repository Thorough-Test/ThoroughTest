---
summary: Creates a channel that carries messages between Luau states.
---

# create_comm_channel

```luau
create_comm_channel() -> (any, BindableEvent)
get_comm_channel(id: any) -> BindableEvent
```

Lets two Luau states send messages to each other, like your script and code you ran inside an Actor. It returns an id and a channel, and any state can get the same channel by passing that id to `get_comm_channel`.

To use it, pass the id to your Actor code, then connect to `Channel.Event` on one side and call `Fire` on the other.

## Example

```luau
local Id, Channel = create_comm_channel()

Channel.Event:Connect(function(Message)
    print(Message) -- loaded
end)

run_on_actor(getactors()[1], [[
    local Id = ...
    get_comm_channel(Id):Fire("loaded")
]], Id)
```

### What a game script sees

Creating or using a channel can't add anything to the game that a script could find. A BindableEvent parented into the game fires `DescendantAdded`, for example.

## Must

- Return an id and a channel with an `Event`.
- Send every value through `get_comm_channel` in the same Luau state, nils included.
- Deliver messages from inside an Actor to the outside, including Roblox values like `Vector3`.
- Let code inside an Actor connect to the channel and receive messages from the outside.
- Add no instances that fire a game script's `DescendantAdded`.

## Should

- Have a `Fire` method on the returned channel, so sending doesn't need `get_comm_channel`.
