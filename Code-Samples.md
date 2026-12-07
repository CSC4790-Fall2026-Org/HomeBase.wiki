### Code Snippet #1: "Right Now" — Who's Home

```typescript
// --------------------------------------------------
// "RIGHT NOW" — WHO'S HOME
// Only personal events count. Reminders never mark anyone as away.
// --------------------------------------------------

const nowDateString = toDateString(now);
const nowTimeString = `${pad2(now.getHours())}:${pad2(now.getMinutes())}`;

const rightNowStatuses = useMemo(() => {
  return roommates.map((roommate) => {
    const awayEvent = visibleEvents.find((event) => {
      if (event.type !== "event") return false;
      if (event.roommateId !== roommate.id) return false;
      if (event.visibility !== "house") return false;

      const starts = getOccurrenceStarts(event, nowDateString, nowDateString);
      if (starts.length === 0) return false;

      if (event.allDay) return true;
      if (!event.startTime || !event.endTime) return false;

      return (
        nowTimeString >= event.startTime && nowTimeString < event.endTime
      );
    });

    return { roommate, awayEvent };
  });
}, [roommates, visibleEvents, nowDateString, nowTimeString]);
```

### Code Snippet #2: Event Visibility and Privacy

```typescript
// Private events are only ever shown to the person who made them.
const visibleEvents = useMemo(
  () =>
    events.filter(
      (event) => event.visibility === "house" || event.roommateId === user?.uid
    ),
  [events, user?.uid]
);
```
### Code Snippet #3: Assigning Tasks to House Members

```tsx
{members.map((member) => (
  <TouchableOpacity
    key={member.id}
    style={[
      styles.assignOption,
      assignedTo === (member.userId || member.id) &&
        styles.assignOptionSelected,
    ]}
    onPress={() => {
      setAssignedTo(member.userId || member.id);
      setAssignedToName(
        member.name ||
          member.email ||
          "House member"
      );
    }}
    activeOpacity={0.7}
  >
    <Text
      style={[
        styles.assignText,
        assignedTo === (member.userId || member.id) &&
          styles.assignTextSelected,
      ]}
    >
      {member.name ||
        member.email ||
        "House member"}
    </Text>
  </TouchableOpacity>
))}
```