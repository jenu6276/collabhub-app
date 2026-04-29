# Bug fixes: chat duplicates & task UI

## Summary

| Issue | Root cause | Fix |
|--------|------------|-----|
| Chat messages appear multiple times | (1) Server emitted `newMessage` twice. (2) Client added an optimistic row then applied socket events. (3) Socket listeners were never removed on channel change, so handlers stacked and each fired on every message. | Single emit per message, scoped to the channel room; removed optimistic append; `socket.off` in `useEffect` cleanup; server `joinChannel` joins one room and leaves the previous channel room. |
| Tasks not reflected in UI | (1) `GET /api/tasks/:channelId` returns `{ tasks: [...] }` but the client did `setTasks(res.data)`, so state was an object, not an array (wrong tab count / list / `.map`). (2) `updateTaskStatus` never refetched after PUT. (3) Client listened for `task_update` while the server emitted `taskUpdate`. | `setTasks` from `res.data.tasks`; `await fetchTasks()` after status update; align event name to `taskUpdate`; emit `taskUpdated` with `{ channelId }` after create/update so other clients in the room refresh. |

---

## Files changed

- `server/index.js` — Socket.IO: channel rooms, single broadcast, leave previous room on navigation, task events scoped to channel.
- `client/src/pages/ChannelDetail.jsx` — Listener cleanup, channel filtering, task API shape, refetch on status change, `taskUpdate` event name, `taskUpdated` emit for collaboration.

## Technical notes

### Channel rooms

Sockets join `channel:<channelId>` when the client emits `joinChannel` with the current route id. Messages and task notifications use `io.to('channel:<id>').emit(...)` so only clients viewing that channel receive events (and the sender gets one copy when in the same room).

### Backward compatibility

`fetchTasks` uses `res.data?.tasks ?? res.data` so either an array or `{ tasks }` from the API still works.
