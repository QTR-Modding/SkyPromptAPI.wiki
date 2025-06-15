# SkyPrompt Papyrus API Documentation

The SkyPrompt Papyrus API allows you to create, display, and manage interactive prompts from Papyrus scripts. <br>
This enables mod authors to add custom UI prompts and handle user input directly from their scripts.

> ⚠️ [Link to full video explanation!](https://youtu.be/TTSWAxGN17o?si=Iocnwy4HXKhynKCc)

---

## Registering for SkyPrompt Events

Before you can send or receive prompt events, you must register your script or quest for SkyPrompt events.

### Register

```papyrus
int clientID = SkyPrompt.RegisterForSkyPromptEvent(myQuestOrScript)
```

- **Returns**: A unique client ID for your script.
- **Parameter**: `myQuestOrScript` is the script or quest object you want to receive events on.

### Unregister

```papyrus
bool success = SkyPrompt.UnregisterFromSkyPromptEvent(myQuestOrScript)
```

---

## Sending a Prompt

To display a prompt to the player:

```papyrus
bool success = SkyPrompt.SendPrompt(
    int clientID,
    string text,
    int eventID,
    int actionID,
    int promptType,
    Form refForm,
    int[] devices,
    int[] keys
)
```

- **clientID**: The ID returned by `RegisterForSkyPromptEvent`.
- **text**: The prompt text to display.
- **eventID**: An integer to identify the event.
- **actionID**: An integer to identify the action.
- **promptType**: The type of prompt (0 = SinglePress, 1 = Hold, 2 = HoldAndKeep).
- **refForm**: (Optional) The form the prompt is attached to.
- **devices**: Array of input device enums.
- **keys**: Array of key codes, one for each device.

> **Note**: `devices` and `keys` must be the same length.

---

## Removing a Prompt

```papyrus
SkyPrompt.RemovePrompt(int clientID, int eventID, int actionID)
```

---

## Handling Prompt Events

Your script will receive the `OnSkyPromptEvent` event when the player interacts with a prompt:

```papyrus
Event OnSkyPromptEvent(int clientID, int eventType, int eventID, int actionID, float deltaX, float deltaY)
    ; Handle the event here
EndEvent
```

- **clientID**: The client ID for your script.
- **eventType**: The type of event (see below).
> The full list of event types can be found [here](https://github.com/QTR-Modding/SkyPromptAPI/wiki/Prompt-Event-Types).
- **eventID**, **actionID**: Identifiers you specified.
- **deltaX**, **deltaY**: Analog input deltas from mouse or thumbstick movement (0 otherwise).

---

## Example

```papyrus
Scriptname MyPromptScript extends Quest

int myClientID

Event OnInit()
    myClientID = SkyPrompt.RegisterForSkyPromptEvent(self)
    
    int[] devices = new int[1]
    int[] keys = new int[1]
    devices[0] = 0 ; Keyboard
    keys[0] = 49 ; Key code for '1'
    
    SkyPrompt.SendPrompt(myClientID, "Press 1 to continue", 100, 0, 0, None, devices, keys)
EndEvent

Event OnSkyPromptEvent(int clientID, int eventType, int eventID, int actionID, float deltaX, float deltaY)
    if eventType == 0 ; Accepted
        Debug.Notification("Prompt accepted!")
        SkyPrompt.RemovePrompt(clientID, eventID, actionID)
    endif
EndEvent
```