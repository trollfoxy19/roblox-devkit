# Server-side ability cooldowns

Copy `src/Cooldown.luau` into a `ModuleScript` named `Cooldown` in `ServerScriptService`.

## Ability cooldown example

```luau
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Cooldown = require(game.ServerScriptService.Cooldown)

local abilityCooldowns = {
	dash = Cooldown.new(3),
	fireball = Cooldown.new(8),
}

local remote = ReplicatedStorage:WaitForChild("UseAbility")

remote.OnServerEvent:Connect(function(player, abilityId)
	-- Validate untrusted client input against a server-side allowlist.
	if typeof(abilityId) ~= "string" then
		return
	end

	local cd = abilityCooldowns[abilityId]
	if not cd then
		return
	end

	-- Also verify character state and gameplay permissions before acting.
	local character = player.Character
	local humanoid = character and character:FindFirstChildOfClass("Humanoid")
	if not humanoid or humanoid.Health <= 0 then
		return
	end

	-- Build keys on the server so clients cannot spoof or share another player's key.
	local key = tostring(player.UserId)
	if not cd.tryStart(key) then
		return
	end

	-- Perform the server-authoritative ability effect here.
end)

Players.PlayerRemoving:Connect(function(player)
	local key = tostring(player.UserId)
	for _, cd in pairs(abilityCooldowns) do
		cd.clear(key)
	end
end)
```

## Why client-side cooldowns are not authoritative

A client controls its own memory and scripts, so any cooldown tracked only on the client can be bypassed, reset, or ignored by firing the `RemoteEvent` directly. Never accept cooldown durations, timestamps, or ready flags from the client.

Client-side timers are still useful for responsive UX (such as disabling an ability button or displaying a countdown), but the server must remain the source of truth that validates inputs, checks player state and permissions, and gates execution with `tryStart`.

## API notes and testing

- `Cooldown.new(duration, clock?)` asserts that `duration >= 0` and `duration < math.huge`. The optional `clock` defaults to `os.clock`, and you can pass a stub clock for deterministic unit tests.
- `remaining(key)` returns the seconds left before `key` can start again (`0` when ready).
- `clear(key)` removes the stored deadline for `key`. Always clear player keys in `Players.PlayerRemoving` so the internal `deadlines` table does not grow unboundedly.

Run the unit tests from the repository root with the standalone Luau CLI:

```sh
luau tests/Cooldown.spec.luau
```
