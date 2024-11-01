# Rule Creation Guide

## Basic Rules

The simplest way to create a rule is to use a basic text match. However, remember that simpler rules can have broader effects.

```
ExampleUser     # Blocks ANY content containing "ExampleUser"
!commands       # Blocks ANY content containing "!commands"
```

**⚠️ Important:** Simple rules like these will match *anywhere* in messages, usernames, or replies. Consider using more specific rules for better control.

## Specific Rule Types

### 1. Display Name Rules
To block specific users:
```
display-name=NightBot
display-name=StreamElements
```
This only blocks messages from these exact usernames.

### 2. User ID Rules
For more precise user blocking:
```
user-id=123456789
```
**Advantage:** User IDs never change, even if the user changes their display name.

### 3. User Type Rules
Block based on user categories:
```
user-type=mod
user-type=subscriber
```

### 4. Message Content Rules
To block specific message patterns:
```
:this is an example message    # Blocks this exact message
example phrase                 # Blocks messages containing this phrase
!gamble                        # Blocks messages containing this command
```

## Best Practices

1. **Be Specific**
   - ❌ Bad: `hello` (blocks any message containing "hello")
   - ✅ Good: `display-name=SpamBot123` (blocks specific user)

2. **Common Bot Blocking**
   ```
   display-name=StreamElements
   display-name=Nightbot
   display-name=Moobot
   display-name=Fossabot
   ```

3. **Common Command Blocking**
   ```
   !join
   !gamble
   !followage
   !watchtime
   ```

## Finding Removed Messages

- All blocked messages appear in the browser console as warnings
- Format: `removed message: [message data]`

## Notes

- Rules are case-sensitive
- More specific rules reduce false positives
- The extension stores rules locally for privacy

⚠️ Remember: The more specific your rules, the less likely they are to accidentally block desired content.